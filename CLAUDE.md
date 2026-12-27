# OnionCat — Claude Code 지침서

게임 컨셉 상세는 `GameConcept.md`, **지금 어디인지는 `STATUS.md`**, 할일은 `TODO.md`, 임시로 해 둔 것은 `TEMP.md`, 아트 할일은 `TODO_Art.md`, 문서 지도는 `README.md` 참고.

---

## 프로젝트 관리 (2026-12-27~) — 사람이 돌아왔을 때 길을 잃지 않게

- **작업을 시작할 때** `STATUS.md`를 먼저 읽는다. 사람이 "어디까지 했지?"라고 물으면 이 문서를 기준으로 답한다 (열린 줄기 · 마지막으로 한 것 · 다음 한 걸음)
- **작업이 끝날 때마다** (커밋 전에) `STATUS.md`를 고친다 — 그 줄기의 '마지막으로 한 것'·'다음 한 걸음'·진행 수, "한눈에" 표, 작업 기록 한 줄 (10줄 넘으면 오래된 줄을 지움). 묻지 않고 한다
- **줄기** = 끝나는 조건이 있는 일 묶음 (`TODO.md` 위쪽). **동시에 여는 줄기는 3개까지.** 사람이 새 일을 꺼내면 어느 줄기인지 먼저 말하고, 열린 줄기가 아니면 "지금 열린 것은 A·B·C인데 이것을 열까요, 보관함에 넣을까요"를 한 번 묻는다 (사람이 그래도 하자고 하면 한다)
- **임시로 만든 것은 `TEMP.md`에 한 줄** (무엇이 임시 · 무엇으로 바뀌나 · 어느 줄기에서 고치나). 고치면 그 줄을 지운다. 코드·문서에 "임시"라고만 적고 끝내지 말 것
- **급한 결정**은 `STATUS.md` "결정 대기"에 (급한 순, 8줄쯤까지). 자세한 내용은 각 설계 문서의 ❓에
- **아트 요청 표** (`TODO_Art.md`)는 네 단계 — 요청 전 → 요청함(👤 체크) → 도착(👤 체크, `Art/Final`에 승인본) → 연결됨(🤖). 요청을 쓸 때 **'같이 바뀌는 게임 작업'** 칸을 채운다 (그림만 바꾸면 끝나지 않는 것)
- **아트 쪽은 따로 움직인다** (다른 에이전트, 지침 `AGENTS.md` · 규격 `Art/README.md` · 진행 `Art/Work`). 그림과 관련된 작업을 시작하기 전에 `Art/README.md`의 규격과 `Art/Final`에 무엇이 있는지를 **직접 확인**할 것 — 이 문서의 그림 규격이 낡았을 수 있다
  - ⚠ 2026-12-20부터 아트는 **v3 규격** (가상 화면 960×540 × 2배 · 고양이 약 51×54도트). 게임은 아직 아래 "픽셀 밀도" 규격이고 `Art/Final`은 비어 있다 → 게임이 v3를 따라갈지 정해지기 전에는 **가져오기 메뉴 3종(Import Final Art · Import Backgrounds · Import Painted Rooms)을 돌리지 말 것**
- **3D 시험** (2026-12-28, 유니티 브랜치 `test/3d-room` — 결정 전이라 `master`에 합치지 말 것): `Assets/Test3D`. 게임은 XY 평면 그대로, **높이 = -Z**. 배경은 `Environment`(-90도 돌려 안쪽은 Y가 위) + 판정은 `Colliders2D`, 방은 `Test3DBuilder.cs` → 메뉴 `OnionCat > Test 3D > Build Test Room`(다시 만들면 씬을 손으로 고친 것은 사라짐). 모델 = `Actor3D`, 카메라 = `View3D`

---

## 역할

버그 없는 C# 코드 작성, 기존 시스템과의 호환성 유지.
**유니티 에디터 조작도 직접 수행** (아래 Unity CLI 섹션 참고) — 가이드 문서만 쓰고 넘기지 말 것.

---

## 경로 정보

| 항목 | 경로 |
|------|------|
| Unity 프로젝트 | `C:\workspace\unity\Onioncat_AG` (**git, → GitHub 비공개 저장소, 브랜치 `master`**) |
| 문서 / 설계 워크스페이스 | `C:\workspace\claude\Game_Develop\OnionCat` (**git, → GitHub**) |
| 스크립트 | `C:\workspace\unity\Onioncat_AG\Assets\Scripts\` |
| **Unity CLI** | `C:\Users\feedb\AppData\Local\Unity\bin\unity.exe` (**PATH에 없음 — 전체 경로로 호출**) |
| GitHub 저장소 (문서) | `https://github.com/ljhl1108/joo` (브랜치 `main`) |
| GitHub 저장소 (유니티) | `https://github.com/ljhl1108/OnionCat-Unity` (**Private**, 브랜치 `master`) |

- 두 저장소 모두 git으로 관리됨. **에디터를 조작하기 전에 작업트리가 깨끗한지 확인**하면 실패 시 `git checkout`으로 되돌릴 수 있다.
- 유니티 버전 `6000.3.9f1`, URP 2D, New Input System.

---

## Unity CLI — 에디터 직접 조작

Pipeline 패키지(`com.unity.pipeline`)를 통해 **실행 중인 에디터**에 151개 도구로 접근한다.
씬/프리팹/레이어/임포트 설정을 직접 읽고 쓰고, 플레이 모드를 돌려 검증할 수 있다.

### 기본 호출 형태

```bash
export MSYS_NO_PATHCONV=1                      # 필수 (아래 함정 참고)
U="/c/Users/feedb/AppData/Local/Unity/bin/unity.exe"
P="C:/workspace/unity/Onioncat_AG"

"$U" pipeline list --no-banner                 # 연결 상태 (Server Reachable 확인)
"$U" list --no-banner                          # 사용 가능한 도구 151종
"$U" command --query <검색어> --detail full --project-path "$P"   # 특정 도구 파라미터 조회
"$U" cmd <도구> --<파라미터> <값> --project-path "$P" --no-banner --result-only
```

### 시작 절차

