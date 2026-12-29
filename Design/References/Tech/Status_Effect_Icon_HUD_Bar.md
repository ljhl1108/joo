# 상태이상·버프 아이콘 HUD 바

리서치 날짜: 2026-12-29

## 개요
화상·둔화·기절 같은 상태이상과 방 N개 동안 지속되는 임시 효과(TimedEffects)를 화면에서 읽을 수 있게 아이콘+남은 시간으로 보여 주는 UI. 커플 협동에서는 "지금 누가 어떤 상태인지" 말로 설명하지 않아도 보이게 하는 것이 목적이다. 공유 체력이라 고양이 쪽(몸)에 붙는 효과와 양파 쪽 효과를 한 줄에 섞지 말고 구분하면 읽기 쉽다.

## Unity 구현 방법
1. 상태 하나 = `StatusIconData` ScriptableObject (아이콘 Sprite, 색, 이름, 설명 키).
2. 아이콘 슬롯 프리팹: Image + 채움형 Radial360 Image(남은 시간) + TMP 중첩 횟수 텍스트.
3. `HorizontalLayoutGroup` 컨테이너에 슬롯을 풀링으로 생성 (`PoolManager` 재사용).
4. 상태가 추가·갱신·해제될 때만 이벤트를 받아 갱신 (Update 폴링 금지):
```csharp
public static event Action<StatusIconData,float,int> OnStatusChanged; // 데이터, 남은 비율, 중첩
void OnEnable()  => StatusSource.OnStatusChanged += Refresh;
void OnDisable() => StatusSource.OnStatusChanged -= Refresh;
```
5. 남은 시간 채움은 슬롯 안에서만 `fillAmount`를 매 프레임 갱신 (슬롯 수가 적어 비용 낮음).
6. 만료 직전 1초는 깜빡임(알파 사인파)으로 예고.
7. 정렬은 우선순위(해로움 → 이로움) 후 남은 시간순.

## OnionCat 적용 포인트
- `EnemyBase.Status.cs`의 적 상태는 월드 공간 작은 아이콘(적 머리 위, `Enemy_WorldSpace_HPBar`와 같은 자리), 고양이 쪽은 `CoreHUD` 왼쪽 아래 고양이 영역에 표시.
- 물음표 방의 `TimedEffects`("방 N개 동안")는 남은 방 수를 숫자로, 시간 채움 대신 칸 점으로 표시.
- 세트 효과로 얻는 지속 버프는 오른쪽 아래 세트 영역과 겹치지 않게 별도 줄.
- 색맹 대비를 위해 색만이 아니라 아이콘 모양으로 구분 (`Colorblind_Accessibility_Mode` 참고).
- HUD 캔버스는 1920×1080 고정이므로 아이콘은 32px 정수 배.

## 참고 링크
- Unity UGUI Image Fill: https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/script-Image.html
- Layout Group: https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/comp-HorizontalLayoutGroup.html
- C# 이벤트: https://learn.microsoft.com/dotnet/csharp/events-overview
