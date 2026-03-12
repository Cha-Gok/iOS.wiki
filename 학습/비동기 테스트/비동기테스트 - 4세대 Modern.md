[[비동기테스트|전체 개요로 돌아가기]]

## 4세대: 무상태(Stateless) 대기와 최신 테스트 프레임워크 (현재 ~ Swift 6)

### 요약

4세대에서는 `AsyncStream.never`를 활용해 CPU/시간을 거의 쓰지 않는 **무한 대기(suspended) 상태**를 만들고, 그 위에서 In‑Flight Cancellation을 결정론적으로 테스트하는 패턴이 자리 잡았다.  
또한 Swift Testing의 `#expect(throws:)` 매크로와 Strict Concurrency + actor 기반 Mock를 조합해, 취소 에러와 그 부수 효과(상태 변화)를 간결하고 안전하게 검증할 수 있게 되었다.  
이 단계에서 비동기 취소 테스트는 **표현력, 성능, 안정성 측면에서 성숙한 형태**에 도달한다.

### 5.1. `AsyncStream.never`로 완벽한 “멈춤” 시뮬레이션

- `AsyncSequence`의 일종인 `AsyncStream`을 사용하면, 의도적으로 **절대 값이 나오지 않는 스트림**을 만들 수 있다.

```swift
extension AsyncStream where Element == Never {
    static var never: AsyncStream<Never> {
        AsyncStream<Never> { _ in }
    }
}
```

- 이제, 비즈니스 로직에서 어떤 작업이 “무한 대기” 상태에 들어간다고 가정해보자.

```swift
struct LongRunningUseCase {
    func execute() async throws {
        try Task.checkCancellation()

        for await _ in AsyncStream<Never>.never {
            // 절대 도달하지 않음
        }

        // 여기도 절대 도달하지 않음
    }
}
```

#### 테스트에서의 In‑Flight Cancellation

```swift
func test_longRunning_cancel_in_flight() async {
    let task = Task {
        try await LongRunningUseCase().execute()
    }

    // Task가 for-await 루프에 진입할 시간을 준다
    await Task.yield()

    task.cancel()

    await XCTAssertThrowsErrorAsync(
        try await task.value,
        errorType: CancellationError.self
    )
}
```

#### 이 패턴의 장점

- `AsyncStream.never`는 **CPU를 쓰지 않고** Task를 `suspended` 상태로 만든다.
- 실제 시간도 필요 없다. 단지 `yield` 한 번으로 “들어갔음”을 확보하고, 곧바로 취소를 걸 수 있다.
- “실행 도중 취소(In‑Flight Cancellation)”을 **가장 빠르고 안정적으로 재현**할 수 있는 패턴 중 하나다.

#### 워스트 케이스 / 주의점

- 프로덕션 코드에 실제로 `AsyncStream.never`를 사용하면 **실제 로직이 영원히 끝나지 않는 버그**를 만들 수 있다.
- 이 패턴은 “테스트용/Mock용” 패턴으로 한정하거나, 실제 비즈니스 상황에서는 명시적 타임아웃/종료 조건을 둬야 한다.

#### 자주 하는 실수

- 무한 대기 패턴을 도입하면서 취소 체크를 빠뜨림 → `cancel()`해도 Task가 종료되지 않는 버그.
- `Never`가 아닌 다른 `Element` 타입의 스트림에서, 더 이상 값이 나오지 않아도 루프를 빠져나오게 만들지 않고 **영원히 기다리게** 만드는 설계.

### 5.2. Swift Testing 도입 후 (`#expect(throws:)` 기반) 취소 테스트

- Swift 5.9+에서 발표된 **Swift Testing**(일명 “새 테스트 프레임워크”)는 `XCTest` 대신 `#expect` 매크로 기반의 테스트 스타일을 제공한다.
- 취소 테스트 예시:

```swift
import Testing

@Test
func execute_cancelled_throws_cancellationError() async {
    let task = Task {
        try await LongRunningUseCase().execute()
    }

    await Task.yield()
    task.cancel()

    await #expect(throws: CancellationError.self) {
        try await task.value
    }
}
```

#### 장점

- `do-catch` + `XCTFail`를 매번 작성할 필요 없이, 한 줄로 “이 블록은 `CancellationError`를 던져야 한다”를 표현할 수 있다.
- async 컨텍스트와 자연스럽게 맞물려, 비동기 취소 테스트의 표현력이 좋아진다.

#### 자주 하는 실수

- `#expect(throws:)`를 쓸 때, **테스트할 비동기 블록 자체가 제대로 취소 포인트에 도달하지 않았는데** 그냥 `cancel()` 후 곧바로 `#expect`를 호출 → 여전히 타이밍 문제가 존재한다.
- `throws:` 타입을 구체적으로 지정하지 않고, 단순히 “어떤 에러든 던지면 됨”으로 테스트를 써버려 취소인지, 로직 에러인지 구분이 안 된다.

### 5.3. Strict Concurrency + Actor 기반 안전한 상태 검증

- Swift 6의 Data‑Race Safety(엄격한 동시성) 정책 아래에서는,
  - 공유 mutable state는 `actor`나 `isolated` 컨텍스트로 보호해야 한다.
  - 취소 상태를 검증하는 Mock도 **actor 기반으로 설계하는 것이 자연스러워진다.**

#### 예시: 취소 관찰용 Mock Actor

```swift
actor CancellationObserver {
    private(set) var didCancel = false

    func markCancelled() {
        didCancel = true
    }
}

struct CancellableUseCase {
    let observer: CancellationObserver

    func execute() async throws {
        try Task.checkCancellation()
        do {
            // 무한 대기 혹은 긴 작업
            for await _ in AsyncStream<Never>.never { }
        } catch is CancellationError {
            await observer.markCancelled()
            throw CancellationError()
        }
    }
}
```

테스트:

```swift
@Test
func execute_marks_observer_on_cancellation() async {
    let observer = CancellationObserver()
    let useCase = CancellableUseCase(observer: observer)

    let task = Task {
        try await useCase.execute()
    }

    await Task.yield()
    task.cancel()

    await #expect(throws: CancellationError.self) {
        try await task.value
    }

    let didCancel = await observer.didCancel
    #expect(didCancel == true)
}
```

#### 베스트 케이스

- 취소의 부수 효과(예: 로깅, 리소스 정리, 상태 플래그 변경)를 **actor 내부 상태로 안전하게 검증**할 수 있다.
- Data‑race 없이, 멀티 스레드 환경에서도 일관된 테스트 결과를 얻을 수 있다.

#### 자주 하는 실수

- actor를 사용하면서도 프로퍼티를 `nonisolated`로 만들어버리거나, 동기 접근을 허용해 strict 모드에서 경고/에러 발생.
- 취소 핸들링을 `catch` 에서만 처리하고, `Task.checkCancellation()` 호출을 잊어버려 실제로는 취소가 잘 안 걸리는 코드.

### 이전 세대와의 연결

- [[비동기테스트 - 3세대 Deterministic|3세대: 스케줄링 제어와 결정론적 테스트]]에서 다룬 `Task.yield`, `Clock`, `withCheckedContinuation` 기법 위에,
  - `AsyncStream.never`를 얹어 CPU/시간을 쓰지 않는 정지를 만들고,
  - Swift Testing과 Strict Concurrency를 더해 **현대적인 취소 테스트 스택**을 완성한다.

