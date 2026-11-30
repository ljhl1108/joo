# Roguelike 아이템 중복 업그레이드 시스템

리서치 날짜: 2026-11-30

## 개요

로그라이크에서 **같은 아이템을 두 번 얻었을 때 "레벨업(강화)"으로 처리**하는 패턴. 아이템 슬롯이 고정된 게임(Hades, OnionCat)에서 흔히 쓰이며, 중복을 "폐기"가 아닌 "성장"으로 바꿔 보상감을 유지시킨다.

OnionCat에서는 현재:
- **같은 슬롯 다른 아이템 획득** = 기존 아이템 분해 → 씨앗(통화) 획득
- **정확히 같은 아이템 획득** = 레벨업 (강화)

---

## 중복 처리 패턴 비교

| 게임 | 패턴 | 특징 |
|---|---|---|
| Hades | 같은 무기 Aspect를 다시 얻음 → 강화치 상승 | 복잡도 낮음, 기대감 명확 |
| Risk of Rain 2 | 같은 아이템 여러 개 중첩 → 효과 배율 증가 | 무한 중첩 가능, 말기 빌드 폭발적 |
| Dead Cells | 중복 무기 없음 — 슬롯 자체가 없고 드롭이 항상 새것 | 중복 개념 없음 |
| Rogue Legacy 2 | 하이룸에서 같은 클래스 장비 → 강화 | 특정 조건에서만 |
| Tiny Rogues | 중복 아이템 → "Fuse" (별도 화폐로 전환) | 항상 가치 보장 |
| **OnionCat** | 같은 아이템 = 레벨업, 다른 아이템(같은 슬롯) = 분해 → 씨앗 | 현행 |

---

## Unity 구현 방법

### 핵심 데이터 구조

```csharp
// GearItem SO의 레벨 데이터
[Serializable]
public class LevelData {
    public int level;           // 1~최대
    public float statMultiplier; // 기본 스탯 배율
    public string effectUpgrade; // 효과 텍스트 변경 (optional)
}

[CreateAssetMenu]
public class GearItem : ItemData {
    public LevelData[] levels;  // 레벨별 데이터
    public int maxLevel = 3;
}
```

### RunData에서 레벨 추적

```csharp
// RunData.cs 내부
private Dictionary<string, int> gearLevels = new();

public int GetGearLevel(GearItem gear) {
    return gearLevels.TryGetValue(gear.name, out int lvl) ? lvl : 1;
}

public bool TryUpgrade(GearItem gear) {
    int current = GetGearLevel(gear);
    if (current >= gear.maxLevel) return false;
    gearLevels[gear.name] = current + 1;
    RecomputeGear(); // PlayerStats 재계산
    return true;
}
```

### 보상 선택 시 중복 감지

```csharp
// RewardTable.RollFor 에서 호출
public RewardResult Evaluate(GearItem offered, RunData run) {
    bool alreadyOwned = run.HasGear(offered);
    bool sameSlot = run.GetGearInSlot(offered.slot) != null;
    
    if (alreadyOwned) {
        if (run.GetGearLevel(offered) < offered.maxLevel)
            return RewardResult.Upgrade;   // 같은 아이템 → 강화
        else
            return RewardResult.MaxLevel;  // 최대레벨 → 씨앗 보상
    }
    if (sameSlot) {
        return RewardResult.Replace;       // 다른 아이템 같은 슬롯 → 교체 선택
    }
    return RewardResult.New;
}
```

### 레벨업 UI 표시

```csharp
// UpgradeSelectUI 에서
void ShowItem(GearItem item, RewardResult result) {
    nameText.text = item.itemName;
    if (result == RewardResult.Upgrade) {
        levelBadge.text = $"Lv.{run.GetGearLevel(item)} → Lv.{run.GetGearLevel(item)+1}";
        frameImage.color = upgradeColor; // 금색 테두리
        effectText.text = item.levels[run.GetGearLevel(item)].effectUpgrade;
    }
    // ...
}
```

---

## 레벨 설계 고려사항

### 레벨당 증가량 결정

**단순 배율 방식** (추천): `스탯 += base × (level - 1) × 0.3f`
- Lv1: 100% / Lv2: 130% / Lv3: 160%
- 직관적, 과도한 폭발 없음

**역할 변화 방식** (Hades식): 레벨이 오르면 효과 텍스트 자체가 변경
- Lv1: "할퀴기 피해 +20%" → Lv2: "할퀴기 적중 시 불꽃 추가" → Lv3: "불꽃이 주변 적에게 번짐"
- 콘텐츠가 풍부해지지만 밸런싱 비용이 큼

### 최대레벨 도달 시 처리

옵션 비교:
| 처리 | 장점 | 단점 |
|---|---|---|
| 씨앗(통화)으로 교환 | 항상 가치 있음 | 감흥 없음 |
| 더 강한 보너스 효과 | 극적 | 과도한 강화 위험 |
| 풀링에서 제거 | 다른 아이템 출현 증가 | 선택 다양성 증가 |

**OnionCat 현행**: 최대레벨 도달 시 씨앗 → 적절함. 단, "최대 레벨 달성" 연출(파티클, 사운드)로 보상감 높일 것.

---

## OnionCat 적용 포인트

### 현재 구조와의 연결

OnionCat은 이미 "같은 아이템 = 레벨업"을 구현했음. 보완할 부분:

1. **레벨 수치가 얼마나 증가하는지 명확히 표시**
   - 현재 아이템 카드에 "Lv.1 → Lv.2" 표시와 증가량 미리보기
   - `UpgradeSelectUI`의 `effectText`에 "+30% 더 강해짐" 형식

2. **최대 레벨에서 씨앗 환산 시 얼마나 나오는지 미리 보여주기**
   - 선택지 카드 하단에 씨앗 아이콘 + 수량 표시

3. **고양이+작물 세트 아이템의 레벨업 시너지**
   - 세트 중 하나가 Lv2 이상이면 세트 보너스 계수가 올라가는 설계
   - `CombatModifiers.SetBonus` 계산 시 최고 레벨 아이템 기준으로 보너스 조정

4. **보상 풀 관리**: 최대레벨 도달 아이템을 `RewardTable.Pool`에서 제거 → 새 아이템 등장 확률 상승

---

## 참고 링크

- Hades Item Design: https://www.supergiantgames.com/blog/hades-design/
- Risk of Rain 2 Item Stacking Math: https://riskofrain2.fandom.com/wiki/Items#Stacking
- Unity ScriptableObject Pattern (Unity Learn): https://learn.unity.com/tutorial/introduction-to-scriptable-objects
