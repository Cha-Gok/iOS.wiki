# UICollectionView 자동 사이징 — 셀 측정과 레이아웃의 닭·달걀 문제

`UICollectionViewCompositionalLayout.list`로 셀 높이를 자동으로 맞추는 과정에서 겪은 레이아웃 문제의 원인과 해결 과정을 정리합니다.

`intrinsicContentSize`만으로 해결되지 않는 경우가 있다는 점, `sizeThatFits`와 `systemLayoutSizeFitting`이 다른 메서드라는 점, 그리고 "측정 시점"과 "배치 시점"이 다르다는 점이 핵심입니다.

---

## 문제 상황

보이스노트 화면의 키워드 섹션에서 칩들이 화면에 표시되지 않았습니다.

- 섹션 자체는 존재하지만 셀 높이가 0
- `layoutSubviews`에서 올바른 높이를 계산하지만 화면 반영 안 됨
- 키포인트·스크립트 등 다른 섹션은 정상

```swift
final class KeywordsContentView: UIView, UIContentView {
    private var contentHeight: CGFloat = 0

    override func layoutSubviews() {
        super.layoutSubviews()
        contentHeight = layoutChips(for: bounds.width)
        invalidateIntrinsicContentSize()
    }

    override var intrinsicContentSize: CGSize {
        CGSize(width: UIView.noIntrinsicMetric, height: contentHeight)
    }
}
```

겉보기엔 전형적인 self-sizing 패턴이지만 **칩이 안 보입니다**. 왜일까요?

---

## UIKit 레이아웃 파이프라인

원인을 이해하려면 UIKit이 뷰의 크기를 "결정"하는 시점과 "배치"하는 시점이 다르다는 것부터 알아야 합니다.

### 1단계: 측정 (Measurement)

`.list` 레이아웃은 각 셀의 크기를 알아내기 위해 아래 메서드를 호출합니다:

```swift
cell.systemLayoutSizeFitting(
    CGSize(width: sectionWidth, height: UIView.layoutFittingCompressedSize.height),
    withHorizontalFittingPriority: .required,
    verticalFittingPriority: .fittingSizeLevel
)
```

이 호출은 **Auto Layout 제약만으로** 크기를 계산해 반환합니다. **`layoutSubviews`를 호출하지 않습니다.** Auto Layout 엔진이 제약과 `intrinsicContentSize` 값만 보고 사이즈를 풀어냅니다.

### 2단계: 배치 (Layout)

측정 결과를 바탕으로 셀이 화면에 배치됩니다. 그 이후에 `layoutSubviews`가 호출됩니다.

```
측정(systemLayoutSizeFitting)으로 셀 크기 확정
        ↓
셀이 그 크기로 배치됨
        ↓
layoutSubviews 호출 (이제야)
```

**중요:** `.list` 레이아웃은 한 번 측정한 셀 크기를 캐시에 넣고 재사용합니다. `layoutSubviews`에서 "내 적정 크기가 바뀌었어"라고 신호를 보내도 **collection view는 듣지 않습니다**.

---

## 닭·달걀 문제

위 파이프라인을 우리 코드에 대입해보면:

```
1. Cell 초기화 → contentHeight = 0
2. .list가 systemLayoutSizeFitting(sectionWidth, ...) 호출
3. Auto Layout이 KeywordsContentView의 intrinsicContentSize 쿼리
   → contentHeight = 0 반환
4. 셀 높이 0으로 확정
5. 셀이 0 높이로 배치됨
6. layoutSubviews 실행 → layoutChips로 contentHeight = 90 계산
7. invalidateIntrinsicContentSize() 호출
8. 하지만 .list는 이미 셀 크기를 0으로 확정했고 재측정 안 함
9. 결과: 셀 높이 0, 칩 안 보임
```

정답을 알기 위해 `layoutSubviews` 실행이 필요하지만, `layoutSubviews`가 실행되려면 먼저 셀이 배치되어야 하고, 셀을 배치하려면 측정 단계에서 이미 높이가 정해져야 합니다.

