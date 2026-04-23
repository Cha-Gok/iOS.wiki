# [ADR] Coordinator 클래스 기반에서 프로토콜 기반으로 마이그레이션

> **작성일**: 2026-04-23
> **관련 기술**: #Coordinator #Swift6 #UIKit #ISP #Protocol
> **관련 이슈**: #240
> **작업 브랜치**: `refactor/240-coordinator-cleanup`

---

## 상태 (Status)
승인됨 (Accepted)

## 맥락 (Context)

기존 Coordinator 구현은 아래와 같은 설계 부채를 안고 있었습니다.

### 1. `BaseCoordinator<T>` 제네릭 클래스 상속 기반

```swift
@MainActor
class BaseCoordinator<ControllerType: UIViewController>: Identifiable {
    let id: UUID
    private(set) var childCoordinators: [UUID: Any] = [:]
    let presenter: ControllerType

    func start() { preconditionFailure("Not implemented") }
}

extension BaseCoordinator {
    func store(coordinator: BaseCoordinator<some UIViewController>) { ... }
    func free(coordinator: BaseCoordinator<some UIViewController>) { ... }
}
```

- child를 `[UUID: Any]` dictionary로 관리 — 타입 안전성이 런타임까지 미뤄짐
- `start()`가 `preconditionFailure` 기반 abstract 메서드 — 컴파일러 보장 없음
- `presenter`가 `ControllerType` 제네릭으로 묶여 있어 하위 Coordinator가 서로 다른 presenter 타입을 가질 때 교환이 번거로움

### 2. `BaseCoordinatorDelegate` 단일 프로토콜 (ISP 위반)

```swift
public protocol BaseCoordinatorDelegate: AnyObject {
    func pop()
    func presentFolderList(with: Receive, dismiss: ((String) -> Void)?)
}
```

- 모든 기능별 `CoordinatorDelegate`가 이 베이스를 상속 (`TrashCoordinatorDelegate`, `VoiceNoteCoordinatorDelegate`, `FolderCoordinatorDelegate` …)
- 결과적으로 `MoveFolderListViewModel`은 `pop()`·`presentFolderList`를 호출할 일이 없음에도 해당 프로토콜 요구사항을 충족해야 했음 — 불필요한 구현 의무
- `MoveSheetCoordinator` 분리 시 `presentFolderList`는 자신이 호출할 일이 없는 요구사항임에도 **no-op**로 빈 구현을 제공해야 했음

### 3. 시트 프레젠테이션 로직 중복

`VoiceNoteCoordinator`와 `FolderDetailCoordinator` 양쪽 모두 `MoveFolderList` / `NewFolder` 시트 프레젠테이션·dismiss·detent 조정 로직을 중복으로 가지고 있었습니다.

```swift
// VoiceNoteCoordinator.swift, FolderDetailCoordinator.swift — 거의 동일한 ~40줄 블록이 반복
extension XxxCoordinator: MoveFolderListCoordinatorDelegate {
    func presentFolderList(with receive: Receive, ...) { /* sheet 구성 */ }
    func pushNewFolder() { /* detent 재계산 */ }
    ...
}
```

### 4. 기타 부차 문제

- **명명 혼선**: `…CoordinatorDelegate`가 "ViewModel이 의존하는 흐름 인터페이스"와 "코디네이터 간 책임 인터페이스" 양쪽 의미로 혼용됨
- `Receive` 타입 — 동사형 명명으로 가독성 저하 + 도메인 의미가 불분명 (음성 노트 선택이라는 의도 반영 안 됨)
- `presentRecodingView` 오타가 코드와 테스트 양쪽에 잔류

---

## 💡 고민한 대안들 (Options Considered)

### Option 1: 기존 `BaseCoordinator<T>` 유지 + Delegate만 분리
- **장점**: 변경 범위가 작음, 점진적
- **단점**: 제네릭 상속과 `childCoordinators: [UUID: Any]`의 타입 안전성 문제 미해결, `BaseCoordinatorDelegate` 상속 구조도 잔존

### Option 2: 완전히 프로토콜 기반으로 전환 (채택)
- **장점**:
  - `Coordinator` 프로토콜로 단일 계약 수립 (`navigationController`, `children`, `parent`, `start`, `finish`)
  - Flow 프로토콜 세분화로 ISP 준수
  - `addChild` / `removeFromParent` 확장으로 수명 관리 표준화
  - 상속 트리 제거 — 테스트 및 교체 용이
