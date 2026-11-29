# 아케이드 / 스코어 어택 모드

리서치 날짜: 2026-11-29

## 개요

스코어 어택 모드는 성장(메타 진행)이 없는 단순 규칙으로 **점수를 경쟁하는 모드**다. 데모·넥스트 페스트·인디 쇼케이스에서 "지금 당장 한 판" 하기 좋고, 로컬 협동 게임의 재방문 동기를 높인다.

OnionCat 맥락: 현재 메인 모드는 ~1시간 런(온실 해금 포함)이라 쇼케이스에서 보여주기 무겁다. 스코어 어택 모드는 **5~10분짜리 완결 체험**을 제공하고, 협동 플레이에 "점수 경쟁"이라는 명확한 목표를 더한다.

## 핵심 설계 원칙

### 1. 배수기 (Multiplier) 설계

배수기가 없으면 모든 플레이가 같아 보인다. 위험을 감수할 이유를 만들어야 한다.

**효과적인 배수기 조건 (인디 개발자 사례 종합):**

```
① 활동적인 행동에 올라간다  → 근접, 연속 타격, 적에 근접
② 시간이 지나면 천천히 내려간다  → 멈추면 패널티
③ 피격 시 크게 내려간다   → 위험 회피 보상
④ 1×~5× 단계로 직관적     → 현재 배수가 얼마인지 한눈에
```

나쁜 배수기:
- "죽으면 0점" → 너무 가혹, 협동에서 긴장만 높이고 재미 없음
- 조건이 불분명 → 플레이어가 왜 올라가는지 모름

### 2. 연쇄 타이머 (Combo Chain)

적을 연속으로 쓰러뜨리면 점수가 배로 올라간다.

```
1번째 처치 → 타이머 시작 (예: 3초)
2번째 처치 (타이머 안에) → 연쇄 2×
3번째 처치 → 연쇄 3×
타이머 소진 → 체인 리셋
```

인디 개발자 경험: 체인 카운터를 **5회 이전에는 숨기면** 초반에 "점수를 못 내고 있어" 느낌을 줄인다. 5회 달성 순간 처음으로 UI가 나타나면서 "이런 게 있었구나!" 발견의 쾌감.

### 3. 모드 규칙 단순화

메인 런의 복잡한 시스템을 그대로 넣으면 익히는 시간이 길어진다.

| 메인 런 | 스코어 어택 단순화 |
|---|---|
| 온실 해금 | 모든 장비 처음부터 사용 가능 |
| 메타 진행 | 없음 — 점수만 |
| ~1시간 런 | 고정 3방 × 3스테이지 = 10분 |
| 보스 처치 후 선택지 | 보스 처치 시 보너스 점수 |

### 4. 로컬 하이스코어 테이블

서버 없이 PlayerPrefs나 JSON으로 상위 10개 점수 저장.

```csharp
public class ScoreTable
{
    const string KEY = "score_table";
    
    public List<ScoreEntry> Load()
    {
        string json = PlayerPrefs.GetString(KEY, "[]");
        return JsonUtility.FromJson<ScoreList>(json).entries ?? new List<ScoreEntry>();
    }
    
    public void Submit(int score, string initials)
    {
        var table = Load();
        table.Add(new ScoreEntry { score = score, initials = initials,
                                   date = System.DateTime.Now.ToString("MM-dd") });
        table.Sort((a, b) => b.score.CompareTo(a.score));
        if (table.Count > 10) table.RemoveRange(10, table.Count - 10);
        
        var list = new ScoreList { entries = table };
        PlayerPrefs.SetString(KEY, JsonUtility.ToJson(list));
        PlayerPrefs.Save();
    }
}

[System.Serializable] class ScoreEntry { public int score; public string initials; public string date; }
[System.Serializable] class ScoreList { public List<ScoreEntry> entries; }
```

### 5. 이니셜 입력 UI

아케이드 감성의 3자리 이니셜 입력.

```
게임 오버 → 하이스코어 달성? → 이니셜 입력 (← → 로 글자 선택, A/Enter 확정)
                                → 10위권 아니면 → 순위표만 표시
```

## Unity 구현 방법 (OnionCat 기준)

### GameState 추가
```csharp
// GameManager.cs에 ScoreAttack 상태 추가
public enum GameState { ... ScoreAttack, ScoreResult }

// RunData에 점수 필드 추가
public int score;
public int multiplier = 1;
public int comboCount;
public float comboTimer;
```

### 배수기 업데이트
```csharp
// 적 처치 시 호출 (EnemyBase.OnDeath에서)
public void OnEnemyKilled(EnemyBase enemy)
{
    if (GameManager.Instance.State != GameState.ScoreAttack) return;
    
    var run = GameManager.Instance.Run;
    
    // 콤보 체인
    run.comboCount++;
    run.comboTimer = 3f;
    int comboBonus = Mathf.Min(run.comboCount, 10);
    
    // 점수: 적 기본값 × 배수기 × 콤보
    int baseScore = enemy.scoreValue; // EnemyBase에 scoreValue 필드 추가
    run.score += baseScore * run.multiplier * comboBonus;
    
    FloatingNumber.Show(transform.position, $"+{baseScore * run.multiplier * comboBonus}");
}

// Update: 배수기 감소
void UpdateScoreAttack()
{
    if (run.comboTimer > 0)
    {
        run.comboTimer -= Time.deltaTime;
        if (run.comboTimer <= 0) run.comboCount = 0;
    }
    
    // 피격 시 배수기 절반
    // GameManager.OnPlayerHit += () => run.multiplier = Mathf.Max(1, run.multiplier / 2);
}
```

### 모드 선택 화면
메인 메뉴에 "일반 런 / 스코어 어택" 선택 추가. 스코어 어택은 `DungeonManager.stagePlan`을 고정 짧은 버전으로 세팅.

## OnionCat 적용 포인트

1. **데모 / 쇼케이스 활용**: Steam Next Fest나 행사에서 "지금 5분 체험" — 스코어 어택 고정 시드로 모두 같은 방을 플레이하고 점수 비교
2. **협동 보너스**: 2인이 함께 콤보를 이어가면 (고양이 근접 → 작물 사격 → 고양이 근접 연속) 협동 콤보 보너스가 배수기에 더해짐 → `Attacker.Cat/Onion` 교대 판정 활용
3. **점수 UI**: `CoreHUD`에 현재 점수 + 배수기 표시 — 배수기가 올라갈 때 숫자가 커지는 작은 애니메이션
4. **방 단위 클리어 보너스**: 방을 클리어할 때 남은 HP × 배수기 추가 → HP 관리가 점수에도 영향
5. **단독 출시 전 목표**: 메인 런보다 먼저 완성하기 쉬움. 콘텐츠가 적어도 반복 플레이 가능.

## 참고 링크

- [Unity Leaderboards 공식 문서](https://docs.unity3d.com/Manual/building-blocks-liveops-leaderboard.html)
- [LootLocker 샘플 — 이름 없이 점수 제출](https://docs.lootlocker.com/the-basics/samples/leaderboard-samples/)
- [PubNub 실시간 스코어보드 튜토리얼](https://www.pubnub.com/blog/realtime-highscores-leaderboards-in-unity/)
- [Asset Store — RF High Scores (로컬 저장, $8)](https://assetstore-fallback.unity.com/packages/templates/systems/rf-high-scores-70527)
