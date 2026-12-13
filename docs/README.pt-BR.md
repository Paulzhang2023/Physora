# Physora

**Motor 3D headless e independente de renderizador para movimento, cinemática e contato deformável em TypeScript.**

[English](https://github.com/Paulzhang2023/Physora/blob/main/.github/README.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.es.md) | **Português** | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ar.md)

[Roteiro Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.pt-BR.md) · [Registro de Desenvolvimento Development Log](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.pt-BR.md)

---

## O que é o Physora?

O Physora é um motor leve e independente de renderizador para **controle de movimento 3D, cinemática e simulação de contato deformável** em TypeScript.

Ele permite acionar braços robóticos, esqueletos humanos, mecanismos industriais e superfícies deformáveis com uma arquitetura headless e determinística—rodando offline em **Node.js** para validação em lote ou integrando-se em tempo real ao **Three.js / WebGPU** e outros renderizadores.

* **Zero dependência de renderizador**: Os módulos centrais de movimento, rig e superfície não dependem de APIs do navegador ou motores gráficos.
* **Projetado para engenharia real**: Ideal para robótica web e teleoperação, validação headless leve para IA incorporada (Embodied AI), gêmeos digitais industriais e simulação interativa de contato macio.

---

## Arquitetura Básica

| Módulo | Visão Geral |
| :--- | :--- |
| **`@physora/motion`** | Trajetórias curvas espaciais suaves, controle automático de velocidade em curvas, coordenação de pose, sincronização multieixo, seguimento em malha fechada, desvio de obstáculos e controle de força |
| **`@physora/rig`** | Rigs genéricos sem dependências para estruturas em árvore e malha fechada, cinemática inversa (IK) multi-DOF, prioridades de tarefas, limites articulares e prevenção contínua de colisões |
| **`@physora/human`** | Presets independentes de esqueleto humano (corpo inteiro e simplificado), proporções paramétricas de corpo e membros, e alcance coordenado de corpo inteiro |
| **`@physora/surface`** | Consultas de contato em malhas dinâmicas sem dependências, detecção antitunelamento, arrasto tangencial, materiais deformáveis multicamada e retorno de força de contato |
| **`@physora/core` & Adapters** | Loop de simulação com passo fixo, integração com física rígida e adaptadores de renderização (como Three.js e retargeting GLB) |

---

## Linha de Base Verificada (Physora 0.2 em Desenvolvimento)

O foco atual é o marco **Physora 0.2** (trajetórias curvas desacopladas, seguimento multiarticular em malha fechada e controle híbrido força/posição):

* **Verificação automatizada**: **138 testes unitários aprovados** (trajetórias, seguimento de pose, restrições multiarticulares e de malha fechada, malhas dinâmicas e materiais deformáveis), além de verificações em desktop e mobile.
* **Desempenho em alta frequência** (Apple M5 Pro · Node.js 24.24.0 · simulação em software):
  * **0.38 ms** de mediana por tick a 120 Hz para 20 cadeias seriais em extensão máxima;
  * **0.61 ms** de mediana por tick a 120 Hz para resolução de restrições de corpo humano completo com 81 nós;
  * **Seguimento de pose em malha fechada** (60 / 120 / 240 Hz): erro pico de posição **< 0.5 mm** em braços robóticos e alcances humanos com pés fixos (1.55 m / 1.85 m), com desvio dos pés no nível de precisão de ponto flutuante (~10⁻¹⁵ m).

Veja [DEVELOPMENT.md](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.pt-BR.md) para o histórico de versões e benchmarks, e [ROADMAP.md](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.pt-BR.md) para os próximos marcos.

> Nota: Este repositório publica atualmente a visão geral do projeto, o roteiro e os registros locais de validação. O lançamento público do código-fonte e dos pacotes npm está em preparação. Todas as medições são provenientes de simulações em software.

---

## Licenciamento e Uso Comercial

O Physora adota um modelo de licenciamento em duas faixas pensado para equipes pequenas (o texto formal de `LICENSE` será publicado junto com o código-fonte):

* **Uso Gratuito (Free Tier)**: Gratuito para desenvolvedores individuais, pesquisa acadêmica e **equipes pequenas de até 10 pessoas (≤ 10 pessoas)**.
* **Licença Comercial (Commercial License)**: Necessária para **equipes ou organizações com mais de 10 pessoas (> 10 pessoas)** para uso em produção, integração em produtos comerciais ou implantação interna em escala.

Para licenciamento comercial, solvers personalizados ou suporte corporativo, entre em contato diretamente com o autor no GitHub: **[@Paulzhang2023](https://github.com/Paulzhang2023)** (ou abra uma Issue neste repositório).