1. `unity pipeline list` → `Server Reachable=true` 확인
2. 에디터가 안 떠 있으면 **직접 켠다**: `"$U" open "$P"` (사용자에게 요청하지 말 것)
3. 기동/도메인 리로드 후 **Pipeline 서버가 올라오기까지 약 8초** — 재시도 루프로 대기
4. 작업 시작 시 한 번 켜두고 유지. 매번 껐다 켜면 대기 시간만 쌓인다

### ⚠️ 함정 (전부 실제로 겪은 것)

- **`MSYS_NO_PATHCONV=1` 없으면** Git Bash가 `/Room_01/ExitDoor`를 `C:/Program Files/Git/Room_01/ExitDoor`로 바꿔버린다
- **`--project-path`를 항상 붙일 것.** 없으면 "현재 디렉터리가 속한 프로젝트"를 찾는데, 작업 폴더(문서)와 유니티 프로젝트 경로가 다르다
- **모르는 파라미터 키는 조용히 무시된다.** 에러 대신 `"No changes specified"`가 뜨므로 성공으로 착각하기 쉽다.
  → **`dry_run` 결과에 `"dryRun": true`가 떠야 제대로 인식된 것**
- **`eval`에서 `Object`는 이름 충돌** → `UnityEngine.Object.DestroyImmediate(...)`처럼 명시
- **씬 변경 후 `save_scene` 호출 필수.** 안 하면 에디터 메모리에만 남는다
- **백그라운드 에디터에서는 플레이 모드 게임 시간이 멈춘다** (Player Settings `Run In Background` 꺼짐).
  플레이 테스트 시작 직후 `eval`로 `UnityEngine.Application.runInBackground = true;` (런타임 값만, 설정 파일 불변)
- **캡처 전 일시정지 요령**: `isPaused = true` 직후엔 TMP 메시가 아직 없어 글자가 안 찍힘 →
  `UnityEditor.EditorApplication.Step()`으로 한 프레임 진행 후 `capture_game_view`
- **시간 대기는 `sleep` 대신 `wait_for`** — 예: `{"member":"GameManager.Instance.State","op":"equals","value":"Victory"}`.
  단 `findType` 대상 멤버는 **public 읽기 가능 멤버만** (private 필드 불가)
- **플레이 테스트 중 고양이 생존**: `typeof(PlayerHealth).GetProperty("CurrentHealth").SetValue(ph, 999)` — 적을 죽여야 하는 테스트용
- 파괴적 명령은 `--confirm` 필요. 먼저 `--dry_run`으로 확인할 것
- **MCP `eval`에서는 `using` 문 불가** → `UnityEngine.InputSystem.Keyboard`처럼 전체 이름으로 쓸 것. 기본 타임아웃 5초라 재임포트 등은 `timeout`을 늘릴 것
- **입력 시뮬레이션 불가**: 에디터가 백그라운드면 가상 키 입력이 액션까지 전달되지 않는다. 조작 확인은 사용자에게 요청
- **캡처 `save_path`는 `Assets/` 기준이고 `..` 불가** → 저장 후 반드시 `AssetDatabase.DeleteAsset`으로 지울 것
- **사용자가 플레이 중일 때 recompile 금지**: 플레이 모드 중 도메인 리로드가 일어나면 `GameManager.Instance` 등 static이 null이 되어 게임이 반쯤 죽는다.
  `editor_status`로 playing 여부를 먼저 확인하고, 플레이 중이면 컴파일·플레이 모드 조작을 하지 말 것 (사용자 테스트를 방해함)
- **플레이 테스트 시 적을 먼저 제거**: 입력 없이 서 있는 고양이는 약 5초 만에 슬라임에게 죽는다
- **`eval`은 게임 스크립트 타입을 직접 참조 가능** (`GameManager.Instance`, `UnityEngine.Object.FindFirstObjectByType<PlayerHealth>()`).
  단, 방금 만든 스크립트는 recompile 후에 쓸 것. private 메서드는 리플렉션으로 호출해 입력 없이 로직 검증
- **코드의 기본값을 바꿔도 이미 저장된 프리팹·씬 값이 우선한다** (`[SerializeField] float x = 9f`를 14로 고쳐도 프리팹은 9 유지).
  수치를 바꿨으면 **프리팹/씬 값도 SerializedObject로 함께 갱신**하고, 플레이에서 실제 값을 확인할 것
- **`EditorApplication.Step()`은 일시정지 상태를 남긴다** → 이후 Start/Update가 전혀 안 돌아 "적이 안 나온다"처럼 보인다.
  캡처 후에는 반드시 `isPaused = false`로 되돌릴 것
- **씬 diff가 수천 줄이어도 당황하지 말 것**: 오브젝트를 추가하면 Unity가 파일 내 순서를 재정렬한다.
  `grep -c '^--- !u!1 &'`로 GameObject 수가 (이전 + 추가분)과 맞는지, 삭제된 이름이 다시 추가됐는지 확인
- **에셋스토어 패키지가 ProjectSettings를 덮어쓸 수 있다** (실제로 Cainos 타일 팩이 레이어·태그·물리·품질 설정을 날린 적이 있다 — 그 팩은 2026-11-14에 삭제).
  증상: 월드가 전혀 렌더링되지 않음. 확인: 임포트 직후 `git status ProjectSettings`.
  복구: 에디터 종료 → `git checkout -- ProjectSettings` → 에디터 재기동 (ProjectSettings는 기동 시 읽으므로 재시작 필수)
- **대용량 패키지 임포트 중에는 MCP 명령이 모두 타임아웃된다** (메인 스레드 점유).
  `du -s Library`가 안정될 때까지 기다린 뒤 진행할 것
- **유니티 저장소에는 git 사용자 설정이 없다** → 직전 커밋 작성자를 재사용:
  `git -c user.name="$(git log -1 --format=%an)" -c user.email="$(git log -1 --format=%ae)" commit ...`

### 알아낸 파라미터 형식

```bash
# 레이어/태그
--settings '{"setLayers":[{"index":8,"name":"Wall"}],"addTags":["Foo"],"removeTags":["Bar"]}'

# 자주 쓰는 도구
get_scene_hierarchy / find_gameobjects / get_component_properties   # 씬 조사
set_layer / set_tag / set_transform / set_serialized_field          # 오브젝트 수정
create_gameobject / add_component / create_prefab                   # 생성
recompile → recompile_status → console --level Error                # 컴파일 검증
editor_play / editor_stop / screenshot / capture_game_view          # 플레이 검증
batch                                                               # 트랜잭션 (실패 시 전체 롤백)
```

