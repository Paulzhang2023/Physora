# Physora

**TypeScript를 위한 렌더러 독립형 헤드리스 3D 모션, 기구학(IK) 및 연체 접촉 시뮬레이션 엔진.**

[English](https://github.com/Paulzhang2023/Physora/blob/main/.github/README.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ja.md) | **한국어** | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ar.md)

[로드맵 Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) · [개발 로그 Development Log](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md)

---

## Physora란?

Physora는 또 다른 3D 렌더링 엔진이 아닙니다. Web 3D와 공학 시뮬레이션 사이에 빠져 있던 **모션 제어, 역기구학(IK) 및 연체 접촉 역학 커널**입니다.

단일 헤드리스(Headless)·결정론적(Deterministic) TypeScript 아키텍처로 로봇 팔, 인체 스켈레톤, 폐루프 기구, 변형 가능한 접촉면을 기술할 수 있으며, **Node.js**에서 오프라인 배치 검증을 수행하거나 **Three.js / WebGPU** 등의 렌더러를 실시간으로 구동할 수 있습니다.

* **렌더러 무의존**: 핵심 패키지(`rig`, `surface`, `motion`, `human`)는 브라우저 API나 특정 렌더러에 의존하지 않습니다.
* **실전 공학 워크로드 지향**: 웹 로보틱스 및 원격 조작, Embodied AI 경량 헤드리스 검증, 산업용 디지털 트윈, 의료·웨어러블 연체 접촉 시뮬레이션에 적합합니다.

---

## 아키텍처 및 모듈

| 모듈 | 주요 기능 |
| :--- | :--- |
| **`@physora/motion`** | 기하 경로와 시간 스케일링 분리(큐빅 스플라인 / 베지어 / 원호, 호장 역산, 곡률 속도 제한), 7구간 S-커브 및 다축 위상 동기화, SE(3) 포즈 궤적(SO(3) 회전 스플라인 / 스크루 보간), Minimum-Jerk/Snap 최적화, `PoseFollower`, 구성 공간 계획, 암시적 힘 제어 축 |
| **`@physora/rig`** | 의존성 제로 트리·폐루프 리그, 6-DOF 태스크 공간 QP-IK, 자유 회전 포인팅, 태스크 우선순위, 거리 기반 속도 댐퍼 가드, 캡슐 연속 충돌 스윕(`sweepCapsules`) |
| **`@physora/human`** | 독립형 인체 리그 프리셋(81노드 전신 / 25노드 간소화), 파라메트릭 체형·팔 길이 조절, 양발 고정 및 한 걸음 전신 리치 협응 |
| **`@physora/surface`** | 의존성 제로 동적 삼각형 메시 BVH 공간 질의 및 연속 관통 방지 스윕, 접선 스틱-슬립 드래그(`MeshDrag`), 다층 Kelvin–Voigt 점탄성 패드(`LayeredPad`), 변형 솔리드 접촉 반력 |
| **`@physora/core` & Adapters** | 고정 타임스텝 시뮬레이션 루프, `@physora/rapier`(Rapier WASM 강체 충격량 연동), `@physora/three`(GLB 스켈레톤 바인딩 및 렌더 보간) |

---

## 검증된 로컬 베이스라인 (Physora 0.2 개발 중)

현재 **Physora 0.2**(곡선 궤적 계획, `TaskRig` 폐루프 포즈 추종, 하이브리드 힘/위치 제어)를 중심으로 개발 중입니다:

* **자동화 검증**: 궤적, 포즈 추종, 전역 QP-IK, 폐루프 제약, 동적 메시, 다층 연체 재료를 포함한 **138개 단위 테스트 전원 통과** 및 데스크톱/모바일 뷰포트 인터랙션 검증 완료.
* **고주파 솔버 벤치마크** (Apple M5 Pro · Node.js 24.24.0 · 소프트웨어 시뮬레이션):
  * 120 Hz 기준 20개 직렬 체인 최대 신전 시 틱당 중앙값 **0.38 ms**;
  * 120 Hz 기준 81노드 전신 인체 QP-IK 틱당 중앙값 **0.61 ms**;
  * **`PoseFollower` + `TaskRig`** (60 / 120 / 240 Hz): 로봇 팔 및 신장 1.55 m / 1.85 m 양발 고정 리치에서 최대 위치 추종 오차 **< 0.5 mm**, 발 드리프트는 부동소수점 정밀도 수준(~10⁻¹⁵ m).

상세 벤치마크 표와 한계는 [DEVELOPMENT.md](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md), 향후 계획은 [ROADMAP.md](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md)에서 확인할 수 있습니다.

> 참고: 현재 이 저장소는 프로젝트 개요, 로드맵 및 로컬 검증 로그를 공개하고 있습니다. 정식 소스 코드와 npm 패키지 배포는 준비 중이며, 모든 측정값은 소프트웨어 시뮬레이션 기준입니다.

---

## 라이선스 및 상업적 이용

Physora는 소규모 팀 친화적인 이중 라이선스 정책을 채택합니다(정식 `LICENSE` 문서는 소스 공개 시 함께 제공됩니다):

* **무료 이용 (Free Tier)**: 개인 개발자, 학술 연구 및 **10명 이하의 소규모 팀(≤ 10명)**은 무료로 사용할 수 있습니다.
* **상업적 라이선스 (Commercial License)**: **10명을 초과하는 팀 또는 기업·조직(> 10명)**이 프로덕션, 상업 제품 통합 또는 대규모 내부 배포에 사용하는 경우 상업적 라이선스가 필요합니다.

상업적 라이선스, 맞춤형 솔버 개발 또는 기술 문의는 GitHub를 통해 작성자에게 직접 연락해 주세요: **[@Paulzhang2023](https://github.com/Paulzhang2023)** (또는 이 저장소에 Issue를 등록해 주세요).
