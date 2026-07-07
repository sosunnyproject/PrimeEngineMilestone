# 01. PrimeEngine 아키텍처 분석

> 이 문서는 본 저장소(`PEWorkspace/`)의 PrimeEngine(USC CSCI 522 교육용 C++ 게임 엔진, Windows/DirectX9 기반)의 클래스 구조, 구성, 로직과
> 마일스톤 과제로 추가 구현된 커스텀 기능을 분석한 것이다.
> Three.js 재구현(→ `02-threejs-migration-plan.md`)의 근거 자료가 된다.

---

## 1. 전체 구성

```
PEWorkspace/
├── Code/
│   ├── PrimeEngine/          # 엔진 코어
│   │   ├── MemoryManagement/ # Handle, MemoryPool (핸들 기반 메모리)
│   │   ├── Events/           # Component, Event, EventQueue, 표준 이벤트 정의
│   │   ├── Game/             # GameContext, ClientGame/ServerGame, GlobalRegistry
│   │   ├── GameObjectModel/  # GameObjectManager, DefaultGameControls(입력→게임 이벤트 변환)
│   │   ├── Scene/            # SceneNode 계열(그래프), Camera, Light, Mesh, TextMesh, DebugRenderer, DrawList
│   │   ├── Render/           # D3D9/D3D11/GL 렌더러, ShaderActions
│   │   ├── APIAbstraction/   # 플랫폼/그래픽 API 추상화(DX9, DX11, OGL, 입력, 타이머, GPU버퍼)
│   │   ├── Geometry/         # CPU측 버퍼(MeshCPU, PositionBufferCPU, NormalBufferCPU, SkeletonCPU …)
│   │   ├── Lua/              # LuaEnvironment — 에셋/오브젝트 생성 커맨드 처리
│   │   ├── Networking/       # 클라이언트/서버 네트워크, Lua 커맨드 서버
│   │   ├── GameThreadJob.cpp # 게임 스레드 메인 루프 (프레임 1회 실행)
│   │   ├── RenderJob.cpp     # 드로우(렌더) 스레드 루프 + ImGui 메뉴(커스텀)
│   │   └── Import/imgui/     # (커스텀) Dear ImGui 라이브러리 + DX9/Win32 백엔드
│   ├── CharacterControl/     # 게임플레이 레이어 (엔진 사용 예제 게임)
│   │   ├── ClientCharacterControlGame.cpp  # 게임 초기화(엔트리)
│   │   ├── ClientGameObjectManagerAddon.*  # 탱크/솔저/우주선 생성, WayPoint 관리
│   │   ├── Characters/       # SoldierNPC + Behavior/Movement/Animation 상태머신
│   │   ├── Tank/             # ClientTank, TankGameControls
│   │   └── WayPoint.*        # 웨이포인트(순찰 경로)
│   └── lua_dist, luasocket_dist, glues …  # 서드파티
├── AssetsOut/                # Maya→파이프라인 산출 에셋(.levela, .mesha, .skela, 텍스처, .cgps 셰이더)
│   └── Default/GPUPrograms/  # 셰이더 소스 (커스텀 수정 포함)
└── Tools/                    # premake 빌드, pyclient(파이썬 원격 커맨드 클라이언트)
```

- **플랫폼**: Win32 + DirectX9 (premake로 vs2022 솔루션 생성). DX11/OGL/iOS 추상화 코드도 존재.
- **스레딩**: 게임 스레드 + 드로우 스레드 2개가 락/CV로 동기화(`PYENGINE_2_0_MULTI_THREADED`).
- **에셋 파이프라인**: Maya → 파이썬 익스포터 → `AssetsOut/`의 텍스트 기반 버퍼 파일(.mesha/.skela/.levela) → 런타임 로드.
  pyclient(루아 소켓)로 실행 중 엔진에 `CREATE_LIGHT`/`CREATE_MESH` 등의 커맨드를 원격 전송할 수 있다.

## 2. 핵심 서브시스템

