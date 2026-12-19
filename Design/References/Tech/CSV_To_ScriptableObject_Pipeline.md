# CSV → ScriptableObject 데이터 파이프라인

리서치 날짜: 2026-12-19

## 개요
OnionCat은 사람이 엑셀로 고치는 CSV(`Design/Data/*.csv`)와 코드 표(`ContentBuilder.cs`, `EnemyBuilder.cs`)가 따로 있어 어긋날 위험이 있다. CSV를 한 방향의 원본으로 삼고 에디터 메뉴가 ScriptableObject를 생성/갱신하면 수치 조정이 코드 수정 없이 끝난다. 초보 개발자에게도 "표만 고치고 메뉴 한 번" 흐름이 실수가 적다.

## Unity 구현 방법
1. CSV 파서: 쉼표·따옴표 처리가 필요하면 직접 작성하지 말고 간단한 `ParseLine` (따옴표 토글 상태 머신) 사용. 인코딩은 `utf-8-sig`(BOM) 읽기 → `File.ReadAllText(path, Encoding.UTF8)`.
2. 열 이름 → 필드 매핑을 `Dictionary<string,int>`로 만들어 열 순서가 바뀌어도 동작하게 한다.
3. 에셋 갱신은 "있으면 덮어쓰기, 없으면 생성": `AssetDatabase.LoadAssetAtPath<T>` → null이면 `CreateInstance<T>` + `CreateAsset`. 참조(스프라이트 등)는 ID 열로 찾고, CSV에 없는 필드는 건드리지 않는다.
4. 값 변경 후 `EditorUtility.SetDirty(asset)` → 마지막에 `AssetDatabase.SaveAssets()`.
5. 검증 단계: 중복 ID, 비어 있는 필수 칸, 알 수 없는 열거형 문자열을 모아 한 번에 `Debug.LogError`로 보고 (처음 오류에서 멈추지 말 것).
6. `[MenuItem("OnionCat/Content/Import CSV")]`로 노출, `--dry run` 옵션처럼 변경 건수만 출력하는 모드를 둔다.

```csharp
foreach (var row in rows) {
    var so = LoadOrCreate<GearItem>($"Assets/Data/Gear/{row["id"]}.asset");
    so.baseDamage = float.Parse(row["damage"], CultureInfo.InvariantCulture);
    EditorUtility.SetDirty(so);
}
```
주의: 숫자는 `CultureInfo.InvariantCulture` (한국/영어 로케일 소수점 차이), 엑셀이 `2.0`→`2`로 바꾸는 것은 무해.

## OnionCat 적용 포인트
- 지금은 CSV와 `ContentBuilder.cs`를 양방향 수동 동기화 → 장기적으로 "수치 열만 CSV 원본, 효과 조합은 코드 표" 식으로 역할 분리하면 어긋남이 줄어든다.
- 체력 ×5 / ×3 변환(`EnemyBuilder.HpOf`)처럼 규칙 있는 변환은 임포터 한 곳에만 둔다.
- 변경된 행만 diff로 보고하면 사람이 고친 칸 확인 절차와 맞물린다.
- 가져온 뒤 `Rebuild Game Database` 호출을 파이프라인 마지막에 자동화.

## 참고 링크
- ScriptableObject: https://docs.unity3d.com/Manual/class-ScriptableObject.html
- AssetDatabase: https://docs.unity3d.com/ScriptReference/AssetDatabase.html
- EditorUtility.SetDirty: https://docs.unity3d.com/ScriptReference/EditorUtility.SetDirty.html
