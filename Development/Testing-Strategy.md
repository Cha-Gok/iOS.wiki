# 🧪 테스트 전략 (Testing Strategy)

프로젝트에서 테스트를 어떤 범위·수준으로 작성할지에 대한 기준입니다.

---

## 목표

- **회귀 방지**: 리팩터링·기능 추가 시 기존 동작 유지
- **설계 피드백**: 테스트 가능한 구조 유도 (의존성 주입, 프로토콜 분리)
- **문서 역할**: 유스케이스·API 사용 예시로 활용

---

## 테스트 수준

| 수준 | 대상 | 도구·방식 |
|------|------|-----------|
| **단위 테스트** | UseCase, 도메인 로직, 유틸 | XCTest, Test Double([Test-Double](Test-Double)) |
| **통합 테스트** | Repository + 실제/가짜 데이터 소스 | XCTest, Mock API / Fake |
| **UI 테스트** | 중요 플로우만 선택적 | XCUITest |

---

## 작성 기준

- **UseCase·도메인**: 성공/실패·경계값 시나리오 위주로 단위 테스트 작성
- **Repository**: 프로토콜 대신 Fake 구현으로 검증 가능하면 충분
- **ViewModel**: 입력·상태·부수효과(호출 횟수 등) 검증 시 Spy/Mock 활용

---

## 네이밍

- `test_동작_조건_기대결과` 또는 `test_메서드명_시나리오_예상값` 형식 권장
- Given-When-Then 주석으로 가독성 유지

---

## 참고

- [Test-Double](Test-Double) — Dummy, Stub, Spy, Mock, Fake
- [그라운드-룰](그라운드-룰) — `test/` 브랜치 prefix
