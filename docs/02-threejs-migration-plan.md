# 02. Three.js 재구현 플랜

> **목표**: `docs/01-engine-analysis.md`에서 분석한 PrimeEngine과 마일스톤 커스텀 기능(F1~F11)을
> Three.js 기반 웹 애플리케이션으로 재구현한다.
> 모델/메시는 Maya 에셋을 쓰지 않고, Three.js에 어울리는 **로우폴리(low-poly) 프로시저럴 모델**로 새로 제작한다
> (→ `05-lowpoly-asset-guide.md`).

---

## 1. 비전과 원칙

- **결과물**: 브라우저에서 바로 실행되는 데모. 카메라를 날아다니고, 화면 위 버튼 UI로 탱크/솔저를 움직이고,
  라이트를 생성하고, 텍스트 색을 바꾸고, 솔저가 웨이포인트를 순찰하며 자동차와 충돌하는 —
  원본 마일스톤 데모의 **기능 패리티**를 웹에서 재현.
- **정신은 유지, 구현은 관용적으로(idiomatic)**: PE의 Component/Event 구조와 프레임 파이프라인 개념은 살리되,
  Handle 메모리 풀·듀얼 스레드·Lua 커맨드 서버처럼 웹에 맞지 않는 층은 웹 표준 메커니즘으로 대체한다.
  대응 관계는 `04-pe-to-threejs-mapping.md`에 고정한다.
- **개선은 명시적으로**: 원본의 기술 부채(01 문서 §4)는 그대로 이식하지 않고 개선하되, 어떤 것을 바꿨는지 문서에 남긴다.
- **검증 가능한 단계**: 각 Phase는 "브라우저에서 눈으로 확인 가능한 수용 기준"을 갖는다. 리뷰는 `03-code-review-guidelines.md`를 따른다.

## 2. 기술 스택

| 영역 | 선택 | 이유 |
|---|---|---|
| 렌더링 | **three.js** (최신 안정판, npm 고정 버전) | 목표 요구사항 |
| 언어 | **TypeScript** (strict) | 모델 생성 코드의 리뷰 가능성·타입 안전 |
| 빌드/개발 서버 | **Vite** | 표준적, GitHub Pages 배포 용이 |
| UI(버튼/메뉴) | **HTML/CSS 오버레이(DOM)** + 상태 저장소 | PE 텍스트 버튼의 역할을 웹 네이티브로. 히트테스트 휴리스틱 제거 |
| 디버그 패널(ImGui 대응) | **lil-gui** 또는 자체 미니 패널 | ImGui 패널(F5)의 색 피커·숫자 입력·읽기 전용 표시 대응 |
| 3D 내 텍스트 | 캔버스 텍스처 `Sprite`(월드) / DOM(오버레이) | TextMesh 대응. 폰트 아틀라스 재구현 불필요 |
| 물리 | **자체 구현** (구–AABB, 중력) | assignment4 스펙이 단순하므로 라이브러리 불필요. 학습 목적 보존 |
| 애니메이션 | three.js `AnimationMixer` + 프로시저럴 관절(그룹 계층) | Maya 스켈레톤 없이 로우폴리 파츠 애니메이션 |
| 테스트 | **Vitest** (수학/물리/상태머신 단위 테스트) | 리뷰 게이트에 필요 |
| 배포 | GitHub Pages (Actions) | 웹 공개 목표 |

## 3. 디렉토리 구조 (신규 `web/`)

