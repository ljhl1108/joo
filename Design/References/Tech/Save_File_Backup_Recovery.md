# 세이브 파일 백업·손상 복구

리서치 날짜: 2026-12-18

## 개요
쓰는 도중 꺼짐·디스크 오류로 `meta.json`이 깨지면 플레이어의 모든 진행(이야기 단계·해금)이 사라진다. 원자적 쓰기 + 백업 순환 + 로드 실패 시 자동 복구로 막는다. `Save_Data_Migration_System`(버전 관리)과 짝이 되는 안전장치다. OnionCat의 `meta.json`은 실제 진행이 들어 있어 특히 중요하다.

## Unity 구현 방법
1. **임시 파일에 쓰고 교체** (원자적 쓰기):
```csharp
string tmp = path + ".tmp";
File.WriteAllText(tmp, json);
if (File.Exists(path)) File.Replace(tmp, path, path + ".bak"); // 이전본이 .bak으로
else File.Move(tmp, path);
```
2. **로드 순서**: `meta.json` → 파싱 실패/빈 파일이면 `meta.json.bak` → 그것도 실패면 새 데이터. 복구했으면 토스트로 "저장 파일을 복구했습니다" 안내.
3. **검증**: 파싱 성공 + `saveVersion` 존재 + 필수 필드 범위 확인 (예: Chapter 1~4).
4. **손상 파일 보존**: 실패한 파일은 `meta.corrupt-날짜.json`으로 이름만 바꿔 남김 (삭제 금지, 지원·디버그용). 최근 3개만 유지.
5. **저장 시점**: 방 클리어·마을 진입·종료 시. 매 프레임·잦은 저장 금지. `OnApplicationPause/Quit`에서도 한 번.
6. **저장 경로**: `Application.persistentDataPath`. 백업은 같은 폴더의 `Backups/`에 일 1회 사본(최근 5개).
7. 테스트: 파일 중간을 잘라낸 JSON, 빈 파일, 읽기 전용 파일로 로드 확인.

## OnionCat 적용 포인트
- `MetaProgress` 저장/로드 함수 한 곳만 고치면 됨(런 중간 저장 `RunData`도 같은 유틸 사용).
- 개발 중 테스트로 meta.json을 되돌리는 절차(CLAUDE.md)가 있음 → 백업 순환이 자동 안전망이 된다.
- 에디터 메모리의 `MetaProgress.data` 와 파일이 어긋나지 않게, 복구 후 메모리 데이터를 다시 로드.
- 구현 순서: ① 원자적 쓰기 ② `.bak` 폴백 로드 ③ 손상 파일 보존 ④ 일일 백업.

## 참고 링크
- https://learn.microsoft.com/dotnet/api/system.io.file.replace
- https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html
- 관련: `Save_Data_Migration_System.md`, `Save_Load_System.md`
