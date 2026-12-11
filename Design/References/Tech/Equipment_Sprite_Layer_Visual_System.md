# Equipment Sprite Layer Visual System

리서치 날짜: 2026-12-11

## 개요

장비(무기·방어구·장신구)를 착용하면 캐릭터 스프라이트 위에 시각적으로 표시하는 시스템.
픽셀아트 2D 로그라이트에서 흔한 패턴이며, Dead Cells·Hades·Rogue Legacy 2가 이 방식을 쓴다.
OnionCat에서는 고양이가 착용한 장비(머리·몸·발·무기)를 스프라이트 레이어로 표시하면 플레이어에게 현재 빌드를 한눈에 보여줄 수 있다.

## Unity 구현 방법

### 방법 1: 복수 SpriteRenderer 레이어 (권장)
캐릭터 오브젝트 아래 자식 SpriteRenderer를 슬롯마다 추가, Sorting Order로 위아래 조정.

```
Cat (SortingGroup)
├── CatBody         (SpriteRenderer, order 0)
├── CatLegs         (SpriteRenderer, order 1)  ← 발 장비
├── CatBody_Armor   (SpriteRenderer, order 2)  ← 몸 장비
├── CatHead_Armor   (SpriteRenderer, order 3)  ← 머리 장비
└── CatWeapon       (SpriteRenderer, order 4)  ← 무기
```

**핵심**: `SortingGroup`을 최상위에 두면 외부 오브젝트와 정렬이 섞이지 않음.

```csharp
// GearVisualController.cs
public class GearVisualController : MonoBehaviour
{
    [SerializeField] SpriteRenderer[] slots; // 슬롯별 SpriteRenderer 배열

    public void Refresh(RunData run)
    {
        for (int i = 0; i < slots.Length; i++)
        {
            var gear = run.catGear[i]; // GearItem 또는 null
            slots[i].sprite = gear != null ? gear.equipSprite : null;
        }
    }
}
```

### 방법 2: Sprite Atlas + 머터리얼 프로퍼티 블록 (고급)
동일 텍스처 아틀라스 안에 모든 장비 스프라이트를 넣고 `MaterialPropertyBlock`으로 UV만 교체.
드로우콜이 하나로 합쳐져 성능에 유리. 구현 복잡도가 높음.

### 방법 3: 런타임 팔레트 스왑 (색상만 변경)
장비 종류별로 새 스프라이트를 만들지 않고 기본 스프라이트의 색만 바꿔 등급(레어리티)이나 세트를 표현.
`Runtime_Palette_Swap_System.md` 참고.

### 애니메이션 동기화
장비 레이어도 캐릭터와 같은 프레임에서 움직여야 함.

```csharp
// Animator가 하나의 AnimatorController를 공유 — 같은 타이밍에 프레임 전진
// 각 SpriteRenderer의 AnimatorController를 같은 것으로 연결하거나,
// SpriteSheetAnimator 커스텀 클래스로 프레임 인덱스만 공유

public class LayeredSpriteAnimator : MonoBehaviour
{
    [SerializeField] Animator baseAnimator;
    [SerializeField] SpriteRenderer[] layers;
    [SerializeField] Sprite[][] framesByLayer; // 레이어별 프레임 배열

    void Update()
    {
        // base animator의 현재 프레임 인덱스 읽어 각 레이어에 적용
        var info = baseAnimator.GetCurrentAnimatorStateInfo(0);
        int frame = Mathf.FloorToInt(info.normalizedTime *
                    baseAnimator.GetCurrentAnimatorClipInfo(0)[0].clip.length *
                    FPS) % framesByLayer[0].Length;
        for (int i = 0; i < layers.Length; i++)
            layers[i].sprite = framesByLayer[i][frame];
    }
}
```

**더 간단한 방법**: 장비 레이어용 Animator를 베이스와 같은 AnimatorController로 연결 → Unity가 프레임을 자동 동기화 (트리거·파라미터를 같이 세팅해야 함).

### 등급(레어리티) 시각적 차이
- **색 테두리**: SpriteOutline 쉐이더에 레어리티 색상 전달 (`Sprite_Outline_Highlight_System.md` 참고)
- **스프라이트 자체**: 레어리티마다 별도 스프라이트 아트 (가장 명확하지만 아트 작업량 많음)
- **파티클 이펙트**: 에픽/전설 장비 착용 시 간단한 파티클 (작업량 중간)

## OnionCat 적용 포인트

### 현황
- `CatArtRenderer.cs` : 몸(CatBody SpriteRenderer) + 꼬리·화분·흙·작물 자식이 이미 있음
- 고양이 장비 슬롯: 무기 + 머리/몸/발/장신구 (4~5 슬롯)

### 추천 구현 순서
1. `GearVisualController` 컴포넌트를 Cat 프리팹의 `CatBody` 형제로 추가
2. 슬롯별 SpriteRenderer 자식 추가 (머리/몸/발/무기) + 적절한 Sorting Order
3. `RunData.RecomputeGear()` 완료 후 `GearVisualController.Refresh(runData)` 호출
4. 각 `GearItem` ScriptableObject에 `Sprite equipSprite` 필드 추가
5. `ContentBuilder.cs`에서 장비 생성 시 스프라이트 연결 처리

### 주의: SortingGroup 필수
고양이는 꼬리·화분 등 여러 파츠가 있음 → 이미 CLAUDE.md에 "파츠가 여러 장인 캐릭터는 SortingGroup으로" 명시. 장비 레이어도 같은 SortingGroup 안에 넣을 것.

### MVP (최소 구현)
스프라이트 없이 아이콘 UI만 먼저: 장비 아이콘을 HUD 슬롯에 표시 (`UpgradeSelectUI` 흐름 활용). 나중에 스프라이트 오버레이로 업그레이드.

## 참고 링크

- Unity SortingGroup docs: https://docs.unity3d.com/ScriptReference/Rendering.SortingGroup.html
- Sprite Layer Tutorial (2D): https://docs.unity3d.com/Manual/2DSorting.html
- MaterialPropertyBlock 최적화: https://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html
- Dead Cells 장비 시스템 분석 (GDC): https://www.gdcvault.com/play/1026463