```
web/
├── index.html
├── package.json / tsconfig.json / vite.config.ts
├── src/
│   ├── main.ts                 # 부트스트랩 (엔진 생성, 씬 로드, 루프 시작)
│   ├── core/
│   │   ├── Engine.ts           # rAF 루프, 프레임 파이프라인(update→sceneUpdate→physics→render)
│   │   ├── EventBus.ts         # 타입드 이벤트 버스 (PE EventQueue 대응)
│   │   ├── GameContext.ts      # 서비스 접근점 (scene, camera, bus, ui, physics…)
│   │   └── GameObject.ts       # 컴포넌트 보유 엔티티 (PE Component 트리의 경량 대응)
│   ├── input/
│   │   └── InputManager.ts     # 키보드(WASD/화살표)·마우스 → 게임 이벤트 변환 (DefaultGameControls 대응)
│   ├── scene/
│   │   ├── CameraRig.ts        # 비행 카메라 (FLY_CAMERA/ROTATE_CAMERA 대응)
│   │   ├── LightFactory.ts     # 점/방향/스팟 라이트 생성 (button_CREATE_LIGHT 대응)
│   │   └── Level.ts            # 레벨 구성: 지면, 나무, 가로등, 자동차, 웨이포인트 배치
│   ├── assets/                 # 로우폴리 프로시저럴 모델 팩토리 (05 문서 규격)
│   │   ├── palette.ts
│   │   ├── Tank.ts / Soldier.ts / Car.ts / Tree.ts / StreetLamp.ts / Ground.ts
│   ├── gameplay/
│   │   ├── SoldierNPC.ts       # Behavior/Movement/Animation 3-상태머신 이식
│   │   ├── TankController.ts
│   │   └── WayPoint.ts
│   ├── physics/
│   │   ├── PhysicsSystem.ts    # g_physicsManager 대응 (컴포넌트 배열 + step)
│   │   ├── colliders.ts        # SphereCollider, AABBCollider, 구–AABB 판정
│   │   └── debug.ts            # 바운딩 구/박스 와이어프레임 시각화
│   ├── ui/
│   │   ├── UIState.ts          # 토글/색상 상태 저장소 (GameContext의 btn* 필드 대체)
│   │   ├── ButtonOverlay.ts    # 텍스트 버튼 UI (F6·F7): CAM/TANK/SOLDIER/LIGHTS/TEXT색/디버그 토글
│   │   └── DebugHud.ts         # FPS·카메라 위치·이동 상태 표시 + lil-gui 패널 (F4·F5)
│   └── utils/                  # 수학 헬퍼 등
└── tests/                      # Vitest (physics, 상태머신, EventBus)
```

## 4. 아키텍처 설계 요점

1. **프레임 파이프라인**: PE의 이벤트 순서를 함수 단계로 단순화 —
   `input.poll()` → `bus.flush()` → `update(dt)`(게임플레이 SM) → `physics.step(dt)` → (three가 렌더 시 월드 행렬 자동 계산) → `hud.update()` → `renderer.render()`.
   단일 스레드(rAF). `dt`는 clamp(≤0.1s)해 PE의 `m_frameTime` 안전장치를 재현.
2. **EventBus**: `bus.emit('flyCamera', {relativeMove})` 형태의 타입드 이벤트. PE처럼 "input→general 큐 변환" 2단계를 두지 않고,
   InputManager가 곧바로 도메인 이벤트를 발행한다. 큐잉이 필요한 경우(같은 프레임 내 순서 보장)만 내부 배열로 지연 처리.
3. **GameObject/Component**: three의 `Object3D`를 상속하지 않고 **소유**한다(`go.object3D`). 컴포넌트는 `update(dt)` 훅을 가진 평범한 클래스.
   PE의 클래스ID/핸들 체계는 도입하지 않는다.
4. **UI와 게임의 결합 규칙**: DOM 버튼 → `UIState` 변경 또는 `EventBus` 이벤트 발행까지만. 게임 객체를 직접 만지지 않는다.
   (PE에서 `DefaultGameControls`가 `tankSNarray[0]->m_base`를 직접 수정하던 것을 이벤트로 승격: `bus.emit('nudgeObject', {id:'tank1', delta})`)
5. **라이트 생성**: `LightFactory.create(type)` — 빨강 `PointLight` / 초록 `DirectionalLight` / 파랑 `SpotLight`, 원본 프리셋 위치·색 유지.
   생성 후 목록을 HUD에 표시. 원본의 "1회만 클릭 가능" 제약은 제거하되 생성 개수 상한(예: 8개)을 둔다(성능 가드).