### 2.1 메모리: Handle / MemoryPool
- 모든 엔진 오브젝트는 `new(Handle("이름", size)) T(...)` 형태로 **이름 있는 메모리 풀**에서 placement-new로 생성된다.
- `Handle`은 포인터 대신 쓰는 간접 참조로, `h.getObject<T>()`로 실제 객체를 얻는다. (조각모음/재배치를 염두에 둔 설계)
- `PE::MemoryArena`로 클라이언트/서버 아레나를 구분.
- **알려진 버그**: `MemoryPool.h`의 `freeBlock()`에서 nullptr 역참조 크래시가 있어, 커스텀 기능(버튼 라이트 생성)에서는 이벤트 큐를 우회하고 핸들러를 직접 호출하는 워크어라운드를 썼다(§3.4).

### 2.2 Component / Event 시스템
- 기반 클래스 `PE::Components::Component`. 매크로 `PE_DECLARE_CLASS` / `PE_IMPLEMENT_CLASS1(자식, 부모)`로 클래스 ID 체계를 만든다.
- 이벤트는 `PE::Events::Event` 파생 구조체이며 역시 클래스 ID를 갖는다 (`Event_UPDATE`, `Event_FLY_CAMERA` 등).
- 컴포넌트는 `addDefaultComponents()`에서 `PE_REGISTER_EVENT_HANDLER(Event_X, Class::do_X)`로 핸들러를 등록하고,
  `handleEvent(pEvt)`가 클래스 ID로 디스패치한다. 컴포넌트는 트리를 이루며 이벤트가 자식으로 전파된다.
- `EventQueueManager`가 이름 있는 큐를 관리: **"input"** 큐(OS 입력 이벤트), **"general"** 큐(게임 이벤트).

### 2.3 GameContext — 서비스 로케이터
`Code/PrimeEngine/Game/Common/GameContext.h`
- 엔진 전역 접근점: `getGameObjectManager()`, `getLuaEnvironment()`, `getGPUScreen()`(IRenderer), `getMeshManager()`, `getNetworkManager()`, `getDefaultGameControls()` 등.
- `m_pGameSpecificContext`로 게임측 컨텍스트(`CharacterControlContext`)를 확장.
- **커스텀 확장(마일스톤)**: UI 상태가 여기에 전역으로 추가됨 —
  `m_button`(카메라 이동 상태 표시), `imgui_wasd`(ImGui 버튼→키 입력 브리지), `text_rgb_1~3`(텍스트 색),
  `g_cursorPos`(마우스 클릭 좌표), `toggleDebugInfo`, `btnTank1~3_toggle/rgb`, `btnSol1_toggle/rgb`, `btnCam_toggle/rgb`, `btnLight_toggle/rgb`.

### 2.4 게임 루프 (GameThreadJob.cpp — `ClientGame::runGameFrame()`)
프레임당 이벤트 발행 순서가 엔진의 심장이다:

1. `Application::processOSEventsIntoGlobalEventQueue()` — OS 입력을 "input" 큐로.
2. "general" 큐에 순서대로 push: `Event_PHYSICS_START` → `Event_UPDATE` → `Event_SCENE_GRAPH_UPDATE` → `Event_CALCULATE_TRANSFORMATIONS`.
3. 큐를 비우며 디스패치:
   - `UPDATE` → `GameObjectManager`(및 자식 컴포넌트 전체: DefaultGameControls, 게임플레이 SM들).
   - `CALCULATE_TRANSFORMATIONS` → 루트 씬노드가 월드 행렬 계산. 이어서 `PRE_GATHER_DRAWCALLS`, `GATHER_DRAWCALLS_Z_ONLY`(섀도우 캐스터 라이트 시점), `GATHER_DRAWCALLS`(카메라 시점, First/Last 순서 2패스), `PHYSICS_END`를 push.
   - `GATHER_DRAWCALLS` 처리 시 `DrawList`를 리셋하고 씬 트리를 순회해 드로우콜을 수집한 뒤, **렌더 컨텍스트 소유권을 획득**(`AcquireRenderContextOwnership(mask)`)하고 `Event_PRE_RENDER_needsRC`를 돌린다. 이 구간에서 디버그 텍스트/버튼 UI를 매 프레임 생성한다(§3.2). 끝나면 `DrawList::swap()` 후 드로우 스레드를 깨운다.
   - `FLY_CAMERA` / `ROTATE_CAMERA` → 활성 카메라 씬노드의 `m_base` 행렬을 직접 이동/회전.
