# [의사결정] 도메인 에러 설계: 유스케이스별 vs 도메인(기능)별

- **작성일**: 2026-03-06
- **관련 기술**: #Swift #CleanArchitecture #ErrorHandling #DomainDrivenDesign

---

## 🚀 배경 및 목표

VoiceNotes 기능의 유스케이스(Create, Read, Update, Delete, AudioToSummary)와 리포지토리에서 던지는 에러 타입을 어떻게 나눌지 기준이 필요했습니다. 유스케이스마다 별도 에러 타입을 두다 보니 에러 종류가 많아지고, 호출부(ViewModel 등)에서 처리할 타입이 늘어나는 문제가 있었습니다.

- **목표**: 유지보수와 호출부 단순화를 모두 고려한 에러 타입 설계 기준 수립.

---

## 💡 고민한 대안들

### Option 1: 유스케이스별 에러 (당시 구조)

- **구조**: `CreateVoiceNoteUseCaseError`, `ReadVoiceNoteUseCaseError`, `UpdateVoiceNoteUseCaseError`, `DeleteVoiceNoteUseCaseError`, `AudioToSummaryUseCaseError` + `VoiceNoteRepositoryError`.
- **장점**:
  - 호출부에서 타입만으로 “어느 유스케이스에서 실패했는지” 구분 가능.
  - 각 유스케이스의 고유 검증 실패(예: Create의 `invalidDuration`)를 해당 타입에만 두어 의미가 분명함.
- **단점**:
  - 에러 타입 수가 많아짐 (VoiceNotes만 5개 + 리포지토리 1개).
  - Read/Update/Delete는 사실상 리포지토리 에러를 그대로 옮겨 둔 형태라, 타입을 나눠 둔 이득이 적음.
  - UI 레이어에서 여러 에러 타입을 각각 catch/switch 해야 함.

### Option 2: 도메인(기능)별 에러로 통합

- **구조**: VoiceNote CRUD 4개 유스케이스는 **`VoiceNoteUseCaseError`** 하나로 통합. 전사/요약은 역할이 다르므로 **`AudioToSummaryUseCaseError`** 는 유지.
- **장점**:
  - VoiceNotes 관련 유스케이스 에러 타입이 1개로 줄어 호출부가 단순해짐.
  - 한 기능(VoiceNote)에 대한 실패를 한 enum으로 관리할 수 있음.
  - Create 전용 검증 실패는 `validationFailed` 등 한 케이스로 표현 가능.
- **단점**:
  - “어느 유스케이스에서 실패했는지”는 타입이 아니라 케이스(예: `createFailed`, `updateFailed`)로만 구분 가능.

---

## ✅ 결정과 근거

**최종 선택**: **Option 2 (도메인별 에러 통합)**. VoiceNote CRUD 4개 유스케이스는 `VoiceNoteUseCaseError` 하나를 사용하고, AudioToSummary는 기존처럼 `AudioToSummaryUseCaseError` 를 유지합니다.

- **선택 이유**:
  1. Read/Update/Delete 에러는 모두 리포지토리 실패 + unknown 래핑이라, 유스케이스마다 타입을 나눠 둔 실질적 이득이 적음.
  2. 호출부(ViewModel 등)에서 하나의 에러 타입만 처리하면 되어 분기와 로깅이 단순해짐.
  3. Create만 갖는 검증 실패는 `VoiceNoteUseCaseError` 의 한 케이스(예: `validationFailed`)로 두어도 의미가 명확함.

- **트레이드오프**: “어디서 실패했는지”를 타입이 아니라 케이스로 구분하게 되지만, VoiceNote 기능 단위로 묶여 있어 UI에서는 `VoiceNoteUseCaseError` 만 처리하면 되므로 수용 가능한 비용으로 판단했습니다.

---

## 🛠 구현 포인트

### Before (유스케이스별)

- 5개 유스케이스 에러 타입 + `VoiceNoteRepositoryError`.
- 호출부 예시: `CreateVoiceNoteUseCaseError`, `ReadVoiceNoteUseCaseError` 등 여러 타입을 각각 처리.

### After (도메인별 통합 시 목표 구조)

- **`VoiceNoteUseCaseError`**:  
  `validationFailed(...)`, `createFailed`, `fetchAllFailed`, `recordNotFound`, `fetchFailed`, `updateFailed`, `deleteFailed`, `unknown` 등.
- **`VoiceNoteRepositoryError`**: 기존 유지 (리포지토리 계약).
- **`AudioToSummaryUseCaseError`**: 기존 유지 (전사/요약은 별도 도메인).
- 호출부: VoiceNote 관련 흐름에서는 `VoiceNoteUseCaseError` 만 catch 후 `errorDescription` 또는 케이스별 분기.

---

## 📈 결과 및 배운 점

- **에러 타입 수**: VoiceNotes 유스케이스 에러를 5개 → 1개로 줄여, 도메인 단위로 에러를 묶는 것이 유지보수와 호출부 단순화에 유리함을 확인했습니다.
- **적용 기준**: “역할이 확실히 다른 경우”(예: AudioToSummary)는 별도 에러 타입 유지, “동일 기능의 CRUD”는 하나의 도메인 에러로 통합하는 패턴을 정리했습니다.
- **다음에 비슷한 문제가 생기면**: 새 기능 설계 시 “유스케이스당 에러”를 기본으로 두기보다, “기능(도메인) 단위로 에러를 묶을 수 있는지”를 먼저 검토하는 쪽으로 개선할 예정입니다.