### 컴파일 검증

```bash
"$U" cmd recompile --project-path "$P" --no-banner --result-only
"$U" cmd recompile_status --project-path "$P" --no-banner --result-only     # completed 까지 폴링
"$U" cmd console --level Error --tail 20 --project-path "$P" --no-banner --result-only
```

`.claude/scripts/check_compile.ps1`도 여전히 동작하지만, 에디터가 떠 있으면 위쪽이 빠르고 정확하다.

---

## 픽셀아트 파이프라인

| 항목 | 값 |
|------|-----|
| Aseprite | `D:\SteamLibrary\steamapps\common\Aseprite\Aseprite.exe` (1.3.18.5, Steam판) |
| 유니티 임포터 | `com.unity.2d.aseprite` 3.0.1 — **`.aseprite` 파일을 `Assets/`에 넣으면 스프라이트·애니메이션 클립 자동 생성** |
| 작업 분담 | 그림은 사람이 Aseprite에서, 반복 작업(슬라이스·팔레트 검사·유니티 연결·프리팹 교체)은 CLI로 자동화 |

```bash
A="/d/SteamLibrary/steamapps/common/Aseprite/Aseprite.exe"
"$A" --batch --list-layers <파일>             # 레이어 확인
"$A" --batch <파일> --list-tags --list-slices  # 애니메이션 태그·슬라이스 확인
"$A" --batch <파일.aseprite> --sheet out.png --data out.json --sheet-type packed  # 시트 추출
"$A" --batch --script <스크립트.lua> <파일>    # Lua 스크립트 실행 (일괄 편집)
```

- **Aseprite 태그 이름이 유니티 애니메이션 클립 이름이 된다** → `idle` / `walk` / `attack` 규칙으로 달 것
- PixelLab 확장은 구독 해지 후 제거됨 (2026-09-24). 백업: `%APPDATA%\Aseprite\pixellab_disabled_backup`
  → 남겨두면 CLI 배치 실행마다 `handle-pose.lua` 에러가 출력된다
- 구매한 에셋스토어 패키지는 계정에 묶여 있어 로컬에서 확인 불가. 확인하려면 Package Manager → My Assets에서 다운로드 필요

---

## 설치된 Unity 스킬

`~/.claude/skills/`에 15종. **세션(프로세스) 시작 시 로드**되므로 설치 직후에는 안 잡힌다.

`unity-cli`(CLI 내장본) + `2d-pixel-perfect`, `manage-sprite-atlas`, `sprite-editor`,
`sprite-segment-3x3grid`, `tilemap-palette-create`, `tilemap-ruletile-createempty`,
`audio-setup-mixers`, `optimize-audio`, `ui-ugui`, `optimize-text-mesh-pro`,
`localization`, `urp-postprocessing`, `unity-package-management`, `generate-editor-search-query`

```bash
# 추가 설치 — -s 는 쉼표 목록 불가, 플래그를 반복해야 한다
npx skills add Unity-Technologies/skills -g -a claude-code -y --copy -s <이름> -s <이름2>
```

`--copy` 권장 (Windows에서 심볼릭 링크는 관리자 권한이 필요할 수 있음).
유니티 쪽 YAML 오류로 `physics-3d-collision`, `tilemap-ruletile-createfromsegment`, `ui`, `ui-imgui`는 설치 불가.

### 업데이트는 전부 수동

```bash
"$U" pipeline list          # Update Available 열 확인 → "$U" pipeline upgrade
"$U" skill refresh          # CLI 업데이트 후 내장 스킬 재생성 (잊기 쉬움)
npx skills update           # npx로 받은 스킬 갱신
```

---

## 안전 수칙

- `.unity` / `.prefab` / `.asset` 파일을 **텍스트로 직접 수정 금지** → 반드시 Unity CLI 도구 사용
- 에디터를 조작하는 변경 후에는 **`git diff`로 실제 파일 변경을 확인**할 것 (의도치 않은 대량 변경 탐지)
- `[SerializeField]` 변수가 생기면 CLI로 직접 연결하고, 못 하면 그때 안내
- 유니티 프로젝트는 **비공개** 원격 `OnionCat-Unity`에 커밋 후 push (2026-09-27부터)
- ⚠️ **유니티 저장소를 절대 공개(Public)로 바꾸지 말 것** — 구매 에셋(Honeti GUI의 그림 29장 — `Assets/Art/UI/GUI`)이 들어 있고, 지운 팩(SPUM·Cainos·Honeti 나머지)도 git 기록에 남아 있어 공개 시 라이선스 위반

---

## 코딩 컨벤션

- `Update()` 내 `GetComponent` / `FindObjectOfType` / `GameObject.Find` 금지 → `Awake()`에서 캐싱
- Inspector 노출 변수는 `public` 대신 `[SerializeField] private`
- 외부 참조 시 항상 null 체크
- 입력: New Input System (UnityEngine.InputSystem) — Legacy Input 금지
- 교체 가능한 능력은 추상 기반 클래스 상속 구조 유지

### 프로젝트 고유 규칙

- **레이어**: 8 Wall / 9 Player / 10 PlayerAttack / 11 PlayerProjectile / 12 Enemy / 13 EnemyProjectile / 14 Props
- **태그**: Player, Enemy, Wall (코드가 `CompareTag`로 참조하므로 레이어와 별개로 유지)
- 투사체는 `targetTag`로 피아 구분: `Projectile_Seed`=플레이어용, `Projectile_Seed 1`=적용
- **게임 상태 전환은 `GameManager.Instance.ChangeState()`로만.** `Time.timeScale`을 직접 바꾸지 말 것
- 상태에 반응하는 시스템은 `GameManager.OnStateChanged`를 `OnEnable/OnDisable`에서 구독/해제
- 런 누적 데이터는 `GameManager.Instance.Run`(RunData). 씬 이름은 `SceneNames` 상수 사용
- **런타임 생성·제거가 잦은 오브젝트는 `PoolManager.Spawn/Despawn`** (Instantiate/Destroy 금지). 풀링 대상은 상태 초기화를 `OnEnable`에서
- **플레이어 행동 입력**(공격·대쉬·발사·실드)은 `GameManager.IsGameplayActive`로 막을 것 (업그레이드 선택·일시정지 중 새지 않게)
- **업그레이드 스탯**: 기본값은 Inspector, 보정은 `PlayerStats.Current`에서 읽어 합산/곱셈. 컴포넌트 필드를 직접 바꾸지 말 것.
  새 스탯 = `StatType` 추가 + `PlayerStats.Modify` 분기 + 사용하는 곳에서 읽기