- **단점**:
  - 전면 마이그레이션 비용 (기존 모든 CoordinatorDelegate, Mock, 테스트 수정)
  - Swift 프로토콜 특유의 함정 (기본 인자, existential 추론) 학습 필요

---

## ✅ 결정 (Decision)

완전한 프로토콜 기반 Coordinator로 전환합니다. 점진적 마이그레이션(feature coordinator 단위)으로 진행하며, 기존 코드와 공존 가능한 구간을 두고 순차 교체했습니다.

### 베이스 프로토콜

```swift
@MainActor
protocol Coordinator: AnyObject {
    var navigationController: UINavigationController { get }
    var children: [any Coordinator] { get set }
    /// concrete에서 반드시 `weak`로 선언할 것 (부모 retain 방지)
    var parent: (any Coordinator)? { get set }
    func start()
    func finish()
}

extension Coordinator {
    func addChild(_ child: any Coordinator) {
        child.parent = self
        children.append(child)
        child.start()
    }

    func removeChild(_ child: any Coordinator) {
        child.parent = nil
        children.removeAll { $0 === child }
    }

    func removeFromParent() {
        parent?.removeChild(self)
    }

    func push(_ viewController: UIViewController, animated: Bool = true) {
        navigationController.pushViewController(viewController, animated: animated)
    }

    func pop() { navigationController.popViewController(animated: true) }
    func pop(animated: Bool) { navigationController.popViewController(animated: animated) }
}
```

### Flow 프로토콜 — ViewModel별 좁은 인터페이스

| ViewModel | Flow 프로토콜 | 메서드 |
|---|---|---|
| `MainViewModel` | `MainFlow` | `pushTrashView`, `pushMyFolderView`, `pushVoiceNoteView`, `presentRecordingView` |
| `TrashViewModel` | `TrashFlow` | `pop`, `pushVoiceNoteView`, `pushMyFolderDetailView` |
| `VoiceNoteViewModel` | `VoiceNoteFlow` | `pop`, `presentMoveFolderSheet` |
| `FolderViewModel` | `FolderFlow` | `pop`, `pushMyFolderDetailView` |
| `FolderDetailViewModel` | `FolderDetailFlow` | `pop`, `pushVoiceNoteView`, `presentMoveFolderSheet` |
| `MoveFolderListViewModel` | `MoveFolderListFlow` | `dismiss`, `pushNewFolder` |
| `NewFolderViewModel` | `NewFolderFlow` | `cancel`, `folderCreated` |
| `RecordingViewModel` | `RecordingFlow` | `cancelRecording`, `finishRecording` |
| `OnBoardingViewModel` | `OnBoardingFlow` | `finishOnBoarding` |

각 ViewModel은 자기가 실제 호출하는 메서드만 선언된 Flow에만 의존합니다.

### Sheet 프레젠테이션 분리 — `MoveSheetCoordinator`

```swift
@MainActor
final class MoveSheetCoordinator: Coordinator {
    let navigationController: UINavigationController  // 시트 내부 nav 직접 소유
    ...
    func start() {
        // 시트 초기 구성
        parent?.navigationController.present(navigationController, animated: true)
    }

    func finish() {
        parent?.navigationController.dismiss(animated: true) { [weak self] in
            self?.removeFromParent()
        }
    }
}

extension MoveSheetCoordinator: MoveFolderListFlow, NewFolderFlow { ... }
```

호출 측(`VoiceNoteCoordinator`, `FolderDetailCoordinator`)은 `addChild(MoveSheetCoordinator(...))` 한 줄로 시트 생성/해제까지 일임합니다.

---

## 🛠 구현 포인트 (Implementation Details)

### 마이그레이션 순서

1. `Coordinator` 프로토콜 + `AppCoordinator` 도입 (기존 `BaseCoordinator`와 공존)
2. `TrashCoordinator` → `TrashFlow`
3. `VoiceNoteCoordinator`, `FolderCoordinator`, `FolderDetailCoordinator` 차례로 전환
4. `MoveSheetCoordinator`로 시트 로직 추출 → 중복 제거
5. `MainCoordinator`를 마지막으로 `BaseCoordinator<T>` 상속 제거, `MainFlow` 채택
6. `BaseCoordinator.swift`, `BaseCoordinatorDelegate`, 구 `…CoordinatorDelegate`들 일괄 삭제
7. `Receive` → `VoiceNoteSelection` 이름 변경
8. `presentRecodingView` 오타 수정 (코드 + 테스트)

