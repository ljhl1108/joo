# 아이템 비교 UI (Item Comparison Tooltip UI)

리서치 날짜: 2026-12-09

## 개요

장비를 획득하거나 보상을 고를 때, 현재 장착 중인 아이템과 새 아이템을 나란히 비교하는 UI.
OnionCat은 보상 획득 시 3개 중 1개를 고르는 구조이므로, 선택 화면에서 현재 장착 장비 대비 수치 차이를 보여주는 것이 핵심이다.

OnionCat에서는:
- 고양이: 무기 / 머리·몸·발 방어구 / 장신구 슬롯
- 작물: 무기 / 마법서 3개 / 화분 슬롯

각 슬롯에 현재 장착 아이템이 있고, 보상으로 같은 슬롯 아이템이 나오면 비교 UI가 필요하다.

---

## Unity 구현 방법

### 1. 데이터 구조 설계

```csharp
// GearItem에 비교용 스탯 정의 (이미 있는 클래스에 추가)
public class GearItem : ItemData
{
    // 기존 필드들...
    
    // 비교용: 주요 수치 요약 반환
    public StatSummary GetSummary()
    {
        return new StatSummary
        {
            attackMod  = this.attackModifier,   // 공격 계수
            defMod     = this.defenseModifier,  // 방어 계수
            speedMod   = this.speedModifier,    // 이동속도 계수
            effectDesc = this.effect?.ShortDescription  // 효과 한줄 요약
        };
    }
}

[System.Serializable]
public struct StatSummary
{
    public float attackMod;
    public float defMod;
    public float speedMod;
    public string effectDesc;
}
```

### 2. 비교 패널 컴포넌트

```csharp
// ItemComparePanel.cs
public class ItemComparePanel : MonoBehaviour
{
    [SerializeField] private ItemDisplayCard currentCard;   // 현재 장착
    [SerializeField] private ItemDisplayCard newCard;        // 새 아이템
    [SerializeField] private StatDeltaRow[] deltaRows;       // 수치 차이 표시 줄

    public void Show(GearItem current, GearItem incoming)
    {
        gameObject.SetActive(true);
        
        if (current == null) {
            currentCard.ShowEmpty();
        } else {
            currentCard.Show(current);
        }
        newCard.Show(incoming);
        
        // 수치 차이 계산
        var curSum = current != null ? current.GetSummary() : default;
        var newSum = incoming.GetSummary();
        
        deltaRows[0].SetDelta("공격", curSum.attackMod, newSum.attackMod);
        deltaRows[1].SetDelta("방어", curSum.defMod,    newSum.defMod);
        deltaRows[2].SetDelta("속도", curSum.speedMod,  newSum.speedMod);
    }

    public void Hide() => gameObject.SetActive(false);
}
```

### 3. 수치 차이 표시 (StatDeltaRow)

```csharp
// StatDeltaRow.cs
public class StatDeltaRow : MonoBehaviour
{
    [SerializeField] private TMP_Text labelText;
    [SerializeField] private TMP_Text valueText;
    [SerializeField] private TMP_Text deltaText;    // ▲ +12%  or  ▼ -5%
    
    // 색상 토큰
    private static readonly Color ColorUp   = new Color(0.3f, 0.9f, 0.4f);  // 초록
    private static readonly Color ColorDown = new Color(0.9f, 0.3f, 0.3f);  // 빨강
    private static readonly Color ColorSame = new Color(0.7f, 0.7f, 0.7f);  // 회색
    
    public void SetDelta(string label, float oldVal, float newVal)
    {
        labelText.text = label;
        valueText.text = FormatStat(newVal);
        
        float diff = newVal - oldVal;
        if (Mathf.Abs(diff) < 0.001f) {
            deltaText.text  = "—";
            deltaText.color = ColorSame;
        } else if (diff > 0) {
            deltaText.text  = $"▲ {FormatDelta(diff)}";
            deltaText.color = ColorUp;
        } else {
            deltaText.text  = $"▼ {FormatDelta(diff)}";
            deltaText.color = ColorDown;
        }
    }
    
    private string FormatStat(float v)  => v >= 1f ? $"×{v:F2}" : $"×{v:F2}";
    private string FormatDelta(float d) => d >= 0 ? $"+{d:P0}" : $"{d:P0}";
}
```