- **입력**: 컨트롤 스킴 `Cat`(키보드·게임패드 둘 다 선택) / `Onion`(마우스). 배치는 `CoopInputLayout`이 자동 전환
  - 패드 모드(패드 연결): 고양이 = 패드만 / 양파 = 마우스 + Q W E R 스킬 · 1~5 가방 · Space 합동기
  - 고양이 특수 공격(야성 게이지, `CatSpecial`) = 키보드 **왼쪽 Ctrl** / 패드 **Y** (Player1/Special). 장비 효과 발동 `EffectTrigger.SpecialHit`
  - 키보드 모드(패드 없음): 고양이 = WASD · Space 대쉬 · **왼쪽 Shift 할퀴기 · 왼쪽 Ctrl 특수 공격** · Q 던지기 · E 합동기 · Z/X 가방
  - **걷어차기는 삭제** (2026-11-14 — 코드·입력·에셋 모두. 필요해지면 새로 만든다). 적을 날려보내는 것은 강타·특수 공격·밀치는 효과 (`EnemyBase.Launch`), 날아간 적이 벽·적에 부딪히면 벽꽝 (`EffectTrigger.WallCrash`). `EffectTrigger.Reserved1`·`SfxId.Reserved12`는 에셋 번호를 유지하려고 남긴 빈자리 — 지우거나 쓰지 말 것
  - 적 크기는 4등급만 (작음 0.5 · 보통 0.6 · 큼 0.75 · 보스 1.1) — `EnemyBuilder.SizeOf`
    / 양파 = 마우스 + 1~4 스킬 · 6~0 가방 · 휠 클릭 합동기 (W가 이동과 겹쳐서 숫자로)
  - 양파 키보드 키는 페어링과 무관한 독립 InputAction(`OnionInputKeys`)으로 읽는다
- **코어 시스템** (설계 `Design/04_Combat.md`·`05_Items.md`, 구현 목록 `Design/00_Implemented.md`, 테스트 결과 `Guides/Done/v4_playtest.md`)
  - 성장은 장비 하나로 (아래 "성장은 장비 v4"). `Passive`·`ClawStyle`·`OnionSkill` 에셋은 장비가 감싸서 쓰는 부품 — 예전 카드 방식(중점 축 `RewardAxis`·스탯 카드 `StatUpgrade`·`UpgradePool`)은 2026-11-14에 삭제
  - 보상: 방마다 고양이·양파가 **동시에** 각자 장비 3개 중 1개 (`UpgradeSelectUI` ← `RewardTable.RollFor`)
  - 세트 보너스는 `PassiveHost.Recalculate` → `CombatModifiers`(정적, 읽기 전용)로 반영
  - 적에게 피해를 줄 때 `TakeDamage(..., Attacker.Cat/Onion)`을 넘길 것 — 협동 콤보가 "누가 때렸나" 기준
  - 적 목록은 `EnemyBase.Active` (FindObjectsByType 금지). 상태이상은 `ApplyBurn / ApplySlow / ApplyStun / Launch`
  - 새 아이템 = `ItemData` 상속 → `itemDrops`. **ScriptableObject는 클래스마다 같은 이름 파일 필수**
  - 런 상태(스킬·패시브·할퀴기 변형·공유 가방·게이지)는 `RunData`에, 쿨다운처럼 씬에 묶인 값은 컴포넌트에
  - **성장은 장비 v4** (`Design/05_Items.md`): `GearItem` 에셋(`Assets/Data/Gear`) → `RewardTable.catGear/cropGear`. 능력치·효과·할퀴기·스킬은 `RunData.RecomputeGear`가 장비에서 다시 계산 (Passive·ClawStyle을 직접 넣지 말 것)
  - **장비·효과·스킬 콘텐츠는 `Assets/Editor/ContentBuilder.cs` 표에서 고치고 메뉴 `OnionCat > Content > Build v4 Content`** (에셋·보상표·GameDatabase까지 갱신). 효과는 조합형 `GearEffect`(발동 → 행동 → 대상), 상태이상은 `EnemyBase.Status.cs`, 세트 단계는 `CombatModifiers.Has(세트, 단계)`
  - **새 장비·효과·소모품을 손으로 만들면 메뉴 `OnionCat > Rebuild Game Database`** (중간 저장이 이름으로 찾음)
  - 런 순서는 `DungeonManager.stagePlan` 문자열, 특수 방(보물·상점·휴식)은 `Room_Special` 하나를 돌려 씀. 게임 상태 `Inventory` = 장비 화면
  - 코어 HUD(`CoreHUD`)는 코드로 생성. HUD 캔버스는 **1920×1080 고정 픽셀**이라 `uiScale` 2배 기준으로 배치
  - 대쉬는 충전식(`Dash_Default.Charges`), 고양이 발밑 탄창은 `CatPips` (고양이 스프라이트 바닥에 자동 정렬)
  - 플레이 테스트 메뉴 `OnionCat > Debug` (세트·할퀴기 변형 지급, 게이지, 적 제거, 무적)
- **사운드** (2026-10-04, 확인 가이드 `Guides/sound_check.md`)
  - 효과음 `Sfx.Play(SfxId.X)`, 음악 `Music.Play(MusicId.X)` — `AudioManager`가 자동 생성·씬 유지 (씬에 배치 불필요)
  - 새 효과음 = `SfxId` 추가 → `Assets/Audio/SFX/<이름>_0.ogg …` → 메뉴 **OnionCat > Audio > Rebuild Sound Bank**
  - 음량·음높이·연타 간격은 `Assets/Resources/Audio/SoundBank.asset`. 음원은 전부 CC0 (`Assets/Audio/LICENSE_AUDIO.txt`에 출처 기록 유지)
  - Claude는 소리를 들을 수 없음 → 소리 품질 판단은 사람에게
