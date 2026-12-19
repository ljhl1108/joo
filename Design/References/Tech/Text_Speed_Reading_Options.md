# 대사 속도·가독성 옵션

리서치 날짜: 2026-12-19

## 개요
말풍선 대사(`Dialogue`)는 글자가 한 자씩 나온다. 읽는 속도는 사람마다 크게 달라, 속도 옵션·즉시 표시·자동 진행·글자 크기 설정은 완성도 높은 설정 메뉴의 필수 항목이다. 이 설정은 접근성(난독, 저시력)에도 직접 연결된다.

## Unity 구현 방법
- 설정 값은 `SettingsData`(JSON)에 `textSpeed`(초당 글자 수 또는 0=즉시), `autoAdvance`(bool), `autoDelay`, `textScale` 저장. 기본값은 약 30자/초.
- 타자기 효과: 코루틴 대신 TMP의 `maxVisibleCharacters`를 `Time.unscaledDeltaTime` 누적으로 증가시키면 게임 일시정지 중에도 안전하고 리치텍스트 태그가 깨지지 않는다.
- 문장부호(`.`, `,`, `…`, `?`)에서 소량 멈춤(0.1~0.3s)을 두면 읽기가 자연스럽다.
- 입력: 첫 입력 = 현재 문장 즉시 완성, 두 번째 = 다음 문장 (이미 구현된 클릭·Enter·A와 같은 규칙 유지).
- 자동 진행: 문장 완성 후 `글자 수 × 0.05s + 기본 1s` 대기.
- 설정 변경 즉시 미리보기용 샘플 문장을 설정 화면에 표시.

## OnionCat 적용 포인트
- 설정 화면(음량·화면 흔들림)에 "대사 속도" 슬라이더 1개 추가 → `Dialogue`에서 읽기. 책의 깐깐한 대사가 길 때 체감 효과 큼.
- 협동 중 한 명이 읽는 속도가 느리면 진행이 막히므로 두 사람 중 누가 눌러도 진행되게(이미 그렇다면 유지).
- 글자 크기는 Galmuri11 픽셀 폰트라 정수 배율(1×/1.5×/2×)만 허용해야 뭉개지지 않는다.

## 참고 링크
- TMP maxVisibleCharacters: https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.0/api/TMPro.TMP_Text.html
- Game Accessibility Guidelines: https://gameaccessibilityguidelines.com/
