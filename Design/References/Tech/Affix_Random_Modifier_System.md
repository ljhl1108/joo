# 장비 접사(Affix) 무작위 부여 시스템

리서치 날짜: 2026-12-22

## 개요
같은 장비라도 판마다 능력치 보정이 조금씩 달라지는 "접사"(예: 날카로운 +공격력 8%). Path of Exile·Diablo의 접사와 Rogue Legacy 특성처럼 "같은 아이템 = 다른 손맛". OnionCat은 장비 1개 = 기본 능력치 + 효과 1개 구조라 **접사는 능력치 한 줄만 얹는 작은 층**이 적합 (효과·세트 로직은 건드리지 않음).

## Unity 구현 방법
1. `AffixData : ScriptableObject` (파일명=클래스명) — `StatType stat`, `float min/max`, `int weight`, 허용 슬롯.
2. 가중치 선택 — 가중치 합 × 난수로 하나 뽑고, 같은 장비 내 같은 stat 중복 제외.
3. 희귀도별 개수: 일반 0 · 희귀 1 · 영웅 2 · 전설 2 + 값 범위 상향.
4. 롤 시점에 값 확정 저장 — `struct AffixRoll { int affixId; float value; }`를 장비 인스턴스에 두고 `RunData`에 기록(이어하기 호환).
5. 적용은 기존 경로로만: `RunData.RecomputeGear`가 `PlayerStats.Modify`에 넘김. 컴포넌트 필드 직접 수정 금지.
6. 시드 고정 필요 시 `new System.Random(runSeed ^ itemId ^ slotIndex)` (전역 `UnityEngine.Random` 오염 방지).

```csharp
AffixRoll Roll(AffixData[] pool, System.Random rng, HashSet<StatType> used) {
    int sum = 0; foreach (var a in pool) if (!used.Contains(a.stat)) sum += a.weight;
    int pick = rng.Next(sum);
    foreach (var a in pool) {
        if (used.Contains(a.stat)) continue;
        if ((pick -= a.weight) < 0)
            return new AffixRoll { affixId = a.id, value = Mathf.Lerp(a.min, a.max, (float)rng.NextDouble()) };
    }
    return default;
}
```

## OnionCat 적용 포인트
- `ContentBuilder.cs` 표에 접사 풀 표 추가, `items.csv`에는 "접사 허용" 열만.
- 중복 획득 = 레벨업 규칙 유지: 접사 값은 **높은 쪽 유지**(재굴림 금지).
- 분해(씨앗) 때 접사 값이 높으면 씨앗 보너스.
- `UpgradeSelectUI` 툴팁에 접사 한 줄, 상위 롤은 "★" 하나로 표시.
- 세트 카운트는 접사와 무관 (읽기 쉬움 기둥 유지).

## 참고 링크
- PoE 접사: https://www.poewiki.net/wiki/Modifiers
- ScriptableObject: https://docs.unity3d.com/Manual/class-ScriptableObject.html
- System.Random: https://learn.microsoft.com/dotnet/api/system.random
