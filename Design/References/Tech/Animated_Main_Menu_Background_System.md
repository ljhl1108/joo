# Animated Main Menu Background System

리서치 날짜: 2026-12-07

## 개요

메인 메뉴 화면의 배경을 살아있게 만드는 시스템. 멈춰 있는 정지 화면 대신  
**캐릭터가 움직이고, 파티클이 흩날리고, 시차 레이어가 미세하게 흔들리는** 연출.

**OnionCat에서 중요한 이유**:
- 2026-11-14 커밋에서 "메인 메뉴 배경을 농장 그림 + Final 고양이로" 변경됨
- 현재 배경은 정지 이미지 — 여기에 움직임을 더하면 첫인상이 크게 달라짐
- 완성된 인디 게임의 필수 polish 요소
- Steam 스토어 캡슐 이미지와 함께 "게임의 첫 화면"이 판매에 직접 영향

---

## Unity 구현 방법

### 1. 전체 구조

```
MainMenu (Scene)
├── Canvas (UI)
│   ├── BackgroundPanel
│   │   ├── FarBG_SpriteRenderer  ← 가장 먼 배경 (고정)
│   │   ├── MidBG_SpriteRenderer  ← 중간 (아주 느리게 흔들)
│   │   └── NearBG_SpriteRenderer ← 가까운 (약간 흔들)
│   ├── CharacterGroup
│   │   ├── CatIdle               ← Animator: idle/tail 흔들기
│   │   └── OnionInPot            ← Animator: 꽃잎 흔들기
│   ├── ParticleGroup
│   │   ├── DustMotes             ← 떠다니는 먼지/반딧불
│   │   └── LeafParticles         ← 나뭇잎 떨어짐
│   └── LogoAndButtons
└── MainMenuController.cs
```

### 2. 패럴랙스 배경 흔들림

```csharp
// MainMenuParallax.cs
public class MainMenuParallax : MonoBehaviour
{
    [SerializeField] RectTransform[] layers; // FarBG, MidBG, NearBG 순
    [SerializeField] float[] parallaxFactors = { 0.002f, 0.005f, 0.01f };
    [SerializeField] float driftSpeed = 0.3f;

    Vector2 origin;

    void Start() { origin = Vector2.zero; }

    void Update()
    {
        // 사인파로 천천히 흔들기
        float offsetX = Mathf.Sin(Time.time * driftSpeed) * 8f;
        float offsetY = Mathf.Sin(Time.time * driftSpeed * 0.7f) * 4f;

        for (int i = 0; i < layers.Length; i++)
        {
            layers[i].anchoredPosition = new Vector2(
                offsetX * parallaxFactors[i],
                offsetY * parallaxFactors[i]
            );
        }
    }
}
```

### 3. 캐릭터 아이들 애니메이션

메인 메뉴용 별도 Animator Controller를 만들고, 간단한 clip을 연결:

```csharp
// 고양이 꼬리 흔들기 (Animator 없이 코드로)
public class CatTailWag : MonoBehaviour
{
    [SerializeField] Transform tail;
    [SerializeField] float wagSpeed = 1.5f;
    [SerializeField] float wagAngle = 20f;

    void Update()
    {
        float angle = Mathf.Sin(Time.time * wagSpeed) * wagAngle;
        tail.localRotation = Quaternion.Euler(0, 0, angle);
    }
}

// 화분 위아래 떠오르기 (DOTween)
void Start()
{
    transform.DOMoveY(transform.position.y + 0.1f, 1.2f)
             .SetEase(Ease.InOutSine)
             .SetLoops(-1, LoopType.Yoyo);
}
```

### 4. 파티클 (반딧불/먼지 티끌)

Unity Particle System 설정:
```
Emission: Rate over Time = 2
Velocity over Lifetime: Random Between Two Constants
  - X: (-0.3, 0.3), Y: (0.1, 0.5)
Start Lifetime: Random(3, 6)
Start Size: Random(0.02, 0.05) ← 픽셀 아트에서는 아주 작게
Color over Lifetime: 알파 0 → 1 → 0 (페이드 인/아웃)
Renderer: Sorting Layer = "항상 위"
```

### 5. 메뉴 버튼 호버 애니메이션

