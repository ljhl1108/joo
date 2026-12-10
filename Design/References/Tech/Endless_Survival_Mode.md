# Endless Survival Mode

리서치 날짜: 2026-12-10

## 개요

메인 런(스테이지 클리어)을 끝낸 뒤에도 계속 플레이할 수 있는 "무한 생존 모드". 적이 무한히 나오고 난이도가 계속 올라가며, 플레이어는 얼마나 오래 버티는지를 목표로 한다. 로그라이크에서는 Hades의 "히트 카운터 도전", Dead Cells의 "Boss Cell (Hard Mode)", Vampire Survivors의 "30분 돌파 후 Reaper 소환"이 대표 사례.

OnionCat에서 이 모드가 필요한 이유:
- 메인 런을 클리어한 플레이어의 "더 하고 싶다" 욕구 충족
- 협동 플레이의 "우리 최고 기록" 경쟁 동기
- 밸런스 테스트: 장비 조합의 한계를 측정하는 가장 빠른 방법

---

## Unity 구현 방법

### 1. 모드 진입 조건

```csharp
// GameManager에 모드 플래그 추가
public enum RunMode { Normal, Endless }
public RunMode CurrentMode { get; private set; }

// 엔딩 클리어 후 선택 화면 또는 메인 메뉴에서 진입
public void StartEndlessRun()
{
    CurrentMode = RunMode.Endless;
    RunData.Reset();
    DungeonManager.StartEndless();
}
```

### 2. 웨이브 난이도 스케일링

```csharp
[System.Serializable]
public struct EndlessScaling
{
    public int waveNumber;
    public float enemyHpMultiplier;    // 웨이브마다 ×1.08
    public float enemyDamageMultiplier;
    public int additionalEnemyCount;   // 웨이브마다 +1마리
}

public class EndlessManager : MonoBehaviour
{
    int currentWave = 0;

    public EndlessScaling GetScaling()
    {
        return new EndlessScaling
        {
            waveNumber = currentWave,
            enemyHpMultiplier = Mathf.Pow(1.08f, currentWave),
            enemyDamageMultiplier = Mathf.Pow(1.05f, currentWave),
            additionalEnemyCount = currentWave / 3
        };
    }

    void OnRoomCleared()
    {
        currentWave++;
        if (currentWave % 5 == 0) SpawnEliteWave();
        if (currentWave % 10 == 0) SpawnBossWave();
    }
}
```

**지수 스케일링 주의**: 1.08^20 ≈ 4.66배. 초반 성장이 빠르고 나중에 압도적으로 강해짐 → 의도한 "언젠가는 죽는" 경험.

### 3. 보상 순환 — 계속 고를 이유

```csharp
// N방마다 장비 선택 기회 추가
int rewardInterval = 3;  // 3방 클리어마다 보상

void OnRoomCleared()
{
    currentWave++;
    if (currentWave % rewardInterval == 0)
        GameManager.Instance.ChangeState(GameState.Reward);
}
```

- 무한 모드에서도 장비 보상이 계속 나와야 "빌드가 성장하는 재미" 유지
- 웨이브가 높아질수록 보상 등급 올라감 (희귀→에픽→레전더리 비율 조정)

### 4. 목숨 (Life) 시스템 — 선택적 추가

```csharp
// 무한 모드 전용: 목숨 N개로 더 오래 도전 가능
public class EndlessLives : MonoBehaviour
{
    int livesLeft = 3;

    public bool TryRevive()
    {
        if (livesLeft <= 0) return false;
        livesLeft--;
        // 체력 절반으로 부활, 목숨 HUD 업데이트
        GameManager.Instance.playerHealth.Heal(maxHp * 0.5f);
        return true;
    }
}
```

협동의 경우: 두 플레이어 모두 같은 목숨 풀 공유 (OnionCat 공유 체력과 동일 설계)

### 5. 최고 기록 저장

```csharp
[System.Serializable]
public class EndlessRecord
{
    public int highestWave;
    public float survivedSeconds;
    public int totalKills;
    public string[] equippedGear;  // 어떤 빌드로 달성했는지
    public System.DateTime date;
}

// MetaProgress에 추가
public EndlessRecord endlessRecord;

void SaveRecord(int wave, float time, int kills)
{
    if (wave > endlessRecord.highestWave)
    {
        endlessRecord = new EndlessRecord
        {
            highestWave = wave,
            survivedSeconds = time,
            totalKills = kills,
            equippedGear = RunData.GetGearIds(),
            date = System.DateTime.Now
        };
        MetaProgress.Save();
    }
}
```

### 6. 게임 오버 화면 — 무한 모드 전용

```csharp
// RunResult에 EndlessMode 판단 추가
bool isEndless = GameManager.Instance.CurrentMode == RunMode.Endless;

if (isEndless)
{
    ShowEndlessResult(currentWave, survivedTime, totalKills, isNewRecord);
}
```

표시 항목: 도달 웨이브, 생존 시간, 처치 수, 최고 기록 갱신 여부, 이번 빌드 장비 목록.

### 7. 특수 "무한 방" — 같은 방 재사용

```csharp
// DungeonManager.StartEndless()
public void StartEndless()
{
    // 일반 런과 달리 방 풀을 순환 사용
    // PaintedRoom 없으면 절차적 방으로 대체
    roomPool = GetEndlessRoomPool();  // 전투방 풀만, 휴식/보물 방은 일정 간격으로
    currentWaveIndex = 0;
    StartNextRoom();
}

IEnumerator EndlessRoomLoop()
{
    while (true)
    {
        yield return StartCoroutine(PlayRoom());
        currentWaveIndex++;
        yield return ApplyEndlessReward(currentWaveIndex);
        LoadNextEndlessRoom(currentWaveIndex);
    }
}
```

---

## OnionCat 적용 포인트

- **진입 조건**: 메인 런 클리어(엔딩 도달) 후 메인 메뉴에 "무한 생존" 버튼 추가. `MetaProgress.endingCleared` 플래그로 잠금 해제
- **웨이브 = 10방 단위**: 지금 DungeonManager의 stagePlan 대신 "10방 = 1스테이지 레벨"로 무한 반복. 10방마다 보스 1마리 추가
- **기존 방 재활용**: `PaintedRoom.Pick(stageIndex)`의 `stageIndex`를 `waveNumber % 6`으로 순환하면 새 콘텐츠 없이 무한 모드 가능
- **협동 기록 의미 강화**: "13웨이브에서 함께 죽었다"는 협동 경험의 기억 포인트. 최고 기록 화면에 두 플레이어 장비 조합 표시 → "다음엔 이 조합으로 더 멀리"
- **밸런스 테스트 도구**: 개발 중 `EndlessManager.currentWave = 20`으로 강제 설정하면 "장비 풀 갖추고 웨이브 20"부터 테스트 가능. 장비 조합 OP 여부를 2분 내에 확인

---

## 참고 링크

- Vampire Survivors — Endless Design Analysis: https://www.gamedeveloper.com/design/game-design-deep-dive-the-appeal-of-vampire-survivors
- Dead Cells Boss Cell 시스템: https://www.youtube.com/watch?v=aedHgzDxpfs (GDC 2019)
- Hades Heat System 설계: https://www.supergiantgames.com/blog/pyre-heat-design/
- Unity ScriptableObject 기반 웨이브 설계: https://docs.unity3d.com/Manual/class-ScriptableObject.html
