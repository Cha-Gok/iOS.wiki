# [의사결정]: CoreData loadPersistentStores 비동기 처리 전략

> **작성일**: 2026-04-07
> **관련 기술**: #CoreData #Swift6 #AsyncAwait #Concurrency

---

## 🚀 1. 배경 및 목표 (Context & Goals)

`CoreDataLocalDataBase`를 초기화할 때 `NSPersistentContainer.loadPersistentStores`를 호출해야 한다.

원래 코드는 아래와 같았다:

```swift
public init(inMemory: Bool = false) throws(CoreDataStorageError) {
    // ...
    var initializationError: Error?
    newContainer.loadPersistentStores { _, error in
        initializationError = error
    }

    if let initializationError {
        throw .initializeFailed
    }
}
```

이 패턴은 Apple의 Xcode CoreData 템플릿에서도 사용하는 관용적 코드지만, `loadPersistentStores`의 실제 인터페이스를 보면 잠재적 문제가 있다:

```swift
open func loadPersistentStores(
    completionHandler block: @escaping (NSPersistentStoreDescription, (any Error)?) -> Void
)
```

`@escaping`은 **"이 클로저는 함수가 반환된 이후에 호출될 수 있다"**는 API 계약이다. 따라서 원래 코드는 이론상 race condition이 존재한다.

```
loadPersistentStores 호출
       ↓
함수 반환 (completion은 아직 미호출 가능)
       ↓
if let initializationError  ← 항상 nil일 수 있음 → 에러를 못 잡음
```

---

## 💡 2. 고민한 대안들 (Options Considered)

### Option 1: 원래 코드 유지 (방치)

```swift
var initializationError: Error?
newContainer.loadPersistentStores { _, error in
    initializationError = error
}
if let initializationError { throw .initializeFailed }
```

- **장점**: 코드 변경 없음. Apple 공식 템플릿과 동일한 패턴. 실제로는 동기적으로 동작함.
- **단점**: API 계약(`@escaping`) 위반. Apple이 내부 구현을 바꾸면 조용히 깨질 수 있음.

---

### Option 2: DispatchSemaphore

```swift
let semaphore = DispatchSemaphore(value: 0)
var initializationError: Error?
newContainer.loadPersistentStores { _, error in
    initializationError = error
    semaphore.signal()
}
semaphore.wait()
if let initializationError { throw .initializeFailed }
```

- **장점**: 동기 `init throws` 유지. completion이 비동기로 호출되어도 안전하게 대기.
- **단점**: `semaphore.wait()`는 스레드를 블로킹한다. Swift Concurrency는 스레드 풀을 협력적으로 관리하는데, 블로킹은 그 스레드를 독점 점거한다. Actor 위에서 호출 시 데드락 위험이 있고, Swift 6에서 권장하지 않는 패턴이다.

---

### Option 3: async init

```swift
public init(inMemory: Bool = false) async throws(CoreDataStorageError) {
    // ...
    try await withCheckedThrowingContinuation { continuation in
        newContainer.loadPersistentStores { _, error in
            if let error { continuation.resume(throwing: error) }
            else { continuation.resume() }
        }
    }
}
```

- **장점**: Swift 6 친화적. 비동기 API를 올바르게 처리.
- **단점**: 모든 호출부가 `async` 컨텍스트를 요구한다. DI 컨테이너 등 동기 컨텍스트에서 초기화하는 코드가 있다면 `async`가 연쇄적으로 전파된다.

---

### Option 4: static async factory

```swift
public static func make(inMemory: Bool = false) async throws(CoreDataStorageError) -> CoreDataLocalDataBase {
    // ...
    try await withCheckedThrowingContinuation { continuation in
        newContainer.loadPersistentStores { _, error in
            if let error { continuation.resume(throwing: error) }
            else { continuation.resume() }
        }
    }
    return CoreDataLocalDataBase(container: newContainer)
}

private init(container: NSPersistentContainer) { ... }
```

- **장점**: Swift 6 친화적. `init` 자체는 동기로 유지. 비동기 초기화 의도를 호출부에 명시적으로 드러냄.
- **단점**: 호출부 수정 필요 (`CoreDataLocalDataBase()` → `await CoreDataLocalDataBase.make()`). `init`이 아닌 factory를 써야 한다는 컨벤션을 팀이 알아야 함.

---

## ✅ 3. 결정 및 근거 (Decision & Rationale)

- **최종 선택**: Option 1 (원래 코드 유지)
- **선택 이유**:
  - `loadPersistentStores`는 실제로 단순 SQLite/In-Memory 스토어에서 동기적으로 동작하며, Apple 공식 Xcode 템플릿도 동일한 패턴을 사용한다.
  - 호출부(DI 컨테이너)에 `async` 전파를 최소화하는 것이 현시점에서 더 중요하다.
- **Trade-offs**:
  - 얻은 것: 호출부 변경 없음, 단순한 코드 유지
  - 포기한 것: API 계약의 완전한 준수. Apple의 내부 구현이 바뀔 경우 에러 감지 실패 위험

> **완전히 올바른 해결책**을 원한다면 Option 4(static async factory)가 유일한 선택이다.
> 현재 결정은 실용성을 우선한 타협이며, 마이그레이션 등 비동기가 실제로 필요한 상황이 생기면 재검토가 필요하다.

---

## 🛠 4. 구현 포인트 (Implementation Details)

### 핵심 딜레마 구조

```
비동기 API (loadPersistentStores @escaping)
              ↓
    동기 init으로 감싸고 싶다
              ↓
    ┌─────────────────────┬─────────────────────┐
    │    스레드 블로킹      │     async 전파        │
    │    (세마포어)         │  (async init/factory) │
    ├─────────────────────┼─────────────────────┤
    │  Swift 6 비친화적    │  호출부 수정 필요      │
    │  데드락 위험          │  async 컨텍스트 필요   │
    └─────────────────────┴─────────────────────┘
```

비동기 API를 동기로 강제하는 방법은 Swift 6에 존재하지 않는다. 어느 방법을 선택해도 trade-off가 따른다.

---

## 📈 5. 결과 및 배운 점 (Results & Learnings)

- **배운 점**:
  - `@escaping`은 단순한 문법이 아니라 **API 계약**이다. `@escaping`이 붙어 있다면, 해당 클로저가 비동기로 호출될 가능성을 반드시 고려해야 한다.
  - Apple의 관용적 코드 패턴이라도 API 계약 관점에서 완전히 안전하지 않을 수 있다.
  - Swift 6의 Structured Concurrency는 스레드 블로킹(`semaphore.wait()`, `Thread.sleep()` 등)을 지양하며, 비동기 API는 `async/await`로 처리하는 것이 원칙이다.
- **향후 과제**: 코어데이터에 무거운 마이그레이션이 추가되거나 실제로 비동기 문제가 발생하면, Option 4(static async factory)로 전환을 검토한다.

---

## 🔗 6. 참고 자료 (References)

- [Apple Documentation - loadPersistentStores(completionHandler:)](https://developer.apple.com/documentation/coredata/nspersistentcontainer/loadpersistentstores(completionhandler:))
- [Swift Evolution - SE-0296 async/await](https://github.com/apple/swift-evolution/blob/main/proposals/0296-async-await.md)