6. **텍스트 색 기능(F8)의 재해석**: 원본은 셰이더/노멀버퍼 해킹이었지만 웹에서는
   ① 오버레이 텍스트(DOM)의 CSS 색 변경 + ② 월드 내 3D 텍스트 스프라이트 1개에 `ShaderMaterial`(정점 색 attribute → fragment)로
   **원리 시연용 재현**을 남긴다. 이 항목이 "엔진 학습 흔적"의 핵심이므로 ②를 생략하지 않는다.
7. **솔저 애니메이션**: Maya 스켈레톤 대신 로우폴리 파츠(몸통/머리/팔/다리 그룹)를 코드로 흔드는 워크 사이클
   (`AnimationMixer` 클립 또는 사인 기반 프로시저럴). AnimationSM의 상태 전환(IDLE↔WALK)은 그대로 이식.

## 5. 단계별 계획 (Phase 0–8)

각 Phase는 독립 PR 단위이며, 완료 조건(AC)을 모두 만족하고 `03-code-review-guidelines.md` 리뷰를 통과해야 다음으로 넘어간다.
진행 상황은 `06-implementation-checklist.md`에 기록한다.

### Phase 0 — 스캐폴딩
- Vite+TS+three+Vitest 셋업, ESLint/Prettier, GitHub Actions(빌드+Pages 배포) 초안.
- **AC**: `npm run dev`로 빈 씬(배경색 `#1a1a1a`, 원본 클리어색 0.1,0.1,0.1 대응)이 뜨고, `npm test`·`npm run build` 통과.

### Phase 1 — 코어 루프·이벤트 버스 (F1 일부)
- `Engine`(rAF, dt clamp), `EventBus`, `GameContext`, `GameObject`.
- **AC**: 프레임 파이프라인 순서가 코드로 고정되고, EventBus 단위 테스트 통과. FPS 카운터 표시.

### Phase 2 — 카메라와 입력 (F1)
- `InputManager`(WASD 이동, 화살표 회전, 프레임 독립 `Debug_Fly_Speed=4.0` 등가), `CameraRig`.
- 마우스 클릭 좌표 캡처(추후 UI/피킹용), 창 리사이즈 대응.
- **AC**: WASD/화살표로 원본과 유사한 비행 조작. 카메라 위치가 HUD에 실시간 표시. 이동 방향 텍스트("Move Forward" 등) 표시.

### Phase 3 — 로우폴리 월드 (F2)
- `assets/` 팩토리: Ground(격자 도로 포함), Tree, StreetLamp, Car. `Level.ts`가 ccontrollvl0 배치를 근사 재현.
- 그림자 1개 광원(방향광) + 헤미스피어 라이트, 플랫 셰이딩 스타일 확립.
- **AC**: 지면+나무+가로등+자동차 배치 씬. 05 문서의 폴리곤 예산·팔레트 준수. 60fps.

### Phase 4 — 캐릭터와 게임플레이 (F3)
- Tank(6대 배치, `TankController`), Soldier(파츠 애니메이션), `WayPoint` + `SoldierNPCBehaviorSM/MovementSM/AnimationSM` 이식(상태 enum·전환 로직 보존).
- **AC**: 솔저가 웨이포인트를 순찰(회전→이동→도달 이벤트→다음 웨이포인트), idle/walk 애니메이션 전환. 탱크 6대 표시.

### Phase 5 — UI 버튼 시스템 (F6·F7·F10)
- `ButtonOverlay`: CAM(FWD/LEFT/BACK/RIGHT), TANK1~3(LEFT/RIGHT/UP/DOWN), SOLDIER1(〃), LIGHTS(POINT/DIR/SPOT), TEXT 색(R/G/B), SHOW/HIDE DEBUG INFO.
  토글 시 버튼 색 변화(원본 마젠타 계열 유지), 서브메뉴 표시/숨김.
- 개선: 클릭당 미세 이동 대신 **누르는 동안 연속 이동**(pointerdown~up), 이동량은 원본 비율 존중.
- `DebugHud`: FPS·카메라 위치·프레임 타이밍 표시 + 디버그 토글 연동.
- **AC**: 01 문서 §3.2의 버튼 목록 전부 동작. UI→게임 조작이 EventBus 경유로만 이뤄짐(리뷰 확인 항목).

