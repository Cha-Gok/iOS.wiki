# ⚙️ Development (개발 표준)

프로젝트 개발을 위한 공통 규칙과 가이드입니다.

- [[Coding-Convention]]
- [[Testing-Strategy]]

---

## 📂 프로젝트 폴더 구조

프로젝트는 **Layer-based** 아키텍처를 기반으로 하며, 각 모듈 내부는 도메인별로 그룹화되어 있습니다.

### 🏛 전체 모듈 구조
- **App**: 애플리케이션의 진입점 (AppDelegate, SceneDelegate) 및 초기 설정
- **Presentation**: UI 레이어 (ViewController, ViewModel, View)
- **Domain**: 비즈니스 로직 및 추상화 레이어 (Entities, UseCases, Interfaces, Repositories)
- **Data**: 데이터 소스 구현 레이어 (Repositories, API, Storage)
- **Core**: 공통 유틸리티 및 기술적 공통 모듈 (Logger, Constant, Extensions)

---

### 🧬 Domain 모듈 세부 구조
Domain 모듈은 가장 핵심적인 비즈니스 규칙을 담고 있으며, 다음과 같이 레이어별로 분리되어 있습니다.

#### **Sources/**
- **Entities/**: 핵심 도메인 모델 (Folder, VoiceNote 등)
- **UseCases/**: 개별 비즈니스 로직 (도메인별 하위 폴더링)
    - `Authority/`, `Folders/`, `Languages/`, `Storage/`, `VoiceNotes/`, `VoiceRecords/`, `WasteBaskets/`, `WorkSpace/`
- **Interfaces/**: 외부 레이어와의 통신을 위한 프로토콜 규격 (도메인별 하위 폴더링)
- **Repositories/**: (선택 사항) 도메인에서 직접 관리하는 리포지토리 인터페이스나 관련 로직
- **Errors/**: 도메인 레벨의 에러 정의 (도메인별 하위 폴더링)
- **Policy.swift**: 도메인 전체에 적용되는 정책 및 상수 (예: 제목 최대 길이 등)

#### **Tests/**
실제 테스트 코드 및 테스트 지원 도구들이 위치합니다.
- **Stubs/**: 테스트용 데이터 생성을 위한 Stub 모음
- **Mocks/**: 비즈니스 로직 검증을 위한 Repository Mock 모음
- **UseCases/**: 개별 유스케이스 유닛 테스트 (도메인별 하위 폴더링)
- **Entities/**: 엔티티 관련 테스트
- **Interfaces/**: 인터페이스 관련 테스트 (필요 시)

---

### 🛠 설정 및 도구
- **Tuist**: 프로젝트 생성 및 관리 도구 (`Project.swift`, `Workspace.swift`)
- **SwiftFormat**: 코드 스타일 자동 정렬 (`.swiftformat`)
- **mise**: 개발 도구 버전 관리 (`mise.toml`)

---

### 🧬 Data 모듈 세부 구조
- **Authority/**, **System/** 등의 폴더를 통해 데이터 소스별 구현체를 관리합니다.
- **ChaGokData.swift**: Data 모듈의 주요 설정 및 진입점 역할을 수행합니다.

### 🎨 Presentation 모듈 세부 구조
- 현재 UIKit 기반의 `ContentViewController`를 포함하여 UI 컴포넌트와 뷰 로직을 관리합니다.