- **방 배치** (2026-10-04, 가이드 `Guides/room_layout.md`)
  - 방 모양은 `Assets/Data/RoomLayouts/*.asset`(글자 지도, W 벽·X 벽 덩어리·D 출구 포함 시 크기·모양 자유 — 최대 40×20글자, **한 글자 = 그림 타일 2×2칸 = 1.33유닛**) → 메뉴 **OnionCat > Rooms > Apply Room Layouts**로 씬에 찍는다. 씬의 Layout 자식을 손으로 고치지 말 것 (다시 적용하면 지워짐)
  - 적은 지도 글자로 (1 슬라임·2 원거리·3 분열·4 방패병·B 보스). 런의 방 순서는 `DungeonManager`가 시작방 + 전투방 풀(난이도 tier) + 보스방으로 무작위 생성
  - **정렬 순서 구간**: 바닥 -1000~-900 (바닥 타일·구덩이·장판·벽 타일) / 서 있는 물체 -100~99 (`YSort`가 발 높이로 보정) / 항상 위 100+ (투사체·이펙트·숫자·라벨). 새 그림을 추가할 때 이 구간을 지킬 것
  - **배경은 겹 쌓기** (2026-11-07, 그릴 목록 `Design/Data/backgrounds.csv` · 규격 `Design/Data/README.md` 배경 표): ① 방 바깥 채우기 · ② 바닥 타일 · ③ 바닥 장식 · ④ 벽·담 · ⑤ 소품 · ⑥ 조명. 시점은 **사선 탑다운** (방을 돌리지 않음 — 아이소메트릭 ✗). 고정 장소(농장·마을·등대탑)만 큰 그림 가능
  - 바닥 장식 = `StageDecor` 에셋(`Resources/StageDecor.asset`, 테마별 묶음 + 공통) → `RoomDecor.Scatter`가 방에 들어갈 때마다 흩뿌림 (정렬 -995, 벽·Props 충돌체 위는 피함). 테마별 장식은 배경 가져오기가 채움 (공통 묶음 `common`은 비어 있음)
  - 장애물 = Wall 레이어·태그(탄 막음·CRASH), 구덩이 = `Pit`(Props 레이어, 날려보낸 적만 낙사, 보스 `immuneToPits`)
  - Unity 6에서 스프라이트 9-slice 테두리는 `TextureImporter.spriteBorder`가 안 먹힘 → `SpriteDataProviderFactories`로 설정
- **UI 문구는 한글로** (2026-10-13~) — 글꼴은 **Galmuri11** (`Assets/Fonts/Galmuri`, SIL OFL)로 통일, TMP 기본·대체 폰트로 지정. 언어 선택(영어 등)은 나중에 로컬라이제이션으로
  - Galmuri SDF는 동적 아틀라스라 플레이하면 에셋이 커진다 → 커밋 전에 `ClearFontAssetData(true)`로 비우기 (6KB)
- **적 콘텐츠** (2026-10-15, 목록 `Design/02_Enemies_Content.md`)
  - 새 적 = `Assets/Editor/EnemyBuilder.cs` 표에 한 줄 (조합형 `ModularEnemy`: 움직임 + 공격 + 특성) → 메뉴 **OnionCat > Enemies > Build Enemies** (프리팹 `Prefabs/Enemies` + 명단 `Resources/EnemyRoster` 갱신)
  - 고양이를 아프게 하는 장판·충격은 `EnemyHazard` (적을 아프게 하는 건 `EffectZone`). 방의 적 자리는 `EnemyRoster.Resolve`가 스테이지 테마에 맞게 일부 교체
  - 조합형 적은 `EnemyBase`의 private 메시지 메서드(Update·OnCollisionEnter2D)를 다시 정의하지 말 것 → `FixedUpdate` override와 `InterceptDamage`·`OnDamaged` 훅을 쓴다
  - **체력 기준선** (2026-10-22): 표의 hp는 예전 눈금, 빌드 시 ×5 (소환물·보스 ×3, `EnemyBuilder.HpOf`). `enemies.csv` 체력 칸은 최종값 → CSV를 표에 옮길 때 5(또는 3)로 나눌 것. 기존 적 5종은 메뉴 `Apply Size Classes To Old Enemies`가 크기·체력을 같이 넣음
  - **적 조합**: 전투방 70%는 `EnemyRoster.squads` (표 `EnemyBuilder.BuildSquads`, 스테이지 -1 공통·0~4 테마) → `EnemyRoster.ResolveRoom`
  - **물음표 방 손해 규칙**: 능력치 손해(최대 체력·받는 피해·대쉬 봉인 등)는 영구 금지 → `TimedEffects`로 "방 N개 동안"만. 바로 끝나는 손해(체력·씨앗·매복)는 OK. 매복 = `DungeonManager.StartAmbush(마릿수, 이기면)`
- **공용 데이터 표** (2026-10-18, `Design/Data/README.md`) — 사람과 같이 고치는 표. 적 `enemies.csv` · 아이템 `items.csv` · 세트 `sets.csv` · 스테이지 `stages.csv` · 고양이 `cats.csv`+`cat_weapons.csv` · 작물 `crops.csv`+`crop_seeds.csv` (고양이·작물은 아직 아이디어 — 구현 전)
  - ID 접두어: **임시 `TMP-`**(지금 쓰지만 교체할 것) · **폐기 `OLD-`**(안 쓰기로 한 것 — 지우지 않고 남김). 원래 번호를 붙여 아트 폴더와 이어지게, 한 번 쓴 번호는 다시 쓰지 않음
  - 작업 시작 시 `git diff Design/Data`로 사람이 고친 칸 확인 (엑셀이 `2.0`→`2`처럼 숫자 모양만 바꾼 건 무시) → 적은 `EnemyBuilder.cs`, 아이템·세트는 `ContentBuilder.cs`·`PassiveSetBonus.cs`에 반영 후 빌드 메뉴, **'요청' 열은 처리하고 비운다**
  - 반대로 코드에서 적·아이템을 바꾸거나 추가하면 CSV에도 같은 내용 반영 (둘이 어긋나지 않게). ID·프리팹·에셋 열은 유지
  - CSV 저장은 `utf-8-sig`(BOM) + 쉼표 — 엑셀 호환. 보기 화면은 `python Design/Data/build_viewer.py` (HTML은 gitignore)
  - 사람이 엑셀로 열어 두면 파일이 잠긴다 (PermissionError) — 덮어쓰지 말고 닫아 달라고 할 것
