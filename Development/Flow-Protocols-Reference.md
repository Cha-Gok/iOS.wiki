# Flow 프로토콜 레퍼런스

> ViewModel 이 화면 전환을 위임하는 **Flow 프로토콜** 전체 카탈로그.
> 리팩토링 배경/결정은 [[Coordinator-클래스-기반에서-프로토콜-기반으로-마이그레이션]] 참고.

---

## 📐 아키텍처 개요

### Coordinator 패턴의 역할

ViewModel은 **비즈니스 로직/상태 관리**에 집중하고, **화면 전환(navigation)** 은 Coordinator에 위임합니다. ViewModel이 UIKit(`UIViewController`, `UINavigationController` 등)에 직접 의존하지 않도록 하여 **테스트 가능성·플랫폼 독립성**을 확보합니다.

### Flow 프로토콜의 역할

Flow는 **"이 ViewModel이 Coordinator에게 요청할 수 있는 행동의 목록"** 입니다.

- ViewModel은 `(any XxxFlow)?` 타입의 약한 참조로 Flow를 소유
- 실제 Coordinator가 Flow를 채택(conform) 하여 UIKit 전환을 수행
- ViewModel은 자기가 실제 호출하는 메서드만 선언된 최소 프로토콜에만 의존 (**ISP**)

```
┌──────────────┐   weak var coordinator    ┌─────────────────┐   UIKit     ┌──────────┐
│  ViewModel   │ ──────────────────────▶  │  XxxFlow (I/F)  │ ◀─────────  │Coordinator│
└──────────────┘                           └─────────────────┘             └──────────┘
      ▲                                                                         │
      │ set coordinator                                                         │
      └─────────────────────────────────────────────────────────────────────────┘
```

### 공통 규칙

- 모든 Flow는 `@MainActor` + `AnyObject`
- ViewModel의 `coordinator` 프로퍼티는 **`weak` 약한 참조** (순환 참조 방지)
- Flow는 그 ViewModel이 **실제로 호출하는 메서드만** 담는다 (불필요한 메서드 금지)

---

## 📋 Flow 카탈로그 (요약)

