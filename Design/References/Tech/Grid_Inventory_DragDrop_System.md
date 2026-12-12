# Grid Inventory Drag-Drop System

리서치 날짜: 2026-12-12

## 개요

가방·장비창에서 아이템을 격자(Grid)에 끌어다 놓는(Drag & Drop) 인벤토리 UI 구현법.
OnionCat의 공유 가방(`GameState.Inventory`)에서 아이템을 슬롯에 배치·교체·버리는 흐름에 직접 적용 가능하다.

---

## Unity 구현 방법

### 1. 격자 레이아웃 (GridLayoutGroup)

```csharp
// 가방 그리드 컨테이너에 추가
GridLayoutGroup grid = bagPanel.AddComponent<GridLayoutGroup>();
grid.cellSize = new Vector2(64, 64);   // 슬롯 하나 크기
grid.spacing = new Vector2(4, 4);
grid.constraint = GridLayoutGroup.Constraint.FixedColumnCount;
grid.constraintCount = 5;             // 열 수
```

- 슬롯 오브젝트를 `grid` 자식으로 배치하면 자동 정렬됨
- 슬롯 수는 `GridLayoutGroup`의 자식 수로 제어

### 2. 드래그 감지 (IBeginDragHandler, IDragHandler, IEndDragHandler)

```csharp
public class DraggableItem : MonoBehaviour,
    IBeginDragHandler, IDragHandler, IEndDragHandler
{
    private RectTransform rect;
    private Canvas canvas;
    private Transform originalParent;
    private int originalSlotIndex;

    void IBeginDragHandler.OnBeginDrag(PointerEventData e)
    {
        originalParent = transform.parent;
        originalSlotIndex = transform.GetSiblingIndex();
        // 드래그 중 다른 UI가 레이캐스트를 받도록 CanvasGroup 차단
        GetComponent<CanvasGroup>().blocksRaycasts = false;
        // 최상단으로 이동 (다른 슬롯 위에 그려지도록)
        transform.SetParent(canvas.transform);
    }

    void IDragHandler.OnDrag(PointerEventData e)
    {
        rect.anchoredPosition += e.delta / canvas.scaleFactor;
    }

    void IEndDragHandler.OnEndDrag(PointerEventData e)
    {
        GetComponent<CanvasGroup>().blocksRaycasts = true;
        // Drop 대상이 없으면 원위치
        ReturnToOriginal();
    }

    private void ReturnToOriginal()
    {
        transform.SetParent(originalParent);
        transform.SetSiblingIndex(originalSlotIndex);
    }
}
```

### 3. 드롭 대상 슬롯 (IDropHandler)

```csharp
public class ItemSlot : MonoBehaviour, IDropHandler
{
    public int slotIndex;
    public GearSlotType slotType;   // Cat_Weapon, Onion_Seed 등

    void IDropHandler.OnDrop(PointerEventData e)
    {
        DraggableItem dragged = e.pointerDrag?.GetComponent<DraggableItem>();
        if (dragged == null) return;

        // 슬롯 타입 호환 확인
        if (!CanAccept(dragged.ItemData))
        {
            dragged.ReturnToOriginal();
            return;
        }

        // 슬롯에 이미 아이템이 있으면 위치 교환
        DraggableItem existing = GetCurrentItem();
        if (existing != null)
            existing.MoveTo(dragged.OriginalSlot);

        dragged.MoveTo(this);
        InventoryManager.Instance.OnItemMoved(dragged.ItemData, slotIndex);
    }

    private bool CanAccept(GearItem item) =>
        item.SlotType == slotType || slotType == GearSlotType.Any;
}
```

### 4. 유효 슬롯 하이라이트

드래그 시작할 때 모든 슬롯을 순회하여 호환 여부로 색상 변경:

```csharp
void IBeginDragHandler.OnBeginDrag(PointerEventData e)
{
    foreach (var slot in FindObjectsByType<ItemSlot>(FindObjectsSortMode.None))
    {
        bool valid = slot.CanAccept(ItemData);
        slot.SetHighlight(valid ? Color.green : Color.red);
    }
}
```