```csharp
// MenuButtonAnimator.cs
public class MenuButtonAnimator : MonoBehaviour,
    IPointerEnterHandler, IPointerExitHandler
{
    Vector3 baseScale;

    void Start() { baseScale = transform.localScale; }

    public void OnPointerEnter(PointerEventData _)
    {
        transform.DOScale(baseScale * 1.08f, 0.1f).SetEase(Ease.OutBack);
        Sfx.Play(SfxId.MenuHover); // 간단한 UI 소리
    }

    public void OnPointerExit(PointerEventData _)
    {
        transform.DOScale(baseScale, 0.1f).SetEase(Ease.InSine);
    }
}
```

### 6. 배경 동적 조명 (URP 2D Light2D)

```csharp
// 등불 깜빡임
public class LanternFlicker : MonoBehaviour
{
    Light2D light2D;
    float baseIntensity;

    void Start()
    {
        light2D = GetComponent<Light2D>();
        baseIntensity = light2D.intensity;
    }

    void Update()
    {
        // Perlin noise로 자연스러운 깜빡임
        float noise = Mathf.PerlinNoise(Time.time * 3f, 0f);
        light2D.intensity = baseIntensity + (noise - 0.5f) * 0.15f;
    }
}
```

### 7. 씬 전환 — 메인 메뉴 ↔ 게임 시작

```csharp
// 버튼 누르면 먼저 연출하고 씬 전환
async void OnStartButtonClick()
{
    // 버튼 비활성화 (중복 클릭 방지)
    startButton.interactable = false;

    // 화면 페이드 아웃 (기존 Fade_Transition_System.md 활용)
    await FadeTransition.FadeOut(0.4f);
    SceneManager.LoadScene(SceneNames.GameStart);
}
```

---

## OnionCat 적용 포인트

### 현재 상태와 개선 방향

| 현재 | 개선 |
|---|---|
| 농장 배경 정지 이미지 + Final 고양이 스프라이트 | 고양이 꼬리 흔들기 애니메이션 추가 |
| 파티클 없음 | 반딧불/먼지 티끌 Particle System 1~2개 |
| 버튼 애니메이션 없음 | Hover 시 DOTween Scale 살짝 커지기 |
| 배경 고정 | 사인파 패럴랙스 (매우 미세하게, factor 0.003 이하) |
| 등불 그림 고정 | LanternFlicker 컴포넌트 (Perlin noise 깜빡임) |

### 최소 작업으로 최대 효과 (우선순위)

1. **고양이 꼬리 흔들기** (CatTailWag, 10분 작업) — 가장 티 나는 변화
2. **반딧불 파티클** (Particle System 1개, 20분) — 분위기 UP
3. **메뉴 버튼 호버 사운드+스케일** (30분) — 조작감 UP
4. 등불 깜빡임, 패럴랙스는 그 다음

### 주의: 픽셀 퍼펙트 카메라와 DOTween

현재 PPU 96, 픽셀 퍼펙트 카메라 → DOTween 이동이 서브픽셀에서 흔들릴 수 있음.  
`DOTween.To` 목표값을 `Mathf.Round(x * 96f) / 96f` 처럼 픽셀 단위로 반올림하거나,  
`transform.DOMove` 대신 `Animator`의 키프레임(픽셀 정렬) 사용 권장.

### DOTween 미설치 시 대안

```csharp
// DOTween 없이 Coroutine으로
IEnumerator FloatUpDown(Transform t, float height, float duration)
{
    float origin = t.position.y;
    while (true)
    {
        float elapsed = 0;
        while (elapsed < duration)
        {
            elapsed += Time.deltaTime;
            float y = origin + Mathf.Sin(elapsed / duration * Mathf.PI) * height;
            t.position = new Vector3(t.position.x, y, t.position.z);
            yield return null;
        }
    }
}
```

---

## 참고 링크

- [Unity Docs: Particle System](https://docs.unity3d.com/Manual/ParticleSystems.html)
- [DOTween 공식](https://dotween.demigiant.com/documentation.php)
- [Unity URP 2D Lights Tutorial](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@14.0/manual/2DLighting-intro.html)
- [How to Make a Great Main Menu — Game Maker's Toolkit](https://www.youtube.com/watch?v=I2lMnlEcHq8)
- [Unity Main Menu Animation Tutorial — Brackeys (archived)](https://www.youtube.com/watch?v=zc8ac_qUXQY)
