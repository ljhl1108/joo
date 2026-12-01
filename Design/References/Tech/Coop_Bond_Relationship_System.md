# 2인 협동 인연 성장 시스템

리서치 날짜: 2026-12-01

## 개요

두 플레이어가 함께 플레이하면서 쌓인 협동 성과가 **수치화된 "인연"**으로 성장하고, 이에 따라 대사·보너스·해금이 달라지는 시스템. OnionCat에서 고양이와 작물의 관계를 메카닉으로 표현하는 방법이다.

OnionCat 연관: `RunData`, `MetaProgress`, `Dialogue.Play`, `CombatModifiers`, `CoopCombo`, `JointGauge`

---

## 왜 필요한가

- 2인 협동 게임의 차별점은 "함께여서 더 강하다"는 체감
- 현재는 협동 콤보·합동기가 있지만 **장기적 협동 보상이 없다**
- "우리 고양이와 작물이 얼마나 호흡이 맞나"를 수치로 보여주면 반복 플레이 동기 강화

---

## Unity 구현 방법

### 인연 수치 설계

```csharp
// MetaProgress에 추가
public int BondLevel;        // 0~5 (런 외 영구)
public int BondPoints;       // 현재 단계 내 누적 점수
public int TotalCoopCombos;  // 통계용 (런 외 누적)
```

```csharp
// RunData에 추가
public int runBondGained;    // 이번 런에 얻은 인연 점수
```

### 인연 점수 획득 조건

| 조건 | 점수 |
|------|------|
| 협동 콤보 10연타 | +3 |
| 합동기 발동 | +5 |
| 패리 직후 고양이 공격 (타이밍 콤보) | +2 |
| 보스 처치 | +10 |
| 함께 HP 10% 미만 생존 클리어 | +15 |
| 작물 씨앗이 고양이 발밑 목표물 명중 | +1 (최대 런당 20) |

### 인연 단계별 보상

```csharp
static readonly BondTier[] Tiers = {
    new(0, 0,   "낯선 사이",    bonus: none),
    new(1, 50,  "조심스런 동행", bonus: "합동기 충전 +5%"),
    new(2, 150, "믿음직한 파트너",bonus: "협동 콤보 피해 +10%"),
    new(3, 300, "오랜 친구",    bonus: "최대 HP +10, 합동기 쿨다운 -10%"),
    new(4, 500, "한 몸 같은 사이",bonus: "협동 콤보 10연타 → 1초 무적"),
    new(5, 800, "떼려야 뗄 수 없는",bonus: "합동기 위력 +25%, 특수 대사 해금"),
};
```

### 런 종료 시 처리

```csharp
// RunResult 화면에서
void AwardBond()
{
    int gained = GameManager.Instance.Run.runBondGained;
    MetaProgress.data.BondPoints += gained;
    
    while (MetaProgress.data.BondLevel < Tiers.Length - 1 &&
           MetaProgress.data.BondPoints >= Tiers[MetaProgress.data.BondLevel + 1].RequiredPoints)
    {
        MetaProgress.data.BondLevel++;
        ShowBondLevelUp(MetaProgress.data.BondLevel); // 연출
    }
    MetaProgress.Save();
}
```

### 인연 보너스를 CombatModifiers에 반영

```csharp
// CombatModifiers.cs
public static bool HasBond(int minLevel) =>
    MetaProgress.data.BondLevel >= minLevel;

// PlayerStats.cs - RecomputeGear 이후 호출
void ApplyBondBonus()
{
    int bond = MetaProgress.data.BondLevel;
    if (bond >= 2) Current.coopDamageMultiplier *= 1.1f;
    if (bond >= 3) Current.maxHP += 10;
    if (bond >= 5) Current.jointGaugeCooldown *= 0.75f;
}
```

### UI 표시

**HUD 작은 하트 아이콘** (고양이와 작물 사이, 인연 단계 수만큼 채워짐):
```csharp
// CoreHUD.cs
void UpdateBondHUD()
{
    for (int i = 0; i < 5; i++)
        _bondPips[i].SetActive(i < MetaProgress.data.BondLevel);
}
```

**런 결과 화면** 인연 획득량 표시:
```
"이번 런에서 인연 +23 (총 171 / 300)"
```

### 단계 달성 연출 (말풍선 활용)

```csharp
// 인연 2단계 달성 시
Dialogue.Say(BookTransform, "낡은 책",
    "... 이 고양이와 작물 사이, 무언가 달라졌군.", Color.gray);
```

인연 5단계 도달 시 → 엔딩 이후 특별 대사 추가 (`StoryLines.cs`에 등록).

---

## OnionCat 적용 포인트

### 구현 순서 (최소 버전)
1. `MetaProgress`에 `BondLevel`·`BondPoints` 추가
2. `CoopCombo` 연타 10회·합동기 발동 시 `Run.runBondGained` 증가
3. 런 결과 화면에 인연 획득량 표시 + MetaProgress 저장
4. `PlayerStats.ApplyBondBonus()` 추가 (레벨 1~2는 약한 보너스)
5. HUD에 소형 pip 5개 (인연 단계 아이콘)

### 주의사항
- **1인 플레이** (고양이만): 인연 획득 속도 절반 (협동 콤보 적음)
- **meta.json에 저장**되므로 테스트 후 반드시 되돌릴 것
- 단계 보너스는 선택 무효화(모든 빌드에서 같은 보너스)이므로 **너무 강하면 안 됨** — 최대 10~15% 범위로

### 선택적 확장
- 인연 5단계 전용 비밀 대사 (`StoryLines.BondMax`)
- 인연 도달 단계에 따라 메인 메뉴 고양이+화분 일러스트 변화
- 합동기 연출 색상이 인연 레벨에 따라 변함 (흰 → 금빛)

---

## 참고 링크

- [Relationship System Design — GDC Talk (Fire Emblem Three Houses)](https://www.youtube.com/watch?v=... ) *(검색: "GDC relationship system JRPG")*
- [Hades God Gauge / Relationship mechanic breakdown](https://www.supergiantgames.com/blog/hades-design/)
- [Unity ScriptableObject-based MetaProgression Pattern](https://unity.com/how-to/architect-game-code-scriptable-objects)
- [Roguelike Bond/Synergy design — Dead Cells 'Cursed Run' tension](https://www.youtube.com/watch?v=mGSmncNnxDY)
