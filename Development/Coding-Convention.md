# 📐 코딩 컨벤션 (Coding Convention)

프로젝트 내 Swift/iOS 코드 작성 시 공통으로 따르는 규칙입니다.

---

## 네이밍 (Naming)

| 대상 | 규칙 | 예시 |
|------|------|------|
| 타입·프로토콜·enum | PascalCase | `VoiceRecord`, `STTRepository` |
| 변수·함수·매개변수 | camelCase | `recordList`, `fetchSummary()` |
| 상수 | camelCase (전역은 예외적으로 PascalCase) | `maxRetryCount` |
| enum case | camelCase | `.idle`, `.loading` |
| 약어 (Acronyms) | **ID, URL, UUID, JSON** 등은 대문자 유지 | `userID`, `requestURL` (SwiftFormat 자동 적용) |
| 파일명 | 타입명과 동일 | `VoiceRecord.swift` |

---

## 구조·포맷

- **들여쓰기**: 스페이스 4칸 (`indent: 4`)
- **줄 길이**: **120자** 권장 (`max-width: 120`)
- **빈 줄**: 타입/함수 사이 한 줄, 논리 블록 구분 시 한 줄
- **제어어 위치**: `else`, `catch` 등은 닫는 중괄호와 같은 줄에 위치 (`else-position: same-line`)
- **어트리뷰트**: 함수/타입/변수의 어트리뷰트는 본체 앞줄에 배치 (`prev-line`)

---

## guard let

- **옵셔널 바인딩**: `if let`보다 **`guard let` 우선**. early return으로 중첩을 줄이고 정상 경로를 한 depth로 유지한다.
- **위치**: 실패 시 곧바로 탈출할 수 있도록, 해당 스코프 **앞부분**에서 검사·바인딩한다.
- **else 필수**: `guard`의 `else`에는 반드시 `return`, `throw`, `break`, `continue` 등으로 실행 경로를 종료한다. 빈 `else`나 로그만 남기는 것은 지양한다.
- **여러 값 바인딩**:
  - **한 개**: `guard let 변수명 else { ... }` (Swift 5.7+ shorthand). `else`는 같은 줄 또는 다음 줄.
  - **여러 개**: `guard`는 첫 줄에 두고, 다음 줄부터 `let` 바인딩을 들여쓰기로 나열한 뒤, 마지막에 `else`를 다음 줄에 둔다. `guard` 블록 사이에는 빈 줄을 둔다.
  ```swift
  guard let id else { return }

  guard
      let id = id,
      let name = name,
      let createdAt = createdAt
  else { return }
  ```

---

## 접근 제어

- **순서**: `public, private, static, final` 순으로 배치합니다.
- 기본은 `private` / `internal`으로 제한하고, 필요한 것만 `public`
- 프로토콜·타입은 모듈 경계에 맞춰 노출

---

## 주석·문서화

- 공개 API는 **DocC** 또는 `///` 문서 주석 권장
- 복잡한 비즈니스 로직에만 한글 주석, “왜”를 설명

---

## 참고

- [[그라운드-룰]] — 브랜치·커밋 컨벤션
- [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/)