**측정 시점에는 `contentHeight`가 0이고, 진짜 값을 알 때는 이미 너무 늦었습니다.**

---

## intrinsicContentSize와 noIntrinsicMetric

해결책을 보기 전에 관련 개념 두 가지를 짚고 넘어갑니다.

### intrinsicContentSize의 의미

Auto Layout이 "이 뷰는 자기 자체적으로 얼마나 크길 원하나?"라고 물어보는 창구입니다. 부모가 명시적 크기 제약을 주지 않으면 이 값이 사용됩니다.

### UIView.noIntrinsicMetric 센티넬

```swift
CGSize(width: UIView.noIntrinsicMetric, height: contentHeight)
```

`noIntrinsicMetric`의 실제 값은 `-1.0`입니다. **"이 축은 내 선호가 없으니 무시해달라"**는 뜻.

다른 값을 넣으면 Auto Layout이 그 값으로 intrinsic 제약을 생성해 부모와 충돌합니다:

```swift
CGSize(width: 0, height: 100)    // "내 가로는 0이 적정"이라 주장 → 0으로 찌그러짐
CGSize(width: 300, height: 100)  // "내 가로는 300"이라 주장 → 부모가 준 너비와 충돌
```

축 단위로 사용할 수 있다는 게 포인트입니다. 한 축은 명확한 선호가 있고 다른 축은 없을 때 한쪽만 `noIntrinsicMetric`를 쓰는 패턴이 표준입니다.

### invalidateIntrinsicContentSize의 한계

- 자기 자신의 intrinsic 캐시를 무효화하는 "신호"
- 부모가 다시 물어보면 새 값을 답할 수 있게 해줌
- 하지만 **누가 다시 물어보느냐**가 중요

`UICollectionView`는 초기 측정 이후 셀의 intrinsic 변화를 자동으로 관찰하지 않습니다. 따라서 `invalidateIntrinsicContentSize()`를 아무리 외쳐도 collection view는 이미 캐시된 셀 크기를 그대로 사용합니다.

---

## 해결: systemLayoutSizeFitting 오버라이드

닭·달걀을 끊으려면 **측정 단계에서 정답을 반환**해야 합니다. 그 진입점이 `systemLayoutSizeFitting(_:withHorizontalFittingPriority:verticalFittingPriority:)`입니다.

```swift
override func systemLayoutSizeFitting(
    _ targetSize: CGSize,
    withHorizontalFittingPriority horizontalFittingPriority: UILayoutPriority,
    verticalFittingPriority: UILayoutPriority
) -> CGSize {
    let height = layoutChips(for: targetSize.width)
    return CGSize(width: targetSize.width, height: height)
}
```

### 왜 동작하는가

- `.list`가 이 메서드를 호출할 때 **`targetSize.width`에 의도한 너비가 이미 들어와 있음**
- 닭·달걀이 없음 — 너비를 알고 있으니 바로 높이 계산 가능
- 계산 결과를 리턴하면 `.list`가 그 값으로 셀 높이 확정

### layoutSubviews는 여전히 필요한가

회전이나 split view 등으로 bounds가 변할 수 있으니 안전망으로 남겨둡니다:

```swift
override func layoutSubviews() {
    super.layoutSubviews()
    _ = layoutChips(for: bounds.width)
}
```

`layoutChips`가 각 `chipLabel.frame`을 세팅하는 부수 효과가 있으므로, bounds가 변할 때 재배치가 필요합니다.

---

## sizeThatFits vs systemLayoutSizeFitting

두 메서드는 이름이 비슷해서 혼동되지만 역할이 다릅니다.

| 메서드                                          | 용도                                | `.list` 레이아웃이 호출? |
|-------------------------------------------------|-------------------------------------|-------------------------|
| `sizeThatFits(_:) -> CGSize`                    | 레거시 UIView 메서드. 수동 크기 조회 | **아니오** (호출 안 함) |
| `systemLayoutSizeFitting(_:withHorizontal...)`  | Auto Layout 기반 크기 계산           | **예** (셀 측정에 사용) |