### 기술적 함정과 해결

#### (1) 기본 인자 메서드는 프로토콜 요구사항을 충족시키지 않음

```swift
// Coordinator 확장에 아래만 있을 경우
func pop(animated: Bool = true) { ... }

// 이는 다음 요구사항을 충족 못 함
protocol TrashFlow {
    func pop()   // ← 별도 오버로드가 필요
}
```

→ `pop()`과 `pop(animated:)` 두 오버로드를 모두 extension에 선언.

#### (2) Existential 타입에서 associated value 추론 실패

```swift
// coordinator 타입이 (any VoiceNoteFlow)?일 때
coordinator?.presentMoveFolderSheet(with: .single(voiceNote))   // ❌ 타입 추론 실패
coordinator?.presentMoveFolderSheet(with: VoiceNoteSelection.single(voiceNote))   // ✅
```

Existential 통한 호출 시 Swift가 `.single`의 소속 타입을 역추론하지 못하므로 명시.

#### (3) `BaseCoordinatorDelegate.presentFolderList` 상속 폐기물

기존에는 `MoveFolderListCoordinatorDelegate`가 `BaseCoordinatorDelegate`를 상속했기 때문에 `MoveSheetCoordinator`에 `presentFolderList`를 구현 의무가 생겼으나 실제로 호출되지 않음 → **no-op 빈 구현**이 필요했음. 이는 ISP 위반의 직접적 증거였고, 상속 분리 후 완전히 제거.

#### (4) SourceKit stale diagnostics

Tuist 다중 모듈 환경에서 Presentation 쪽 프로토콜 이름 변경 시, App 모듈이 `tuist generate` 전까지 재인덱싱되지 않아 `Cannot find type 'XxxFlow' in scope` 류의 허위 진단이 다수 발생. **실제 빌드와 무관**하나 리팩토링 중 노이즈로 작용. 각 커밋 후 `tuist generate`를 실행해 해소.

#### (5) 자식 Coordinator 수명 관리 전환

```swift
// Before: MainCoordinator가 feature coordinator를 private var로 직접 retain
private var trashCoordinator: TrashCoordinator?
func pushTrashView() {
    let coordinator = TrashCoordinator(...)
    trashCoordinator = coordinator
    coordinator.start()
}

// After: addChild로 일괄 위임
func pushTrashView() {
    addChild(TrashCoordinator(...))
}
```

child는 `children` 배열에 retain되고, 자식 쪽에서 `finish()` 시 `removeFromParent()`로 스스로 해제.

### 단일 Coordinator 통합 (후속 정리)

초기에는 feature별로 Coordinator를 분리했으나 (`TrashCoordinator`, `FolderCoordinator`, `FolderDetailCoordinator`, `VoiceNoteCoordinator`), 실제로 각 구현이 다음과 같은 한 줄의 반복이었습니다.

```swift
func pushXxxView(...) {
    let coordinator = XxxCoordinator(...)
    addChild(coordinator)
}
```

**다형성 이득이 0 인 분업**이었고 보일러플레이트(`navigationController`, `children`, `parent`, `start`, `finish`)만 반복되고 있었습니다. 이 앱의 네비게이션이 **push/pop 기반 선형 이동** 뿐이라는 점도 명확했습니다.

**결정 기준**: "이 Coordinator에 **모달 lifecycle** 이 있는가?"

- ✅ 모달 있음 → 별도 Coordinator 유지 (`RecordingCoordinator`, `MoveSheetCoordinator`)
- ❌ push/pop만 → `MainCoordinator`가 Flow를 흡수

결과적으로 `MainCoordinator`가 `MainFlow` + `TrashFlow` + `FolderFlow` + `FolderDetailFlow` + `VoiceNoteFlow` 를 모두 채택합니다. 공통 메서드(`pushVoiceNoteView`, `pushMyFolderDetailView`, `presentFolderList`, `pop`)는 **한 구현이 여러 Flow 요구사항을 동시 만족** 합니다.

### 최종 디렉토리 구조

