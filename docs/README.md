# PrimeEngine → Three.js 마이그레이션 문서

**목표**: 이 저장소의 PrimeEngine(C++/DX9, USC CSCI 522)과 마일스톤에서 추가 구현한 기능들을
Three.js 기반 웹 애플리케이션으로 재구현한다. 모델/메시는 Maya 없이 로우폴리 프로시저럴 모델로 새로 만든다.

원본 기능 레퍼런스: 저장소 루트의 `milestone2.txt` · `milestone3.md` · `assignment4.md`
(블로그 https://sosunnyproject.github.io/portfolio/prime-engine/ 와 동일 내용) 및 커밋 히스토리.

## 문서 구성

| 문서 | 역할 | 주 독자 |
|---|---|---|
| [01-engine-analysis.md](01-engine-analysis.md) | 원본 엔진의 클래스·구성·로직 분석 + 커스텀 기능 인벤토리(F1~F11). **모든 패리티 판단의 원천** | 전원 |
| [02-threejs-migration-plan.md](02-threejs-migration-plan.md) | 재구현 플랜: 스택, 아키텍처, Phase 0~8, 수용 기준 | 구현 모델 |
| [03-code-review-guidelines.md](03-code-review-guidelines.md) | 구현 모델이 생성한 코드의 리뷰·검수 가이드라인(심각도, 체크리스트, 수동 테스트 스크립트, 안티패턴) | 리뷰어 |
| [04-pe-to-threejs-mapping.md](04-pe-to-threejs-mapping.md) | PE 개념 ↔ Three.js 대응 고정표 | 구현 모델·리뷰어 |
| [05-lowpoly-asset-guide.md](05-lowpoly-asset-guide.md) | 로우폴리 모델 스타일/팔레트/예산/팩토리 API 규격 | 구현 모델·리뷰어 |
| [06-implementation-checklist.md](06-implementation-checklist.md) | Phase·기능 패리티 진행 트래커 + 의사결정 로그 | 전원 |

## 워크플로

```
        (스펙)                     (구현)                    (검수)
01 분석 + 04 매핑 + 05 에셋 ──▶ 02 플랜의 Phase N 구현 ──▶ 03 가이드라인으로 리뷰
                                      │                        │
                                      ▼                        ▼
                              PR (03 §9 서식)          병합 & 06 트래커 갱신
```

1. **구현 모델**은 Phase 하나를 골라 02 문서의 AC를 목표로 구현한다. 판단이 필요하면 01(원본 동작)·04(대응 규칙)·05(에셋 규격)를 따르고, 새로운 결정은 06의 의사결정 로그에 남긴다.
2. **PR**은 03 문서 §9 서식으로 작성한다. Phase 혼합 금지.
3. **리뷰어**는 03 문서의 순서(AC → 패리티 → 아키텍처 → three.js 품질 → 일반 품질)로 검수하고 심각도 라벨을 붙인다.
4. 병합 시 06 트래커를 갱신한다. 다음 Phase는 이전 Phase 완료 후에만 시작한다.

## 저장소 내 위치

- 원본 엔진: `PEWorkspace/Code/` (분석 대상, 수정하지 않음)
- 웹 구현: `web/` (Phase 0에서 생성 예정)
- 이 문서들: `docs/`
