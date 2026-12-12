# Two-Player Shared Save Design

리서치 날짜: 2026-12-12

## 개요

2인 협동 게임에서 한 세이브 파일을 두 플레이어가 공유할 때 발생하는 문제를 해결하는 설계 패턴.
OnionCat은 1캐릭터를 P1(고양이)·P2(양파)가 함께 플레이하므로 세이브의 "소유권"이 불분명하다.
혼자 플레이할 때 어떤 슬롯을 쓸지, 메타 진행(MetaProgress)을 어떻게 나눌지 등을 미리 결정해야 개발 중 혼선이 줄어든다.

---

## 핵심 질문과 해답

### Q1. 세이브 파일은 누가 "소유"하는가?

**OnionCat 권장 방식: 세이브 = 하드웨어/프로필에 귀속하지 않고, 게임 자체에 귀속**

- 세이브 슬롯 1~3이 "이 기기에 설치된 게임의 세이브"
- P1·P2 구분 없이 같은 세이브 사용 → 혼자 해도 "친구 없이 같은 캐릭터를 이어서 하는" 느낌
- 복잡한 계정 연동 없이 로컬 파일로 관리 가능

### Q2. 혼자 플레이할 때는?

OnionCat에서 "1인 플레이"는 한 사람이 P1·P2를 동시에 담당 (키보드+마우스+패드 혼용).
별도 "솔로 모드 세이브"를 만들기보다 **같은 세이브 슬롯으로 접근** 권장:

- `MetaProgress.json`에 솔로/코옵 세션 기록이 섞여도 무방
- 런 중 한쪽이 조작을 안 해도 (P2가 없어도) 세이브 구조는 동일

### Q3. 런 중간 세이브(이어하기)는 어떻게 저장하는가?

```csharp
[System.Serializable]
public class MidRunSaveData
{
    public string sceneId;           // 현재 씬/방 ID
    public SerializedRunData run;    // RunData 스냅샷
    public SerializedMetaData meta;  // MetaProgress 스냅샷 (런 시작 시점 값)
    public int randomSeed;           // 이후 방 생성에 같은 시드 재사용
    public string savedAt;           // ISO 8601 타임스탬프
}
```

- **런 중간 세이브는 1개만 유지**: 저장하면 이전 중간 세이브가 덮임
- 불러올 때 `MetaProgress`는 런 시작 시점 값으로 복원 (런 중 메타 변경 차단)
- 런이 끝나면 중간 세이브를 삭제

### Q4. MetaProgress는 런 중에 바꿔도 되는가?

**아니요. 런 중 MetaProgress 변경은 런 종료 시에만 반영.**

```csharp
// 런 종료 처리
public void OnRunEnd(bool cleared)
{
    // 1. RunData에서 획득한 것 집계
    int fragments = run.fragmentsEarned;
    // 2. MetaProgress 갱신
    MetaProgress.data.fragmentsEarned += fragments;
    if (cleared) MetaProgress.data.chapter++;
    // 3. 중간 세이브 삭제
    SaveManager.DeleteMidRunSave();
    // 4. MetaProgress 저장
    SaveManager.SaveMeta();
}
```

- 테스트 중 "런 중에 MetaProgress가 바뀌어 있다"는 버그는 이 규칙이 깨진 것

### Q5. 세이브 슬롯이 여러 개일 때 UI는?

OnionCat처럼 로컬 협동 게임에서는 슬롯 1~3 정도면 충분:

```
[ 세이브 1 ] 2026-10-15  챕터 2  플레이 2h 14m
[ 세이브 2 ] 비어있음
[ 세이브 3 ] 비어있음
[ 새로 시작 ]
```

- 슬롯 선택 → 최신 중간 세이브가 있으면 "이어하기" 옵션 표시
- 슬롯 삭제 시 확인 다이얼로그 필수

---

## Unity 구현

### 파일 구조

```
Application.persistentDataPath/
  meta.json          ← MetaProgress (영구 진행, 런 간 유지)
  save_1.json        ← 세이브 슬롯 1 (런 중간 세이브 포함)
  save_2.json
  save_3.json
```

### SaveManager 핵심 메서드

```csharp
public static class SaveManager
{
    static string MetaPath => Path.Combine(Application.persistentDataPath, "meta.json");
    static string SlotPath(int slot) =>
        Path.Combine(Application.persistentDataPath, $"save_{slot}.json");

    public static void SaveMeta()
    {
        var json = JsonUtility.ToJson(MetaProgress.data, prettyPrint: true);
        File.WriteAllText(MetaPath, json);
    }

    public static void SaveMidRun(int slot, RunData run, int seed)
    {
        var data = new MidRunSaveData
        {
            sceneId = SceneManager.GetActiveScene().name,
            run = run.Serialize(),
            meta = MetaProgress.data.Clone(),
            randomSeed = seed,
            savedAt = DateTime.UtcNow.ToString("O")
        };
        File.WriteAllText(SlotPath(slot), JsonUtility.ToJson(data, prettyPrint: true));
    }

    public static bool HasMidRunSave(int slot) =>
        File.Exists(SlotPath(slot));

    public static void DeleteMidRunSave(int slot) =>
        File.Delete(SlotPath(slot));

    public static MidRunSaveData LoadMidRun(int slot)
    {
        if (!HasMidRunSave(slot)) return null;
        return JsonUtility.FromJson<MidRunSaveData>(
            File.ReadAllText(SlotPath(slot)));
    }
}
```

### 세이브 슬롯 선택 화면 흐름

```
[ 게임 시작 ] 버튼
   ↓
SaveSlotScreen (슬롯 1~3 목록)
   ↓ 슬롯 선택
   ├─ 중간 세이브 있음 → "이어하기" / "새 런 시작" 선택
   └─ 중간 세이브 없음 → 바로 메인 메뉴 (또는 런 시작)
```

---

## OnionCat 적용 포인트

### 현재 구조 연결
- `MetaProgress.json`은 이미 사용 중 (챕터·해금·파편·등불 빛)
- 중간 세이브도 `10-10` 커밋에서 구현됨 (`RunData` 직렬화)
- 이 가이드는 "미구현인 세이브 슬롯 선택 화면"과 "런 종료 시 MetaProgress 갱신 흐름"에 주로 적용

### 테스트 주의사항
- CLAUDE.md에 명시된 것처럼 **테스트 전 meta.json 백업 필수**
- 런이 끝날 때 `MetaProgress.data`가 에디터 메모리에 남아 있으면 다음 저장 때 테스트 값이 덮어씌워짐
  → 테스트 후 에디터에서 `MetaProgress.data = null` (또는 디버그 메뉴 `OnionCat > Debug > Story`로 초기화)

### 세이브 슬롯 없이 운영하는 경우 (지금)
- 슬롯이 없으면 모든 플레이가 하나의 `meta.json`을 공유
- 테스터가 여럿이거나 여러 빌드 테스트 시 세이브가 뒤섞이는 문제 발생 가능
- 출시 전에라도 세이브 슬롯 1개라도 구분하면 테스트·데모 혼선이 줄어든다

---

## 참고 링크

- Application.persistentDataPath: https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html
- JsonUtility: https://docs.unity3d.com/ScriptReference/JsonUtility.html
- 세이브 시스템 패턴 (Unity Learn): https://learn.unity.com/tutorial/implementing-data-persistence-between-scenes
- Hades 스타일 세이브 흐름 분석: https://gamedeveloper.com/design/how-supergiant-games-made-the-narrative-of-hades