### 5. 아이템 교환 vs. 겹치기 (중복 업그레이드)

OnionCat에서 중복 아이템 → 레벨업 규칙:

```csharp
void IDropHandler.OnDrop(PointerEventData e)
{
    var dragged = e.pointerDrag?.GetComponent<DraggableItem>();
    var existing = GetCurrentItem();

    if (existing != null && existing.ItemData.id == dragged.ItemData.id)
    {
        // 같은 아이템 → 업그레이드 처리
        InventoryManager.Instance.TryUpgrade(existing.ItemData, slotIndex);
        Destroy(dragged.gameObject); // 드래그 아이템 소비
    }
    else if (existing != null)
    {
        // 다른 아이템 → 위치 교환
        existing.MoveTo(dragged.OriginalSlot);
        dragged.MoveTo(this);
    }
    else
    {
        dragged.MoveTo(this);
    }
}
```

### 6. 가방 버리기 영역 (Drop Trash Zone)

화면 가장자리에 `IDropHandler`를 가진 "버리기 영역"을 두면 아이템 처분 가능:

```csharp
public class TrashZone : MonoBehaviour, IDropHandler
{
    void IDropHandler.OnDrop(PointerEventData e)
    {
        var dragged = e.pointerDrag?.GetComponent<DraggableItem>();
        if (dragged == null) return;
        InventoryManager.Instance.Discard(dragged.ItemData);
        Destroy(dragged.gameObject);
    }
}
```

### 7. 터치/패드 지원

`EventSystem` → `StandaloneInputModule`의 `mousePosition`을 패드 아날로그 커서로 변환하면
게임패드에서도 같은 Drag & Drop 로직이 동작한다.
OnionCat처럼 P1은 패드, P2는 마우스인 경우 — P2가 마우스로 가방을 조작하는 흐름이 자연스럽다.

---

## OnionCat 적용 포인트

### 현재 구조와의 연결
- `GameState.Inventory` 진입 시 `UpgradeSelectUI` 대신 가방 그리드를 여는 흐름
- 슬롯 타입: `GearSlotType`(Cat_Weapon, Cat_Head, Cat_Body, Cat_Feet, Cat_Trinket, Onion_Weapon, Onion_Seed1~3, Onion_Pot)
- P2(마우스)가 아이템을 슬롯에 끌어다 놓는 UI → P1(패드)은 이동·전투에 집중

### 중복 업그레이드 흐름
- 같은 ID 아이템을 같은 슬롯에 드롭 → `Dismantle` → 레벨 +1 (기존 `RunData.RecomputeGear` 호출)
- 다른 슬롯의 아이템 드롭 → 슬롯 교체 (기존 슬롯 아이템은 가방으로 돌아옴)

### 세트 보너스 실시간 갱신
- `OnItemMoved` 이벤트 → `PassiveHost.Recalculate()` → `CombatModifiers` 갱신
- 가방 화면에서 세트 아이콘 활성/비활성이 실시간으로 바뀌어 "지금 보너스가 켜졌다"는 피드백 제공

### 주의사항
- `CanvasGroup.blocksRaycasts = false`를 드래그 시작/종료 때 토글하지 않으면 아이템이 드롭 대상을 가려버려 이벤트가 아이템 자신에게 간다
- `canvas.scaleFactor`로 나누지 않으면 고해상도에서 아이템이 커서를 따라가지 않음
- UI는 `1920×1080` 고정 (`CoreHUD`와 같은 캔버스 설정 — `uiScale` 2배)

---

## 참고 링크

- Unity UI Toolkit Drag and Drop: https://docs.unity3d.com/Manual/UIE-drag-events.html
- uGUI IDropHandler: https://docs.unity3d.com/ScriptReference/EventSystems.IDropHandler.html
- GridLayoutGroup: https://docs.unity3d.com/ScriptReference/UI.GridLayoutGroup.html
- 커뮤니티 튜토리얼: https://www.youtube.com/watch?v=F7OZSwPkWMk (Unity Inventory System)
