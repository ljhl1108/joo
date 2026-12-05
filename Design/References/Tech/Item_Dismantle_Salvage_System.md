# 아이템 분해·해체(Salvage) 시스템

리서치 날짜: 2026-12-05

## 개요

로그라이크에서 **불필요하거나 중복된 아이템을 재료(통화)로 전환**하는 시스템. 단순 "폐기"가 아닌 "투자 회수"로 느끼게 해서 플레이어가 모든 보상 선택에서 가치를 얻도록 만드는 핵심 경제 메커니즘.

OnionCat과의 관계:
- 현재 구현: 같은 슬롯에 다른 아이템 선택 시 기존 아이템 → 씨앗(통화) 자동 분해
- 이 문서는 그 경험을 더 명확하고 만족스럽게 만드는 구현 패턴을 다룸

---

## 타 게임 분해 시스템 비교

| 게임 | 분해 방식 | 얻는 것 | 특징 |
|---|---|---|---|
| Hades | 없음 — 아이템이 아예 겹치지 않음 | — | 슬롯 없는 구조 |
| Void Bastards | 무기 직접 분해 → 부품(금속 조각) | 제작 재료 | 플레이어가 직접 선택 |
| Tiny Rogues | 중복 아이템 → Fuse (별도 화폐) | 강화 화폐 | 항상 같은 양으로 단순화 |
| Path of Exile | 아이템 분해 → 큐브/오브 | 제작 재료 | 아이템 등급에 따라 다름 |
| Dead Cells | 아이템 선택 시 나머지는 자동 소멸 | 없음 | 단순, 보상 없음 |
| **OnionCat** | 다른 슬롯 아이템 선택 → 씨앗 획득 | 씨앗(통화) | 자동 분해, 선택의 자유도 |

---

## Unity 구현 방법

### 1. 분해 가치 계산 (등급별 씨앗 양)

```csharp
public static class SalvageTable {
    // GearItem의 rarity에 따라 씨앗 획득량 결정
    public static int GetSeedValue(GearItem gear) {
        return gear.rarity switch {
            Rarity.Common    => 2,
            Rarity.Rare      => 5,
            Rarity.Epic      => 10,
            Rarity.Legendary => 20,
            _ => 1
        };
    }
    
    // 레벨업된 아이템: 기본값 + 레벨당 추가
    public static int GetSeedValueWithLevel(GearItem gear, int level) {
        return GetSeedValue(gear) + (level - 1) * 2;
    }
}
```

### 2. 분해 연출 (시각적 보상감)

분해 연출이 없으면 "손해를 봤다"는 느낌이 남는다. 최소한 아이콘이 씨앗으로 바뀌는 연출 필요:

```csharp
public class SalvageEffect : MonoBehaviour {
    [SerializeField] private GameObject _seedParticlePrefab;
    [SerializeField] private AudioClip _salvageSound;
    
    // 아이템 카드에서 호출
    public IEnumerator PlaySalvageAnimation(Vector2 fromPos, int seedCount) {
        // 1. 아이템 아이콘이 씨앗 아이콘으로 변환 (0.2초)
        yield return StartCoroutine(IconTransition());
        
        // 2. 씨앗 파티클이 HUD의 씨앗 카운터로 날아감
        for (int i = 0; i < Mathf.Min(seedCount, 5); i++) {
            var particle = PoolManager.Spawn(_seedParticlePrefab, fromPos, Quaternion.identity);
            StartCoroutine(FlyToCounter(particle, i * 0.08f));
        }
        
        // 3. 씨앗 카운터 숫자 증가 + 흰색 플래시
        yield return new WaitForSeconds(0.4f);
        HUDManager.Instance.FlashSeedCount(seedCount);
        
        Sfx.Play(SfxId.Salvage); // SfxId에 추가 필요
    }
}
```

### 3. 분해 미리보기 (카드 호버 시)

보상 화면에서 카드를 호버할 때 "선택 시 현재 아이템이 N 씨앗으로" 미리 보여줌:

```csharp
// UpgradeSelectUI의 OnPointerEnter에서 호출
void ShowSalvagePreview(GearItem currentEquipped, GearItem hovered) {
    if (currentEquipped == null) return; // 빈 슬롯이면 분해 없음
    if (currentEquipped == hovered) return; // 같은 아이템이면 레벨업 (분해 아님)
    
    int seeds = SalvageTable.GetSeedValueWithLevel(currentEquipped, _currentLevel);
    _salvageHint.text = $"현재 [{currentEquipped.itemName}] → 씨앗 {seeds}개";
    _salvageHint.gameObject.SetActive(true);
}
```

### 4. OnionCat의 현재 구조에 연결

```csharp
// RunData.cs 내 장비 선택 로직에서
public void EquipGear(GearItem newGear, GearSlot slot) {
    GearItem oldGear = GetEquippedGear(slot);
    
    if (oldGear != null && oldGear != newGear) {
        // 분해 발생 조건
        int seeds = SalvageTable.GetSeedValueWithLevel(oldGear, GetGearLevel(oldGear));
        Seeds += seeds;  // RunData.Seeds에 추가
        
        // 연출 트리거 (UpgradeSelectUI에서 받아 재생)
        OnGearSalvaged?.Invoke(oldGear, seeds);
    }
    
    // 기존 장비 교체
    SetEquippedGear(slot, newGear);
    RecomputeGear();
}
```

### 5. 씨앗 사용처 (분해 → 소비 루프 완성)

분해 가치는 씨앗의 **사용처가 명확할 때** 완성됨:

```csharp
// 씨앗 사용 예시 (온실, 상점, 특수 방)
public enum SeedUse {
    UnlockGear,       // 온실 — 장비 해금 (MetaProgress)
    RerollReward,     // 보상 화면 — 다시 뽑기 (3씨앗)
    BuyFromShop,      // 상점 — 아이템 구매
    ReviveAtRest,     // 쉬어가는 방 — 추가 체력 회복
}
```

---

## 분해 UX 체크리스트

```
분해 경험 품질 기준:
[ ] 분해 후 씨앗 획득량이 즉각 표시됨
[ ] 카드 호버 시 "X개 씨앗이 됩니다" 미리 보기
[ ] 분해 연출이 0.5초 내에 완료 (너무 길면 반복 시 짜증)
[ ] 씨앗 카운터가 HUD에 항상 보임 (분해할 때 가치 인식)
[ ] 같은 아이템 선택(레벨업) vs 다른 아이템 선택(분해) 연출 구분
[ ] 분해가 실수로 발생하지 않음 (카드를 클릭해야 확정)
```

---

## OnionCat 적용 포인트

### 현재 갭: 분해 연출이 없음

현재 `RunData.EquipGear`에서 분해가 발생할 때 씨앗만 추가되고 시각 연출이 없다면:
1. 가장 먼저 추가할 것: 씨앗 파티클이 카드에서 HUD로 날아가는 연출
2. 카드 호버 시 "분해 미리보기" 텍스트 추가
3. 분해 효과음 추가 (`SfxId.Salvage` → SoundBank 갱신 메뉴)

### 등급별 씨앗 차등

현재 모든 아이템이 같은 씨앗 양을 주는지 확인 필요:
- Legendary 아이템을 버릴 때 더 많은 씨앗이 나와야 "무거운 선택"이 됨
- 단, 너무 복잡하면 혼란 → Common/Rare/Epic/Legendary 4단계만 (2/5/10/20)

### 레벨업 아이템 분해

현재 같은 아이템을 2번 얻으면 레벨업. 레벨 2짜리를 버리면?:
- 레벨업된 아이템은 더 많은 씨앗으로 → "레벨업 후 버리기" 전략성
- `SalvageTable.GetSeedValueWithLevel(gear, level)` 로 처리

---

## 참고 링크

- [Roguelike Economy Design — 아이템 경제 설계](https://www.gamedeveloper.com/design/the-economy-of-roguelikes)
- [Path of Exile — 아이템 분해 시스템 wiki](https://www.poewiki.net/wiki/Currency)
- [How Dead Cells Handles Gear (Game Design Review)](https://www.youtube.com/watch?v=aFSe_w8y0PY)
- [Unity ScriptableObject 아이템 시스템 패턴](https://learn.unity.com/tutorial/introduction-to-scriptable-objects)
- [게임 경제 UX — "분해 느낌이 좋아야 한다"](https://www.gdcvault.com/play/1027124/)