4. 프레임 시간 측정(`m_frameTime`) 및 통계 갱신.

### 2.5 씬 그래프 (Code/PrimeEngine/Scene/)
| 클래스 | 역할 |
|---|---|
| `SceneNode` | 트리 노드. `m_base`(로컬 4x4 행렬), `m_worldTransform`(월드 행렬). `CALCULATE_TRANSFORMATIONS`에서 부모→자식 곱. |
| `RootSceneNode` | 싱글턴 루트. `m_lights` 배열(라이트 핸들 목록) 보유. |
| `CameraSceneNode`, `Camera`, `CameraManager` | 뷰/프로젝션 행렬 계산, 활성 카메라 관리. |
| `Light` | 위치/방향(u,v,n) + ambient/diffuse/specular/attenuation/spotPower/range/type(0 점,1 방향,2 스팟) cbuffer. |
| `Mesh`, `MeshInstance`, `MeshManager` | 에셋 버퍼로부터 GPU 메시 로드, 인스턴스 공유. |
| `Skeleton`, `SkeletonInstance`, `DefaultAnimationSM` | 스켈레탈 애니메이션(.skela/.animseta) 재생. |
| `TextMesh`, `TextSceneNode` | 폰트 아틀라스 기반 텍스트 렌더. 오버레이2D/월드 배치. (커스텀 확장 §3.2·3.3) |
| `DebugRenderer` | 싱글턴. 텍스트 노드 풀(128개)과 라인 메시 풀로 디버그 텍스트/선을 매 프레임 그림. |
| `DrawList` | 수집된 드로우콜 목록. 게임/드로우 스레드 간 더블 버퍼(`swap()`). |
| `SH_DRAW`, `EffectManager` | 셰이더 테크닉 바인딩과 드로우 실행. |

### 2.6 렌더링
- `IRenderer`(GameContext의 GPUScreen) 아래 DX9/DX11/OGL 구현. 셰이더는 `AssetsOut/Default/GPUPrograms/*.cgps/.fx` (HLSL/CG 계열, `PS_wrapper_*` 매크로로 API 추상화).
- `RenderJob.cpp`의 드로우 스레드가 `DrawList`를 소비해 렌더. **커스텀**: 이 파일에 ImGui 프레임 시작/렌더와 커스텀 메뉴가 추가됨(§3.1).

### 2.7 게임플레이 레이어 (CharacterControl)
- `ClientCharacterControlGame::initGame()`: 배경색 지정 → `DefaultGameControls` 생성 → `ClientGameObjectManagerAddon` 생성 → **탱크 6대 생성**(`createTank`) → TankGameControls/SpaceShipControls(비활성) 등록.
- `ClientGameObjectManagerAddon`: `createTank/createSoldierNPC/createSpaceShip`, `WayPoint` 관리. 레벨 `.levela` 로드 이벤트 처리.
  **커스텀**: `static std::vector<SceneNode*> tankSNarray` — UI 버튼에서 탱크 씬노드에 직접 접근하기 위한 전역 배열.
- `SoldierNPC`: 컴포넌트 3개의 상태머신 조합 —
  - `SoldierNPCBehaviorSM`: IDLE / WAITING_FOR_WAYPOINT / PATROLLING_WAYPOINTS. 웨이포인트를 찾아 MovementSM에 목표 전달.
  - `SoldierNPCMovementSM`: 목표 지점으로 회전+이동, 도달 시 `TARGET_REACHED` 이벤트. **커스텀**: `static m_soldier_movement_sm` 포인터로 외부(UI/ImGui)에서 솔저 위치 접근.
  - `SoldierNPCAnimationSM`: 이동 상태에 맞는 애니메이션(idle/walk) 재생.
- 레벨: `AssetsOut/CharacterControl/Levels/ccontrollvl0.x_level.levela` — 평면, 나무, 가로등(스팟/포인트 라이트), 자동차, 도로 표지판 등 + `Basic/Levels/lightingtest` 등.

