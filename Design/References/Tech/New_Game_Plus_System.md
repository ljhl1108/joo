# 뉴게임플러스 시스템 (New Game Plus / NG+)

리서치 날짜: 2026-12-09

## 개요

메인 스토리를 한 번 클리어한 플레이어가 새로운 도전으로 재플레이할 수 있게 해주는 시스템.
로그라이크에서는 "히트 카운터" 또는 "저주 단계" 형식으로 자주 등장한다.

OnionCat은 `MetaProgress.Chapter` 1~4를 통해 이야기가 단계별로 열리는 구조. 최종 보스(등대탑)를 처치하면 "첫 번째 엔딩". 이후 플레이어가 더 어려운 도전을 원할 때 NG+ 시스템이 필요하다.

**유명 사례**:
- Hades: **히트 1~32** — 적 HP 증가, 엘리트 등장 증가, 플레이어 드랍 감소
- Dead Cells: **보스 세포 1~5** — 단계별로 새 적 패턴, 더 빠른 적, 새 아이템 해금
- Binding of Isaac: **하드 모드 → 고난 → 그레드 → 데스티니** — 자주 비공개 조건으로 해금
- Rogue Legacy 2: **뉴게임+ 1~9** — 적 체력·공격력 배수 증가, 새 보스 패턴
- Curse of the Dead Gods: **저주 단계** — 플레이어가 직접 불이익을 가져가는 대신 보상도 커짐

---

## Unity 구현 방법

### 1. 데이터 구조

```csharp
// MetaProgress.cs (기존 클래스에 추가)
[System.Serializable]
public partial class MetaProgressData
{
    // 기존 필드들...
    
    public int ngPlusLevel = 0;         // 0 = 기본 게임, 1+ = NG+ 단계
    public bool firstClearDone = false; // 첫 번째 클리어 여부
}
```

### 2. NG+ 활성화 흐름

```csharp
// GameEndHandler.cs 또는 DungeonManager.cs
public void OnFinalBossDefeated()
{
    MetaProgress.data.firstClearDone = true;
    MetaProgress.Save();
    
    // 엔딩 연출 재생
    StartCoroutine(PlayEndingSequence());
}

// 엔딩 이후 메인 메뉴로 돌아갈 때
public void OnReturnToMainMenu()
{
    if (MetaProgress.data.firstClearDone) {
        // "다음 도전을 시작하시겠습니까?" UI 표시
        ngPlusPrompt.Show(MetaProgress.data.ngPlusLevel + 1);
    }
}
```

### 3. NG+ 조건 테이블

```csharp
// NGPlusSettings.cs (ScriptableObject)
[CreateAssetMenu(fileName = "NGPlusSettings", menuName = "OnionCat/NG+ Settings")]
public class NGPlusSettings : ScriptableObject
{
    [System.Serializable]
    public struct NGPlusLevel
    {
        public int   level;
        public float enemyHpMultiplier;        // 적 체력 배수
        public float enemyDamageMultiplier;    // 적 공격력 배수
        public float eliteSpawnChanceBonus;    // 엘리트 등장 확률 보너스
        public int   additionalEnemiesPerRoom; // 방당 추가 적 수
        public bool  enableSpecialModifier;    // 특별 변경자 활성화 여부
        public string modifierDescription;     // 설명 텍스트
    }
    
    public NGPlusLevel[] levels;
    
    // 예: levels[0] (NG+1) = ×1.3 HP, ×1.2 공격, +10% 엘리트
    //     levels[1] (NG+2) = ×1.6 HP, ×1.4 공격, +20% 엘리트, +1 적/방
    //     levels[2] (NG+3) = ×2.0 HP, ×1.6 공격, +30% 엘리트, 특별 변경자 (보스 2페이즈 추가)
}
```

### 4. 런 시작 시 NG+ 적용

```csharp
// DungeonManager.cs
private void ApplyNGPlusModifiers()
{
    int ng = MetaProgress.data.ngPlusLevel;
    if (ng <= 0) return;
    
    var settings = Resources.Load<NGPlusSettings>("NGPlusSettings");
    var lvl = settings.levels[Mathf.Min(ng - 1, settings.levels.Length - 1)];
    
    // 적 스탯 조정 (EnemyBuilder가 사용하는 글로벌 배율)
    GlobalModifiers.enemyHpScale     = lvl.enemyHpMultiplier;
    GlobalModifiers.enemyDamageScale = lvl.enemyDamageMultiplier;
    
    // 적 조합에 엘리트 확률 추가
    EnemyRoster.eliteChanceBonus = lvl.eliteSpawnChanceBonus;
    EnemyRoster.extraEnemyCount  = lvl.additionalEnemiesPerRoom;
}
```

### 5. NG+ UI (메인 메뉴 / 런 시작 화면)