- **한 판의 흐름** (2026-10-27 이야기 구조, `Design/07_StoryMeta.md` 1장): `StoryRoute`가 길을 만든다 — 스테이지와 마을이 번갈아 (언덕 위 농장(시작, 말하는 책·온실·화분) → 1 → 2 → 마을 → 3·4 → 등대 입구 → 5 → 등대탑 → 6 최종), 테마는 무작위(고르기 없음). 이야기 단계 `MetaProgress.Chapter` 1~4가 판이 끝나는 마을을 정한다. 스테이지마다 갈림길 지도(`RunMap.cs`, 8층), 마을은 방 하나짜리 지도(`StepKind.Village`, `Room_Special` 재사용 — 등불·샘물·가판대). 방은 씬의 것을 재사용(`Room.ResetForReuse`). 지도 UI `MapScreen`(GameState.Map)
  - **대사 = 말풍선** `Dialogue.Play(lines)` (`Dialogue.Say(말하는 쪽 Transform, 이름, 문구, 이름표 색)` — 글자가 한 자씩, 클릭·Enter·패드 A로 넘김, 게임이 멈추면 숨음). 이야기 대사는 `StoryLines.cs` (책 = 깐깐한 존댓말, 이름표 "낡은 책" → 등대탑 반전(`MetaProgress.WitchFreed`) 뒤 "그리모", 고양이 "새벽"). 3단계 첫 등대탑 = 그림자 마녀 보스전(`ShadowWitch` — 죽지 않고 `Subdued`, 프리팹은 메뉴 `OnionCat > Enemies > Build Shadow Witch`, 명단 `EnemyRoster.shadowWitch`) → 반전 장면 → 마녀의 부탁으로 작물의 빛 모으기. **반전 전 대사·이름에 마녀의 정체를 드러내지 말 것**
  - **작물** = `CropData` 에셋 (`Assets/Resources/Crops/` — 빛 색·해금 단계·탄 색/속도/피해/연사·고유기 R·광합성 씨앗·임시 화분 색). 농장 화분을 밟으면 해금된 작물을 돌아가며 고른다 (`RunData.Crop`, 지난번 고른 것 `MetaProgress.LastCrop`). 지금 양파(빨강)·해바라기(노랑, 2단계부터)·푸른 버섯(파랑, 3단계부터 — 독 포자탄 `ShotPoison`). 새 작물 = 에셋 하나 + 고유기 스킬 에셋 (+ `crops.csv`)
  - **빛 색깔 퀘스트**: 마을 등불에 작물의 빛(`LightColor`, 판마다 쌓여 섞임)을 비추면 다음 단계. 필요한 빛 `StoryRoute.NeedOf`, 작물 목록·빛 `StoryRoute.Crops` (지금 양파뿐 → 낼 수 있는 빛만 요구). 등대탑 = 작물 종류 모으기. 최종 보스 처치 = 엔딩
  - meta.json — **사람의 실제 진행이 들어 있음** (이야기 단계·등불 빛·파편·해금). 테스트 전에 백업하고 끝나면 되돌릴 것 + 에디터 메모리의 `MetaProgress.data`도 null로 (안 그러면 다음 저장 때 테스트 값이 다시 써짐). 디버그 메뉴 `OnionCat > Debug > Story` (사람용 안내 `Guides/story_debug.md`)
  - 보스는 자리별 `EnemyRoster.BossFor(RouteSlot)` (bossFirst/Middle/Last + 비어 있는 bossFinal)
  - **온실** (2026-10-23): 메인 메뉴 → `GreenhouseScreen`. 장비 `GearItem.UnlockCost` > 0이면 `MetaProgress`에서 해금하기 전까지 `RewardTable.Pool`에서 빠짐. 가격 표 `Editor/GreenhouseBuilder.cs` ↔ `items.csv` 해금 열. 퀘스트용 파편 수는 `fragmentsEarned`(써도 안 줄어듦). 테스트로 해금했으면 meta.json 되돌릴 것
  - 고르기 화면(지도·스테이지·물음표)은 `MapScreen` 하나 — 둘이 같으면 바로, 한 명이면 5초. 물음표 이벤트 `RunEvents.cs`, 새 방 모양 `RoomShapeBuilder.cs`, 덩어리 `RoomChunks`(템플릿 `?`)
- **타격감·연출 수치는 `Assets/Resources/HitFeelSettings.asset`** (플레이 중 조절 가능). 전체 조절 항목은 `Design/06_FeelParameters.md`
  - **조절 수치를 새로 만들거나 기본값을 바꾸면 `06_FeelParameters.md`에도 한 줄** (⚡ 에셋 / 🧩 씬·프리팹 / 🛠 코드 / 📊 CSV 표시 + 실제 저장된 값). 사람이 "그 수치 어디서 고쳐?"를 이 문서 하나로 찾게
