# 05. 로우폴리 에셋 제작 가이드

> Maya를 사용하지 않는다. 모든 모델은 Three.js 프리미티브와 `BufferGeometry` 조합으로
> **코드에서 프로시저럴하게 생성**하며, 이 문서의 스타일·예산·API 규격을 따른다.
> 리뷰어는 이 문서를 근거로 에셋 PR을 검수한다.

## 1. 스타일 가이드

- **플랫 셰이딩**: 모든 머티리얼 `flatShading: true` (`MeshStandardMaterial` 기준, roughness 0.8~1.0, metalness 0).
- **텍스처 없음**: 색은 머티리얼 컬러 또는 정점 색만 사용. (F8 시연용 정점색 텍스트 제외하고 이미지 텍스처 금지)
- **실루엣 우선**: 디테일은 폴리곤이 아니라 파츠 분리(별도 박스/실린더)로 표현.
- **비율**: 1 unit = 1m. 솔저 키 ≈ 1.8, 탱크 길이 ≈ 4, 자동차 길이 ≈ 3.5, 나무 높이 3~5(랜덤 변형 허용), 가로등 4.
- **원점 규칙**: 모든 모델의 원점은 **바닥 중앙**(y=0이 접지면). PE에서 솔저 씬노드가 바닥 기준이었던 것과 일치 — 물리 구 중심 +1.0y 규칙이 그대로 성립한다.
- **전방 규칙**: 모델의 전방은 **+Z**. (컨트롤러가 `lookAt` 후 이동할 때 일관성)

## 2. 컬러 팔레트

채도를 낮춘 밀리터리+파스텔 톤. 아래 이름으로 `palette.ts`에 상수화하고, 임의 hex 직접 사용 금지.

| 이름 | Hex | 용도 |
|---|---|---|
| `ground` | `#8a9a5b` | 지면(모스 그린) |
| `road` | `#5c5c5c` | 도로/포장 |
| `treeFoliage` | `#4f7942` | 나무 잎(콘) |
| `treeTrunk` | `#6f4e37` | 나무 기둥 |
| `tankBody` | `#6b7d5a` | 탱크 차체(올리브) |
| `tankDark` | `#4a5642` | 탱크 포탑/궤도 |
| `carBody` | `#b23a48` | 자동차 차체(레드) |
| `carGlass` | `#9fb8c8` | 자동차 유리 |
| `soldierUniform` | `#5a6b4f` | 솔저 군복 |
| `soldierSkin` | `#d9a066` | 솔저 피부 |
| `lampPole` | `#3d3d3d` | 가로등 기둥 |
| `lampLight` | `#ffd97d` | 가로등 발광부(emissive) |
| `accent` | `#ff0080` | UI 강조(원본 버튼 마젠타 계승) |

## 3. 폴리곤 예산

| 에셋 | 예산(삼각형) | 구성 힌트 |
|---|---|---|
| Ground + 도로 | ≤ 200 | PlaneGeometry + 도로 스트립, GridHelper는 디버그 전용 |
| Tree | ≤ 120 | Cylinder(6각, trunk) + Cone(6~8각) 1~2단 |
| StreetLamp | ≤ 150 | Cylinder 기둥 + Box 암 + Sphere/Box 발광부(emissive) + SpotLight 부착 |
| Car | ≤ 400 | Box 차체 2단 + Cylinder(8각) 바퀴 4 + 유리 Box |
| Tank | ≤ 600 | Box 차체 + Box/Cylinder 포탑 + Cylinder 포신 + 궤도 Box |
| Soldier | ≤ 800 | 파츠 리그: 몸통 Box, 머리 Box, 팔×2, 다리×2 (각 Box) — 관절 피벗은 Group으로 |
| **씬 전체** | ≤ 50,000 | 나무 수십 그루 + 탱크 6 + 기타 포함 |

## 4. 팩토리 API 규격

모든 에셋 모듈은 동일한 형태를 따른다:

```ts
// assets/Tree.ts
export interface TreeOptions { height?: number; seed?: number; }
export function createTree(opts: TreeOptions = {}): THREE.Group {
  // 지오메트리/머티리얼은 모듈 레벨 캐시 공유
}
```

- 반환은 항상 `Group`(파츠 계층 포함), `group.name` 지정 (`'tree'`, `'tank'` …).
- **지오메트리·머티리얼은 모듈 레벨에서 생성해 공유**(호출마다 new 금지). 색 변형이 필요하면 머티리얼 사전 등록.
- 그림자: `castShadow = true`(지면 제외), 지면은 `receiveShadow = true`.
- 랜덤 변형(나무 높이 등)은 `seed` 옵션으로 결정적(deterministic)이어야 테스트/스크린샷 비교 가능.
- 애니메이션 파츠(솔저 팔다리, 탱크 포탑)는 **피벗용 Group으로 감싸고 `name`을 부여** (`'legL'`, `'armR'`, `'turret'`) — AnimationSM이 이름으로 조회.

## 5. 솔저 리그와 워크 사이클

```
Group(soldier)            ← 원점: 발바닥
├── Group(hips) y≈0.9
│   ├── Group(legL pivot) → Box(다리)   ← 피벗은 고관절
│   └── Group(legR pivot) → Box(다리)
├── Group(torso) → Box(몸통)
│   ├── Group(armL pivot) → Box(팔)     ← 피벗은 어깨
│   ├── Group(armR pivot) → Box(팔)
│   └── Group(head) → Box(머리)
```

- **walk**: `legL.rotation.x = A·sin(ωt)`, `legR = -legL`, 팔은 반대 위상. A ≈ 0.6rad, ω는 이동 속도에 비례.
- **idle**: 미세 호흡(torso y 스케일 또는 위치 진동, 진폭 ≤ 0.02).
- 상태 전환 시 0.2s 블렌딩(선형 보간)으로 튐 방지.
- 구현은 사인 기반 프로시저럴을 기본으로 하고, `AnimationClip`화는 선택.

## 6. 레벨 배치 (ccontrollvl0 근사)

- 지면 60×60. 중앙에 십자 도로.
- 웨이포인트 4~6개를 도로 주변 루프로 배치(원본 순찰 루프 재현).
- 자동차 1대를 솔저 순찰 경로 근처에 배치(F11 충돌 데모 성립 조건).
- 탱크 6대는 한쪽 공터에 2×3 그리드.
- 나무 20~40그루 랜덤(시드 고정) 배치, 도로·웨이포인트와 겹침 금지.
- 가로등 4~8개 도로변, 각 SpotLight(약한 강도, 그림자 off)로 야간 무드 연출 가능하나 기본은 주간.

## 7. 검수 포인트 (리뷰어용 요약)

- [ ] 팔레트 상수 외 색상 사용 없음, 이미지 텍스처 없음.
- [ ] 예산 초과 없음 (`renderer.info.render.triangles`로 씬 전체 확인).
- [ ] 팩토리 시그니처·Group 반환·이름 규칙 준수, 지오메트리/머티리얼 공유.
- [ ] 원점=바닥, 전방=+Z, 스케일(1unit=1m) 준수 — 카메라·물리 수치와 정합.
- [ ] 시드 고정 시 배치·형태 결정적.
- [ ] 관절 Group 이름으로 AnimationSM이 동작.