| Flow | 소유 ViewModel | 구현 Coordinator | 주 역할 |
|---|---|---|---|
| [MainFlow](#mainflow) | `MainViewModel` | `MainCoordinator` | 메인 화면에서 4개 카테고리로의 진입점 |
| [TrashFlow](#trashflow) | `TrashViewModel` | `MainCoordinator` | 휴지통 화면에서 상세 화면 진입 |
| [FolderFlow](#folderflow) | `FolderViewModel` | `MainCoordinator` | 개인 폴더 목록에서 폴더 상세로 진입 |
| [FolderDetailFlow](#folderdetailflow) | `FolderDetailViewModel` | `MainCoordinator` | 폴더 상세에서 음성 노트·이동 시트 진입 |
| [VoiceNoteFlow](#voicenoteflow) | `VoiceNoteViewModel` | `MainCoordinator` | 음성 노트 상세에서 이동 시트 진입 |
| [MoveFolderListFlow](#movefolderlistflow) | `MoveFolderListViewModel` | `MoveSheetCoordinator` | 이동 시트 내부에서 닫기·새 폴더 푸시 |
| [NewFolderFlow](#newfolderflow) | `NewFolderViewModel` | `MoveSheetCoordinator` | 새 폴더 화면에서 취소·생성 완료 |
| [RecordingFlow](#recordingflow) | `RecordingViewModel` | `RecordingCoordinator` | 녹음 화면에서 취소·완료 |
| [OnBoardingFlow](#onboardingflow) | `OnBoardingViewModel` | `AppCoordinator` | 온보딩 완료 후 메인 전환 |

> **📌 통합 설계**: push 기반 네비게이션을 담당하는 `MainFlow`·`TrashFlow`·`FolderFlow`·`FolderDetailFlow`·`VoiceNoteFlow` 5개는 **하나의 `MainCoordinator`가 모두 채택** 합니다.
> 모달 lifecycle이 있는 플로우(`MoveSheetCoordinator`, `RecordingCoordinator`)만 별도 Coordinator로 분리.
> 자세한 배경은 [[Coordinator-클래스-기반에서-프로토콜-기반으로-마이그레이션]] 의 "단일 Coordinator 통합" 섹션 참고.

---

## 🌐 전체 화면 전환 맵

```mermaid
graph TD
    subgraph AppLayer["AppCoordinator"]
        App[루트 네비게이션]
    end

    subgraph OnBoardingLayer["OnBoarding (초기 1회)"]
        OB[OnBoardingViewController]
    end

    subgraph MainLayer["MainCoordinator (통합)"]
        MainVC[Main]
        TrashVC[Trash]
        FolderVC[Folder]
        FDVC[FolderDetail]
        VNVC[VoiceNote]
    end

    subgraph ModalLayer["모달 lifecycle"]
        Rec[RecordingCoordinator]
        MS[MoveSheetCoordinator]
    end

    App -->|첫 실행| OB
    OB -->|finishOnBoarding| MainVC
    App -->|재실행| MainVC

    MainVC -->|pushTrashView| TrashVC
    MainVC -->|pushMyFolderView| FolderVC
    MainVC -->|pushVoiceNoteView| VNVC
    MainVC -->|presentRecordingView| Rec

    Rec -.->|finishRecording onComplete| VNVC

    TrashVC -->|pushVoiceNoteView| VNVC
    TrashVC -->|pushMyFolderDetailView| FDVC
    FolderVC -->|pushMyFolderDetailView| FDVC

    FDVC -->|pushVoiceNoteView| VNVC
    FDVC -->|presentMoveFolderSheet| MS
    VNVC -->|presentMoveFolderSheet| MS

    style AppLayer fill:#e1f5ff
    style MainLayer fill:#fff4e1
    style ModalLayer fill:#ffe1e1
```

네비게이션 스택 내의 모든 ViewController는 **같은 `MainCoordinator`** 를 `coordinator` 로 참조합니다.

---

## 🔍 Flow 상세

### MainFlow

**정의 위치**: `Presentation/Sources/ViewModel/Main/MainViewModel.swift`

```swift
@MainActor
public protocol MainFlow: AnyObject {
    func pushTrashView()
    func pushMyFolderView(category: CategoryToggle)
    func pushVoiceNoteView(voiceNote: VoiceNote)
    func presentRecordingView()
}
```

**의존 ViewModel**: `MainViewModel`
**구현 Coordinator**: `MainCoordinator`

| 메서드 | 호출 시점 | 결과 동작 |
|---|---|---|
| `pushTrashView()` | 사용자가 "휴지통" 카테고리 탭 | 휴지통 화면을 push |
| `pushMyFolderView(category:)` | 사용자가 "개인 폴더" 카테고리 탭 | 폴더 목록 화면을 push |
| `pushVoiceNoteView(voiceNote:)` | 최근 기록/기본 폴더의 음성 노트 탭 | 음성 노트 상세를 push |
| `presentRecordingView()` | 녹음 버튼 탭 + 마이크 권한 허용 | 풀스크린 녹음 화면을 present |

**특징**
- 메인은 "허브" — 다른 Coordinator의 진입점만 제공하며, 자신은 pop되지 않음
- `presentRecordingView` 경로에서 녹음 완료 시 `onComplete` 콜백으로 `VoiceNoteCoordinator` 연쇄 생성

---

### TrashFlow

**정의 위치**: `Presentation/Sources/ViewModel/Trash/TrashViewModel.swift`

```swift
@MainActor
public protocol TrashFlow: AnyObject {
    func pop()
    func pushVoiceNoteView(voiceNote: VoiceNote)
    func pushMyFolderDetailView(_ folder: Folder)
}
```

**의존 ViewModel**: `TrashViewModel`
**구현 Coordinator**: `MainCoordinator` (통합)

| 메서드 | 호출 시점 | 결과 동작 |
|---|---|---|
| `pop()` | 뒤로가기 버튼 탭 | 네비게이션 스택에서 pop |
| `pushVoiceNoteView(voiceNote:)` | 삭제된 음성 노트 탭 | 읽기 전용 음성 노트 상세를 push |
| `pushMyFolderDetailView(_:)` | 삭제된 폴더 탭 | 폴더 상세(읽기 전용)를 push |

**특징**
- 휴지통 내부에서 조회되는 폴더·음성 노트는 복원/영구 삭제를 위한 **읽기 전용 뷰** (구체 전환은 동일 Coordinator 타입을 재사용)

---

### FolderFlow

**정의 위치**: `Presentation/Sources/ViewModel/Folder/FolderViewModel.swift`

```swift
@MainActor
public protocol FolderFlow: AnyObject {
    func pop()
    func pushMyFolderDetailView(_ folder: Folder)
}
```

**의존 ViewModel**: `FolderViewModel`
**구현 Coordinator**: `MainCoordinator` (통합)

| 메서드 | 호출 시점 | 결과 동작 |
|---|---|---|
| `pop()` | 뒤로가기 버튼 탭 | 메인으로 pop |
| `pushMyFolderDetailView(_:)` | 폴더 셀 탭 | 해당 폴더의 상세 화면을 push |

**특징**
- 폴더 생성/수정/이동은 **뷰모델 내부 상태** (`showTextField`, `editFolder`)로 처리하며 Flow를 거치지 않음 → Flow는 화면 **전환**만 담당

---

### FolderDetailFlow

**정의 위치**: `Presentation/Sources/ViewModel/Folder/FolderDetailViewModel.swift`

```swift
@MainActor
public protocol FolderDetailFlow: AnyObject {
    func pop()
    func pushVoiceNoteView(voiceNote: VoiceNote)
    func presentMoveFolderSheet(with receive: VoiceNoteSelection, dismiss: ((String) -> Void)?)
}

public extension FolderDetailFlow {
    func presentMoveFolderSheet(with receive: VoiceNoteSelection) {
        presentMoveFolderSheet(with: receive, dismiss: nil)
    }
}
```

**의존 ViewModel**: `FolderDetailViewModel`
**구현 Coordinator**: `MainCoordinator` (통합)

| 메서드 | 호출 시점 | 결과 동작 |
|---|---|---|
| `pop()` | 뒤로가기 버튼 탭 | 폴더 목록으로 pop |
| `pushVoiceNoteView(voiceNote:)` | 음성 노트 셀 탭 | 음성 노트 상세를 push |
| `presentMoveFolderSheet(with:dismiss:)` | "이동" 액션 (다중 선택 포함) | 폴더 이동 시트(`MoveSheetCoordinator`)를 present |

**특징**
- `presentMoveFolderSheet`의 `receive`는 **이동 대상** 을 뜻하는 `VoiceNoteSelection.multiple([VoiceNote])`
- `dismiss` 클로저는 이동 성공 후 상위 화면에 토스트 문구 등을 전달할 때 사용
- 기본 인자 오버로드(`dismiss: nil`)는 extension으로 제공

---

### VoiceNoteFlow

**정의 위치**: `Presentation/Sources/ViewModel/VoiceNote/VoiceNoteViewModel.swift`

```swift
@MainActor
public protocol VoiceNoteFlow: AnyObject {
    func pop()
    func presentMoveFolderSheet(with receive: VoiceNoteSelection, dismiss: ((String) -> Void)?)
}

public extension VoiceNoteFlow {
    func presentMoveFolderSheet(with receive: VoiceNoteSelection) {
        presentMoveFolderSheet(with: receive, dismiss: nil)
    }
}
```

**의존 ViewModel**: `VoiceNoteViewModel`
**구현 Coordinator**: `MainCoordinator` (통합)

| 메서드 | 호출 시점 | 결과 동작 |
|---|---|---|
| `pop()` | 뒤로가기 버튼 탭 / 삭제 성공 후 자동 | 상위 화면으로 pop |
| `presentMoveFolderSheet(with:dismiss:)` | "폴더 이동" 버튼 탭 | 폴더 이동 시트를 present |

**특징**
- `FolderDetailFlow`와 시그니처는 유사하나, `receive`가 항상 **단일** (`VoiceNoteSelection.single(voiceNote)`)
- 두 Flow를 공통 부모로 묶지 않는 이유: 호출 컨텍스트(단일/다중)가 달라 테스트 의도도 분리되기 때문

---

### MoveFolderListFlow

**정의 위치**: `Presentation/Sources/ViewModel/MoveVoiceNote/MoveFolderListViewModel.swift`

```swift
@MainActor
public protocol MoveFolderListFlow: AnyObject {
    func dismiss()
    func pushNewFolder()
}
```

**의존 ViewModel**: `MoveFolderListViewModel`
**구현 Coordinator**: `MoveSheetCoordinator`

| 메서드 | 호출 시점 | 결과 동작 |
|---|---|---|
| `dismiss()` | 닫기 버튼 탭 / 이동 성공 후 자동 | 시트 전체 dismiss (`MoveSheetCoordinator.finish()`) |
| `pushNewFolder()` | "새 폴더" 버튼 탭 | 시트 내부에서 새 폴더 화면 push + detent 재계산 |

**특징**
- `pop()` 이 **없다** — 시트 내부 nav은 `MoveSheetCoordinator`가 직접 소유하며, 뒤로가기는 `NewFolderFlow`에서만 일어남
- `dismiss`는 단순한 시트 닫기이지만 내부적으로 `parent?.navigationController.dismiss` → `removeFromParent` 순서로 lifecycle을 마무리

---

### NewFolderFlow

**정의 위치**: `Presentation/Sources/ViewModel/MoveVoiceNote/NewFolderViewModel.swift`

```swift
@MainActor
public protocol NewFolderFlow: AnyObject {
    func cancel()
    func folderCreated()
}
```

**의존 ViewModel**: `NewFolderViewModel`
**구현 Coordinator**: `MoveSheetCoordinator`

| 메서드 | 호출 시점 | 결과 동작 |
|---|---|---|
| `cancel()` | 취소 버튼 탭 | 시트 내부에서 pop + detent를 medium으로 복귀 |
| `folderCreated()` | 폴더 생성 성공 | 시트 내부에서 pop + detent를 medium으로 복귀 |

**특징**
- `cancel`과 `folderCreated`의 **UIKit 동작은 동일**하지만 의미(사용자 취소 vs 생성 성공)가 달라 분리
- 두 Flow(`MoveFolderListFlow` + `NewFolderFlow`)를 **동일 Coordinator**(`MoveSheetCoordinator`)가 채택 — 시트 내부 전환의 일관성을 위해

---

### RecordingFlow

**정의 위치**: `Presentation/Sources/ViewModel/Recording/RecordingViewModel.swift`

```swift
@MainActor
public protocol RecordingFlow: AnyObject {
    func cancelRecording()
    func finishRecording(voiceNote: VoiceNote)
}
```

**의존 ViewModel**: `RecordingViewModel`
**구현 Coordinator**: `RecordingCoordinator`

| 메서드 | 호출 시점 | 결과 동작 |
|---|---|---|
| `cancelRecording()` | 취소 버튼 탭 / 권한 에러 | 모달 dismiss (`RecordingCoordinator.finish()`) |
| `finishRecording(voiceNote:)` | 녹음 정상 종료 + 저장 성공 | 모달 dismiss → `onComplete(voiceNote)` 콜백으로 상위에 전달 |

**특징**
- **모달 프레젠테이션** — 녹음은 full-screen modal로 뜨고 end 시점에 단방향으로 끝남
- 녹음 결과(`VoiceNote`) 는 Flow가 아닌 **Coordinator의 `onComplete` 클로저**로 상위 Coordinator에 전달되어 다음 `VoiceNoteCoordinator`를 `addChild`시키는 구조

---

### OnBoardingFlow

**정의 위치**: `Presentation/Sources/ViewModel/OnBoarding/OnBoardingViewModel.swift`

```swift
@MainActor
public protocol OnBoardingFlow: AnyObject {
    func finishOnBoarding()
}
```

**의존 ViewModel**: `OnBoardingViewModel`
**구현 Coordinator**: `AppCoordinator`

| 메서드 | 호출 시점 | 결과 동작 |
|---|---|---|
| `finishOnBoarding()` | 온보딩 마지막 단계 완료 | 메인 Coordinator를 새 루트로 시작하고 `UIView.transition` 으로 크로스디졸브 전환 |

**특징**
- Flow 메서드가 **1개뿐** — 온보딩은 선형 플로우라 화면 전환 접점이 "완료" 하나뿐
- 구현은 `AppCoordinator` 쪽에서 `showMain()` 호출 (자식 제거 + `startMain` + 윈도우 전환)

---

## 🧭 설계 원칙 체크리스트

새로운 Flow를 추가할 때 스스로에게 물어볼 질문:

- [ ] ViewModel이 **실제로 호출**하는 메서드만 Flow에 담았나?
- [ ] Flow 메서드명이 **사용자 관점의 의도**(e.g. "이 시점에 이 화면이 필요하다") 를 드러내는가? UIKit 용어에 끌려가지 않았나?
- [ ] Flow 채택 Coordinator가 **한 곳에만** 있는가? 여러 Coordinator가 같은 Flow를 구현한다면 책임이 겹치지 않는지 검토했나?
- [ ] Flow 메서드가 **Coordinator → ViewModel 방향의 콜백**을 포함하려 하고 있지는 않은가? (해당 경우는 `onComplete` 같은 명시적 클로저가 더 적합)
- [ ] Mock 테스트가 작성되었는가? (`MockXxxFlow`)

---

## 📚 관련 문서

- [[Coordinator-클래스-기반에서-프로토콜-기반으로-마이그레이션]] — 리팩토링 배경 및 ADR
- [[Coding-Convention]]
- [[Testing-Strategy]]