```
App/Sources/
└── Navigation/
    ├── Coordinator.swift          # 베이스 프로토콜
    ├── AppCoordinator.swift       # OnBoardingFlow
    ├── MainCoordinator.swift      # MainFlow + TrashFlow + FolderFlow + FolderDetailFlow + VoiceNoteFlow
    ├── MoveSheetCoordinator.swift # MoveFolderListFlow + NewFolderFlow (시트 lifecycle)
    └── RecordingCoordinator.swift # RecordingFlow (모달 lifecycle)
```

파일 수: feature별 분리 시 9개 → **통합 후 5개**, 총 라인 수 ~450줄 → **~160줄**.

### 삭제된 파일

- `App/Sources/Coordinator/BaseCoordinator.swift`
- `App/Sources/Coordinator/MainCoordinator.swift` (레거시)
- `Presentation/Sources/ViewModel/CoordinatorDelegate/BaseCoordinatorDelegate.swift` (`Receive` enum만 분리해 `VoiceNoteSelection.swift`로 이전)
- `Presentation/Sources/ViewModel/CoordinatorDelegate/MainCoordinatorDelegate.swift` (`MainFlow`는 `MainViewModel.swift` 인라인)
- `Presentation/Tests/Mocks/MockBaseCoordinatorDelegate.swift`

---

## 📈 결과 및 배운 점 (Results & Learnings)

### 결과

- **ISP 준수**: 각 ViewModel은 실제 호출하는 메서드만 아는 최소 프로토콜에 의존
- **DRY**: 시트 프레젠테이션 중복 로직 40여 줄 × 2곳 → `MoveSheetCoordinator` 단일 지점
- **수명 관리 표준화**: 모든 feature coordinator가 `addChild`/`removeFromParent`로 통일
- **타입 안전성**: `[UUID: Any]` dictionary 대신 `[any Coordinator]` 배열로 런타임 검사 제거
- **오타 정리**: `presentRecodingView` → `presentRecordingView`

### 배운 점

1. **Protocol 상속은 ISP를 쉽게 위반시킨다**: 상위 프로토콜을 상속받는 순간, 하위를 구현하는 모든 쪽이 상위 요구사항까지 떠안게 됨. 공통 항목이 있어 보여도 실제 호출 패턴을 먼저 확인하고 묶을지 결정해야 함.
2. **기본 인자는 메서드 식별자의 일부가 아니다**: `func pop(animated: Bool = true)`는 `func pop()` 프로토콜 요구사항을 충족하지 않는다. 필요한 오버로드를 모두 선언해야 함.
3. **Existential에서 연관값 추론은 실패할 수 있다**: `(any SomeProtocol)?`로 받은 coordinator를 호출할 때 `.case` 문법이 실패하면 타입 명시가 필요.
4. **점진적 마이그레이션의 실천**: feature coordinator 단위로 끊어가며 기존/신규 시스템을 공존시키면, 한 커밋이 깨지더라도 되돌리기 쉽고 리뷰도 작게 유지됨.
5. **명명은 역할을 드러내야 한다**: `Receive`는 "행동"으로 읽히지만 실제는 "선택된 음성 노트 집합" 상태 타입. `VoiceNoteSelection`으로 바꾸는 것만으로 호출부 가독성이 크게 개선.
6. **분리가 정당한가는 "책임"이 아니라 "다형성"으로 판단한다**: 처음에는 feature 단위로 Coordinator를 쪼개는 게 직관적으로 보이지만, 실제 구현이 반복 한 줄(`addChild(XxxCoordinator(...))`)이면 **다형성 이득이 0** 이다. 분리 기준을 "기능"이 아니라 **"lifecycle이 다른가"** 로 잡으면 과분리가 줄어든다.
7. **ViewModel : Flow = 1:1 이어도 Flow 프로토콜은 필요**: Flow가 존재해야 하는 본질적 이유는 ISP가 아니라 **레이어 경계(Presentation ↛ App)** 와 **테스트용 Mock 주입**. 1:1이라는 구조는 ISP의 부수 효과일 뿐.

### 향후 과제

- Deep link 진입 시 여러 coordinator를 프로그래밍적으로 연쇄 push하는 경로 검증
- `VoiceNote 폴더 이동 시트` 최대 detent 제한 (segment control 하단까지 확장되지 않는 이슈 — 후속 이슈로 분리)

---

## 🔗 참고 자료 (References)

- 이슈: `#240 Coordinator 패턴 리팩토링`
- 관련 커밋: `refactor/240-coordinator-cleanup` 브랜치 전체
- [코딩 컨벤션](../Development/Coding-Convention.md)
