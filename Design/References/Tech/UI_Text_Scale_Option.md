# UI 글자 크기 옵션

리서치 날짜: 2026-12-31

## 개요
설정 메뉴에서 글자 크기를 보통/크게/아주 크게로 바꾸는 접근성 기능. 한글 픽셀 폰트(Galmuri11)는 작게 보이기 쉽고, 협동은 TV 앞 거리에서 하는 경우가 많아 효과가 크다. 구현 비용이 작은 편(반나절).

## Unity 구현 방법
1. 배율 값 `uiTextScale`(1.0 / 1.25 / 1.5)을 설정 JSON에 저장 (`Save_Load_System`의 설정 파일).
2. 모든 TMP 글자를 직접 건드리지 말고 **`ScaledText : MonoBehaviour`** 컴포넌트를 붙여 `Awake`에서 원래 `fontSize`를 저장, `Apply()`에서 `tmp.fontSize = baseSize * scale`.
3. 정적 이벤트 `UiScale.Changed`를 `OnEnable/OnDisable`에서 구독 → 설정 변경이 열려 있는 화면에 즉시 반영.
4. 코드로 만드는 UI(`CoreHUD`)는 생성 시 `ScaledText`를 같이 붙이거나 헬퍼 `UiText.Create()`를 하나 두기.
5. 넘침 방지: TMP `Auto Size` 최소/최대 지정 또는 `Overflow = Ellipsis`, 레이아웃은 `ContentSizeFitter`·`LayoutGroup` 사용.
6. 픽셀 폰트는 **정수배**(1x, 1.5x는 흐려짐 주의 → 2x 단계) 권장. 선명도 때문에 단계를 보통/큼(2x 아틀라스 크기)로 줄이는 것도 방법.
7. 미리보기: 설정 화면에 샘플 문장 한 줄.

## OnionCat 적용 포인트
- HUD 캔버스는 1920×1080 고정 픽셀(uiScale 2배 기준) → HUD는 배율 대신 "중요 글자만"(스킬 이름·대사 말풍선·툴팁) 적용.
- 말풍선 `Dialogue`는 글자가 한 자씩 나오므로 크기 변경 시 말풍선 크기 재계산 필요.
- 한/영 로컬라이제이션과 함께 설계: 영어는 폭이 달라 넘침 확인.
- Galmuri SDF 동적 아틀라스는 커밋 전 `ClearFontAssetData(true)`.
- 수치 위치는 `06_FeelParameters.md` 규칙대로 기록 (채택 시).

## 참고 링크
- https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.0/manual/index.html
- https://gameaccessibilityguidelines.com/provide-subtitles-or-text-in-a-large-clear-font/
