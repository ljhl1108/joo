# Narrative Flag System

리서치 날짜: 2026-12-17

## 개요

**이야기 진행 플래그 시스템**은 "어떤 사건이 일어났는가"를 boolean 또는 정수로 기록하고, 그 값에 따라 대화·보상·이벤트를 다르게 처리하는 패턴이다.

OnionCat에는 이미 `MetaProgress` 클래스가 있고 `Chapter`, `WitchFreed`, `LightColors`, `fragmentsEarned` 등의 필드가 존재한다. 이 시스템이 커질수록 플래그 관리가 복잡해지므로 사전에 구조를 잡아두는 것이 중요하다.

**왜 중요한가**: 플래그 없이 이야기를 조건화하면 하드코딩된 if 체인이 늘어나 나중에 고치기 어렵다. 플래그를 ScriptableObject나 JSON으로 관리하면 디자이너가 코드 없이 조건을 추가할 수 있다.

## Unity 구현 방법

### 1. 단순 JSON 방식 (OnionCat 현행)

```csharp
[Serializable]
public class MetaProgress
{
    public int Chapter;           // 이야기 단계 1~4
    public bool WitchFreed;       // 마녀 반전 여부
    public int fragmentsEarned;   // 기억 파편 누적
    public LightColor lightColors; // 등불 빛 조합
    // ... 추가 플래그
}
```

현행 방식의 문제점:
- 필드가 늘어날수록 `MetaProgress` 클래스가 비대해짐
- 플래그를 "언제 어디서 무엇이 세팅하는가"가 흩어짐
- 같은 플래그를 여러 시스템이 직접 읽어 의존성이 생김

---

### 2. 플래그 딕셔너리 방식

```csharp
[Serializable]
public class MetaProgress
{
    // 기존 구조화된 필드는 유지
    public int Chapter;
    
    // 추가 이야기 플래그는 딕셔너리로
    public Dictionary<string, bool> storyFlags = new();
    public Dictionary<string, int>  storyInts  = new();
    
    public bool GetFlag(string key)        => storyFlags.TryGetValue(key, out var v) && v;
    public void SetFlag(string key, bool v) => storyFlags[key] = v;
    public int  GetInt (string key)        => storyInts.TryGetValue(key, out var v) ? v : 0;
    public void SetInt (string key, int v)  => storyInts[key] = v;
}
```

사용 예시:
```csharp
// 보스 처치 후
MetaProgress.Instance.SetFlag("boss_witch_defeated", true);

// 대사 조건 확인
if (MetaProgress.Instance.GetFlag("boss_witch_defeated"))
    Dialogue.Play(StoryLines.WitchAfterDefeat);
```

장점:
- 새 플래그를 코드 한 줄로 추가, 클래스 변경 없음
- 에디터 디버그 메뉴에서 `storyFlags` 딕셔너리를 직접 출력·수정 가능
- JSON 직렬화 그대로 유지

단점:
- 오타에 취약 → 상수 클래스로 키 이름 관리 필요

---

### 3. 플래그 이름 상수 클래스 (오타 방지)

```csharp
public static class StoryFlag
{
    public const string WitchDefeated    = "boss_witch_defeated";
    public const string WitchFreed       = "witch_freed";
    public const string MetGreenhouseNPC = "met_greenhouse_npc";
    public const string SawLighthouseKey = "saw_lighthouse_key";
    // 새 플래그 추가는 여기에만
}
```

사용:
```csharp
MetaProgress.Instance.SetFlag(StoryFlag.WitchDefeated, true);
if (MetaProgress.Instance.GetFlag(StoryFlag.WitchFreed)) { ... }
```

---

### 4. 이벤트 채널과 연동 (ScriptableObject)

플래그가 세팅될 때 이벤트를 발행하면 여러 시스템이 반응할 수 있다:

