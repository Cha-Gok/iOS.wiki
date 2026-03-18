# [의사결정] Data 레이어 시스템 프레임워크 추상화: Service vs Repository

- **작성일**: 2026-03-18
- **관련 기술**: #Swift #CleanArchitecture #TDD #AVFoundation #DataLayer

---

## 🚀 배경 및 목표

Data 레이어에서 `DefaultVoiceRecordRepository`를 TDD로 구현하려면
`AVAudioRecorder` / `AVAudioSession` (시스템 프레임워크)을 직접 사용할 수 없습니다.
두 클래스 모두 final 클래스 또는 싱글톤이라 테스트 환경에서 교체가 불가능하기 때문입니다.

이를 해결하기 위해 **Data 레이어 내부에 테스트 가능한 추상화 레이어**를 추가하기로 했고,
이 레이어의 네이밍 기준을 세울 필요가 있었습니다.

- **목표**: 시스템 프레임워크를 감싸는 내부 추상화 레이어의 네이밍 기준 수립.

---

## 💡 고민한 대안들

### Option 1: Repository

- **구조**: `AudioRecorderRepository`, `AudioSessionRepository`
- **장점**:
  - 프로젝트 내 기존 Repository 네이밍 패턴과 형태가 일치함.
- **단점**:
  - 이 프로젝트에서 `Repository`는 Domain 계층에서 정의한 **데이터 영속성 계약**을 의미함.
  - 시스템 API 래퍼에 같은 접미사를 붙이면 **역할 혼동** 발생.
  - 실제로 데이터를 저장/조회하지 않는 레이어에 Repository를 붙이는 것은 의미적으로 부정확.

### Option 2: Service

- **구조**: `AudioRecorderService`, `AudioSessionService`
- **장점**:
  - **시스템 리소스 제어 / 행위 캡슐화** 역할을 이름으로 명확히 표현.
  - `Repository`는 Domain 계약 전용으로 유지되어 레이어 간 역할 구분이 명확해짐.
  - TCA 등 특정 프레임워크에 종속되지 않으며, 비TCA iOS 프로젝트에서 광범위하게 사용됨.
- **단점**:
  - Clean Architecture 원서(Robert C. Martin)의 공식 용어(`Gateway`)는 아님.
  - 프로젝트에 새로운 네이밍 패턴이 추가됨.

### Option 3: Client

- **구조**: `AudioRecorderClient`, `AudioSessionClient`
- **장점**:
  - Point-Free/TCA가 시스템 프레임워크 래퍼에 채택한 관례.
- **단점**:
  - 이 프로젝트는 TCA를 사용하지 않으므로 근거가 성립하지 않음.
  - TCA를 모르는 팀원에게 낯선 표현.

---

## ✅ 결정과 근거

**최종 선택**: **Option 2 (Service)**

- **선택 이유**:
  1. `Repository`는 Domain이 정의한 데이터 계약이라는 팀 내 합의가 이미 존재함.
     시스템 API 래퍼에 Repository를 붙이면 이 합의가 무너짐.
  2. AVAudioSession / AVAudioRecorder는 마이크 제어, 오디오 엔진 동작이라는 **행위**를 담당하며,
     데이터 저장소(persistence)가 아님.
  3. 이 프로젝트는 TCA를 사용하지 않으므로 `Client`(Point-Free/TCA 관례)보다
     프레임워크 비종속적인 `Service`가 더 적합함.

- **트레이드오프**: Service 접미사가 프로젝트에 처음 등장하는 패턴이지만,
  역할이 다른 것을 다르게 부르는 비용은 감수할 수 있다고 판단했습니다.

---

## 🛠 구현 포인트

### 최종 구조

```
[Domain]   VoiceRecordStartRepository   (protocol, public)  ← 계약 정의
           VoiceRecordPauseRepository   (protocol, public)
           VoiceRecordResumeRepository  (protocol, public)
           VoiceRecordFinishRepository  (protocol, public)
                        ↑
[Data]     DefaultVoiceRecordRepository (struct, internal)  ← Domain 프로토콜 채택
                        ↓ 의존성 주입
           AudioSessionService          (protocol, internal) ← AVAudioSession 래퍼 (STT 재사용 가능)
           AudioRecorderService         (protocol, internal) ← AVAudioRecorder 래퍼
                        ↑
           DefaultAudioSessionService   (struct, internal)
           DefaultAudioRecorderService  (struct, internal)
```

