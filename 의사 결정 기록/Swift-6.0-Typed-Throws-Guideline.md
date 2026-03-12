# [의사결정]: Swift 6.0 Typed Throws를 활용한 에러 매핑 구조 표준화

> **작성일**: 2026-03-11
> **관련 기술**: #Swift6.0 #TypedThrows #UseCase #ErrorHandling #CleanArchitecture

---

## 🚀 1. 배경 및 목표 (Context & Goals)
**어떤 문제를 해결하려 했으며, 당시 상황은 어땠나요?**
- **핵심 문제**: 각 UseCase의 `catch` 블록마다 동일한 Repository 에러들을 UseCase 에러로 변환하는 `switch-case` 문이 반복되어 코드가 비대해지고 유지보수가 어려웠습니다.
- **기술적 목표**: Swift 6.0의 **Typed Throws**를 적극 활용하여 컴파일 타임에 에러 타입을 보장하고, 유즈케이스 내부 에러 변환 로직을 캡슐화하여 비즈니스 로직의 순수성을 유지하고자 했습니다.

## 💡 2. 고민한 대안들 (Options Considered)

### Option 1: UseCase 내부에서 수동 매핑 (기존 방식)
- **장점**: 별도의 구조 설계 없이 즉시 구현 가능.
- **단점**: 유사한 에러 처리 코드가 모든 유즈케이스에 중복 발생. 리포지토리 에러 케이스가 추가될 때마다 모든 관련 유즈케이스 코드를 수정해야 함.

### Option 2: UseCaseError 내부 매핑 생성자(`init`) 도입
- **장점**: 
    - 에러 변환 로직이 에러 정의부(`UseCaseError`)로 캡슐화됨.
    - 유즈케이스 본문 코드가 한 줄(`throw UseCaseError(error)`)로 단순화됨.
    - 테스트 코드에서 타입 캐스팅 없이 구체적인 에러 케이스 조회가 가능해짐.
- **단점**: 초기 구현 시 각 에러 타입마다 매핑 익스텐션을 작성해야 하는 공수가 발생함.

## ✅ 3. 결정 및 근거 (Decision & Rationale)

- **최종 선택**: **Option 2 (Mapping Initializer 패턴)**
- **선택 이유**: 
    - **책임의 분리(Separation of Concerns)**: 유즈케이스는 "비즈니스 수행"에 집중하고, 에러 변환 정책은 에러 객체 스스로가 담당하도록 책임을 분리했습니다.
    - **안정성**: Typed Throws와 결합하여 잘못된 에러 타입이 던져지는 것을 컴파일 타임에 원천 차단했습니다.
    - **가독성**: UseCase 본문의 에러 처리 로직이 획기적으로 줄어들어 핵심 로직 파악이 쉬워졌습니다.
- **Trade-offs**: 명시적으로 매핑되지 않은 리포지토리 에러를 처리할 때 `.unknown(Error)`으로 래핑함으로써 결과적으로 '이중 래핑'이 발생하지만, 이는 원본 에러 정보를 보존하여 디버깅 시 유리한 측면이 더 크다고 판단했습니다.

## 🛠 4. 구현 포인트 (Implementation Details)

### 설계/코드 스니펫 (Before / After)

**[Before: 수동 매핑]**
```swift
public func execute() async throws(UseCaseError) -> Folder {
    do {
        return try await repository.create(...)
    } catch {
        // 매번 반복되는 지루한 switch 문
        switch error {
            case .cancelled: throw .cancelled
            case .duplicateName: throw .duplicateName
            default: throw .unknown(error)
        }
    }
}