```csharp
// StoryFlagChangedEvent.asset (ScriptableObject)
[CreateAssetMenu]
public class StoryFlagEvent : ScriptableObject
{
    private List<Action<string, bool>> listeners = new();
    public void Raise(string flag, bool value) => listeners.ForEach(l => l(flag, value));
    public void Register(Action<string, bool> cb)   => listeners.Add(cb);
    public void Unregister(Action<string, bool> cb) => listeners.Remove(cb);
}

// MetaProgress 세팅 시
public void SetFlag(string key, bool value)
{
    storyFlags[key] = value;
    storyFlagEvent.Raise(key, value);  // 구독자 모두 알림
}
```

이렇게 하면 `RoomArt`, `StoryLines`, `Dialogue`, `GreenhouseScreen` 등이 각자 구독해 처리할 수 있다.

---

### 5. 조건 평가 (Condition 클래스)

대사나 이벤트에 여러 조건을 조합할 때:

```csharp
[Serializable]
public class StoryCondition
{
    public string flagKey;
    public bool   expectedBool = true;
    public int    minInt       = -1;  // -1 = 무시

    public bool Evaluate(MetaProgress progress)
    {
        if (!string.IsNullOrEmpty(flagKey) && progress.GetFlag(flagKey) != expectedBool) return false;
        if (minInt >= 0 && progress.GetInt(flagKey) < minInt) return false;
        return true;
    }
}
```

대사 ScriptableObject에서 사용:
```csharp
[CreateAssetMenu]
public class DialogueLine : ScriptableObject
{
    public string speaker;
    public string[] lines;
    public StoryCondition[] conditions;  // 모두 충족할 때만 재생
}
```

---

## OnionCat 적용 포인트

### 현재 상태 분석
`MetaProgress` 직접 필드 방식을 쓰고 있어 `WitchFreed`, `Chapter`, `fragmentsEarned` 등은 잘 정의됨. 추가 플래그가 필요할 때 클래스를 수정하는 패턴.

### 권장 개선 순서
1. **상수 클래스 `StoryFlag`부터** — 오타 방지만으로도 디버깅 시간 단축
2. `MetaProgress`에 `storyFlags Dictionary<string, bool>` 추가 — 새 플래그는 여기에
3. 에디터 디버그 메뉴(`OnionCat > Debug > Story`)에서 딕셔너리 내용 출력
4. (선택) `StoryFlagEvent` ScriptableObject — 대사·UI 반응이 늘어날 때

### OnionCat의 현재/잠재 플래그

| 플래그 키 | 타입 | 세팅하는 곳 | 읽는 곳 |
|---|---|---|---|
| `Chapter` | int | `MetaProgress.AdvanceChapter` | `StoryRoute`, `StoryLines` |
| `WitchFreed` | bool | 반전 연출 | `StoryLines`(이름 변경), 대화 조건 |
| `boss_witch_defeated` (추가 예정) | bool | 보스전 클리어 | 반전 연출 트리거 |
| `saw_lighthouse_cutscene` (추가 예정) | bool | 등대탑 첫 방문 | 첫 방문 전용 대사 |
| `met_grimoire` (추가 예정) | bool | "그리모" 첫 대화 | 이름 표시 조건 |

### 주의할 함정

1. **플래그 중복** — 같은 의미의 플래그를 Chapter와 별도 bool로 둘 다 관리하면 불일치 발생. 하나로 계산 가능하면 하나만
2. **meta.json 직렬화** — Dictionary<string, bool>은 Unity JsonUtility가 직렬화를 못 함 → `Newtonsoft.Json` 또는 수동 직렬화 필요. 현재 커스텀 직렬화를 쓴다면 거기에 맞춰 처리
3. **플레이 테스트 오염** — 디버그로 플래그를 켰다가 테스트 후 meta.json을 복구 안 하면 실제 진행에 영향. 디버그 메뉴에 "모든 플래그 초기화" 버튼 추가 권장

## 참고 링크
- Hades 이야기 플래그 설계 분석: https://gamedeveloper.com/design/how-supergiant-s-hades-procedurally-generates-narrative
- Unity ScriptableObject 이벤트 패턴: https://unity.com/how-to/architect-game-code-scriptable-objects
- Game Programming Patterns (Singleton 대신 Event): https://gameprogrammingpatterns.com/event-queue.html
- Ink narrative scripting (복잡해질 경우): https://www.inklestudios.com/ink/
