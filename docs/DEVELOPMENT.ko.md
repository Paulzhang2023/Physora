# Physora 개발 로그

[English](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ja.md) | **한국어** | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ar.md)

[프로젝트 개요](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ko.md) · [로드맵](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ko.md) · [GitHub 저장소](https://github.com/Paulzhang2023/Physora)

버전별 주요 발전 내역과 로컬 소프트웨어 시뮬레이션 검증 결과를 기록합니다(측정 환경: Apple M5 Pro, Node.js 24, 실물 하드웨어 미보정).

---

## Avatar 0.2 · 어깨 연동과 시선 추적

양팔의 길이를 각각 측정합니다. 상대 동작의 방향 전환은 부드럽게 처리하고 월드 좌표 목표는 고정합니다. 눈이 머리보다 먼저 움직이는 시각 효과는 물리적 접촉에 영향을 주지 않습니다.

키 1.70 m 모델이 어깨에서 수평으로 0.68 m 앞을 향해 손을 뻗는 시험에서 120 Hz로 1.5초 후 측정한 손바닥 오차가 어깨 보조로 25.02 mm에서 4.09 mm로 줄었습니다. 로컬 테스트 151개를 통과했습니다.

---

## Avatar 0.1 · Expression 0.1 · Human 0.13 — 동작 리타기팅과 표정

양팔 및 전신 데모에서 Rocketbox 캐릭터 두 명과 Walker, 골격 보기 사이를 전환할 수 있습니다. 호환되는 MPFB 파일을 로컬에서 열 수 있습니다. 얼굴 확대 보기에서 시선, 눈 깜박임, 미소, 턱과 여덟 가지 입 모양을 확인할 수 있습니다. 호흡과 흔들림은 화면에만 반영됩니다.

로컬 테스트 145개를 통과했습니다.

[Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) · MIT · Male Adult 04 / Female Adult 07

---

## Motion 0.12.6 & Rig 0.7.3 · 인체 모델과 도구 축 추적

양팔 및 전신 데모에서 옷을 입은 인체 모델이 실시간 관절 자세에 따라 움직입니다. **Show character** 를 끄면 골격이 표시됩니다. 접촉과 도달 오차는 기존과 같이 솔버 골격을 기준으로 계산합니다.

5자유도 추적은 도구의 방향을 유지하면서 축 회전을 허용합니다. 로컬 테스트 140개를 모두 통과했습니다.

[Casual Walker · tevy](https://tevy.dev/models/casual-walker) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)

---

## Motion 0.12.5 & Rig 0.7.2 · 다관절 폐루프 포즈 추종

공간 포즈 궤적과 다관절 모션 솔버를 연동하여 관절 한계·속도/가속도 제한·안전 가드 조건 아래 로봇 팔과 전신 스켈레톤이 안정적으로 추종하도록 구현했습니다.

- **폐루프 추종 및 오류 격리**: 관절 속도 제한으로 지연이 발생하면 참조 시계를 자동 감속·일시 정지하고 시간 초과 시 정체 상태를 보고하며, 안전 가드 작동이나 실행 불가능 목표 시 현재 자세와 시계를 온전히 보존합니다.
- **유연한 자세 제약**: 위치 추종이 우선인 경우 국소 회전 자유도를 해제해 과구속 중단을 방지합니다.

### 다조건 추종 벤치마크 (위치 허용 오차 1 mm · 회전 허용 오차 0.003 rad)

**로봇 팔 (120 Hz)**

| 조건 (팔 길이 / 하한 / 속도 제한) | 상태 | 진행률 | 최대 위치 오차 | 최대 회전 오차 | 최대 관절 속도 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 표준 팔 (0.31 m / 0.1 / 2.0 rad/s) | 완료 | 100% | 0.170 mm | 8.3×10⁻⁶ rad | 0.966 rad/s |
| 긴 팔 (0.39 m / 0.1 / 2.0 rad/s) | 완료 | 100% | 0.069 mm | 6.7×10⁻⁶ rad | 0.720 rad/s |
| 저속 제한 (0.31 m / 0.1 / 0.55 rad/s) | 완료 | 100% | 1.664 mm | 5.1×10⁻⁴ rad | 0.550 rad/s |
| 하한 강화 (0.31 m / 1.2 / 2.0 rad/s) | 제한 정지 | 58.2% | 1.175 mm | 8.3×10⁻⁶ rad | 0.919 rad/s |
| 짧은 팔 (0.26 m / 0.1 / 2.0 rad/s) | 제한 정지 | 61.8% | 2.010 mm | 1.2×10⁻⁵ rad | 2.000 rad/s |

60 / 120 / 240 Hz 전 주파수 검증 완료(표준 팔 최대 위치 오차: 0.243 mm → 0.134 mm 단조 수렴).

**전신 인체 양발 고정 추종 (120 Hz)**

| 신장 / 조건 | 상태 | 진행률 | 최대 위치 오차 | 최대 회전 오차 | 양발 드리프트 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1.55 m · 표준 경로 | 완료 | 100% | 0.499 mm | 2.7×10⁻⁴ rad | ~1.0×10⁻¹⁵ m |
| 1.85 m · 표준 경로 | 완료 | 100% | 0.379 mm | 2.5×10⁻⁴ rad | ~9.8×10⁻¹⁶ m |
| 1.55 m · 높은 목표 (엄격 자세) | 제한 정지 | 52.6% | 1.114 mm | 7.1×10⁻⁴ rad | ~8.1×10⁻¹⁶ m |
| 1.85 m · 높은 목표 (엄격 자세) | 제한 정지 | 53.9% | 1.153 mm | 8.1×10⁻⁴ rad | ~8.2×10⁻¹⁶ m |
| 1.55 m · 높은 목표 (국소 회전 해제) | 완료 | 100% | 0.040 mm | 0.328 rad | ~1.4×10⁻¹⁵ m |
| 1.85 m · 높은 목표 (국소 회전 해제) | 완료 | 100% | 0.032 mm | 0.283 rad | ~9.4×10⁻¹⁶ m |

- **검증**: **138개 자동화 테스트 전원 통과**; 이중 라이선스 정책(10명 이하 무료 / 10명 초과 상업적 라이선스) 확정.

---

## Motion 0.12.4 · 공간 곡선 및 포즈 궤적 프로토타입

기하 경로·속도 시간 계획·도구 자세를 분리하여 경로 형상을 유지한 채 코너 감속과 명시적 정지를 동적으로 조정할 수 있습니다.

| 횡가속도 상한 | 계측 횡가속도 피크 | 최대 곡률 구간 속도 | 총 소요 시간 |
| :--- | :--- | :--- | :--- |
| 0.4 m/s² | 0.383 m/s² | 0.425 m/s | 4.270 s |
| 1.6 m/s² | 1.504 m/s² | 0.851 m/s | 2.924 s |

- **검증**: 132개 테스트 통과, 데스크톱/모바일 브라우저 및 5개 패키지 독립 설치 검증 완료.

---

## Physora 0.2 베이스라인 (Rig 0.7.1 · Motion 0.12.1 · Human 0.12.0 · Surface 0.11.0)

- 120 Hz 기준 20개 체인 최대 신전 중앙값 약 2.03 ms → **0.38 ms**로 단축;
- 120 Hz 기준 81노드 전신 인체 제약 솔버 중앙값 약 1.33 ms → **0.61 ms**로 단축;
- 기존 5개 벤치마크 궤적 출력이 최적화 전과 완전 일치, 123개 테스트 통과.

---

## Motion 0.11 · 치수 적응 및 컴플라이언트 접촉 피드백

체형·팔 길이·링크 비율에 맞춘 자동 동작 적응을 구현하고, 자유 동작(비율 스케일링)과 물리 접촉(월드 좌표 유지 및 도달 격차 보고)을 분리했습니다. 12 mm 목표 압입 시 관절 힘 피드백을 켜면 실압입 9.20 mm·수직 반력 4.94 N으로 유연하게 양보합니다(꺼짐 시 12.00 mm·7.05 N). 96개 테스트 통과.

---

## Motion 0.10 ~ 0.1 이전 마일스톤 요약

- **Motion 0.10**: 다층 연체 재료, 정력 압입 제어, 다점 하중 분배 및 강체 양방향 반력 연동(12 N 정력 기준 소프트 코어 13.76 mm / 하드 코어 6.95 mm); 84개 통과.
- **Motion 0.9**: 대규모 동적 메시 최근접점 질의 약 50배 가속(131,072 삼각형 0.584 ms → **0.0116 ms**), 연속 관통 방지 및 곡면 드래그; 72개 통과.
- **Motion 0.8**: 다중 트랙 동기화 및 스키닝 메시 동적 접촉 연동(3,560 정점·120 Hz P95 0.956 ms, 밀착 오차 < 0.001 mm); 64개 통과.
- **Motion 0.7**: 평면·회전 곡면 연체 접촉, 다점 드래그 회복, 경유지 연속 연결(11,481 정점 평면 P95 0.113 ms / 곡면 0.172 ms); 57개 통과.
- **Motion 0.6**: 프레임 간 연속 충돌 예측, 부드러운 유계 구동 및 능동 회피; 50개 통과.
- **Motion 0.5**: 로컬 GLB 리타게팅, 자기 충돌 감지, 의존성 제로 연체 서피스 프로토타입; 41개 통과.
- **Motion 0.4**: 범용 리그(`@physora/rig` ~7 KB)와 인체 프리셋(`@physora/human` ~3 KB) 완전 분리; 29개 통과.
- **Motion 0.3**: 3D 다관절 연동 및 역관절 방지(1,800프레임 반복 역꺾임 0건, 파지 오차 < 1 mm); 23개 통과.
- **Motion 0.2**: 부드러운 연속 동작, 다중 궤적 블렌딩, 장애물 회피, 강체 파지(3,000 병렬 풀이: TS 2.863 ms vs Rust/WASM 2.471 ms); 16개 통과.
- **Motion 0.1**: 독립 모션 모듈 및 TS vs Rust/WASM 벤치마크(30,000 궤적: TS 128.4 μs vs Rust/WASM 직접 접근 85.1 μs, 수치 오차 0); 9개 통과.

---

## 설립 비전 및 핵심 원칙

> **Simple things should be simple. Complex things should be possible. New technologies should be pluggable.**

핵심 설계 원칙: `Simple First`, `AI Native`, `Physics Aware`, `Motion Native`, `Representation Agnostic`, `Web Native`, `Modular`, `Open by Design`.
