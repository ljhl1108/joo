# 프레임 제한·수직동기(VSync) 설정

리서치 날짜: 2026-12-25

## 개요
설정 메뉴의 "그래픽" 항목 중 해상도·전체화면 외에 꼭 필요한 것: VSync, 프레임 상한(30/60/120/무제한), 화면 흔들림 같은 접근성은 이미 있음. 잘못 두면 노트북 발열·팬소음, 모니터 주사율 불일치로 인한 끊김이 생긴다. 초보 개발자가 출시 직전 가장 자주 놓치는 항목.

## Unity 구현 방법
1. **VSync**: `QualitySettings.vSyncCount = 0/1/2` (1=모니터 주사율, 2=절반). VSync가 켜져 있으면 `Application.targetFrameRate`는 무시됨.
2. **프레임 상한**: VSync를 끄고 `Application.targetFrameRate = 60;` (-1 = 플랫폼 기본).
3. **저장**: `PlayerPrefs` 대신 이미 쓰는 설정 JSON에 `vsync`, `fpsCap` 두 필드 추가. 로드 즉시 `Apply()`.
```csharp
public void ApplyDisplay(int vsync, int cap){
    QualitySettings.vSyncCount = vsync;
    Application.targetFrameRate = vsync > 0 ? -1 : cap;
}
```
4. **물리 고정**: `Time.fixedDeltaTime`은 프레임 상한과 별개이므로 건드리지 말 것. 120Hz에서 `FixedUpdate` 이동 보간(`Rigidbody2D.interpolation = Interpolate`)을 켜 두면 떨림이 없다.
5. **프레임 의존 버그 점검**: 쿨다운·대시가 `Time.deltaTime` 대신 프레임 수를 쓰면 30/144fps에서 난이도가 달라진다 → 30·60·144로 각각 플레이 테스트.
6. **UI**: 드롭다운(VSync 끔/켬/절반) + 상한 선택. 패드 네비게이션 대응.

## OnionCat 적용 포인트
- Pixel Perfect Camera(PPU 96, 1920×1080)와 VSync 끔 상태에서 서브픽셀 흔들림이 보이면 VSync 켬을 기본값으로.
- 2인 패드·마우스 입력 지연에 민감하므로 기본값은 VSync 켬 + "입력 지연 줄이기" 안내문.
- 히트스톱(`timeScale` 대신 `GameManager.ChangeState`·고정 시간 방식)이 프레임 상한과 무관하게 동일한 길이인지 확인.
- 설정 화면 문구는 한글: "수직 동기화", "프레임 제한".

## 참고 링크
- Application.targetFrameRate: https://docs.unity3d.com/ScriptReference/Application-targetFrameRate.html
- QualitySettings.vSyncCount: https://docs.unity3d.com/ScriptReference/QualitySettings-vSyncCount.html
- Rigidbody2D interpolation: https://docs.unity3d.com/ScriptReference/Rigidbody2D-interpolation.html