자동 사이징 셀에서는 `systemLayoutSizeFitting`이 정답입니다. `sizeThatFits`를 오버라이드해봐야 `.list` 레이아웃이 호출하지 않으므로 동작하지 않습니다.

---

## 비슷하지만 다른 문제: ScriptCell 편집 중 높이 변화

스크립트 셀에서 `UITextView` 텍스트가 편집되면서 높이가 바뀔 때도 비슷한 맥락입니다.

**차이점:**
- 키워드: **초기 측정 시점**에 높이를 틀리게 잡음 → `systemLayoutSizeFitting` 오버라이드로 해결
- 스크립트: **초기엔 맞지만 편집 후** 변경된 높이가 반영 안 됨 → 명시적 재측정 트리거 필요

**스크립트 쪽의 해법 후보 (가벼운 순):**
```swift
// 1. 보이는 셀들만 재측정
collectionView.performBatchUpdates(nil)

// 2. 특정 indexPath만
let context = UICollectionViewLayoutInvalidationContext()
context.invalidateItems(at: [indexPath])
collectionView.collectionViewLayout.invalidateLayout(with: context)

// 3. 전체 재계산 (현재 코드)
collectionView.collectionViewLayout.invalidateLayout()
```

**공통된 뿌리:** `UICollectionView`는 셀 내부의 `intrinsicContentSize` 변화를 **자동으로 관찰하지 않는다**. 그래서 언제든 "셀 크기가 바뀔 수 있는 상황"에서는 누군가가 명시적으로 알려주거나 가로채야 합니다.

---

## 정리

### 핵심 개념

- **측정(systemLayoutSizeFitting)과 배치(layoutSubviews)는 다른 시점에 일어난다**
- **`.list`는 한 번 측정한 셀 크기를 캐시에 저장하고 기본적으로 재측정하지 않는다**
- **`invalidateIntrinsicContentSize`는 신호일 뿐, 누가 듣느냐가 별개 문제**
- **높이가 너비에 의존하는 뷰는 `systemLayoutSizeFitting` 오버라이드가 정답**

### 체크리스트

자동 사이징 셀에서 높이가 이상할 때 확인할 것:

- [ ] 셀 크기가 "측정 시점"에 결정 가능한가? `layoutSubviews`에 의존하고 있지 않은가?
- [ ] `intrinsicContentSize`가 쿼리될 때 이미 올바른 값을 반환할 수 있는가?
- [ ] 콘텐츠가 동적으로 바뀐다면 `performBatchUpdates(nil)` 같은 명시적 재측정을 트리거하고 있는가?
- [ ] `sizeThatFits`가 아니라 `systemLayoutSizeFitting(_:withHorizontalFittingPriority:verticalFittingPriority:)`를 오버라이드했는가?

---

## 스테일(stale)이란

중간에 등장한 용어 하나. **스테일(stale)**은 "낡은, 오래된"이라는 뜻으로, 프로그래밍에서는 **실제 현재 상태와 일치하지 않는 과거 시점의 캐시된 값**을 가리킵니다.

- **스테일 캐시**: 무효화 안 돼서 옛날 값을 반환
- **스테일 데이터**: 서버와 동기화 안 된 로컬 복사본
- **스테일 참조**: 이미 해제된 객체를 가리키는 포인터

이 문서의 맥락에서는 "**`apply()` 이후에 `layoutSubviews`가 돌기 전에 누가 `intrinsicContentSize`를 물으면 예전 값이 반환된다**"는 상황이 스테일 캐시의 예시입니다.

---

## 참고

- Apple Documentation — [systemLayoutSizeFitting](https://developer.apple.com/documentation/uikit/uiview/systemlayoutsizefitting(_:withhorizontalfittingpriority:verticalfittingpriority:))
- Apple Documentation — [intrinsicContentSize](https://developer.apple.com/documentation/uikit/uiview/intrinsiccontentsize)
- WWDC 2019 — Advances in Collection View Layout (UICollectionViewCompositionalLayout 도입)
