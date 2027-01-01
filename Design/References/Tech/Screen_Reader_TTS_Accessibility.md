# 화면 읽기(TTS) 접근성

리서치 날짜: 2027-01-01

## 개요
시각이 불편한 플레이어를 위해 메뉴 항목·선택한 장비 이름과 설명을 음성으로 읽어 주는 기능. 완성 단계에서 넣을 "있으면 좋은" 기능이며, 1인 개발은 **메뉴·보상 선택 화면만** 읽는 것으로 범위를 좁히는 것이 현실적이다. (Unity 6의 접근성 API 지원 범위는 버전별로 달라 공식 문서 재확인 필요.)

## Unity 구현 방법
1. **텍스트 공급원을 한 곳으로**: 모든 UI 버튼/카드가 `IAnnounceable { string AnnounceText }`를 구현. 장비는 이미 한글 이름·설명 문자열이 있으므로 "이름, 희귀도, 효과 한 줄"을 조합.
2. **읽기 엔진은 플랫폼별 래퍼**로 분리: `interface ITtsVoice { void Speak(string s, bool interrupt); void Stop(); }`
   - Windows: NVDA/JAWS가 켜져 있으면 Tolk 같은 라이브러리(네이티브 플러그인)로 스크린 리더에 전달, 없으면 SAPI 호출 플러그인. Unity Mono에는 `System.Speech`가 기본 포함되지 않으므로 네이티브 플러그인 필요.
   - 엔진이 없는 환경에서는 `NullVoice`(무음)로 폴백 — 게임이 죽지 않게.
3. **포커스 이동 시 읽기**: `EventSystem.current.currentSelectedGameObject` 변경을 한 프레임 폴링(선택 변경 이벤트가 없음)해서 `Speak(text, interrupt:true)`.
4. 옵션: 설정 메뉴에 "화면 읽기 켜기 / 속도"를 `SettingsData`에 저장. 첫 실행 화면에서 스크린 리더 감지 시 자동 켜기 제안.
5. 숫자 표기(쿨다운 "3초")·한국어 조사는 `Korean_Josa_Localization.md` 규칙과 같이.

## OnionCat 적용 포인트
- 보상 3택(고양이·양파 동시 선택)에서 **각자 자기 카드만** 읽게: 카드가 어느 플레이어 것인지 `owner` 필드로 구분.
- HUD의 체력·게이지는 읽지 말고, 체력 30% 이하 같은 **경고만 1회** 낭독 (`Low_HP_Warning_Feedback_System.md`와 연결).
- 코드는 `Assets/Scripts/Accessibility/`에 모으고 전체 스위치 하나로 꺼지게 해 나머지 시스템에 영향이 없게.
- 우선순위는 낮음: 출시 전 체크리스트(`Game_Polish_Checklist.md`)에서 "여유가 있으면"으로.

## 참고 링크
- https://docs.unity3d.com/6000.0/Documentation/Manual/accessibility.html (접근성 개요, 버전별 확인)
- https://github.com/dkager/tolk (스크린 리더 통합 라이브러리)
- https://gameaccessibilityguidelines.com/
