# 04. PrimeEngine → Three.js 개념 매핑 레퍼런스

> 구현·리뷰 중 "PE의 X는 웹에서 무엇인가"를 판단하는 고정 기준표.
> 여기 없는 대응을 새로 만들 경우 이 문서에 추가한 뒤 사용한다.

## 1. 코어 시스템

| PrimeEngine | Three.js/웹 구현 | 비고 |
|---|---|---|
| `Handle` / `MemoryPool` / `MemoryArena` | 일반 객체 참조 (GC) | 이식하지 않음. 풀링은 성능 문제가 실측될 때만 |
| `Component` + 클래스ID + `PE_REGISTER_EVENT_HANDLER` | `GameObject`가 보유한 컴포넌트 클래스의 `update(dt)` 훅 + `EventBus` 구독 | 리플렉션/클래스ID 체계 불요 |
| `Event` 파생 구조체 + 클래스ID | `EventBus`의 타입드 이벤트 (discriminated union / 타입 맵) | 이벤트명은 단일 타입 파일에 선언 |
| `EventQueueManager` "input"/"general" 큐 | InputManager가 도메인 이벤트 직발행. 순서 보장 필요 시 버스 내부 지연 큐 | 2단 큐 구조 단순화 |
| `GameContext` (서비스 로케이터) | `GameContext.ts` — scene/camera/bus/ui/physics 참조 주입 | UI 상태(btn* 필드)는 `UIState`로 분리 |
| `GameObjectManager` / `ClientGameObjectManagerAddon` | `Level.ts` + 각 팩토리/컨트롤러 | 전역 static 배열(tankSNarray) 금지 → id 조회 |
| 게임 스레드 + 드로우 스레드, RC 소유권 | 단일 스레드 rAF 루프 | `AcquireRenderContextOwnership` 등 개념 소멸 |
| `m_frameTime` (>10s → 0.1 방어) | `dt = Math.min(clock.getDelta(), 0.1)` | |
| `GlobalRegistry` (이벤트/컴포넌트 등록) | 불요 (모듈 import) | |

## 2. 씬·렌더링

| PrimeEngine | Three.js | 비고 |
|---|---|---|
| `RootSceneNode` | `THREE.Scene` | |
| `SceneNode` (`m_base` 로컬 행렬, `m_worldTransform`) | `Object3D` (`.position/.quaternion/.scale` → `.matrixWorld`) | `CALCULATE_TRANSFORMATIONS` = three 렌더 시 자동 |
| `Matrix4x4.moveForward/Right/Up`, `turnAboutAxis` | `Object3D.translateZ/X/Y`, `rotateOnWorldAxis` | PE의 N축=전방 관례 주의 (three는 -Z 전방) |
| `CameraSceneNode` + `CameraManager` | `PerspectiveCamera` + `CameraRig` | |
| `Light` (type 0/1/2, cbuffer) | `PointLight` / `DirectionalLight` / `SpotLight` | ambient 항은 `AmbientLight`/`HemisphereLight`로 근사 |
| `RootSceneNode::m_lights` 배열 | `LightFactory`가 관리하는 배열 | 생성 상한 가드 추가 |
| `Mesh` / `MeshInstance` / `MeshManager` | `BufferGeometry`+`Material` 공유 캐시, 다수 배치는 `InstancedMesh` | |
| `Skeleton` / `SkeletonInstance` / `DefaultAnimationSM` | 그룹 계층(파츠 리그) + `AnimationMixer` 또는 프로시저럴 | Maya 스켈레톤 비사용 |
| `TextMesh` / `TextSceneNode` (Overlay2D) | DOM 오버레이 텍스트 | 화면 고정 텍스트 전부 |
| `TextSceneNode` (InWorld) | 캔버스 텍스처 `Sprite` | 필요 시 |
| `DebugRenderer.createTextMesh` 풀(128) | `DebugHud`(DOM) — 풀링 불요 | 깜빡임 문제 원천 제거 |
| `DebugRenderer.createLineMesh`, `createRootLineMesh` | `LineSegments` + `BufferGeometry`(동적), `GridHelper`/`AxesHelper` | 충돌체 시각화에 사용 |
| `DrawList` 더블버퍼, `SH_DRAW`, `EffectManager` | `WebGLRenderer` 내부 | 이식하지 않음 |
| `.cgps/.fx` 셰이더, `PS_wrapper_*` | 표준 머티리얼. F8 시연만 `ShaderMaterial` | |
| `StdMesh_Diffuse_A_RGBIntensity_PS`의 노멀버퍼=RGB 트릭 | `BufferAttribute('color')` + `vertexColors` 또는 커스텀 `ShaderMaterial` | 원리 시연 1개 유지 (02 §4.6) |
| Z-only 패스 (그림자) | `renderer.shadowMap` + `castShadow/receiveShadow` | |
| `setClearColor(0.1,0.1,0.1)` | `renderer.setClearColor(0x1a1a1a)` | |