```csharp
// NGPlusSelectScreen.cs
public class NGPlusSelectScreen : MonoBehaviour
{
    [SerializeField] private TMP_Text levelText;        // "NG+3"
    [SerializeField] private TMP_Text modifierListText; // 변경 사항 목록
    [SerializeField] private Button startButton;
    [SerializeField] private Button decreaseButton;     // 단계 낮추기
    [SerializeField] private Button increaseButton;     // 단계 높이기 (도달한 최대까지만)
    
    private int selectedLevel;
    
    public void Open(int currentNGPlus)
    {
        selectedLevel = currentNGPlus + 1;
        RefreshUI();
    }
    
    private void RefreshUI()
    {
        levelText.text = selectedLevel == 0 ? "기본 게임" : $"NG+{selectedLevel}";
        modifierListText.text = BuildModifierText(selectedLevel);
        
        decreaseButton.interactable = selectedLevel > 0;
        increaseButton.interactable = selectedLevel < MetaProgress.data.ngPlusLevel + 1;
    }
}
```

---

## 로그라이크에서의 NG+ 변형 패턴

### A. 하데스 방식 (히트 카운터)

- 클리어 직후 자동으로 "히트 1" 조건 추가 제안
- 1~32까지 세분화 → 조금씩 어려워지는 느낌
- **장점**: 너무 급격하지 않음, 플레이어가 조절 가능
- **단점**: 32단계까지 콘텐츠 채우는 것이 작업량이 큼

### B. Dead Cells 방식 (보스 세포)

- 단계마다 새 적 패턴, 새 아이템 해금이 함께 추가 → 보상이 있는 NG+
- **장점**: "더 어렵지만 더 많은 것을 얻음" 느낌
- **단점**: 각 단계마다 콘텐츠 설계 필요

### C. 저주 방식 (Curse of the Dead Gods)

- 플레이어가 불이익을 선택 → 보상 증가
- **장점**: 플레이어 주도권, 위험-보상 거래
- OnionCat 적합성: 보상 테이블에서 "저주 받기 → 더 좋은 아이템" 가능

### D. 간단한 배수 방식 (Rogue Legacy, Binding of Isaac 하드)

- 적 HP/공격 ×배수만 올림 — 개발 비용 최소
- **OnionCat 추천 첫 단계**: 복잡한 콘텐츠 없이 배수만 올려서 도전을 제공

---

## OnionCat 적용 포인트

### 단계별 추천 로드맵

| NG+ 단계 | 적용 내용 | 개발 복잡도 |
|---------|---------|----------|
| NG+1    | 적 HP ×1.3, 공격 ×1.2 | ★☆☆ |
| NG+2    | ×1.6 HP, ×1.4 공격, 방마다 적 +1 | ★☆☆ |
| NG+3    | ×2.0 HP, 엘리트 확률 +20%, 보스 2페이즈 추가 | ★★☆ |
| NG+4    | 특별 저주 변경자 (랜덤): 방 하나씩 조명 꺼짐, 적이 더 빠르게 등 | ★★★ |

### 첫 엔딩 클리어 → NG+ 해금 흐름

```
보스 처치 → 엔딩 화면 → "다음 도전: NG+1" 버튼 표시
                              ↓
                    메인 메뉴에서 NG+ 단계 선택
                              ↓
                    런 시작 시 DungeonManager가 배율 적용
```

### 2인 협동에서 NG+ 조절

- 2인 플레이는 1인보다 쉬울 수 있음 → NG+ 배수를 플레이어 수에 따라 미세 조정 가능
- `GlobalModifiers.enemyHpScale *= (players == 2) ? 1.15f : 1.0f;`

### 보상 측면

- NG+ 클리어 시 특별 아이템/코스메틱 해금 (온실 추가 장비 등)
- MetaProgress에 최고 클리어 NG+ 단계 기록 → 화면에 표시

### 메인 메뉴에 NG+ 표시

- 현재 NG+ 단계가 0이 아니면 메인 메뉴 타이틀 옆에 "NG+3" 배지
- 첫 클리어 전에는 완전히 숨김 → 클리어 보상의 느낌

---

## 구현 순서 (OnionCat 기준)

1. `MetaProgressData`에 `ngPlusLevel`, `firstClearDone` 필드 추가
2. 최종 보스 처치 시 `firstClearDone = true` 저장
3. `NGPlusSettings` ScriptableObject 생성 (배율 테이블)
4. `DungeonManager.ApplyNGPlusModifiers()` 런 시작 시 호출
5. `GlobalModifiers` 클래스로 적 HP/공격 배율 전파 (EnemyBase에서 읽기)
6. 메인 메뉴에 NG+ 선택 버튼 추가 (첫 클리어 후만 표시)
7. 런 선택 화면에 현재 NG+ 단계 배지 표시

---

## 참고 링크

- Hades NG+ 디자인 분석: https://www.gamedeveloper.com/design/how-hades-keeps-you-playing-with-heat-system
- Dead Cells 보스 세포 설계: https://store.steampowered.com/news/app/588650/view/2884815570955200768
- Rogue Legacy 2 NG+ 구현: https://roguelegacy.fandom.com/wiki/New_Game%2B
- Unity ScriptableObject 패턴: https://docs.unity3d.com/Manual/class-ScriptableObject.html
