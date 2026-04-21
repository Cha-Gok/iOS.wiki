# [ADR] STT Repository 동시 요청 처리: 에러 반환에서 큐잉으로

> **작성일**: 2026-04-21
> **관련 기술**: #Speech #actor #SwiftConcurrency #Repository

## 상태 (Status)
승인됨 (Accepted)

## 🚀 1. 배경 및 목표 (Context & Goals)

`DefaultSTTRepository`는 actor 공유 인스턴스가 전역 `currentTask: SFSpeechRecognitionTask?` 단 하나만 보유하며, 진입 가드가 다음과 같다.

```swift
guard currentTask == nil else { throw .transcribeFailed }
```

### 호출 구조

```
VoiceNoteAnalysisService (voiceNoteID별 Task 1개 보장)
        │
        ▼
DefaultSTTRepository (actor 공유 인스턴스, currentTask 1개)
```

### 문제점

- `VoiceNoteAnalysisService`는 **같은 voiceNoteID**의 중복 enqueue만 막는다. **서로 다른 voiceNote**의 병렬 `transcribe` 호출은 막지 않는다.
- 녹음 1의 STT가 진행 중(10~20초)인 상태에서 녹음 2가 종료되면 `enqueue(2)` → 두 번째 `transcribe`가 가드에 걸려 즉시 `.transcribeFailed`를 던진다.
- `VoiceNoteAnalysisService`의 catch 블록은 이를 "진짜 실패"로 간주해 voiceNote 2를 `.transcriptionFailed` 상태로 persist한다. 사용자에게 **"음성 인식에 실패했습니다"** 메시지가 노출된다.
- 실제로는 실패가 아니라 **단지 먼저 실행 중**이었을 뿐인데, `.transcribeFailed` 코드가 "진짜 Speech Framework 실패"와 "일시적 busy"를 구분하지 못한다.

### 추가 배경

Apple의 `SFSpeechRecognizer`는 디바이스당 동시 인식 요청에 제약이 있으며, 특히 `requiresOnDeviceRecognition = true`에서는 제약이 엄격하다. 서버 모드(`false`)여도 과도한 동시 요청은 디바이스 리소스와 네트워크에 부담을 준다.

## 💡 2. 고민한 대안들 (Options Considered)

### Option A: Repository 내부 큐잉
`transcribe` 진입 시 앞선 작업이 있으면 끝날 때까지 `await`로 대기하고 순차 실행.

- **장점**
  - 책임 분리 명확: 호출 측은 ID별 중복만 관리, Repository는 자기 자원을 스스로 순차화
  - Speech Framework 부하 안정 (암묵적 rate limit)
  - `.transcribeFailed` 의미가 "진짜 실패"로 단순화
- **단점**
  - 두 번째 호출은 앞 호출 완료까지 대기 (체감 지연 증가)

### Option B: 병렬 허용
`currentTask` 공유 제거, 메서드 로컬 변수로 `SFSpeechRecognizer` 인스턴스 격리. `cancelAll` 등 제어를 위해 "진행 중 Task 집합"을 새로 관리.

- **장점**
  - 여러 건 동시 처리로 전체 소요 시간 단축 가능
- **단점**
  - Speech Framework 동시성 한계 노출 (디바이스 리소스, 네트워크 부하)
  - 취소/정리 로직 복잡도 증가

### Option C: 에러 케이스만 분리 (`.alreadyTranscribing`)
최소 수정으로 에러 의미만 분리하고, 호출 측(`VoiceNoteAnalysisService`)이 이 에러를 catch해 `.transcriptionFailed`로 persist하지 않고 재시도 로직을 추가.

- **장점**
  - 변경 범위 최소
- **단점**
  - 호출 측에 책임 전가. Repository가 자기 자원 상태를 알면서 호출자에게 판단을 강요 (추상화 누수)
  - 재시도 백오프, 큐 관리 로직을 Service에 새로 만들어야 함 — 결국 Option A를 호출 측에서 다시 구현하는 격

## ✅ 3. 결정 및 근거 (Decision & Rationale)