### Phase 6 — 라이트 생성 + 텍스트 색 (F8·F9 + F5)
- `LightFactory`(빨강 점광/초록 방향광/파랑 스팟, 원본 위치·프리셋), 라이트 생성 버튼 연결, 생성 라이트 헬퍼 표시(`PointLightHelper` 등).
- 텍스트 색 기능: DOM 텍스트 색 변경 + 정점색 `ShaderMaterial` 3D 텍스트 시연.
- lil-gui 패널: 색 피커(text_rgb), 솔저 위치 XYZ 숫자 입력, 카메라 위치 읽기 — ImGui 패널 재현.
- **AC**: 버튼으로 라이트 3종 생성·씬 조명 변화 확인. 색 피커로 HUD 텍스트 색 실시간 변경. GUI에서 솔저 위치 직접 수정 가능.

### Phase 7 — 물리 충돌 (F11)
- `PhysicsSystem`: 솔저 구 콜라이더(중심=위치+y1.0), 자동차 AABB(지오메트리에서 min/max 자동 산출), 중력, 구–AABB 최근접점 판정, 충돌 시 관통 방지(위치 보정)·순찰 정지 or 우회.
- 디버그 시각화: 바운딩 구/AABB 와이어프레임(디버그 토글 연동).
- **AC**: 솔저가 자동차에 막히고, 디버그 모드에서 충돌체가 보임. 물리 수학 단위 테스트(경계·모서리 케이스) 통과.

### Phase 8 — 폴리시·배포
- 모바일/터치 최소 대응(선택), 로딩 UX, README(web/) 사용법, GitHub Pages 배포 확정, Lighthouse 성능 점검.
- **AC**: 공개 URL에서 전체 데모 동작. `06-implementation-checklist.md` 전 항목 완료 표시.

## 6. 기능 패리티 매핑 (요약)

| PE 기능 (01 문서 §5) | 웹 구현 | Phase |
|---|---|---|
| F1 카메라 비행/입력 | InputManager + CameraRig | 2 |
| F2 레벨 | Level + 로우폴리 팩토리 | 3 |
| F3 탱크/솔저/웨이포인트 | gameplay/ 3-SM 이식 | 4 |
| F4 디버그 텍스트 | DebugHud(DOM) | 2·5 |
| F5 ImGui 패널 | lil-gui 패널 | 6 |
| F6·F7 텍스트 버튼 UI/조작 | ButtonOverlay + EventBus | 5 |
| F8 텍스트 색 셰이더 | CSS + 정점색 ShaderMaterial 시연 | 6 |
| F9 라이트 생성 | LightFactory | 6 |
| F10 디버그 토글 | UIState + HUD | 5 |
| F11 물리 충돌 | PhysicsSystem (자체) | 7 |

## 7. 의도적 비이식(Out of scope)

- Handle/MemoryPool, 듀얼 스레드 렌더, DrawList 더블버퍼 — JS 런타임/three 내부가 대체.
- Lua/pyclient 원격 커맨드, 네트워킹(클라/서버), 사운드.
- Maya 에셋 파이프라인 전체(.mesha/.skela/.levela 파서) — 레벨은 코드/JSON로 기술.
- 그림자 맵 Z-only 패스 재현 — three의 표준 그림자로 대체.

## 8. 리스크와 대응

| 리스크 | 대응 |
|---|---|
| 구현 모델이 아키텍처 규칙(EventBus 경유 등)을 어김 | 03 문서의 리뷰 게이트 + 아키텍처 체크리스트로 PR 차단 |
| 로우폴리 모델 품질 편차 | 05 문서의 팔레트·예산·팩토리 API 규격 고정 |
| 프레임당 할당·dispose 누락으로 성능 저하 | 03 문서 three.js 특화 항목, FPS AC |
| 원본 동작의 세부(이동량, 색 프리셋) 누락 | 01 문서 수치를 명세로 사용, 패리티 표로 대조 |
| 물리 코드 원본 부재로 해석 차이 | assignment4.md를 스펙으로 삼고 테스트로 고정 |
