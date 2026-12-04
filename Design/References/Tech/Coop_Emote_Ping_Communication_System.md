# Co-op Emote & Ping Communication System

리서치 날짜: 2026-12-04

## 개요

협동 플레이 중 두 플레이어가 목소리 없이 의사소통할 수 있도록 하는 **감정 표현(Emote) + 핑(Ping)** 시스템.  
OnionCat처럼 화면을 공유하는 로컬 협동에서는 보조적 역할이지만, 아이템 선택·전략 조율·피로 표현 등에서 체감을 크게 높일 수 있다.

**왜 중요한가**: 비언어 소통이 잘 될수록 협동 게임의 "우리가 함께 한다"는 느낌이 강해진다.  
롤이 핑 시스템을 붙인 이후 협동게임 UX의 표준이 됐고, 소규모 로컬 협동 게임에서도 빠른 커뮤니케이션 도구는 사용률이 높다.

---

## 시스템 구성

### 1. 핑 (Ping)

**지도·전장에서 특정 위치나 오브젝트를 가리킴.**

| 종류 | 용도 |
|------|------|
| 기본 핑 | "여기 봐" (위치 표시) |
| 적 핑 | "이 적 집중 공격" |
| 아이템 핑 | "이 아이템 어때?" |
| 위험 핑 | "조심해" |

구현:
```csharp
// 핑 발동 (InputAction)
void OnPing(InputAction.CallbackContext ctx) {
    if (ctx.performed) {
        Vector2 worldPos = Camera.main.ScreenToWorldPoint(Mouse.current.position.ReadValue());
        PingManager.Instance.Spawn(playerId, worldPos, PingType.Basic);
    }
}

// PingManager — 핑 오브젝트 풀링
public void Spawn(int playerId, Vector2 pos, PingType type) {
    var ping = pool.Get();
    ping.Init(playerId, pos, type);
    // 2초 후 자동 반환
    StartCoroutine(ReturnAfter(ping, 2f));
}
```

### 2. 에모트 (Emote)

**자기 캐릭터 위에 반응 아이콘/말풍선을 띄움.**

추천 에모트 세트 (OnionCat 용):
- 👍 (좋아!) — 아이템 선택에 동의
- ❓ (어떻게 할까?) — 갈림길 지도 고민 중
- ⚠️ (위험!) — 체력 낮거나 압박 상황
- 🎯 (공격 집중!) — 보스 타게팅
- 😴 (잠깐만) — 잠시 멈추고 싶을 때

```csharp
// EmoteUI — SpriteRenderer나 TMP 말풍선 형태
public class EmoteDisplay : MonoBehaviour {
    [SerializeField] Sprite[] emoteSprites;  // 에모트 아이콘 배열
    SpriteRenderer icon;
    Coroutine hideRoutine;

    public void Show(int emoteIndex) {
        if (hideRoutine != null) StopCoroutine(hideRoutine);
        icon.sprite = emoteSprites[emoteIndex];
        icon.enabled = true;
        hideRoutine = StartCoroutine(HideAfter(2.5f));
    }

    IEnumerator HideAfter(float delay) {
        yield return new WaitForSeconds(delay);
        icon.enabled = false;
    }
}
```

### 3. 보상 선택 중 반응

아이템 선택 UI가 열렸을 때 상대방 커서에 반응 표시:

```csharp
// 고양이 플레이어가 아이템 카드 위에 호버 → 작물 HUD에 미리보기 아이콘 표시
public class RewardCardHoverNotifier : MonoBehaviour {
    void OnHoverEnter(RewardCard card) {
        // 상대 플레이어 HUD에 "상대가 이 카드 보는 중" 표시
        HUDManager.Instance.ShowPartnerLook(card.ItemData);
    }
}
```

---

## Unity 구현 방법

### Step 1: InputAction 추가

`PlayerInputActions.inputactions` 에서 각 플레이어 Action Map에:

```
Emote1 — Button (고양이: D-pad Down / 작물: Alt+1)
Emote2 — Button (고양이: D-pad Left / 작물: Alt+2)
Ping    — Button (고양이: D-pad Right / 작물: Middle Mouse)
```

### Step 2: EmoteManager 싱글턴

```csharp
public class EmoteManager : MonoBehaviour {
    public static EmoteManager Instance { get; private set; }

    // 플레이어별 에모트 디스플레이 (CatController, CropController에 연결)
    EmoteDisplay[] displays = new EmoteDisplay[2];

    public void Trigger(int playerId, int emoteIndex) {
        displays[playerId].Show(emoteIndex);
        // 선택적: 짧은 사운드 효과
        Sfx.Play(SfxId.EmoteBleep);
    }
}
```

### Step 3: 핑 오브젝트 풀

핑 아이콘은 WorldSpace Canvas 또는 풀링된 SpriteRenderer로 구현:

```csharp
// 핑 아이콘: 2초 동안 깜빡이다 사라지는 단순 스프라이트
// PoolManager.Spawn("Ping", pos) → PingMarker.Init(type, duration)
```

### Step 4: 아이템 카드 호버 싱크

`UpgradeSelectUI` (보상 선택 UI) 에서 각 카드에 `OnPointerEnter` / `OnPointerExit` 이벤트 연결 → `EmoteManager`에 "파트너가 이 카드 보는 중" 알림.

---

## OnionCat 적용 포인트

### 아이템 선택 소통

OnionCat은 고양이/작물이 **각자 보상 카드 3장을 동시에 선택**한다. 이때:
- 고양이가 카드 위로 커서 가져가면 → 작물 화면 한쪽에 "고양이가 보는 중" 아이콘 표시
- 반대 방향도 동일

이 한 가지만 넣어도 "서로 의논하며 고르는 느낌"이 크게 올라간다.

### 갈림길 지도 소통

`MapScreen` 에서 경로 선택 중:
- 한 플레이어가 경로에 핑 → 상대방 화면에 핑 마커 표시
- 현재 "5초 대기 후 같으면 자동 선택" 로직과 조합하면, 핑으로 의견 표현 → 같은 경로에 핑 → 자동 선택

### 체력 경고 에모트 자동 발동

체력 30% 이하 시 담당 플레이어 캐릭터 위에 ⚠️ 에모트 자동 표시 (1회). 플레이어가 직접 누르는 에모트와 같은 채널 사용.

### 구현 우선순위

OnionCat에서 가장 가성비 높은 순서:
1. **아이템 카드 호버 싱크** (보상 선택 중 "상대가 보는 중" 표시) — 가장 쉽고 효과 큼
2. **기본 에모트 2~3개** (👍, ❓, ⚠️) — 입력 하나로 말풍선
3. **전장 핑** — 적 집중 공격 지시

---

## 참고 링크

- Riot Games: "Pinging in League of Legends" design blog (ping 시스템이 어떻게 협동을 개선했는지)
- Unity InputSystem docs — Multiple Players: https://docs.unity3d.com/Packages/com.unity.inputsystem@latest/manual/PlayerInput.html
- GDC "Cooperative Game Design" talks (Heave-Ho, It Takes Two 개발자 세션)
- Unity UI Toolkit Pointer Events: https://docs.unity3d.com/Manual/UIE-pointer-events.html
