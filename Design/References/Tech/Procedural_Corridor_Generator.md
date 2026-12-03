# Procedural Corridor Generator (절차적 복도 생성)

리서치 날짜: 2026-12-03

## 개요

로그라이크에서 "방 사이를 연결하는 복도"를 절차적으로 생성하는 기법.
Enter the Gungeon, Dead Cells, Hades처럼 각 방이 독립된 프리팹이지만 복도로 자연스럽게 연결되어야 할 때 사용.

OnionCat은 현재 고정된 출구 위치(D 글자로 방향 지정)를 사용하지만, 그려진 방(PaintedRoom)이나 비선형 맵 구조로 확장 시 복도 생성이 필요해질 수 있다.

---

## 복도 생성의 두 가지 접근

### 방식 A: 고정 출구 + 연결 타일
- 각 방에 사전 정의된 출구 위치 (북/남/동/서)
- 출구끼리 직선/L자형 복도로 연결
- **장점**: 단순, 충돌 없음, OnionCat 현재 구조와 호환
- **단점**: 복도 모양이 단조로움

### 방식 B: BSP(Binary Space Partitioning) 기반
- 전체 맵을 재귀적으로 분할 → 각 셀에 방 배치 → 형제 셀끼리 복도로 연결
- **장점**: 맵 전체가 연결됨을 수학적으로 보장
- **단점**: 구현 복잡, 방 모양이 직사각형으로 제한

### OnionCat에 맞는 선택
방식 A가 현재 `RoomLayout` + `DungeonManager.stagePlan` 구조와 자연스럽게 맞음.
단, 복도를 직선이 아닌 **L자형 or S자형**으로 만들면 단조로움 완화.

---

## Unity 구현 방법

### 1단계: 출구 위치 정의

```csharp
public enum ExitDirection { North, South, East, West }

[System.Serializable]
public struct RoomExit {
    public ExitDirection direction;
    public Vector2Int tilePosition;  // 방 로컬 좌표
}
```

### 2단계: L자형 복도 경로 계산

```csharp
public static List<Vector2Int> GetCorridorPath(Vector2Int from, Vector2Int to) {
    var path = new List<Vector2Int>();
    
    // 항상 수평 먼저, 그다음 수직 (L자형)
    // 원하는 경우 수직 먼저로 변경하거나 50% 확률로 선택
    bool horizontalFirst = Random.value > 0.5f;
    
    Vector2Int current = from;
    
    if (horizontalFirst) {
        while (current.x != to.x) {
            current.x += (to.x > current.x) ? 1 : -1;
            path.Add(current);
        }
        while (current.y != to.y) {
            current.y += (to.y > current.y) ? 1 : -1;
            path.Add(current);
        }
    } else {
        while (current.y != to.y) {
            current.y += (to.y > current.y) ? 1 : -1;
            path.Add(current);
        }
        while (current.x != to.x) {
            current.x += (to.x > current.x) ? 1 : -1;
            path.Add(current);
        }
    }
    return path;
}
```

### 3단계: 복도 타일 배치

```csharp
// 복도 경로에 따라 Tilemap에 바닥 타일 배치
void PlaceCorridor(List<Vector2Int> path, Tilemap floorTilemap, TileBase floorTile) {
    foreach (var pos in path) {
        floorTilemap.SetTile(new Vector3Int(pos.x, pos.y, 0), floorTile);
    }
}
```

### 4단계: 복도 너비 처리
1타일짜리 복도는 너무 좁음. 보통 3타일 폭 사용:

```csharp
void PlaceWideCorridor(List<Vector2Int> path, Tilemap tilemap, TileBase tile, int width = 1) {
    foreach (var pos in path) {
        for (int dx = -width; dx <= width; dx++) {
            for (int dy = -width; dy <= width; dy++) {
                tilemap.SetTile(new Vector3Int(pos.x + dx, pos.y + dy, 0), tile);
            }
        }
    }
}
```

### 5단계: 출구 문 배치
복도와 방이 만나는 지점에 문(Door) 오브젝트 배치:

```csharp
void PlaceDoors(Vector2Int fromExit, Vector2Int toExit, Transform parent) {
    // 방 출구 위치에 Door 프리팹 Instantiate
    var door1 = PoolManager.Spawn("Door", WorldPosition(fromExit), Quaternion.identity);
    var door2 = PoolManager.Spawn("Door", WorldPosition(toExit), Quaternion.identity);
    
    // 두 문이 서로를 알도록 연결 (한쪽 열리면 다른 쪽도 열림)
    door1.GetComponent<Door>().linkedDoor = door2.GetComponent<Door>();
    door2.GetComponent<Door>().linkedDoor = door1.GetComponent<Door>();
}
```

---

## 고급 기법: Wave Function Collapse(WFC) 복도

WFC를 사용하면 "자연스럽게 굽은" 복도를 생성 가능:
- 타일 집합(직선/꺾임/T자/+자)을 정의
- 연결 가능한 타일 조합 규칙 설정
- WFC가 규칙에 맞는 복도 패턴 자동 선택

OnionCat 규모에서는 과하므로 추천하지 않음. `WFC_Procedural_Room_Interior.md` 참고.

---

## OnionCat 적용 포인트

### 현재 구조와의 관계
OnionCat은 현재 "방들이 씬 내에서 순서대로 활성화되는" 구조 (`DungeonManager.stagePlan`).
실제 복도가 없이 방 전환이 순간이동 방식.

**복도가 필요한 경우**:
1. 그려진 방(PaintedRoom)이 모두 채워진 후 맵 화면(MapScreen)이 비선형 경로를 보여줄 때
2. 방과 방 사이를 짧게 걸어가는 연출이 필요할 때

**복도가 필요 없는 경우**:
1. 현재처럼 방 전환 시 페이드 아웃/인으로 처리할 때
2. 그려진 방이 입장 연출(WalkIn)을 갖고 있어 복도 대신 입구 연출로 충분할 때

### 현실적 추천
OnionCat의 현재 아키텍처에서는 **복도 생성보다 입구 연출(WalkIn)** 이 더 효과적.
`PaintedRoomView.WalkIn` → `CatController.WalkIn` 패턴을 더 발전시켜 복도처럼 느끼게 하는 편이 구현 비용 대비 효과가 높음.

만약 나중에 비선형 맵(오버월드)을 도입한다면:
- 고정 경로 맵(`StoryRoute`)에서는 L자형 복도만으로 충분
- 오픈 월드식 맵에서는 BSP 복도가 필요

### 복도 없이 연속감 만들기
```csharp
// 방 전환 시 카메라를 슬라이드하면 복도 느낌 연출 가능
// CameraController.PanTo(nextRoom.transform.position, duration: 0.5f)
// 실제 복도 타일 없이도 "이동하는 느낌"을 줌
```

---

## 참고 링크

- 절차적 던전 생성 튜토리얼 (Godot, 개념은 동일): https://www.redblobgames.com/articles/procedural-dungeon/
- BSP 던전 생성 상세 (roguebasin.com): http://www.roguebasin.com/index.php/Basic_BSP_Dungeon_generation
- Unity Tilemap으로 절차적 맵 생성: https://docs.unity3d.com/Manual/tilemaps/work-with-tilemaps/procedural-tilemaps.html
- WFC 복도 생성 예제 (Marian42): https://github.com/marian42/wavefunctioncollapse
- 복도 생성 패턴 비교: https://www.gamedeveloper.com/design/dungeon-corridor-generation-techniques
