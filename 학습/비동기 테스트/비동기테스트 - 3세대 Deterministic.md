[[비동기테스트|전체 개요로 돌아가기]]

## 3세대: 스케줄링 제어와 결정론적 테스트 (Swift 5.7 ~ 5.10)

### 요약

3세대에서는 `Task.yield()`로 실행 기회를 직접 양보하고, `Clock`/`TestClock`을 통해 **시간을 가짜로 조작**함으로써 테스트를 결정론적으로 만드는 패턴이 등장했다.  
또한 `withCheckedContinuation`을 활용해 Task의 정지(Suspension) 지점을 외부에서 제어함으로써, “중간 지점에서의 취소”를 시간 의존 없이 재현할 수 있게 되었다.  
이 시점부터 비동기 취소 테스트는 **시간(Time)** 이 아닌 **실행 흐름(Flow)과 상태(State)** 를 제어하는 방향으로 질적인 도약을 이룬다.

### 4.1. `Task.yield()`로 실행 기회를 명시적으로 양보

- `Task.yield()`는 **실제 시간을 지연하지 않고**, 단지 스케줄러에게 “다른 Task를 먼저 실행해도 좋다”고 양보한다.
- 이를 이용해, “방금 만든 Task가 한 번은 실행 기회를 가지도록” 보장하는 패턴이 등장한다.

```swift
func test_execute_cancelled_after_start() async {
    let task = Task {
        try await FetchUseCase().execute()
    }

    // 새로 생성한 Task가 한 번은 실행되도록 기회를 준다.
    await Task.yield()

    task.cancel()

    await XCTAssertThrowsErrorAsync(
        try await task.value,
        errorType: CancellationError.self
    )
}
```

#### 베스트 케이스

- `FetchUseCase.execute()`가 초반에 `Task.checkCancellation()` 혹은 `await` 지점을 포함하고 있다면,
- `yield()` 한 번으로 “시작됨 → 취소 요청 → 다음 체크에서 CancellationError 발생”이라는 흐름을 **시간에 의존하지 않고** 안정적으로 연출 가능하다.

#### 워스트 케이스

- `execute()`가 내부에서 또 다른 Task를 생성하거나, 매우 복잡한 구조라 `yield()` 한 번으로는 충분히 들어갔는지 확신하기 힘든 경우.
- 이때 **`yield()`를 반복 호출**하는 방식으로 흐름을 통제하기도 하지만, 구조가 복잡할수록 이해와 유지보수가 어려워진다.

#### 자주 하는 실수

- `Task.yield()`와 `Task.sleep`을 혼용 → 어떤 부분이 “스케줄링 제어”이고 어떤 부분이 “진짜 시간 지연”인지 테스트 자체가 모호해짐.
- `yield()`를 남발하면서 **어디서 실제로 취소가 체크되는지**를 명확히 설계하지 않음.

### 4.2. `Clock` 프로토콜과 테스트 가능한 시간

- Swift 5.7에서 도입된 `Clock`(예: `ContinuousClock`)은 시간 개념을 추상화한 프로토콜이다.
- 비즈니스 코드에서 **직접 `Task.sleep`을 호출하지 않고**, `Clock`을 주입받아 사용하면 테스트에서 시간을 마음대로 “점프”시킬 수 있다.

#### 프로덕션 코드 예시

```swift
struct RetryUseCase<C: Clock> where C.Duration == Duration {
    let clock: C

    func execute() async throws {
        for _ in 0..<3 {
            try Task.checkCancellation()
            // ... 작업 시도 ...
            // 실패 시
            try await clock.sleep(for: .seconds(1))
        }
    }
}
```

프로덕션에서는:

```swift
let useCase = RetryUseCase(clock: ContinuousClock())
```

#### 테스트에서 `TestClock` 사용 (예: swift-clocks 라이브러리)

```swift
import Clocks

func test_retry_cancelled_during_backoff() async {
    let clock = TestClock()
    let useCase = RetryUseCase(clock: clock)

    let task = Task {
        try await useCase.execute()
    }

    // 첫 시도 후, backoff에 들어가도록 스케줄링
    await Task.yield()

    // 실제 시간은 흐르지 않지만, "논리적 시간" 1초를 한 번에 진행
    await clock.advance(by: .seconds(1))

    task.cancel()

    await XCTAssertThrowsErrorAsync(
        try await task.value,
        errorType: CancellationError.self
    )
}
```

