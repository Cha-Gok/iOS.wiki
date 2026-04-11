# 🔄 UIKit + @Observable 렌더링 주기 분리 패턴

> **관련 기술**: #UIKit #Observable #Swift6 #Performance

---

## 문제 정의

`@Observable` + `updateProperties()`는 내부에서 접근한 **모든 프로퍼티의 변화**를 트리거로 동작한다.

하나의 `updateProperties()` 안에서 변화 주기가 다른 여러 상태를 함께 읽으면, 가장 빠르게 변하는 상태에 의해 느린 상태의 렌더링도 과도하게 실행된다.

```swift
// ❌ 문제 있는 구조
// currentPlaybackState가 0.1초마다 바뀌면
// analysisState/folderName 관련 로직도 매번 재평가됨
override public func updateProperties() {
    playerView.apply(viewModel.state.currentPlaybackState) // 0.1초 주기
    if viewModel.state.analysisState == .completed {
        applySnapshot() // 매번 실행!
    }
    if viewModel.state.folderName != lastAppliedFolderName { // shadow state 필요
        ...
    }
}
```

이 구조는 두 가지 부작용을 낳는다:

1. **불필요한 UI 작업**: `applySnapshot()`, `reconfigureItems()` 등 비용이 큰 작업이 과도하게 실행됨
2. **shadow state 오염**: `lastAppliedFolderName` 같이 ViewController가 "이전 값"을 직접 기억하는 패턴이 강제됨 — `@Observable`의 설계 의도에 반함

---

## 해결 원칙: 변화 주기별 observation 분리

상태를 **변화 주기**에 따라 분류하고 각각 별도 observation으로 관찰한다.

```
빠른 주기 (0.1초 간격)
  currentPlaybackState ──→ observePlaybackState() ──→ playerView.apply()

느린 주기 (사용자 액션/비동기 작업 완료 시)
  analysisState  ┐
  folderName     ├──→ updateProperties() ──→ applySnapshot() / reconfigureItems()
  errorMessage   ┘
```

`updateProperties()`에서 `currentPlaybackState`를 읽지 않으면, 재생 중에는 트리거가 발생하지 않는다.

---

## 구현 패턴

```swift
final class SomeViewController: UIViewController {

    // MARK: - Lifecycle

    override func viewDidLoad() {
        super.viewDidLoad()
        observePlaybackState()
    }

    // MARK: - Observation

    // 재생 상태 전용 observation: currentPlaybackState만 트리거
    private func observePlaybackState() {
        withObservationTracking {
            playerView.apply(viewModel.state.currentPlaybackState)
        } onChange: {
            Task { @MainActor [weak self] in
                self?.observePlaybackState()
            }
        }
    }

    // 콘텐츠 상태 전용 observation: analysisState, folderName, errorMessage만 트리거
    override public func updateProperties() {
        super.updateProperties()
        if let errorMessage = viewModel.state.errorMessage {
            showErrorAlert(message: errorMessage)
        } else if viewModel.state.analysisState == .completed {
            applySnapshot()
        } else {
            var snapshot = dataSource.snapshot()
            snapshot.reconfigureItems([.metadata])
            dataSource.apply(snapshot, animatingDifferences: false)
        }
        // currentPlaybackState를 읽지 않으므로 재생 중에는 이 함수가 호출되지 않음
        // → lastAppliedFolderName 같은 shadow state 불필요
    }
}
```

---

## 핵심 규칙

- `updateProperties()` 안에서 **빠르게 변하는 상태**를 읽지 않는다
- 렌더링 주기가 다른 상태는 **별도 `withObservationTracking` 체인**으로 분리한다
- ViewController에 `lastAppliedXxx` 같은 shadow state가 생긴다면 observation 혼재의 신호다

---

## 적용 대상

- `updateProperties()` 내에 재생/센서/타이머 등 고주기 상태와 일반 콘텐츠 상태가 혼재하는 경우
- `lastAppliedXxx` 패턴이 반복적으로 등장하는 경우
