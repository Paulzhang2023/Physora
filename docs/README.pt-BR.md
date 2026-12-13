# Physora

**Motor 3D headless e independente de renderizador para movimento, cinemática e contato deformável em TypeScript.**

[English](https://github.com/Paulzhang2023/Physora/blob/main/.github/README.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.es.md) | **Português** | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ar.md)

[Roteiro Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) · [Registro de Desenvolvimento Development Log](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md)

---

## O que é o Physora?

O Physora não é mais um motor de renderização 3D. Ele é o núcleo que faltava para **controle de movimento, cinemática inversa (IK) e simulação de contato deformável** em aplicações Web 3D e engenharia.

Ele permite descrever braços robóticos, esqueletos humanos, mecanismos de malha fechada e superfícies deformáveis com uma única arquitetura TypeScript headless e determinística—rodando offline em **Node.js** para validação em lote ou acionando **Three.js / WebGPU** e outros renderizadores em tempo real.

* **Zero dependência de renderizador**: Os pacotes centrais (`rig`, `surface`, `motion`, `human`) não dependem de APIs do navegador ou motores gráficos.
* **Projetado para engenharia real**: Ideal para robótica web e teleoperação, validação headless leve para IA incorporada (Embodied AI), gêmeos digitais industriais e simulação médica ou de wearables com contato macio.

---

## Arquitetura e Módulos

| Módulo | Principais Recursos |
| :--- | :--- |
| **`@physora/motion`** | Desacoplamento entre trajetória geométrica e escala de tempo (splines cúbicos / Bézier / arcos, inversão por comprimento de arco, limite por curvatura), perfis S-curve de 7 segmentos e sincronização de fase multieixo, trajetórias de pose SE(3) (splines SO(3) / interpolação helicoidal), otimização Minimum-Jerk/Snap, `PoseFollower`, planejamento em espaço de configuração e eixo implícito de controle de força |
| **`@physora/rig`** | Rigs genéricos em árvore e malha fechada sem dependências, QP-IK em espaço de tarefas 6-DOF, apontamento com rotação livre, prioridades de tarefas, barreiras de amortecimento por distância e varredura contínua de colisão de cápsulas (`sweepCapsules`) |
| **`@physora/human`** | Presets independentes de esqueleto humano (81 nós corpo inteiro / 25 nós simplificado), dimensões paramétricas de corpo e membros, e alcance de corpo inteiro com pés fixos ou um passo |
| **`@physora/surface`** | Consultas espaciais BVH em malhas triangulares dinâmicas e varredura contínua antitunelamento sem dependências, arrasto tangencial stick-slip (`MeshDrag`), almofadas viscoelásticas multicamada Kelvin–Voigt (`LayeredPad`) e reações de contato em sólidos deformáveis |
| **`@physora/core` & Adapters** | Loop de simulação com passo fixo, `@physora/rapier` (acoplamento de impulsos rígidos com Rapier WASM) e `@physora/three` (vinculação de esqueletos GLB e interpolação de renderização) |

---

## Linha de Base Verificada (Physora 0.2 em Desenvolvimento)

O foco atual é o marco **Physora 0.2** (trajetórias curvas desacopladas, seguimento em malha fechada com `TaskRig` e controle híbrido força/posição):

* **Verificação automatizada**: **138 testes unitários aprovados** (trajetórias, seguimento de pose, QP-IK global, restrições de malha fechada, malhas dinâmicas e materiais deformáveis multicamada), além de verificações interativas em desktop e mobile.
* **Desempenho em alta frequência** (Apple M5 Pro · Node.js 24.24.0 · simulação em software):
  * **0.38 ms** de mediana por tick a 120 Hz para 20 cadeias seriais em extensão máxima;
  * **0.61 ms** de mediana por tick a 120 Hz para QP-IK de corpo humano completo com 81 nós;
  * **`PoseFollower` + `TaskRig`** (60 / 120 / 240 Hz): erro pico de posição **< 0.5 mm** em braços robóticos e alcances humanos com pés fixos (1.55 m / 1.85 m), com desvio dos pés no nível de precisão de ponto flutuante (~10⁻¹⁵ m).

Veja [DEVELOPMENT.md](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md) para tabelas detalhadas de benchmarks e [ROADMAP.md](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) para os próximos marcos.

> Nota: Este repositório publica atualmente a visão geral do projeto, o roteiro e os registros locais de validação. O lançamento público do código-fonte e dos pacotes npm está em preparação. Todas as medições são provenientes de simulações em software.

---

## Licenciamento e Uso Comercial

O Physora adota um modelo de licenciamento em duas faixas pensado para equipes pequenas (o texto formal de `LICENSE` será publicado junto com o código-fonte):

* **Uso Gratuito (Free Tier)**: Gratuito para desenvolvedores individuais, pesquisa acadêmica e **equipes pequenas de até 10 pessoas (≤ 10 pessoas)**.
* **Licença Comercial (Commercial License)**: Necessária para **equipes ou organizações com mais de 10 pessoas (> 10 pessoas)** para uso em produção, integração em produtos comerciais ou implantação interna em escala.

Para licenciamento comercial, solvers personalizados ou suporte corporativo, entre em contato diretamente com o autor no GitHub: **[@Paulzhang2023](https://github.com/Paulzhang2023)** (ou abra uma Issue neste repositório).