## 3. 입력·UI

| PrimeEngine | 웹 | 비고 |
|---|---|---|
| `DX9_KeyboardMouse` (`GetAsyncKeyState`) | `keydown/keyup` 상태맵 (`InputManager`) | 홀드 = 상태맵 폴링 |
| `Event_KEY_W_HELD` (+`m_move`) | `flyCamera` 이벤트 payload에 스케일 | 키보드/UI 버튼 동일 경로 유지 |
| `Event_MOUSE_LEFT_CLICK` + `g_cursorPos` | DOM `pointerdown` (UI), 씬 피킹은 `Raycaster` | |
| `IsCursorWithinBounds` (15px/글자 휴리스틱) | DOM 히트테스트 (브라우저 제공) | 휴리스틱 제거 |
| `GameContext`의 `btn*_toggle/rgb`, `toggleDebugInfo`, `text_rgb_*` | `UIState` 저장소 | UI 상태 단일 출처 |
| ImGui 패널 (RenderJob) | lil-gui (또는 자체 패널) | 색 피커=`addColor`, 숫자 입력, 읽기전용 표시 |
| `imgui_wasd` 브리지 변수 | 불요 — 버튼이 직접 `flyCamera` 이벤트 발행 | |
| 버튼 클릭당 미세 이동 (0.001/0.0001) | pointerdown~up 동안 연속 이동 | 개선 항목, 문서화 필수 |

## 4. 게임플레이·물리

| PrimeEngine | 웹 | 비고 |
|---|---|---|
| `SoldierNPCBehaviorSM` (IDLE/WAITING/PATROLLING) | `SoldierNPC.ts` 내 BehaviorSM 클래스 — 동일 enum | 전환 조건 보존 |
| `SoldierNPCMovementSM` (+static 포인터) | MovementSM 클래스, static 제거 → id/참조 주입 | `TARGET_REACHED` 이벤트 유지 |
| `SoldierNPCAnimationSM` | AnimationSM — idle/walk 클립 전환 | |
| `WayPoint` (.lua 배치) | `WayPoint.ts` + Level 데이터(JSON/코드) | |
| `createTank` ×6, `TankGameControls` | `Tank` 팩토리 ×6 + `TankController` | |
| `PhysicsComponent` (문서 스펙) | `SphereCollider` / `AABBCollider` | assignment4.md가 스펙 |
| `g_physicsManager` 배열 | `PhysicsSystem` 내부 배열 + `step(dt)` | |
| 구–AABB 판정 (최근접점 거리) | `colliders.ts` 동일 수식 + 단위 테스트 | |
| `EVENT_PHYSICS_START/END` | 파이프라인의 `physics.step(dt)` 단계 | |

## 5. 에셋·툴링

| PrimeEngine | 웹 | 비고 |
|---|---|---|
| Maya → 파이썬 익스포터 → `.mesha/.skela/.levela` | 코드 기반 프로시저럴 팩토리 (05 문서) | **Maya 전면 비사용** |
| `ccontrollvl0.x_level.levela` (레벨 기술) | `Level.ts` 배치 데이터 | 원본 배치를 근사 |
| pyclient/Lua 커맨드 (`CREATE_LIGHT` 등) | UI 버튼 → `LightFactory` (이미 마일스톤3이 이 방향) | 네트워크 계층 불요 |
| 폰트 아틀라스 `.dds` | 시스템 폰트(DOM), 캔버스 텍스처 | |
| premake/VS 빌드 | Vite | |
