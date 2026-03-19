# Mock 설정 누락 감지 방법 트레이드오프

## 배경

`actor` 기반 Mock에서 `PermissionStatus?` (옵셔널)를 반환 타입 `PermissionStatus`로 반환해야 하는 상황.
테스트에서 `setCheckResult()` 호출을 놓쳤을 때 이를 감지하고 싶었고, 어떤 방식이 가장 안전한지 논의했다.

```swift
actor MockMicrophonePermissionService: MicrophonePermissionService {
    private var checkResult: PermissionStatus?  // 설정 누락을 감지하기 위해 옵셔널 유지

    func checkPermission() async -> PermissionStatus {
        // 여기서 nil일 때 어떻게 처리할 것인가?
    }
}
```

---

## 고민한 선택지들

### Option 1: `XCTFail` + 가짜 값 반환

```swift
guard let checkResult else {
    XCTFail("checkResult이 설정되지 않았습니다.")
    return .notDetermined  // 가짜 값
}
return checkResult
```

- **장점**: 다른 테스트 계속 실행됨
- **단점**: `XCTFail` 이후에도 `.notDetermined`라는 가짜 값으로 실행이 계속됨 → 이후 어서션이 오진단될 수 있음

---

### Option 2: `preconditionFailure`

```swift
guard let checkResult else {
    preconditionFailure("checkResult이 설정되지 않았습니다.")
}
return checkResult
```

- **장점**: 가짜 값 전파 없음, 설정 누락 시 즉시 명확한 크래시
- **단점**: 프로세스 전체 중단 → 같은 실행의 다른 테스트도 못 함

---

### Option 3: `XCTFail` + `continueAfterFailure = false`

```swift
// setUp()에서 설정
continueAfterFailure = false

// Mock에서
guard let checkResult else {
    XCTFail("checkResult이 설정되지 않았습니다.")
    return .notDetermined
}
```

- **장점**: 현재 테스트만 즉시 중단 (가짜 값 전파 없음), 다른 테스트는 계속 실행
- **단점**: `setUp()`에서 설정해야 하는데, `actor` 타입 프로퍼티 초기화 시 Swift 6 동시성 경고 발생

---

### Option 4: non-optional + 기본값

```swift
private var checkResult: PermissionStatus = .notDetermined
```

- **장점**: 가장 단순
- **단점**: 설정 누락 자체를 감지하지 못함

---

## 트레이드오프 요약

세 가지 목표를 동시에 만족하는 단일 해법이 없다:

| | 오염 없음 | 다른 테스트 실행 | 동시성 경고 없음 |
|---|---|---|---|
| XCTFail + 가짜 값 (Option 1) | ✗ | ✓ | ✓ |
| preconditionFailure (Option 2) | ✓ | ✗ | ✓ |
| XCTFail + continueAfterFailure=false (Option 3) | ✓ | ✓ | ✗ |
| non-optional + 기본값 (Option 4) | — | ✓ | ✓ |

- **오염 없음**: `XCTFail` 이후 가짜 값이 이후 어서션에 영향을 주지 않는가
- **다른 테스트 실행**: 현재 테스트 실패가 다른 테스트 메서드 실행을 막지 않는가
- **동시성 경고 없음**: Swift 6에서 `actor` 타입 초기화 시 경고가 없는가

---

## 관련 맥락

- `setUp() async throws`를 사용하면 동시성 경고는 해결되지만, `Task` 취소 테스트처럼 저장 프로퍼티에 접근하는 비동기 작업에서 또 다른 격리 문제가 발생할 수 있음
- `makeSUT()` 패턴으로 저장 프로퍼티 자체를 없애면 동시성 문제는 해결되지만, `continueAfterFailure` 설정 위치가 어색해짐
