[[비동기테스트|전체 개요로 돌아가기]]

## 1세대: 콜백 & GCD 시대의 수동 제어 (Pre‑Swift 5.5)

### 요약

1세대 비동기 취소 테스트는 `XCTestExpectation`과 timeout, `DispatchWorkItem`/`Operation`의 `isCancelled` 플래그에 의존하는 구조였다.  
테스트는 주로 `sleep`과 timeout을 조절해 “대충 이 정도 시간이면 작업이 시작/완료되었을 것”이라고 가정하며 취소 시점을 맞추려 했다.  
이 접근은 실제 시간과 스케줄러 비결정성에 강하게 묶여 있어, CI 환경에서 Flaky Test를 양산하는 뿌리가 되었다.

### 배경

당시에는 Swift Concurrency가 없었고, 비동기 작업은 콜백, GCD(DispatchQueue), `OperationQueue`에 의존했다.  
`XCTest`는 `XCTestExpectation`과 `wait(for:timeout:)`을 통해 비동기 완료를 기다리는 기본 메커니즘을 제공했으며, 취소 역시 콜백에서 별도의 상태 플래그를 확인하는 방식으로 처리되었다.  
특히 네트워크/디스크 작업이 많이 포함된 iOS 앱 테스트에서, \"얼마나 기다려야 하는가\"가 설계의 핵심 고민이었고, 이때부터 `sleep`과 긴 timeout이 암묵적인 표준처럼 사용되기 시작했다.

### 2.1. `XCTestExpectation` + timeout의 한계

#### 전형적인 패턴

```swift
func test_fetch_cancelled_before_completion() {
    let exp = expectation(description: "fetch should be cancelled")

    let task = SomeLegacyFetcher()
    task.fetch { result in
        switch result {
        case .success:
            XCTFail("취소되었어야 하는데 성공함")
        case .failure(let error as CancellationError):
            XCTAssertTrue(true)
        default:
            XCTFail("예상치 못한 에러")
        }
        exp.fulfill()
    }

    task.cancel()

    wait(for: [exp], timeout: 1.0)
}
```

#### 베스트 케이스

- 콜백이 **취소 후에 반드시 한 번은 호출된다는 계약**이 있고,
- `cancel()` 호출이 “곧바로” 내부 상태를 바꾸며, 콜백이 이를 반영해 `CancellationError`를 내려주는 구조라면, 위 테스트는 그럭저럭 안정적이다.

#### 워스트 케이스 / Flaky 포인트

- `cancel()`이 단순히 `isCancelled` 플래그만 바꾸고, 실제 콜백 호출 타이밍은 백그라운드 큐에서 비동기로 발생할 때:
  - 콜백이 이미 성공 값으로 예정되어 있고, 테스트의 `timeout`이 그보다 짧으면 **“취소를 기대했는데 timeout”** 으로 실패한다.
  - 반대로, 느린 CI 환경에서 콜백이 늦게 와서, 로컬에선 잘 되던 테스트가 CI에선 **간헐적으로 timeout** 으로 깨진다.
- `wait(for:timeout:)`는 **진짜 시간(Real Time)** 을 기다리므로, 머신 속도/부하에 따라 결과가 달라진다.

#### 자주 하는 실수

- “안정성을 높이겠다”며 `timeout`을 10초, 30초로 늘려버림 → 테스트 속도 저하 + 여전히 Flaky.
- 테스트 안에서 `sleep(1)`을 넣어 “취소가 먼저 적용되도록” 타이밍을 맞추려는 시도(완벽한 안티 패턴의 시작).

### 2.2. `DispatchWorkItem` / `Operation` 취소 테스트

#### GCD 스타일

```swift
func test_dispatchWorkItem_cancel() {
    let exp = expectation(description: "work item cancelled")
    var isCancelledObserved = false

    let workItem = DispatchWorkItem {
        if workItem.isCancelled {
            isCancelledObserved = true
        }
        exp.fulfill()
    }

    DispatchQueue.global().async(execute: workItem)

    workItem.cancel()

    wait(for: [exp], timeout: 1.0)
    XCTAssertTrue(isCancelledObserved)
}
```

#### 베스트 케이스

- `DispatchWorkItem`이 실행될 때마다 `isCancelled`를 *즉시* 확인하고, 취소 시 곧바로 종료/정리하는 구조라면, 그나마 동작은 일관된다.

#### 워스트 케이스 & Anti‑pattern (`sleep`으로 타이밍 벌리기)

```swift
func test_workItem_cancel_with_sleep() {
    let exp = expectation(description: "cancel in flight")

    let workItem = DispatchWorkItem {
        Thread.sleep(forTimeInterval: 0.5)   // "작업 중" 흉내
        if workItem.isCancelled {
            exp.fulfill()
        }
    }

    DispatchQueue.global().async(execute: workItem)

    // 작업이 시작될 시간을 벌어주기 위해
    Thread.sleep(forTimeInterval: 0.1)
    workItem.cancel()

    wait(for: [exp], timeout: 1.0)
}
```

이 패턴의 문제:

- 실제로 작업이 언제 시작되는지는 **스케줄러/GCD 큐 상황에 따라 달라진다.**
- `Thread.sleep(0.1)`이 로컬에서는 “충분한 시간”이지만, CI에서는 **아직 작업이 시작도 안 한 시점**일 수도 있다.
- 그 결과:
  - 어떤 환경에서는 `isCancelled == true`가 관찰되어 테스트 통과.
  - 어떤 환경에서는 `isCancelled`를 확인하기 전에 작업이 끝나버리거나, 아예 시작도 안 해서 Flaky.

#### 자주 하는 실수

- Mock나 테스트 코드 안에 **수많은 `sleep`을 배치**하여 “대충 이 정도면 되겠지…”로 타이밍을 맞추려 함.
- `Operation` 기반 코드에서도 `isCancelled`만 보고, **취소 후에도 콜백을 호출하지 않아서** 상위 테스트가 영원히 기다리게 만듦.

### 현대적 대안으로의 연결

1세대의 문제는 대부분 **실제 시간과 스케줄러에 대한 추측**에서 비롯된다.  
이후 세대에서는 다음과 같은 방식으로 이러한 문제를 해결해 간다.

- [[비동기테스트 - 2세대 Swift Concurrency|2세대: async/await와 협력적 취소]]에서 `Task.cancel()`/`Task.checkCancellation()`을 통한 표준화된 취소 메커니즘 도입.
- [[비동기테스트 - 3세대 Deterministic|3세대: 스케줄링 제어와 Clock]]에서 `Task.yield`, `Clock`/`TestClock`을 통한 결정론적 시간/스케줄링 제어.

