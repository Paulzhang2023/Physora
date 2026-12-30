# Physora

**TypeScript를 위한 렌더러 독립형 헤드리스 3D 모션, 기구학(IK) 및 연체 접촉 시뮬레이션 엔진.**

[English](https://github.com/Paulzhang2023/Physora/blob/main/.github/README.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ja.md) | **한국어** | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ar.md)

[로드맵 Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ko.md) · [개발 로그 Development Log](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ko.md)

**[모든 실험](https://paulzhang2023.github.io/Physora/?lang=ko)** · [양팔 운반](https://paulzhang2023.github.io/Physora/?dual) · [계획 검증](https://paulzhang2023.github.io/Physora/?plan)

브라우저에서 체험하세요. 현재 문서와 검증 기록을 공개하며 소스와 npm 패키지는 준비 중입니다.

| [적응형 손](https://paulzhang2023.github.io/Physora/adaptive-hand-lab/) | [보행](https://paulzhang2023.github.io/Physora/?scene=walk&cadence=105&rate=1&lang=ko) | [협동 운반](https://paulzhang2023.github.io/Physora/?scene=team&lang=ko) |
| --- | --- | --- |
| [![적응형 손](https://paulzhang2023.github.io/Physora/demo-natural.jpg)](https://paulzhang2023.github.io/Physora/adaptive-hand-lab/) | [![보행](https://paulzhang2023.github.io/Physora/demo-walk.jpg)](https://paulzhang2023.github.io/Physora/?scene=walk&cadence=105&rate=1&lang=ko) | [![협동 운반](https://paulzhang2023.github.io/Physora/demo-team.jpg)](https://paulzhang2023.github.io/Physora/?scene=team&lang=ko) |
| 물체에 따라 손가락이 굽는 모습을 관찰하세요. | 보행 빈도를 바꿔 보세요. | 무게 중심에 따른 하중 분배를 확인하세요. |

---

## Physora란?

Physora는 TypeScript를 위한 경량·렌더러 독립형 **3D 모션 제어, 기구학 솔버 및 연체 접촉 시뮬레이션 엔진**입니다.

통합된 헤드리스(Headless)·결정론적 아키텍처로 로봇 팔, 인체 스켈레톤, 산업용 링크 기구, 변형 가능한 접촉면을 구동할 수 있으며, **Node.js** 오프라인 배치 검증부터 **Three.js / WebGPU** 실시간 렌더링까지 유연하게 연동됩니다.

* **렌더러 무의존**: 핵심 모션·리그·서피스 모듈은 브라우저 API나 특정 렌더러에 의존하지 않습니다.
* **실전 공학 워크로드 지향**: 웹 로보틱스 및 원격 조작, Embodied AI 경량 헤드리스 검증, 산업용 디지털 트윈, 인터랙티브 연체 접촉 시뮬레이션에 적합합니다.

---

## 기본 아키텍처

| 모듈 | 개요 |
| :--- | :--- |
| **`@physora/motion`** | 부드러운 공간 곡선 궤적, 코너 자동 감속, 포즈 궤적 협응, 다축 동기화, 폐루프 궤적 추종, 장애물 회피, 힘 제어 모션 |
| **`@physora/rig`** | 의존성 제로 범용 트리·폐루프 기구 리그, 다자유도 역기구학(IK), 태스크 우선순위, 관절 한계, 연속 충돌 방지 |
| **`@physora/human`** | 독립형 인체 스켈레톤 프리셋(전신 / 간소화), 체형·팔 길이 조절, 전신 리치 협응 |
| **`@physora/surface`** | 의존성 제로 동적 메시 접촉 질의, 관통 방지 감지, 접선 드래그, 다층 연체 재료 시뮬레이션, 접촉 반력 피드백 |
| **`@physora/core` & Adapters** | 고정 타임스텝 시뮬레이션 루프, 강체 물리 연동, 렌더러 어댑터(Three.js 및 GLB 리타게팅 등) |

---

## 로컬 검증

정밀 제어와 접촉 피드백 검증을 우선합니다. 아래 결과는 실물 보정 전의 소프트웨어 시뮬레이션입니다.

**SDK 0.31.0 · 311/311 ✓**

* **고주파 솔버 벤치마크** (Apple M5 Pro · Node.js 24.24.0 · 소프트웨어 시뮬레이션):
  * 120 Hz 기준 20개 직렬 체인 최대 신전 시 틱당 중앙값 **0.38 ms**;
  * 120 Hz 기준 81노드 전신 인체 제약 솔버 틱당 중앙값 **0.61 ms**;
  * **폐루프 포즈 추종** (60 / 120 / 240 Hz): 로봇 팔 및 신장 1.55 m / 1.85 m 양발 고정 리치에서 최대 위치 추종 오차 **< 0.5 mm**, 발 드리프트는 부동소수점 정밀도 수준(~10⁻¹⁵ m).

상세 버전 이력과 벤치마크는 [DEVELOPMENT.md](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ko.md), 향후 계획은 [ROADMAP.md](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ko.md)에서 확인할 수 있습니다.

> 참고: 현재 이 저장소는 프로젝트 개요, 로드맵 및 로컬 검증 로그를 공개하고 있습니다. 정식 소스 코드와 npm 패키지 배포는 준비 중이며, 모든 측정값은 소프트웨어 시뮬레이션 기준입니다.

---

## 라이선스 및 상업적 이용

Physora는 소규모 팀 친화적인 이중 라이선스 정책을 채택합니다(정식 `LICENSE` 문서는 소스 공개 시 함께 제공됩니다):

* **무료 이용 (Free Tier)**: 개인 개발자, 학술 연구 및 **10명 이하의 소규모 팀(≤ 10명)**은 무료로 사용할 수 있습니다.
* **상업적 라이선스 (Commercial License)**: **10명을 초과하는 팀 또는 기업·조직(> 10명)**이 프로덕션, 상업 제품 통합 또는 대규모 내부 배포에 사용하는 경우 상업적 라이선스가 필요합니다.

상업적 라이선스, 맞춤형 솔버 개발 또는 기술 문의는 GitHub를 통해 작성자에게 직접 연락해 주세요: **[@Paulzhang2023](https://github.com/Paulzhang2023)** (또는 이 저장소에 Issue를 등록해 주세요).
