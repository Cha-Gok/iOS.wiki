[[비동기테스트|전체 개요로 돌아가기]]

## 2세대: Swift Concurrency 등장과 과도기 (Swift 5.5 ~ 5.6)

### 요약

2세대에서는 `async/await`, `Task.cancel()`, `Task.checkCancellation()`이 도입되어 취소가 **언어 차원의 표준 메커니즘**으로 승격되었다.  
그러나 테스트에서는 여전히 `Task.sleep`을 남용해 “작업이 어느 정도 진행되었을 것”을 실제 시간으로 추측하는 패턴이 남아 있었고, 이는 1세대와 같은 Flaky 문제를 반복하게 만들었다.  
즉, 취소 기초 체계는 정비되었지만, **테스트 기법은 아직 시간 기반 사고에서 완전히 벗어나지 못한 과도기**였다.

### 3.1. `async/await` & 협력적 취소(Cooperative Cancellation)

#### 대표적인 패턴

```swift
struct FetchUseCase {
    func execute() async throws -> String {
        try Task.checkCancellation()

        // 어떤 비동기 작업
        try await Task.sleep(nanoseconds: 1_000_000_000)
        try Task.checkCancellation()

        return "OK"
    }
}
```

```swift
func test_execute_cancelled() async {
    let task = Task {
        try await FetchUseCase().execute()
    }

    task.cancel()

    await XCTAssertThrowsErrorAsync(
        try await task.value,
        errorType: CancellationError.self
    )
}
```

여기서 `XCTAssertThrowsErrorAsync`는 예시 헬퍼라고 가정:

```swift
func XCTAssertThrowsErrorAsync<T, E: Error>(
    _ expression: @autoclosure () async throws -> T,
    errorType: E.Type,
    file: StaticString = #filePath,
    line: UInt = #line
) async {
    do {
        _ = try await expression()
        XCTFail("에러가 발생해야 했습니다", file: file, line: line)
    } catch is E {
        // OK
    } catch {
        XCTFail("예상치 못한 에러: \(error)", file: file, line: line)
    }
}
```

#### 베스트 케이스

- 비즈니스 코드가 **중요한 지점마다 `Task.checkCancellation()`** 을 호출한다.
- 테스트에서는 `Task`를 만들고 곧바로 `cancel()`을 호출한 뒤, `task.value`를 기다리며 `CancellationError`를 기대한다.
- 취소가 표준화된 방식으로 에러를 던지므로, do/catch 혹은 전용 헬퍼로 깔끔하게 검증 가능하다.

#### 과도기적 한계

- `Task.checkCancellation()`은 *협력적* 이므로, **실제로 그 줄에 도달해야 취소가 반영**된다.
- 그 줄에 도달하기 전에 `await`하는 지점(예: `Task.sleep`, 네트워크, I/O 등)들이 있으면,
  - “테스트에서 언제 `cancel()`을 걸어야 하는지” 다시 타이밍 문제가 생긴다.

### 3.2. `Task.sleep` 남용이라는 새 안티 패턴

```swift
func test_execute_cancelled_in_middle() async {
    let task = Task {
        try await FetchUseCase().execute()
    }

    // 비즈니스 로직이 시작될 시간을 주기 위해
    try? await Task.sleep(nanoseconds: 100_000_000)
    task.cancel()

    await XCTAssertThrowsErrorAsync(
        try await task.value,
        errorType: CancellationError.self
    )
}
```

#### 문제점

- 1세대와 동일하게, **진짜 시간에 의존**하고 있다.
- 느린 환경(CI, 구형 디바이스)에서는 `sleep(0.1초)` 동안 로직이 아직 시작도 안 할 수 있다.
- 반대로 매우 빠른 환경에서는 이미 로직이 거의 끝난 후에 `cancel()`이 걸릴 수도 있다 → 기대와 다른 경로로 끝난다.

#### 자주 하는 실수

- “async/await로 바꿨으니 이제 괜찮겠지”라고 생각하지만, 여전히 테스트에 `Task.sleep`을 여기저기 넣어 타이밍을 맞춘다.
- 취소를 검증할 때도 “실제 경과 시간”에 의존하는 설계를 그대로 유지한다.

### 현대적 대안으로의 연결

2세대의 핵심 한계는 \"언어적으로는 취소를 알 수 있는데, **테스트는 여전히 시간으로 흐름을 추측**한다\"는 점이다.  
이후 세대에서는 다음과 같은 방향으로 이 문제를 풀어 간다.

- [[비동기테스트 - 3세대 Deterministic|3세대: 스케줄링 제어와 결정론적 테스트]]에서 `Task.yield()`를 통해 **실행 기회 자체를 제어**한다.
- 같은 파일에서 `Clock`/`TestClock`으로 **실제 시간을 멈추고, 논리 시간만 점프**시키는 패턴을 도입한다.

