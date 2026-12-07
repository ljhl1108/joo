# Player Charge Attack Hold-Release System

리서치 날짜: 2026-12-07

## 개요

버튼을 누르고 있으면 에너지가 충전되고, 놓으면 발동하는 "차지 공격" 메커니즘.  
**OnionCat에서 중요한 이유**:
- 고양이 대쉬가 충전식(2칸, `Dash_Default.Charges`)
- 작물 씨앗 사격에 "길게 눌러 더 강한 탄" 추가 여지
- 고양이 특수 공격(야성 게이지)이 차 있을 때 발동 — 발동 타이밍 판단
- 미래 장비 효과(차지 할퀴기, 풀 차지 씨앗 폭탄) 기반 시스템

기존 `Enemy_Charge_Attack_Pattern.md`는 **적의 예고 공격 패턴** 기준.  
이 문서는 **플레이어가 직접 사용하는** Hold-Release 메커니즘 구현.

---

## Unity 구현 방법

### 1. New Input System 이벤트 흐름

```csharp
// InputAction 설정: Hold 대신 Button (Press Point 낮게) + 직접 감지
// InputActionReference를 Inspector에 연결

[SerializeField] InputActionReference chargeAction;

float chargeStartTime = -1f;
float chargeLevel = 0f; // 0~1

void OnEnable()
{
    chargeAction.action.started   += OnChargeStarted;
    chargeAction.action.canceled  += OnChargeCanceled;
}

void OnDisable()
{
    chargeAction.action.started   -= OnChargeStarted;
    chargeAction.action.canceled  -= OnChargeCanceled;
}

void OnChargeStarted(InputAction.CallbackContext ctx)
{
    chargeStartTime = Time.time;
}

void OnChargeCanceled(InputAction.CallbackContext ctx)
{
    // 버튼을 뗐을 때
    if (chargeStartTime < 0f) return;

    float held = Time.time - chargeStartTime;
    chargeLevel = Mathf.Clamp01(held / maxChargeTime); // maxChargeTime = 1.5f 등

    if (chargeLevel >= minReleaseThreshold) // 최소 발동 조건 (0.2f 등)
        ExecuteChargeAttack(chargeLevel);

    chargeStartTime = -1f;
    chargeLevel = 0f;
}

void Update()
{
    if (chargeStartTime >= 0f)
    {
        chargeLevel = Mathf.Clamp01((Time.time - chargeStartTime) / maxChargeTime);
        UpdateChargeVFX(chargeLevel); // 충전 중 시각 피드백
    }
}
```

### 2. 충전 단계(Tier) 구분

```csharp
enum ChargeTier { None, Low, Mid, Full }

ChargeTier GetTier(float level)
{
    if (level < 0.2f) return ChargeTier.None;
    if (level < 0.5f) return ChargeTier.Low;
    if (level < 0.9f) return ChargeTier.Mid;
    return ChargeTier.Full;
}

void ExecuteChargeAttack(float level)
{
    switch (GetTier(level))
    {
        case ChargeTier.Low:  FireSmallShot();  break;
        case ChargeTier.Mid:  FireMediumShot(); break;
        case ChargeTier.Full: FireBigShot();    break;
    }
}
```

### 3. 시각 피드백 — 충전 게이지

```csharp
// CatPips처럼 발밑 UI를 활용하거나, 간단한 SpriteRenderer 스케일링
void UpdateChargeVFX(float level)
{
    // 방법 1: 색 변화
    chargeSpriteRenderer.color = Color.Lerp(Color.white, Color.yellow, level);

    // 방법 2: 스케일 진동 (충전 중 떨림)
    float pulse = 1f + Mathf.Sin(Time.time * 20f) * 0.05f * level;
    transform.localScale = baseScale * pulse;

    // 방법 3: 충전 게이지 UI Image (fillAmount)
    chargeGaugeImage.fillAmount = level;
}
```

### 4. 풀 차지 도달 시 피드백

```csharp
bool fullChargeReached = false;

void Update()
{
    if (chargeStartTime >= 0f)
    {
        float prev = chargeLevel;
        chargeLevel = Mathf.Clamp01((Time.time - chargeStartTime) / maxChargeTime);

        // 풀 차지 도달 순간 한 번만 연출
        if (!fullChargeReached && chargeLevel >= 1f)
        {
            fullChargeReached = true;
            Sfx.Play(SfxId.ChargeReady); // 소리
            CameraShake.Play(0.1f, 0.05f); // 약한 화면 진동
        }
    }
}
```

### 5. 취소(Cancel) 처리

```csharp
// 다른 버튼(대쉬 등) 누르면 차지 취소
void OnDashStarted(InputAction.CallbackContext ctx)
{
    // 차지 중이었다면 취소만 하고 대쉬 실행
    CancelCharge();
    ExecuteDash();
}

void CancelCharge()
{
    chargeStartTime = -1f;
    chargeLevel = 0f;
    fullChargeReached = false;
    // 충전 VFX 초기화
    UpdateChargeVFX(0f);
}
```

### 6. `GameManager.IsGameplayActive` 연동

```csharp
void Update()
{
    // 보상 선택·일시정지 중 충전 중단
    if (!GameManager.IsGameplayActive && chargeStartTime >= 0f)
        CancelCharge();
    // ...
}
```

---

## OnionCat 적용 포인트

### 가장 직접적인 적용: 작물 씨앗 사격 강화

```
마우스 좌클릭 짧게 → 기본 씨앗 탄
마우스 좌클릭 0.5초 → 큰 씨앗 탄 (범위 넓음, 더 느림)
마우스 좌클릭 1.5초 → 최대 충전 씨앗 탄 (폭발, 범위 크게)
```
장비 `GearEffect`로 "씨앗 차지 사격" 효과 추가 가능 — 기본은 탭 사격만, 특정 마법서 장착 시 차지 사격 활성화

### 고양이 대쉬 UI (CatPips)에 활용

현재 대쉬 충전을 `CatPips`로 표시. 차지 공격도 같은 패턴:  
발동 가능 충전량에 도달하면 Pip가 깜빡이거나 색 변화 → 플레이어가 직관적으로 인지

### 야성 게이지 차지 느낌

현재 야성 게이지(CatSpecial)는 적 타격으로 쌓임 — 발동 버튼을 "유지하는" 형태는 아님.  
하지만 발동 버튼을 약 0.1초 이상 눌러야 발동되게 하면 **"실수로 발동하는 것 방지"** + 체감상 더 무게 있는 느낌

### 미래 장비 아이디어

| 장비 효과 | 메커니즘 |
|---|---|
| 충전 할퀴기 | 0.8초 차지 → 직선 돌진 할퀴기 (3칸 이동) |
| 충전 씨앗 폭탄 | 1.5초 차지 → 특대 씨앗 착지 폭발 |
| 반충전 반사 실드 | 실드 버튼 0.3초 차지 → 차지 패링 (발동 시간 2배, 대신 반사 피해 ×3) |

---

## 참고 링크

- [Unity New Input System — Action Callbacks](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.8/manual/Actions.html#action-callbacks)
- [Unity New Input System — Hold Interaction](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.8/manual/Interactions.html#hold)
- [YouTube: Charge Attacks in Unity (Blackthornprod)](https://www.youtube.com/watch?v=_FyJu5BLJes)
- [Game Feel: Why Your Attacks Should Have Charge States — Game Developer](https://www.gamedeveloper.com/design/game-feel)
