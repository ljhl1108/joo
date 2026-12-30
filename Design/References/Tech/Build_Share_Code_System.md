# 빌드 공유 코드 (Run Build Export/Import)

리서치 날짜: 2026-12-30

## 개요
현재 런의 장비·시드를 짧은 문자열로 만들어 복사/붙여넣기로 공유. 두 사람이 같은 판을 다시 하거나 친구와 비교할 수 있고, 디스코드 커뮤니티·버그 재현에도 유용. 서버 불필요.

## Unity 구현 방법
1. 직렬화 대상: 시드(int), 작물 ID, 장비 ID 목록(`GameDatabase` 정수 인덱스), 레벨. 문자열 ID 대신 **정수 인덱스**로 짧게.
2. 바이트 배열 → `[버전 1바이트][시드 4][개수][id,lv…][체크섬 1]` → Base64Url(`+/`→`-_`, `=` 제거).
3. 불러오기: 버전 확인 → 체크섬 확인 → 각 ID가 `GameDatabase`에 있는지 확인(없으면 건너뛰고 경고).
4. 클립보드: `GUIUtility.systemCopyBuffer`로 복사/붙여넣기.
```csharp
string s = Convert.ToBase64String(bytes).Replace('+','-').Replace('/','_').TrimEnd('=');
```
## OnionCat 적용 포인트
- 결과 화면에 "빌드 코드 복사" 버튼, 메인 메뉴에 "코드로 시작(연습)" — 해금하지 않은 장비는 제외(`UnlockCost` 검사), meta.json 진행에는 반영하지 않음.
- 새 장비 추가로 인덱스가 밀리지 않게 `items.csv` ID(숫자)를 기준으로 하고 한 번 쓴 번호는 재사용 금지(기존 규칙과 일치).
- 주의: 코드로 시작한 판은 업적·최고 기록에서 제외.
## 참고 링크
- https://docs.unity3d.com/ScriptReference/GUIUtility-systemCopyBuffer.html
- https://learn.microsoft.com/dotnet/api/system.convert.tobase64string