> **AudioSessionService를 분리 유지한 이유**
> AVAudioSession은 앱 전체의 오디오 환경(카테고리, 라우팅, 인터럽트)을 관리하는 싱글톤으로,
> VoiceRecord 외에 STT(#48) 등 오디오를 다루는 다른 기능에서도 재사용될 수 있다.
> AudioRecorderService와 합치면 이 재사용 가능성이 사라지므로 분리를 유지한다.

### 호출 흐름

```mermaid
sequenceDiagram
    participant UC as UseCase (Domain)
    participant Repo as DefaultVoiceRecordRepository (Data)
    participant SS as AudioSessionService
    participant RS as AudioRecorderService
    participant AVS as AVAudioSession (System)
    participant AVR as AVAudioRecorder (System)

    UC->>Repo: startRecording()
    Repo->>SS: configureSession()
    SS->>AVS: setCategory(.record)
    AVS-->>SS: success
    SS-->>Repo: success
    Repo->>RS: startRecording()
    RS->>AVR: record()
    AVR-->>RS: AsyncStream<Waveform>
    RS-->>Repo: AsyncStream<Waveform>
    Repo-->>UC: AsyncStream<Waveform>

    UC->>Repo: finishRecording()
    Repo->>RS: stopRecording()
    RS->>AVR: stop()
    AVR-->>RS: fileURL, duration
    RS-->>Repo: VoiceRecord
    Repo-->>UC: VoiceRecord
```

### 테스트 시 흐름 (Mock 교체)

```mermaid
sequenceDiagram
    participant Test as XCTestCase
    participant Repo as DefaultVoiceRecordRepository
    participant MSS as MockAudioSessionService
    participant MRS as MockAudioRecorderService

    Test->>Repo: init(sessionService: Mock, recorderService: Mock)
    Test->>Repo: startRecording()
    Repo->>MSS: configureSession()
    MSS-->>Repo: (미리 설정한 결과 반환)
    Repo->>MRS: startRecording()
    MRS-->>Repo: (미리 설정한 스트림 반환)
    Repo-->>Test: AsyncStream<Waveform>
    Test->>Test: XCTAssert(...)
```

### 테스트에서의 활용

```swift
// 테스트 시 Mock으로 교체
let repository = DefaultVoiceRecordRepository(
    sessionService: MockAudioSessionService(),
    recorderService: MockAudioRecorderService()
)
```

---

## 📈 결과 및 배운 점

- **네이밍 근거는 팀의 기술 스택과 분리될 수 없다.**
  처음에 `Client`를 선택했지만, 이는 Point-Free/TCA의 관례였고 이 프로젝트는 TCA를 사용하지 않는다.
  커뮤니티 관례를 따를 때는 "우리가 그 맥락 안에 있는가"를 먼저 확인해야 한다.

- **이미 팀 내 합의가 있는 용어는 일관성 있게 지켜야 한다.**
  `Repository`를 Domain 계약 전용으로 사용하기로 한 합의가 존재했기 때문에,
  시스템 API 래퍼에 같은 접미사를 붙이는 것은 그 합의를 무너뜨리는 행위였다.
  네이밍 결정은 항상 기존 팀 합의와 충돌하지 않는지 먼저 검토해야 한다.

- **테스트 가능성은 설계 초기에 고려해야 한다.**
  AVAudioRecorder / AVAudioSession은 final 클래스 또는 싱글톤이라 직접 Mock이 불가능하다.
  이런 시스템 프레임워크 의존성은 처음부터 추상화 레이어를 사이에 두고 설계해야
  나중에 테스트 불가능한 구조가 되는 것을 막을 수 있다.

---

## 🔗 참고 자료

- [Robert C. Martin's Blog: The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [멀티 모듈 환경에서의 데이터 레이어 프로토콜 설계](../고민/멀티-모듈-환경에서의-데이터-레이어-프로토콜-설계.md)
- [이슈 #46 DefaultVoiceRecordRepository 구현](https://github.com/Cha-Gok/iOS/issues/46)