### 4. 보상 선택 UI에 연동

```csharp
// UpgradeSelectUI.cs (기존)에 추가
public class UpgradeSelectUI : MonoBehaviour
{
    [SerializeField] private ItemComparePanel comparePanel;
    
    // 카드에 커서/포커스가 올라갈 때 비교 패널 표시
    public void OnCardHovered(GearItem hovered)
    {
        var slotOwner  = hovered.slot.IsCat() ? RunData.catGear : RunData.cropGear;
        var currentItem = slotOwner.GetEquipped(hovered.slot);
        comparePanel.Show(currentItem, hovered);
    }
    
    public void OnCardUnhovered() => comparePanel.Hide();
}
```

### 5. 세트 효과 미리보기 (선택 사항)

```csharp
// 선택 후 세트가 완성되면 하이라이트
public void PreviewSetBonus(GearItem incoming)
{
    int setCount = CountSetAfterEquip(incoming);
    if (setCount >= 2)
    {
        setPreviewPanel.ShowBonus(incoming.setTag, setCount);
    }
}
```

---

## UI 레이아웃 예시

```
┌─────────────────────────────────────────────────────┐
│  [현재 장착]            [새 아이템]                   │
│  ┌──────────┐           ┌──────────┐                 │
│  │ 풀잎 검 │  →→→→→   │ 불꽃 발톱│                 │
│  │  희귀    │           │  영웅    │                 │
│  └──────────┘           └──────────┘                 │
│                                                       │
│  공격     ×1.20          ×1.40      ▲ +17%           │
│  방어     ×0.90          ×0.80      ▼ -11%           │
│  속도     —              —          —                 │
│                                                       │
│  효과: 할퀴기가 불을 붙임     [세트: 불꽃 2개!]       │
└─────────────────────────────────────────────────────┘
```

---

## OnionCat 적용 포인트

### 보상 선택 화면 (UpgradeSelectUI)

- **현재**: 3개 카드 중 선택. 현재 장착 정보 없음
- **추가 목표**: 카드에 호버/포커스 시 비교 패널 슬라이드인
- **입력 고려**: 패드는 포커스(A로 선택 전), 마우스는 호버 → 양쪽 처리 필요

### 중복 아이템 → 해체

- 같은 슬롯 아이템이 나오면 "레벨업" 또는 "해체 → 씨앗"
- 비교 패널에 "레벨업 시 효과" 미리보기 추가 가능

### 고양이/작물 각각 다른 슬롯

- 비교 패널을 고양이용/작물용 두 가지로 나누거나
- `slot.owner`를 보고 동적으로 위치 변경 (왼쪽 = 고양이, 오른쪽 = 작물)

### 2인 동시 선택

- OnionCat은 보상 선택 시 고양이/작물이 동시에 각자 고름 (`UpgradeSelectUI` 2개 활성화)
- 비교 패널이 겹치지 않게 위치 고정 (고양이 UI는 화면 왼쪽, 작물 UI는 오른쪽)

### 세트 완성 프리뷰

- 아이템을 고르면 세트 보너스가 발동할 수 있음
- 비교 패널 하단에 "이걸 고르면 ☀️ 태양 세트 2개!" 하이라이트 → 전략적 선택 도움

---

## 구현 순서 (OnionCat 기준)

1. `GearItem.GetSummary()` 메서드 추가 (공격/방어/속도 계수 반환)
2. `ItemComparePanel` prefab 제작 (Hierarchy: Panel > CurrentCard + NewCard + DeltaRows[])
3. `StatDeltaRow` 스크립트 작성 (▲/▼ 색상 표시)
4. `UpgradeSelectUI`의 `OnCardFocused/OnCardUnfocused` 이벤트에 연동
5. 패드 포커스, 마우스 호버 양쪽에서 이벤트 발생 확인
6. 세트 프리뷰는 선택 사항 (나중에 추가 가능)

---

## 참고 링크

- Hades 비교 UI 분석: https://www.deconstructoroffun.com/blog/hades-ui-design
- Unity TMP 색상 활용: https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.0/manual/ColorTags.html
- Diablo-style 아이템 비교 UX 패턴: https://uxdesign.cc/game-ux-item-comparison-patterns
- Dead Cells 장비 선택 UI 분석: https://www.gamedeveloper.com/design/dead-cells-ui-design-teardown