### 2.8 Lua / 네트워킹
- `LuaEnvironment` + luasocket 기반 커맨드 서버. pyclient(파이썬 GUI)에서 루아 스크립트를 보내 `Event_CREATE_LIGHT`, `Event_CREATE_MESH`, `Event_CREATE_SKELETON`, `Event_CREATE_ANIM_SET` 등을 생성 → `GameObjectManager::do_CREATE_*`가 처리하고, 생성된 핸들을 루아 게임오브젝트 테이블(peuuid 키)에 저장한다.
- 마일스톤 작업의 상당 부분이 "**이 Lua/pyclient 경로를 우회**하고 엔진 내 UI 버튼으로 같은 일을 하기"였다(§3.4).

## 3. 커스텀 구현 기능 (마일스톤/과제)

커밋 히스토리(`b0952df`…`5355125`)와 `milestone2.txt`, `milestone3.md`, `assignment4.md`(블로그 내용과 동일)에 근거한다.

### 3.1 Dear ImGui 통합 (마일스톤 1)
- `Code/PrimeEngine/Import/imgui/` + DX9/Win32 백엔드 추가. `WinApplication.cpp`에서 초기화/WndProc 연결, `RenderJob.cpp`에서 매 프레임 `ImGui_ImplDX9_NewFrame()`→메뉴 구성→렌더.
- "Prime Engine" 패널 구성 (`RenderJob.cpp:146` 부근):
  - **Camera Movement**: FORWARD/LEFT/BACK/RIGHT/STOP 버튼 → `ctx.imgui_wasd` 값(1~4) 설정. `DX9_KeyboardMouse.cpp`가 `GetAsyncKeyState('W')` **또는** `imgui_wasd` 값으로 `Event_KEY_*_HELD`를 발행 — UI 버튼과 키보드가 같은 경로로 수렴.
  - **Camera Position** 실시간 표시, **Mouse** 위치/델타/버튼 상태 표시.
  - **Text Color RGB**: `ColorEdit4` 색상 피커 → `ctx.text_rgb_1~3` → 오버레이 텍스트 색 실시간 변경.
  - **Soldier Position**: `SoldierNPCMovementSM::m_soldier_movement_sm`(static)을 통해 솔저 씬노드 위치를 숫자 입력으로 직접 수정.

### 3.2 엔진 자체 UI 버튼 시스템 (마일스톤 2–3, ImGui 미사용)
DirectX API + 기존 TextMesh 렌더러만으로 만든 클릭 가능한 텍스트 버튼.

- **입력 캡처**: `DX9_KeyboardMouse.cpp` — `GetAsyncKeyState(VK_LBUTTON)` + `GetCursorPos`/`ScreenToClient`로 클라이언트 좌표를 얻어 `GameContext::g_cursorPos`에 저장하고 `Event_MOUSE_LEFT_CLICK`(신규 이벤트, `StandardKeyboardEvents.h`)을 input 큐에 발행.
- **버튼 렌더**: `GameThreadJob.cpp`의 PRE_RENDER 구간에서 `DebugRenderer::createTextMesh(str, …, rgb, uiName)`으로 매 프레임 라벨 버튼 생성.
  버튼 목록: `TOGGLE_DEBUG_INFO`, `CAMERA_BUTTONS`(CAM)+`CAMERA_FWD/LEFT/BACK/RIGHT`, `TANK1~3_BUTTONS`+`TANK1_LEFT/RIGHT/UP/DOWN`(서브메뉴 공유), `SOLDIER1_BUTTONS`+`SOLDIER1_*`, `LIGHT_BUTTONS`+`POINT/DIR/SPOT_LIGHT`, `TEXT1_RED/GREEN/BLUE`.
  토글 상태에 따라 버튼 색(`btn*_rgb`)이 바뀌고 서브메뉴가 보이거나 숨는다.
