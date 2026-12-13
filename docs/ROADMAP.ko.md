# Physora 로드맵

[English](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ja.md) | **한국어** | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ar.md)

[프로젝트 개요](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ko.md) · [개발 로그](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ko.md) · [GitHub 저장소](https://github.com/Paulzhang2023/Physora)

**Physora 0.2는 시스템 수준의 마일스톤입니다.** Motion, Rig, Human, Surface는 각 패키지 버전을 독립적으로 관리하며, 아래 표는 핵심 기능의 개발 순서와 목표를 정리합니다.

---

## Physora 0.2 · 곡선 모션 및 궤적 계획

| 영역 | 단계 및 우선순위 | 핵심 목표 |
| :--- | :--- | :--- |
| 경로와 시간 분리 | 0.12.4 ~ 0.12.5 · P0 | 독립적인 공간 곡선 경로, 코너 자동 감속, 부드러운 통과 및 명시적 정지 제어 |
| 제약 속도 계획 및 온라인 목표 변경 | 0.12.5 / 0.12.8 · P0/P1 | 속도·가속도 한계를 준수하는 부드러운 가감속, 다축 동기화, 실행 중 매끄러운 온라인 재계획 |
| 공간 포즈 궤적 | 0.12.6 · P0 | 병진과 회전의 시간 기준 공유, 큰 각도 회전 및 순수 회전 시 연속성 유지 |
| 다중 경유지 전역 평활화 | 0.12.7 · P1 | 여러 경유지와 경계 조건에서 전역적으로 부드러운 궤적을 생성하고 안전 회랑 제약으로 확장 |

---

## 엔지니어링 기반 및 인터랙티브 제어

| 단계 | 핵심 개발 방향 |
| :--- | :--- |
| **0.12.1 ~ 0.12.2** | 핵심 솔버 저메모리 최적화, 고주파 안정성 검증, 수치 일관성 회귀 |
| **0.12.3** | 고병렬 워크로드용 선택적 Rust/WASM 가속 프로토타입 평가(순수 TypeScript 기본 유지) |
| **0.13** | 공간 컴플라이언스 및 하이브리드 힘/위치 제어(법선 힘 제어 + 접선 경로 추종) |
| **0.14** | 복잡한 동적 곡면에서의 연속 접촉 추적, 변형 적응, 상대 운동 감지 |
| **0.15** | 다축 힘/토크 피드백, 마찰 응답, 다점 하중 분배 |
| **0.16** | 양팔·다중 말단 협동 파지, 폐루프 제약, 동적 장애물 재계획 |
| **0.17** | 관성, 운동량 및 동적 균형 제어 |

---

## 현재 진행 상황

- **0.12.1 ~ 0.12.2**: 고주파 솔버 최적화 및 수치 일관성 회귀 완료. 120 Hz 다중 체인 및 전신 계산 시간을 대폭 단축하면서도 기존 결과와 일관성 유지. [개발 로그 보기](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ko.md)
- **0.12.3**: 선택적 네이티브/WASM 배치 평가는 계획 중이며, 현재는 별도 툴체인 없는 순수 TypeScript를 기본으로 유지합니다.
- **0.12.4**: 공간 곡선 경로, 코너 자동 감속, 포즈 궤적 및 다중 경유지 평활화 로컬 프로토타입 검증 완료.
- **0.12.5**: 다관절 솔버와의 폐루프 포즈 추종을 60 / 120 / 240 Hz·다양한 팔 길이·양발 고정 전신 시나리오에서 검증 완료, **138개 테스트 전원 통과**. [개발 로그 보기](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ko.md)
- **Avatar 0.1 / Expression 0.1** · 동작 리타기팅과 표정. 다음 단계에서 추가 골격 매핑과 체형 매개변수, 의복 변형을 검증합니다.
- **Avatar 0.2** · 어깨 연동과 시선 추적 · 양팔의 길이를 각각 측정합니다. 상대 동작의 방향 전환은 부드럽게 처리하고 월드 좌표 목표는 고정합니다. 눈이 머리보다 먼저 움직이는 시각 효과는 물리적 접촉에 영향을 주지 않습니다.
- **Avatar 0.3** · 발을 내딛는 도중 캐릭터 전환 · 호환 GLB를 선택하면 전신 솔버가 키와 양팔 길이에 맞춰집니다. 전환 시 월드 좌표의 목표와 걸음 진행 상태가 유지됩니다. 다리 길이는 키로 추정합니다.
- **다음 단계**: 실행 중 온라인 목표 변경(0.12.8)과 안전 회랑 제약(0.12.7)을 추진하고 0.13 하이브리드 힘/위치 제어를 시작합니다.

---

## 지속적 품질 기준

- **결정론 및 재현성**: 동일 버전·런타임·스텝 크기에서 안정적 재현을 보장하며 크로스 플랫폼 오차 한계를 명확히 정의.
- **고주파 성능 매트릭스**: 60 / 120 / 240 Hz 및 단일 체인부터 대규모 다중 체인까지 테일 지연과 메모리 할당을 지속 추적.
- **모듈 분리**: 모션·리그·서피스 핵심 패키지의 렌더러 무의존성과 독립 패키징 검증 유지.

---

## 라이선스 및 배포 계획

- **무료 이용**: 개인 개발자, 학술 연구 및 **10명 이하 소규모 팀(≤ 10명)** 무료.
- **상업적 라이선스**: **10명 초과 팀·조직(> 10명)**은 상업적 라이선스가 필요합니다. [@Paulzhang2023](https://github.com/Paulzhang2023)에게 문의해 주세요.
- 정식 `LICENSE` 파일과 npm 패키지는 핵심 API 계약 안정화 후 소스 코드와 함께 공개됩니다.
