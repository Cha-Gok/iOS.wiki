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
| 파일명 | 타입명과 동일 | `VoiceRecord.swift` |

---

## 구조·포맷

- **들여쓰기**: 스페이스 4칸
- **줄 길이**: 120자 권장, 초과 시 줄바꿈
- **빈 줄**: 타입/함수 사이 한 줄, 논리 블록 구분 시 한 줄

---

## 접근 제어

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
