# 원소 반응 시스템 (Elemental Reaction)

리서치 날짜: 2026-12-18

## 개요
서로 다른 상태이상·속성이 겹칠 때 추가 효과가 터지는 규칙 표. OnionCat은 이미 젖음·화상·감전·냉기 상호작용이 일부 구현되어 있다(`EnemyBase.Status.cs`). 이 문서는 그것을 **데이터 표로 일반화**해 새 반응 추가 비용을 낮추는 방법을 다룬다. 협동에서는 "고양이가 A를 걸고 양파가 B를 걸면 반응"이 자연스러운 합동 콤보가 된다.

## Unity 구현 방법
1. 반응을 코드 if문 대신 ScriptableObject/표로 정의: `(상태 A, 상태 B) → 반응`.
```csharp
[Serializable] public struct Reaction {
    public StatusType a, b;      // 순서 무관
    public bool consumeA, consumeB;
    public float damageMul;      // 추가 피해 배수
    public ReactionEffect effect; // 폭발, 연쇄, 빙결 등
}
```
2. 키는 순서 무관이 되게 정규화: `key = (min(a,b), max(a,b))` → `Dictionary<(StatusType,StatusType), Reaction>`.
3. 상태가 **부여되는 순간** `TryReact(newStatus)`를 호출해 이미 걸린 상태와 매칭. Update에서 매 프레임 검사하지 않는다(GC·성능).
4. 반응 발동 시 같은 프레임에 중복 발동 방지(쿨다운 0.2초 또는 소비 플래그).
5. 누가 반응을 일으켰는지 `Attacker.Cat/Onion`을 전달해 협동 콤보 판정에 연결.
6. 화면 표시: 반응 이름 팝업 + 색 구분(데미지 숫자 시스템 재사용). 처음 보는 반응은 도감에 기록.

## OnionCat 적용 포인트
- 기존 규칙(젖음→화상 꺼짐, 감전 ×2 등)을 표로 옮기면 CSV(`Design/Data`)로 사람이 고칠 수 있다.
- 새 반응 후보는 "고양이 걸기(물리/불) + 양파 걸기(포자/독)" 쌍에 우선 배치 → 협동 시너지 가시화.
- `PassiveHost`/`CombatModifiers`에 "반응 피해 +x%" 같은 세트 보너스 연결 가능.
- 밸런스 주의: 반응이 많으면 읽기 어렵다 → 한 스테이지에 노출하는 반응은 3~4개로 제한.

## 참고 링크
- https://docs.unity3d.com/Manual/ScriptableObjects.html
- https://docs.unity3d.com/ScriptReference/Tuple.html
- 참고 게임: Noita(`Design/References/Game/Noita.md`), Magicka(`Magicka.md`)