- **최종 선택**: **Option A (Repository 내부 큐잉)**
- **선택 이유**:
  1. **책임 분리**: Repository가 자기 자원 사용 순차화를 맡는 게 자연스럽다. 호출 측이 Repository의 내부 상태를 알아야 하면 추상화 누수.
  2. **에러 의미의 순수성**: `.transcribeFailed`는 이제 "Speech Framework가 실제로 실패"만 의미한다. 로깅/모니터링/사용자 메시지가 전부 명확해진다.
  3. **Framework 정합**: `SFSpeechRecognizer`는 디바이스 리소스 제약이 있어 순차 처리가 안전.
- **Trade-offs**
  - 얻은 것: 에러 명확성, 호출 측 단순화, Framework 부하 안정
  - 포기한 것: 동시 처리로 얻을 수 있었던 총 소요 시간 단축

## 🛠 4. 구현 포인트 (Implementation Details)

### Before
```swift
public func transcribe(audioFilePath: String) async throws(STTRepositoryError) -> Transcript {
    guard !Task.isCancelled else { throw .cancelled }
    guard currentTask == nil else { throw .transcribeFailed }  // ❌ 즉시 실패
    // ... 실제 인식
}
```

### After (스케치)
```swift
// actor 내부 대기 큐
private var pendingContinuations: [CheckedContinuation<Void, Never>] = []

public func transcribe(audioFilePath: String) async throws(STTRepositoryError) -> Transcript {
    guard !Task.isCancelled else { throw .cancelled }

    // 앞 작업이 있다면 대기
    while currentTask != nil {
        await withCheckedContinuation { continuation in
            pendingContinuations.append(continuation)
        }
        if Task.isCancelled { throw .cancelled }
    }

    defer { wakeUpNext() }
    // ... 기존 인식 로직
}

private func wakeUpNext() {
    guard !pendingContinuations.isEmpty else { return }
    pendingContinuations.removeFirst().resume()
}
```

### 구현 시 고려사항
- **취소 전파**: 대기 중 호출자의 Task가 cancel되면 `withCheckedContinuation`은 즉시 풀리지 않는다. `withTaskCancellationHandler`로 감싸 취소 시점에 대기 continuation을 `resume`하고 큐에서 제거해야 한다.
- **에러 전염 방지**: 앞 작업이 fail로 끝나도 다음 호출자는 **새로운 transcribe**를 시작할 뿐. 실패가 큐에 있는 다음 호출자에게 전염되지 않는다.
- **에러 타입 불변**: `.transcribeFailed`의 *의미*가 좁혀질 뿐, enum 케이스 변경은 불필요.

## 📈 5. 결과 및 배운 점 (Results & Learnings)

- **성과/결과**
  - 동시 녹음 종료 시나리오에서 두 번째 노트가 `.transcriptionFailed`로 오탐되는 현상 제거
  - 에러 로그의 신뢰성 확보 — `.transcribeFailed`는 이제 "진짜 실패"만 의미
- **배운 점**
  - `actor`의 공유 상태는 호출의 시리얼화를 "자동 보장"하지 않는다. actor는 **메서드 내부 상태 접근**을 순차화할 뿐, **외부 자원 점유**의 순차화는 명시적 큐가 필요하다.
  - Repository가 보호해야 할 것은 "내부 변수"가 아니라 "외부 자원(SFSpeechRecognitionTask)"이라는 관점에서 설계를 다시 봐야 한다.
- **향후 과제**
  - Stuck 상태 복구 정책 — 앱 재기동 시 DB에 잔존하는 `.transcribing` / `.summarizing` / `.regenerating` 감지 및 revert
  - Locale 하드코딩(ko-KR) 제거, `LanguageRepository`에서 주입
  - 오프라인 fallback (`requiresOnDeviceRecognition` 동적 설정)

## 🔗 6. 참고 자료 (References)
- [Apple Speech Framework — `SFSpeechRecognizer`](https://developer.apple.com/documentation/speech/sfspeechrecognizer)
- 관련 코드: `DefaultSTTRepository`, `VoiceNoteAnalysisService`