- **픽셀 밀도** (2026-11-08): **타일 1칸 = 64px**, 캐릭터는 `Art/Final` 그대로 (고양이 약 86px ≈ 1.3칸). Pixel Perfect Camera **PPU 96 · 1920×1080** (= 30×17칸, 월드 1유닛 = 96px = 타일 1.5칸 — 화면에 보이는 월드 범위·이동·사거리 수치는 예전과 같음)
  - Final 그림 = 메뉴 **OnionCat > Art > Import Final Art** (Art/Final → `Assets/Art/Final` 복사·자르기, `Assets/Data/Art` 묶음, 적 프리팹·씬 고양이 연결). 적 ID ↔ 프리팹은 `enemies.csv` '프리팹' 열. 적 그림 PPU = 96 × 크기 등급 (루트 크기가 충돌체라서)
  - 고양이 = `CatArtRenderer` (몸 = CatBody SpriteRenderer, 꼬리·화분·흙·작물 자식, 작물은 `attachment_config.json` 소켓), 적 = `DirectionalSprite` (4방향 SW·SE·NW·NE, Idle·Walk만 — 대쉬·공격 동작 그림은 아직 없음)
  - **스테이지 배경** (2026-11-08): 메뉴 **OnionCat > Art > Import Backgrounds** (Import Final Art도 같이) → `Resources/StageArt` (ST1~ST6 = 테마 0~4 + 최종). `RoomArt.Apply`가 방에 들어갈 때 자식 `Art`(64px = 2/3 유닛 칸 타일맵: 바깥·바닥·구덩이·벽)를 다시 그림
    - **방 격자 = 그림 타일 한 칸** (2026-11-13): 방의 `Grid`는 2/3유닛 칸. `Apply Room Layouts`가 판정용 타일(`Assets/Data/RoomTiles` — RoomFloor·RoomWall·RoomBlock·RoomDoor, 이름으로 종류 구분)을 찍고 `RoomArt`가 같은 칸에 그림을 덮는다 (판정과 그림이 1:1). 물건은 글자 칸 가운데, 구덩이는 글자 칸 크기(`Pit` 크기만큼의 타일을 구덩이로 그림). 월드 유닛으로 적은 거리·사거리는 그대로 (방만 1.33배). 고정 장소 방(`Layout_Special`)은 안쪽이 그림 타일 24×12칸이어야 함 (= 글자 12×6)
    - 덩어리 X는 방 템플릿 글자로, 구덩이는 `Pit` 위치로 이어 그림. 장애물 소품(# c b t p → PROP 1~5)·출구 문(벽 방향별, 그림 타일 칸에 맞춰 자식 `Art`) 그림도 교체
    - **곡선 외곽 방** (2026-11-13, `StageArt.organicRooms` 켬): `RoomShape.Apply`가 칸 지도(뼈대)의 테두리를 둥글리고 흔들어 **판정(자식 `Art/Shape`의 PolygonCollider2D — WallMap의 타일 판정은 끔)** 과 벽 그림(메시)을 만든다. 들어갈 때마다 굴곡이 다름. 그림은 반복 텍스처 (`BG-ST*-SHAPE` → `StageArt.Set.wallFace·wallCap·blockTop·floorFill·outsideFill`, 가져오기 `BackgroundArtImporter.RepeatTexture`) — 바닥도 타일이 아니라 큰 무늬 한 장. 구덩이는 그림만 곡선 (판정은 칸별 `Pit`). 방 안의 것이 벽인지 알려면 타일이 아니라 `Physics2D`(Wall 레이어)로 물을 것. 고정 장소는 예전 타일 벽
    - **그려진 방** (2026-11-14 — 방향 전환: 방을 조각으로 자동 조립하지 않고 손으로 구성한 장면으로. 목표 그림 `Art/Concepts/Stage_Boss_Explorations_v1`, 요청 규격 `Guides/art_requests.md` R7): 그림 묶음 `Art/Final/Rooms/ST{n}/{id}/` (Back·Front·Mask·Objects·room.json) → 메뉴 **OnionCat > Art > Import Painted Rooms** (`PaintedRoomImporter` — 합격 기준을 재서 콘솔에 보고) → `Resources/PaintedRooms/{id}.asset` (`PaintedRoom`). 방에 들어갈 때 `DungeonManager`가 그 스테이지의 그려진 방을 뽑아(`PaintedRoom.Pick`) 씬의 빈 방 `Room_Painted`에 `PaintedRoomView.Apply`로 올린다 (없으면 예전 방식 그대로). 이름이 BOSS로 끝나면 보스방. 그림 크기는 자유 (한 화면 1920×1080 ~ 최대 4096 — 한 화면보다 크면 카메라가 따라감). 문: 새 형식은 열린 문을 Back에 그리고 닫힌 문짝 조각만 `exit.closed_at`에 덮는다 (`doorOnBack`), 출구 판정은 문턱 앞 넓은 띠 (잠긴 문에 판정 없음 — 문 너머는 판정 지도가 막음). 판정은 가져올 때 다듬는다 (`PaintedRoomImporter.Soften` — 한 변 약 29px 미만의 막힘은 메워서 얇은 물건은 지나가게, 외곽선은 반경 10px쯤 둥글려 각진 턱에 걸리지 않게. 합격 검사는 원본 지도 기준). 입구 `entry`가 있으면 고양이를 입구에 세우고 시작 자리까지 걸어 들어오게 한다 (`PaintedRoomView.WalkIn` → `CatController.WalkIn`). 적 수는 한 화면짜리 4~6마리, 큰 방은 넓이의 제곱근에 비례. 밀밭(ST1)은 전투방 5 + 보스방이 모두 그려진 방 (2026-11-14). 좌표는 그림 가운데가 (0,0)인 유닛. 한 화면짜리(1920×1080)는 카메라 고정 (`CameraController.Frame`). 그려진 방에서는 `RoomArt`·`RoomDecor`를 부르지 않는다 — 곡선 벽·돌담 조각·자동 풍경·지형 얼룩은 그려진 방이 다 채워지면 은퇴
    - **돌담 조각** (2026-11-13, `StageArt.stoneWalls` 켬): 바깥 벽 그림은 띠가 아니라 `RoomWallPieces`가 조각(`StageArt.Set.wallPieces` ← `BG-ST*-WALL`, 없으면 벽 띠를 자른 임시 조각)을 외곽선 따라 세운다 — 사방 같은 높이, 발 높이로 정렬, 출구 근처는 비움. 판정은 여전히 `Art/Shape` 다각형. 방 안 덩어리(X)만 예전 띠 메시
    - **바깥 풍경** (2026-11-13): `StageArt.Set.scenery` 10장 (`BG-ST*-SCENERY`) → `RoomScenery.Scatter`가 곡선 방 둘레 바깥에 세움 (장식 전용, 정렬은 `YSort.OrderFor`). **방은 모두 y=0 줄에 둘 것** — `YSort`가 월드 y × 6을 ±90으로 자르므로 y가 ±15를 넘는 곳의 방은 앞뒤 정렬이 전부 같아진다. 파츠가 여러 장인 캐릭터(고양이)는 `SortingGroup`으로 한 덩어리로 정렬한다 — 파츠끼리의 순서가 다른 물체와 섞이지 않게
    - **바닥 지형 얼룩** (2026-11-13): `StageArt.Set.terrains` (3×3 + 꺾인 곳 4장, 스테이지마다 2종) → `RoomArt.PaintTerrain`이 전투방 바닥에 얼룩으로 (정렬 -1001, 그림만 — 판정 없음). 그림이 못 그리는 모양(한 칸 폭·대각선 접촉)은 `TerrainPiece`가 -1 → 메우거나 깎음. 양은 `StageArt.terrainCoverage`
    - **고정 장소** (2026-11-13): `StageArt.places` — 마을 단계의 `Room_Special` 안쪽 바닥(그림 타일 24×12칸)에 한 장 + 물건 5개. 물건 자리는 가져오기가 합성 그림(Assembly) − 바닥 그림 차이로 찾음, 기능 짝은 `BackgroundArtImporter.Places` 표(역할 book·greenhouse·pot·lantern·fountain·stall). `DungeonManager.SetupSpecial`이 `Spot(role)`·`Dress(role)`로 표식을 그 물건 자리·그림으로
    - 특수 방 물건(상자·가판대·샘물)은 `StageArt.chestClosed` 등 → `RewardMarker.SetArt`. 높은 윗벽은 `StageArt.tallWalls`(켬 — 벽의 밑선은 그대로, 위(방 바깥)로 솟음)
  - **분위기** (2026-11-13, 수치 `Resources/AtmosphereSettings.asset` · `06_FeelParameters.md` 16장): `Atmosphere.Apply`가 방에 들어갈 때 전역 조명(스테이지·장소 색)·문 빛·고정 장소 물건 빛·후처리(가장자리 어둡게)를 맞춤. **배경만 따로 물들이지 말 것** — 색 분위기는 전역 조명으로 (배경·캐릭터가 같이). 새 조명은 고양이 `Lamp`를 복제 (코드로 AddComponent한 Light2D는 정렬 레이어가 빌 수 있음)
    - 서 있는 그림을 새로 만들면 `BlobShadow.Ensure(오브젝트)`로 발밑 그림자 (고양이·적 `DirectionalSprite`·소품·마을 물건·표식 그림은 이미 붙음)
    - **고양이 충돌체는 둘** (2026-11-13): 몸(첫 번째 BoxCollider2D — 적 접촉·피격, `excludeLayers`로 Wall·Props 무시) + 발(두 번째 — Wall·Props에만 막힘). 벽 앞에 서면 몸이 벽 그림에 겹쳐 보이게. 적은 아직 몸 전체로 벽에 막힘

---

## 작업 워크플로우

1. 관련 기존 코드 파악 (상속 구조, 인터페이스)
2. 에디터 상태가 필요하면 **CLI로 직접 조사** (`get_scene_hierarchy` 등) — 추측하지 말 것
3. C# 스크립트 작성 / 수정
4. `recompile` → `console --level Error`로 검증, 에러 시 수정 반복 (최대 3회)
5. Inspector 연결·레이어·임포트 설정은 **CLI로 직접 수행**
6. 가능하면 `editor_play`로 실제 동작까지 검증 후 `editor_stop`
7. `save_scene` → `git diff` 확인 → 커밋 → push (유니티는 `master`, 문서는 `main`)
8. **사람이 판단해야 하는 것만** `Guides/`에 문서화
   - 예: 타일을 어디에 그릴지, 스프라이트를 어떤 걸 쓸지 같은 디자인 결정
   - 완료된 가이드는 `Guides/Done/`으로 이동
   - 형식: 체크박스(`[ ]`) + 단계별 설명

---

## 일일 루틴 (자동화)

매일 오전 9시(서울) 클라우드 자동 실행. 컴퓨터 꺼져있어도 동작.
결과 확인: `claude.ai/code/routines`

| 항목 | 내용 |
|------|------|
| 루틴 ID | `trig_01RUueN3etcTT1WNuSWwJCEN` |
| 작업 | 로그라이크 게임 리서치 → `Design/IdeaPool/` + `Design/References/` 업데이트 |
| 규칙 | `Design/00~07_*.md` 메인 파일은 건드리지 않음. IdeaPool만 업데이트 |
| 로컬 반영 | `git pull` |

### 파일 정리 규칙

- `Design/IdeaPool/` 루트 = 이번 달 파일. 월이 끝나면 `YYYY-MM/` 폴더로 아카이브
- 루틴이 `Design/References/` 루트에 게임 파일을 만들면 `Game/`으로 이동
- 위 두 가지 + 색인(`IdeaPool/README.md`·`BY_TOPIC.md`·`References/README.md`) 갱신은 `python Design/tidy.py` 한 번으로. `git pull` 뒤에 돌릴 것
- **아트 요청** (2026-11-13, 네 단계는 12-27): 프롬프트는 `Guides/art_requests.md`에 쓰고, `TODO_Art.md` "아트 요청 목록" 표에 한 줄 (번호 R#, '같이 바뀌는 게임 작업' 칸 포함). 사람이 '요청함' → '도착' 칸을 체크하면(또는 말하면) → 합격 기준을 재 봄 → 가져오기·연결 → '연결' 칸에 날짜·커밋, 프롬프트는 문서의 "끝난 요청" 표로 옮김
- 문서 쓰는 법(머리말·표시·끝난 일 옮기기)은 `Design/README.md`. 사람은 `문서_보기.bat`(`Design/docs_viewer.py`, 127.0.0.1:8765 — 저장하면 자동 갱신)로 읽는다 → 새 문서를 만들면 `docs_viewer.py`의 `NAV` 목록에도 한 줄
- **사람은 문서 보기 화면에서 체크 칸을 눌러 `[x]`로 바로 저장한다** (목록 `- [ ]`, 표 칸 맨 앞 `[ ]`). 작업 시작 때 `TODO.md`·`TODO_Art.md`에 새로 체크된 줄(`git diff`)이 있으면: 끝난 일 → `00_Implemented.md` 진행 기록으로 옮기고 지움 + `STATUS.md` 진행 수 갱신, 줄기 C "쌓인 확인"은 소감을 물어본 뒤 지움
- 같은 게임을 재리서치한 중복이 생길 수 있음 — 최신본을 메인으로 두고 구본은 `<details>`로 보존