- **좌표 확보를 위한 TextSceneNode 확장** (`TextSceneNode.h`): `g_pos2D`(화면 px 위치), `m_uiName[256]`(버튼 식별자), `m_strLen`, `m_rgb` 추가. `DebugRenderer`에 `static std::vector<TextSceneNode*> m_textSceneNodes`로 전체 노드 노출. 텍스트 노드 풀은 64→**128**로 증설(깜빡임 버그 해결).
- **히트 테스트/액션**: `DefaultGameControls::handleMouseDebugInputEvents()` — 클릭 시 모든 텍스트 노드를 순회하며
  `IsCursorWithinBounds`: `x ∈ [pos.x, pos.x + 15px × 글자수]`, `y ∈ [pos.y, pos.y + 30px]` (글자폭 15px 휴리스틱)로 판정.
  - 토글 버튼: `btn*_toggle`/`btn*_rgb` 플립.
  - 탱크/솔저 이동 버튼: `tankSNarray[i]->m_base` 또는 솔저 씬노드의 `m_base`에서 위치를 읽어 ±0.001(솔저는 ±0.0001) 이동 후 `setPos` — **런타임에 게임오브젝트를 직접 이동시키는 기능은 원본 엔진에 없던 것**.
  - 카메라 버튼: `Event_KEY_*_HELD`를 **m_move=0.01**로 합성해 input 큐에 재주입(키보드 경로 재사용). `m_button`에 상태 저장 → 화면에 "Move Forward" 등 표시.
  - 텍스트 색 버튼: `text_rgb_1`을 R/G/B로 변경.
  - 라이트 버튼: `GameObjectManager::button_CREATE_LIGHT(type)` 호출(§3.4). `*ClickedOnce` 플래그로 1회만.

### 3.3 텍스트 색상 셰이더 (마일스톤 1–2)
- `TextMesh::loadFromString_needsRC(str, tech, mask, rgb)` — 글리프 쿼드의 **NormalBufferCPU에 정점당 RGB 값**을 채워 넣음(노멀 채널을 색상 채널로 전용).
- 셰이더 `StdMesh_Diffuse_A_RGBIntensity_PS.cgps` 수정: `pIn.iNormalW`를 색으로 사용, 폰트 텍스처와 합성해 글자만(배경 제외) 착색, 알파 계산 후 `clip()`으로 배경 제거.
- 결과: 오버레이 텍스트를 개별 문자열 단위로 실시간 색 변경 가능(버튼 하이라이트, 색상 피커 연동).

### 3.4 Lua 우회 런타임 라이트 생성 (마일스톤 3)
`GameObjectManager.cpp`
- `button_CREATE_LIGHT(float type)`: `Event_CREATE_LIGHT`를 코드에서 직접 구성 —
  고정 위치 `(9.62, 2.9, -0.9)`, 타입별 색 프리셋(**0 점광=빨강, 1 방향광=초록, 2 스팟=파랑(ambient)**), att `(0.03,0.05,0.03)`, range 50.
  `m_sentByLua=false` 플래그(신규, `StandardEvents.h`)로 `do_CREATE_LIGHT` 내부의 루아 테이블/peuuid 로직을 전부 건너뜀.
  이벤트를 큐에 넣으면 MemoryPool 크래시가 나서 **`do_CREATE_LIGHT(pEvt)`를 직접 호출하고 핸들을 수동 release**하는 워크어라운드 적용.
- `do_CREATE_LIGHT`: `Light`를 생성해 `RootSceneNode::m_lights`와 씬 트리에 등록. (`m_sentByLua`일 때만 루아 테이블 저장)
- `button_CREATE_SKELETON`/`button_CREATE_TANKS`: 같은 방식의 시도. 스켈레톤은 Maya/루아 리소스 의존이 커서 미완(코드에 "error" 주석).

### 3.5 키보드/카메라 개선
- `Event_KEY_A/S/D/W_HELD`에 `float m_move` 필드 추가 — 키 누름(1.0)과 UI 버튼(0.01)의 이동량을 분리.
- `Debug_Fly_Speed(4.0)×m_frameTime` 기반 프레임 독립 카메라 비행, 화살표 키 회전(`Event_ROTATE_CAMERA`).
- 카메라 이동 방향("Move Forward/Left/…")을 오버레이 텍스트로 실시간 표시.

