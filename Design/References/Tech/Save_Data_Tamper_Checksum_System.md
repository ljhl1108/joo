# 세이브 파일 무결성 검사(체크섬)

리서치 날짜: 2026-12-22

## 개요
`meta.json`·런 중간 저장이 손상(전원 꺼짐·디스크 오류)되거나 잘못 편집돼도 게임이 죽지 않게 하는 안전망. 치트 방지가 아니라 **손상 감지 + 백업 복구**가 목적. `Save_File_Backup_Recovery.md`의 보완 문서(해시 검사 중심).

## Unity 구현 방법
1. 저장: JSON 직렬화 → 본문 SHA-256 계산 → `{ "v":3, "hash":"...", "data":{...} }`로 저장 (해시는 `hash` 필드를 뺀 본문 기준).
2. 쓰기 순서: `meta.json.tmp`에 쓰고 `File.Replace`로 교체, 이전 것은 `.bak`. 중간에 꺼져도 둘 중 하나는 온전.
3. 로드: 해시 불일치/파싱 실패 → `.bak` → 둘 다 실패 시 새 데이터 + "저장 파일을 복구했어요" 토스트.
4. 버전 `v`로 마이그레이션(`Save_Data_Migration_System.md`)과 연결: 해시 검사 → 버전 올리기 → 적용.
5. 사람이 편집해도 막지 말 것: 불일치 시 플래그만 남기고 로드 허용(디버그용).

```csharp
static string Hash(string body) {
    using var sha = System.Security.Cryptography.SHA256.Create();
    return System.BitConverter.ToString(sha.ComputeHash(System.Text.Encoding.UTF8.GetBytes(body))).Replace("-", "");
}
```

## OnionCat 적용 포인트
- `MetaProgress`의 `meta.json`은 사람의 실제 진행 → 저장 직전 `.bak` 한 세대 유지. 테스트 후 되돌리는 절차와 호환.
- 런 중간 저장 해시 실패 시 런 포기 대신 "방 시작 지점으로 복구" 제공.
- 로드 실패 후에는 에디터 메모리 `MetaProgress.data`를 새로 채워 저장 (어긋남 방지).
- 포커스 손실·종료 저장(`App_Lifecycle_AutoSave_System.md`)과 같은 경로, 중복 호출은 잠금 플래그로 방지.

## 참고 링크
- File.Replace: https://learn.microsoft.com/dotnet/api/system.io.file.replace
- persistentDataPath: https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html
- SHA256: https://learn.microsoft.com/dotnet/api/system.security.cryptography.sha256
