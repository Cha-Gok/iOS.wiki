# [ADR] stateless Infrastructure 서비스의 struct 전환

## 상태 (Status)
승인됨 (Accepted)

## 맥락 (Context)
기존 프로젝트 가이드라인은 Data 레이어의 Infrastructure(Service 구현체)를 모두 `actor`로 정의하도록 권장했습니다. 이는 시스템 프레임워크나 외부 API를 사용할 때 발생할 수 있는 데이터 레이스(data race)를 방지하기 위한 보수적인 접근이었습니다.

하지만 프로젝트가 진행됨에 따라 다음과 같은 이슈가 확인되었습니다:
1. **불필요한 비동기 오버헤드**: 내부 상태가 없는 서비스임에도 불구하고 `actor`로 선언됨에 따라, 호출부에서 불필요한 액터 홉(actor hop)과 그에 따른 `await` 지점이 발생합니다.
2. **복잡성**: 단순 유틸리티 성격의 서비스들까지 액터로 관리되는 것은 코드의 가독성과 유지보수성을 저해할 수 있습니다.

## 결정 (Decision)
내부 가변 상태(mutable state)가 없는 Infrastructure 서비스 구현체의 경우, `actor` 대신 `struct`를 사용하기로 결정했습니다.

### 적용 기준
- **`struct` 사용**: 내부적으로 저장 프로퍼티를 관리하지 않거나, 스레드 안전한(thread-safe) 객체(예: `FileManager.default`, `URLSession.shared`)만을 상수로 보유하는 경우.
- **`actor` 사용**: 내부적으로 상태 변화를 추적해야 하거나(예: 녹음 상태, 버퍼 관리), 스레드 안전하지 않은 레거시 API를 보호해야 하는 경우.

### 적용 대상 (예시)
- `FileManagerStorageService`: `FileManager`의 단순 래퍼이므로 `struct`로 전환.
- `AppleFoundationSummaryService`: 내부 상태 없이 `LanguageModelSession`을 통해 요약만 수행하므로 `struct`로 전환.

## 결과 (Consequences)
- **성능 개선**: 불필요한 액터 간 격리 비용을 줄여 미세한 성능 향상 및 비동기 복잡도를 낮출 수 있습니다.
- **가독성 향상**: 서비스의 유질 가동(stateless) 여부를 타입 선언만으로 명확히 인지할 수 있습니다.
- **Sendable 준수**: `struct`로 선언하더라도 `SummaryService`와 같은 `Sendable` 프로토콜을 문제 없이 준수할 수 있습니다.

---
## 질문 및 답변

**Q: AppleFoundationSummaryService가 액터일 필요가 있나요?**
A: 아니요, 현재 내부 상태가 없으므로 `actor`일 필요가 없습니다. `struct`로 전환하여 효율성을 높이는 것이 권장됩니다. (2026-04-16 결정)