### 3.6 물리 충돌 (Assignment 4 — **문서로만 존재**)
`assignment4.md`에 기술되어 있으나 **이 저장소의 코드에는 커밋되어 있지 않음** (`PhysicsComponent`/`PhysicsManager` grep 결과 없음). 재구현 시 문서 스펙을 따른다:
- `PhysicsComponent`(구/박스 콜라이더), `SceneNode::m_physicsComponent`, 전역 `g_physicsManager` 배열.
- 정적 메시(자동차): 로드 시 `MeshCPU`/`PositionBufferCPU`에서 min/max 정점 저장 → AABB.
- 솔저: 반경 기반 구 콜라이더, 매 UPDATE에 월드 위치(+y 1.0) 갱신, `DebugRenderer::createLineMesh`로 바운딩 구 시각화.
- 매 프레임: 중력 적용 + 구–AABB 거리 판정(클램프 최근접점–구 중심 거리 < 반지름)으로 충돌 처리.

## 4. 재구현 시 유의할 특이점·기술 부채

이식 대상이 아니라 "교훈"으로 옮겨야 할 부분:

1. **UI 상태의 전역화** — 버튼 토글/색이 전부 `GameContext`에 평면적으로 들어 있음. 웹 구현에서는 UI 상태 저장소로 분리할 것.
2. **매 프레임 텍스트 노드 재생성** — 풀 고갈 시 깜빡임(64→128 증설로 회피). 웹에서는 재사용 가능한 UI 레이어(HTML/CSS)로 대체.
3. **글자폭 15px 휴리스틱 히트 테스트** — 해상도/폰트 의존적. 웹에서는 DOM 이벤트가 해결.
4. **버튼 1회 클릭 제한**(`*ClickedOnce`), **하드코딩 라이트 위치/색**, **TANK1_* 서브버튼을 탱크 3대가 공유**(토글된 탱크에 동일 적용) — 명세로 승격해 개선 여지 표기.
5. **이벤트 큐 메모리 버그 워크어라운드**(직접 호출) — 웹 이벤트 버스에서는 불필요.
6. **이동량 상수 비대칭**(탱크 0.001, 솔저 0.0001) — 클릭당 이동이 매우 작음. 웹에서는 누르고 있는 동안 연속 이동으로 개선 권장.
7. **물리 코드 부재** — assignment4는 문서 스펙 기준으로 구현.

## 5. 기능 인벤토리 (재구현 범위의 원천)

| # | 기능 | 원본 위치 | 근거 |
|---|---|---|---|
| F1 | 씬 그래프 + 카메라 WASD/화살표 비행 | GameThreadJob, DefaultGameControls, CameraSceneNode | 원본 엔진 |
| F2 | 레벨(평면·나무·가로등·자동차) 로드 | ccontrollvl0.x_level.levela | 원본 엔진 |
| F3 | 탱크 6대 생성/웨이포인트, 솔저 NPC 3-SM 순찰 | ClientGameObjectManagerAddon, Characters/ | 원본 엔진 |
| F4 | 오버레이 디버그 텍스트(FPS, 스레드 타이밍 등) | DebugRenderer, GameThreadJob | 원본+커스텀 |
| F5 | ImGui 패널(카메라 버튼, 위치 표시, 색 피커, 솔저 위치 입력) | RenderJob, Import/imgui | 마일스톤1 |
| F6 | 텍스트 버튼 UI(토글/서브메뉴/버튼 색 변화) | GameThreadJob, DefaultGameControls, TextSceneNode | 마일스톤2·3 |
| F7 | 마우스 클릭 히트테스트 → 탱크/솔저/카메라 조작 | DefaultGameControls | 마일스톤2·3 |
| F8 | 텍스트 개별 색상(노멀버퍼→셰이더) | TextMesh, StdMesh_Diffuse_A_RGBIntensity_PS | 마일스톤1·2 |
| F9 | 버튼으로 점/방향/스팟 라이트 생성(Lua 우회) | GameObjectManager | 마일스톤3 |
| F10 | 디버그 정보 토글 표시/숨김 | GameThreadJob, DefaultGameControls | 마일스톤2·3 |
| F11 | 구–AABB 물리 충돌 + 중력 + 바운딩 구 시각화 | (문서: assignment4.md) | 과제4 |
