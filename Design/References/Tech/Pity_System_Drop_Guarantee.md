# 확률 보정 시스템 (Pity System / Bad Luck Protection)

리서치 날짜: 2026-12-06

## 개요

로그라이크에서 순수 랜덤 드롭은 "30판 연속 에픽 장비 0개" 같은 극단적 불운을 허용한다. 이는 플레이어를 좌절시키고 게임을 떠나게 만든다.

**Pity System(연민 시스템)** 은 N번 "빈손"이면 다음 보상에서 반드시 좋은 것을 준다는 보장 메카닉이다. OnionCat에서는 에픽/전설 장비가 판 단위로 너무 오래 나오지 않는 상황을 막아야 한다.

## 사용 사례 (실제 게임)

| 게임 | 구현 방식 |
|---|---|
| Path of Exile 2 | 보스 처치 후 항상 레어+ 아이템 1개 보장 |
| Genshin Impact | 90번 뽑기 안에 반드시 5성 획득 (가장 유명한 pity) |
| Dota 2 | PRD (Pseudo-Random Distribution) — 처음엔 낮은 확률, 연속 실패할수록 확률 증가 |
| Warframe | 보스를 N번 처치하면 고유 파츠 100% 드롭 |
| Hades | 소울바인딩 아이템은 최대 4번 보스 처치 후 100% |
| OnionCat 현재 | 없음 — 완전 랜덤 |

## 구현 방식 3가지

### 방식 1: 카운터 기반 (Hard Pity)

```csharp
// RunData에 저장
public int runsSinceEpic = 0;
public int runsSinceLegendary = 0;

// RewardTable.RollFor() 에서 호출
GearItem Roll(GearRarity minRarity = GearRarity.Common) {
    runsSinceEpic++;
    runsSinceLegendary++;

    // 하드 피티: N판 안에 반드시 한 번
    if (runsSinceLegendary >= LEGENDARY_PITY_THRESHOLD)
        minRarity = GearRarity.Legendary;
    else if (runsSinceEpic >= EPIC_PITY_THRESHOLD)
        minRarity = GearRarity.Epic;

    var item = RollWithMinRarity(minRarity);
    if (item.rarity >= GearRarity.Epic) runsSinceEpic = 0;
    if (item.rarity >= GearRarity.Legendary) runsSinceLegendary = 0;
    return item;
}
```

### 방식 2: 확률 증가형 (Soft Pity)

매 실패마다 확률이 조금씩 오른다. 하드 피티처럼 "무조건"은 아니지만 연속 실패할수록 성공 가능성이 급상승.

```csharp
float GetEpicChance(int failStreak) {
    float baseChance = 0.15f; // 15% 기본
    float bonusPerFail = 0.05f; // 실패마다 +5%
    return Mathf.Min(1.0f, baseChance + failStreak * bonusPerFail);
}
```

### 방식 3: PRD (Pseudo-Random Distribution) — Dota 2 방식

첫 시도는 확률이 아주 낮고, 실패할수록 올라가다가 성공하면 초기화. 평균 확률은 원래와 같지만, 연속 성공/실패 없이 고르게 분산.

```csharp
// 목표 확률 p에 대한 PRD 계수 C 계산 (사전 계산)
// C × 1 = 초기 확률, C × n = n번째 시도 확률
// 평균 성공 확률 = p가 되도록 C를 역산

float C = CalculatePRDConstant(targetProbability: 0.15f);
int tryCount = 0;

bool RollPRD() {
    tryCount++;
    bool success = Random.value < C * tryCount;
    if (success) tryCount = 0;
    return success;
}
```

## OnionCat 적용 포인트

### 어디에 적용할까

1. **장비 보상 (방마다)**: 고양이·작물 각자 3개 중 1개 고름
   - 에픽 이상이 연속 N방 안 나오면 보장
   - 권장: `runsSinceEpic >= 6` (3방 싸움 × 2 = 약 6번 보상 기회)

2. **전설 장비**: 판마다 최대 1개 (10판에 1번 보장)
   - `MetaProgress.runsSinceLegendary`에 저장 → 판을 넘겨도 유지

3. **첫 판 보장**: 완전 새 플레이어는 처음 2방 내 반드시 에픽 1개
   - `MetaProgress.totalRuns == 0` 체크

### 구현 위치

```csharp
// RunData.cs 또는 RewardTable.cs
// - runsSinceEpic: 방 보상 카운터 (런 내 초기화 OK)
// - MetaProgress: runsSinceLegendary (판 간 유지)

// RewardTable.RollFor(PlayerRole role) 에서:
// 1. pity 카운터 증가
// 2. 카운터가 임계값이면 minRarity 올리기
// 3. 아이템 선택 후 카운터 초기화
```

### 수치 제안 (밸런싱 필요)

| 등급 | 기본 확률 | 하드 피티 |
|---|---|---|
| 에픽 | 20% | 5번 연속 실패 후 보장 |
| 전설 | 5% | 15번 연속 실패 후 보장 (판 간 유지) |

## 주의사항

- **피티 카운터 저장 필수**: 런 종료 시 `MetaProgress`에 전설 카운터 저장. 런 내 에픽 카운터는 `RunData`에 (런 시작 시 초기화)
- **공개 여부**: "10번 실패하면 보장"을 UI에 보여줄지 말지는 디자인 결정. 가챠 게임은 보통 공개하고, 로그라이크는 보통 숨김
- **중복 취급**: 이미 가진 장비를 또 받으면 씨앗으로 분해 → 피티 카운터를 올려야 하는지 말아야 하는지 결정 필요 (추천: 올리지 않음 — 중복은 의미 있는 보상이므로)

## 참고 링크

- [PRD 계수 계산 도구](https://dota2.fandom.com/wiki/Pseudo_random_distribution)
- [게임 디자인 블로그: Bad Luck Protection (GDC)](https://gdcvault.com/)
- [Hades pity 분석](https://hades.fandom.com/wiki/Weapon#Unlocking)