#### 베스트 케이스

- 테스트는 **한 줄의 `advance`로 “1초가 지났다”**는 상황을 즉시 만들 수 있다.
- 따라서 네트워크 재시도, 타임아웃, backoff 로직 등 “시간 기반” 기능을 **완전히 결정론적**으로 테스트 가능하다.

#### 워스트 케이스

- 비즈니스 코드가 여전히 `Task.sleep`에 직접 의존하고 있다면, `Clock`으로는 제어 불가능하다.
- `Clock`을 도입하면서도 `ContinuousClock`만을 하드코딩해 테스트용 `Clock` DI를 빼먹는 경우.

#### 자주 하는 실수

- `Clock`을 도입했는데, 테스트에서 `TestClock`으로 시간을 advance하지 않고 그냥 `Task.sleep`을 또 써버림 → 이럴 거면 Clock을 도입한 의미가 거의 사라진다.
- `Clock`을 “시간 테스트를 위한 것” 정도로만 생각하고, **취소/재시도/타임아웃 로직과의 결합 설계를 소홀**히 함.

### 4.3. `withCheckedContinuation`를 통한 정밀한 정지(Suspension) 제어

- 레거시 콜백 기반 API를 `async`로 감쌀 때, **특정 지점에서 Task를 멈춰두고 외부에서 취소를 걸고 싶은** 상황이 많다.

#### 예시: 레거시 API를 감싼 use case

```swift
func legacyAsyncOperation(completion: @escaping (Result<String, Error>) -> Void) {
    // 비동기적으로 어떤 작업 수행
}

struct LegacyWrapper {
    func execute() async throws -> String {
        try Task.checkCancellation()

        return try await withCheckedThrowingContinuation { continuation in
            legacyAsyncOperation { result in
                switch result {
                case .success(let value):
                    continuation.resume(returning: value)
                case .failure(let error):
                    continuation.resume(throwing: error)
                }
            }
        }
    }
}
```

#### 테스트에서의 정밀 제어 아이디어

- 진짜 레거시 API를 쓰지 않고, **테스트용으로 “continuation을 외부로 노출하는” Mock**을 만든다.

```swift
actor ContinuationStore {
    var continuation: CheckedContinuation<String, Error>?
}

struct TestableLegacyWrapper {
    let store: ContinuationStore

    func execute() async throws -> String {
        try Task.checkCancellation()

        return try await withCheckedThrowingContinuation { continuation in
            Task { @MainActor in
                await store.set(continuation: continuation)
            }
        }
    }
}

extension ContinuationStore {
    @MainActor
    func set(continuation: CheckedContinuation<String, Error>) {
        self.continuation = continuation
    }
}
```

테스트:

```swift
func test_legacyWrapper_cancelled_while_suspended() async {
    let store = ContinuationStore()
    let wrapper = TestableLegacyWrapper(store: store)

    let task = Task {
        try await wrapper.execute()
    }

    // 실행되어 continuation이 저장될 때까지
    await Task.yield()

    // 이제 Task는 continuation에서 멈춰 있는 상태
    task.cancel()

    await XCTAssertThrowsErrorAsync(
        try await task.value,
        errorType: CancellationError.self
    )
}
```

#### 베스트 케이스

- Task가 실제로 **어디에서 멈춰 있는지(continuation)** 를 테스트에서 정확히 알고 제어할 수 있다.
- “중간 지점에서 취소”라는 시나리오를, 시간에 의존하지 않고 재현 가능하다.

#### 자주 하는 실수

- continuation을 여러 번 resume하거나, `cancel()` 후에 completion에서 다시 resume 시도 → 런타임 크래시.
- 테스트용으로 continuation을 외부로 꺼내면서, 이를 잘 정리하지 않아 메모리/라이프사이클 꼬임.

### 현대적 대안으로의 연결

3세대에서 도입된 스케줄링·시간·정지 제어 기법은 4세대에서 더 세련된 형태로 이어진다.

- [[비동기테스트 - 4세대 Modern|4세대: 무상태 대기와 최신 테스트 프레임워크]]에서 `AsyncStream.never`를 활용해 **CPU/시간을 쓰지 않는 완전한 정지**를 구현한다.
- 같은 파일에서 Swift Testing과 Strict Concurrency를 활용해, 결정론적 취소 테스트와 안전한 상태 검증을 완성한다.

