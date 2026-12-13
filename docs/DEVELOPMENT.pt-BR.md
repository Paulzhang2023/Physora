# Registro de Desenvolvimento do Physora

[English](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.es.md) | **Português** | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ar.md)

[Visão geral](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.pt-BR.md) · [Roteiro](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.pt-BR.md) · [Repositório no GitHub](https://github.com/Paulzhang2023/Physora)

Este registro acompanha a evolução por versões do Physora e os resultados locais de simulação em software (medidos em Apple M5 Pro, Node.js 24; sem calibração em hardware físico).

---

## SDK 0.31.0

A partir do SDK 0.31.0 todos os pacotes usam a mesma versão. Os registros anteriores mantêm a numeração original.

Trajetórias, controle, dinâmica, cenas, DSL e núcleos de cálculo têm pacotes separados. Motion mantém os pontos de entrada anteriores e Avatar deixou de depender de Motion.

`@physora/trajectory` · `@physora/control` · `@physora/dynamics` · `@physora/scene` · `@physora/dsl` · `@physora/kernels`

Verificamos os limites de dependência de 16 pacotes. Os 13 pacotes públicos passaram na instalação individual offline e os 296 testes locais passaram.

---

## Motion 0.29 / 0.30

**Motion 0.29** · firstSphereImpact · Esferas opcionais detectam o primeiro contato entre grupos em movimento linear e bloqueiam o passo inteiro.

**Motion 0.30** · replayScene · Uma captura do estado permite ramificar a simulação. A reprodução também compara os passos rejeitados e indica a primeira divergência.

Duas threads reproduziram a execução sequencial, incluindo o contato a 31,25% do passo rejeitado e a nova tentativa bem-sucedida com um passo menor.

---

## Motion 0.26 / 0.27 / 0.28

**Motion 0.26** · RigidCarry · Três braços transportam uma carga de 6 kg e a giram 90°. Uma colisão no trajeto impede o avanço de toda a equipe.

**Motion 0.27** · MotionPlugins · Plugins por ator validam argumentos DSL, expandem comandos e podem vetar um passo.

**Motion 0.28** · MotionScene · Vizinhos e colegas de equipe ficam juntos. Grupos independentes são processados em paralelo e o quadro é confirmado por inteiro.

Com 2048 atores, os 8 quadros medidos após o aquecimento coincidiram. Mediana em ms por quadro para 1 e 32 cálculos de cinemática inversa plana por ator (sequencial → quatro threads) · `1 × IK  11.88 → 12.42 ms` · `32 × IK  86.30 → 30.83 ms`

---

## Motion 0.25.1 · Motion DSL v1 e interface de planejamento

O aplicativo fornece o objetivo, o estado atual e os recursos disponíveis. Um futuro modelo poderá propor um grafo de ações ou decidir como decompor e revisar a tarefa.

Um exemplo de câmera offline rejeitou uma rota obstruída e validou outra. As duas propostas eram dados de teste. O SDK verifica a solicitação e a versão da cena. O aplicativo escolhe o modelo e a política de novas tentativas.

---

## Motion 0.25 · Instruções em linguagem natural e validação

Uma gramática limitada em chinês e inglês ou um modelo opcional propõe o transporte de uma caixa. A demonstração valida uma simulação independente antes de liberar a reprodução.

Dos 48 casos de gramática, 24 foram concluídos e reproduzidos, 8 excederam os limites dos atuadores e 16 ultrapassaram a altura disponível. O adaptador foi testado com um serviço simulado. A precisão de um modelo real ainda não foi avaliada.

---

## Motion 0.24 · Núcleos Rust e WebAssembly

A cinemática inversa plana reutiliza os pivôs. WASM SIMD permite calcular transformações globais em 3D.

Para 1.024 personagens com 64 ossos cada, a mediana foi de 851 µs em TypeScript, 239 µs com dados em WASM e 424 µs com cópias. Para 1.024 alvos de três juntas, TypeScript otimizado foi mais rápido que WASM. A medição exclui a renderização.

---

## Motion 0.23 · Dinâmica em pé e recrutamento muscular

O modelo aplica as reações do solo aos pés e estima a ativação pelo torque articular, comprimento e velocidade das fibras. Um passo inviável preserva a postura anterior.

As 27 simulações de elevação da palma em 8 cm foram concluídas com três corpos, forças para baixo de 0–80 N e frequências de 60–240 Hz. A margem mínima superou 44 mm. O modelo usa base fixa e grupos musculares sintéticos sem calibração clínica.

---

## Motion 0.21 / 0.22 · Grafos de tarefas e transporte cooperativo

A versão 0.21 inclui ramificações condicionais, espera com prazo, pausa e retomada. Na 0.22, mecanismos independentes compartilham uma carga. As juntas são atualizadas em conjunto após verificar forças de contato, limites dos atuadores, equilíbrio e colisões dos elos selecionados.

Duas plataformas cartesianas concluíram os 54 transportes simulados com 3, 8 ou 14 kg, três posições do centro de massa, dois destinos e frequências de 60 a 240 Hz. Após uma interrupção e um passo rejeitado, a trajetória coincidiu com a execução contínua. A carga permaneceu horizontal e a verificação de colisões cobriu as almofadas de apoio.

---

## Motion 0.20 · Comandos de movimento e execução em lote

Uma fila comum permite programar a preensão, o transporte e a liberação por chamadas encadeadas ou JSON. Comparamos o desempenho de TypeScript, Rust nativo e WebAssembly.

Os 27 ciclos foram concluídos. Dois workers do Node executaram duas simulações de braços e duas de corpos humanos. A contagem de passos, os picos e as configurações articulares finais coincidiram com a execução em série. O módulo WASM opcional faz a amostragem de trajetórias cúbicas. A comparação de cinemática inversa de três articulações abrange apenas o núcleo de cálculo.

| IK × 1,024 | p50 (µs) | p95 (µs) |
| --- | ---: | ---: |
| TypeScript | 1009.2 | 1091.1 |
| Rust → WASM (direct) | 880.6 | 929.5 |
| Rust → WASM (copy) | 845.6 | 1012.5 |
| Rust (native) | 708.2 | 759.7 |

---

## Motion 0.18 / 0.19 · Limites dos atuadores e transições de contato

A versão 0.18 estima os esforços articulares a partir da inércia, da gravidade e das forças externas. A 0.19 verifica a varredura das cápsulas dos elos e coordena a preensão, o transporte e a liberação.

Os 27 ciclos com 3, 8 ou 14 kg a 60–240 Hz foram concluídos com pico de elevação por braço inferior a 78,88 N. Com limite de 40 N por braço, o caso de 14 kg parou durante a transferência da carga. O modelo pressupõe acoplamento ideal e exclui contatos intencionais.

---

## Motion 0.16 / 0.17 · Transporte com dois braços e equilíbrio dinâmico

A versão 0.16 coordena dois pontos de preensão e replaneja após a frenagem. A 0.17 verifica o equilíbrio a cada passo com a inércia dos elos, o momento e as reações do solo.

As 27 simulações com cargas de 3, 8 e 14 kg a 60–240 Hz concluíram o desvio. A margem mínima do centro de pressão por quadro superou 25 mm. A folga entre o disco da carga e o obstáculo móvel durante a varredura superou 20 mm. A varredura exclui os elos dos braços.

---

## Motion 0.14 / 0.15 · Superfícies móveis e forças de contato

A versão 0.14 acompanha pontos materiais da malha deformável. A 0.15 inclui aderência e deslizamento, realimentação de força e torque e distribuição de cargas com restrições.

Em nove varreduras de 12 N a 60–240 Hz, o erro máximo de força após o início do percurso ficou abaixo de 0,121 N. Em duas plataformas independentes com meta total de 24 N, após 0,5 s os erros máximos da força normal total e de seu momento ficaram abaixo de 0,234 N e 0,078 N·m. O momento do atrito foi excluído.

---

## Motion 0.13.1 · Corredores e mudança de alvo em movimento

O planejador verifica toda a curva do centro da ferramenta dentro de cada caixa reduzida. A mudança de alvo mantém a continuidade até a terceira derivada da posição e a aceleração angular. Se a mudança for rejeitada, a trajetória anterior permanece ativa.

Nove simulações de pórtico a 60, 120 e 240 Hz trocaram a saída durante o movimento. A folga mínima medida por quadro entre a borda da ferramenta e o limite atribuído foi de 16,34 mm. O teste avaliou apenas a ferramenta.

---

## Motion 0.13 · Planejamento de poses e controle híbrido de força e posição

Uma trajetória se adapta a diferentes comprimentos de braço, limites articulares e proporções corporais. Gestos relativos admitem amplitudes menores autorizadas. O controle segue a tangente da superfície e regula a força normal.

Em sete simulações com superfície móvel e alvo de 12 N, o erro máximo de força ficou abaixo de 0,242 N e o do centro da sonda abaixo de 0,020 mm após o início do percurso. Usamos um modelo concentrado de duas camadas. A medição exclui o contato inicial e não houve calibração física.

---

## Avatar 0.4 · Calibração corporal e caminhada contínua

Usamos as medidas do tronco e de cada perna. Em piso plano é possível caminhar, mudar de personagem ou cadência e parar com os pés juntos. Roupas justas podem herdar os pesos do esqueleto e as formas corporais compatíveis.

Dois modelos avançaram e voltaram com cada pé. O erro de altura da sola ficou abaixo de 0,001 mm em 320 leituras da malha deformada. Medimos apenas a geometria simulada. A caminhada segue um padrão predefinido sem equilíbrio dinâmico nem adaptação ao terreno.

---

## Avatar 0.3 · Troca de personagem durante um passo

Ao selecionar um GLB compatível, o solucionador de corpo inteiro se ajusta à altura e ao comprimento de cada braço. A troca preserva o alvo global e a fase do passo. O comprimento das pernas é estimado pela altura.

Quatro personagens alcançaram o mesmo alvo no navegador. Em 18 simulações de avanço e retorno em piso plano, o deslocamento do tornozelo de apoio ficou abaixo de 0,001 mm. A medição abrange apenas as articulações do esqueleto. Os 160 testes locais passaram.

---

## Avatar 0.2 · Coordenação dos ombros e do olhar

Cada braço usa sua própria medida. Os gestos relativos mudam suavemente de direção e os alvos globais permanecem fixos. Os olhos se movem antes da cabeça sem alterar os contatos físicos.

Em um modelo de 1,70 m com o alvo 0,68 m à frente do ombro, a assistência reduziu o erro da palma de 25,02 para 4,09 mm após 1,5 s a 120 Hz. Os 151 testes locais passaram.

---

## Avatar 0.1 · Expression 0.1 · Human 0.13 — Adaptação de movimentos e expressões

As duas demonstrações permitem escolher dois personagens Rocketbox, Walker ou o esqueleto e abrir arquivos MPFB compatíveis localmente. O rosto em destaque mostra olhar, piscadas, sorriso, mandíbula e oito formatos de boca. A respiração e a oscilação afetam apenas a imagem.

Os 145 testes locais passaram.

[Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) · MIT · Male Adult 04 / Female Adult 07

---

## Motion 0.12.6 & Rig 0.7.3 · Personagem 3D e rastreamento do eixo da ferramenta

Nas demonstrações dos dois braços e do corpo inteiro, as articulações movem um personagem vestido em tempo real. Desative **Show character** para ver o esqueleto. O contato e o erro de alcance usam o esqueleto do solucionador.

O rastreamento com cinco graus de liberdade mantém a direção da ferramenta e permite a rotação axial. Os 140 testes locais passaram.

[Casual Walker · tevy](https://tevy.dev/models/casual-walker) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)

---

## Motion 0.12.5 & Rig 0.7.2 · Seguimento Multiarticular em Malha Fechada

Conectamos trajetórias de pose espacial ao solver multiarticular para que braços robóticos e esqueletos humanos sigam trajetórias 3D sob limites articulares, limites de velocidade/aceleração e guardas de segurança.

- **Seguimento em malha fechada e isolamento de falhas**: Quando limites de velocidade causam atraso, o relógio de referência desacelera ou pausa automaticamente e reporta bloqueio após timeout; guardas de segurança ou alvos inviáveis preservam intactos a pose e o relógio.
- **Restrições flexíveis de orientação**: Permite liberar a rotação local quando a posição tem prioridade, evitando travamentos por sobre-restrição.

### Benchmarks de Seguimento (tolerância: 1 mm posição / 0.003 rad rotação)

**Braço robótico (120 Hz)**

| Caso (comprimento / limite inferior / velocidade máx.) | Status | Progresso | Erro Pico Posição | Erro Pico Rotação | Velocidade Pico |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Braço padrão (0.31 m / 0.1 / 2.0 rad/s) | Concluído | 100% | 0.170 mm | 8.3×10⁻⁶ rad | 0.966 rad/s |
| Braço longo (0.39 m / 0.1 / 2.0 rad/s) | Concluído | 100% | 0.069 mm | 6.7×10⁻⁶ rad | 0.720 rad/s |
| Baixa velocidade (0.31 m / 0.1 / 0.55 rad/s) | Concluído | 100% | 1.664 mm | 5.1×10⁻⁴ rad | 0.550 rad/s |
| Limite apertado (0.31 m / 1.2 / 2.0 rad/s) | Interrompido | 58.2% | 1.175 mm | 8.3×10⁻⁶ rad | 0.919 rad/s |
| Braço curto (0.26 m / 0.1 / 2.0 rad/s) | Interrompido | 61.8% | 2.010 mm | 1.2×10⁻⁵ rad | 2.000 rad/s |

Verificado também em 60 / 120 / 240 Hz: o erro pico converge monotonicamente com maior frequência (braço padrão: 0.243 mm → 0.134 mm).

**Corpo humano completo com pés fixos (120 Hz)**

| Altura / Caso | Status | Progresso | Erro Pico Posição | Erro Pico Rotação | Desvio dos Pés |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1.55 m · Caminho padrão | Concluído | 100% | 0.499 mm | 2.7×10⁻⁴ rad | ~1.0×10⁻¹⁵ m |
| 1.85 m · Caminho padrão | Concluído | 100% | 0.379 mm | 2.5×10⁻⁴ rad | ~9.8×10⁻¹⁶ m |
| 1.55 m · Alvo elevado (orientação estrita) | Interrompido | 52.6% | 1.114 mm | 7.1×10⁻⁴ rad | ~8.1×10⁻¹⁶ m |
| 1.85 m · Alvo elevado (orientação estrita) | Interrompido | 53.9% | 1.153 mm | 8.1×10⁻⁴ rad | ~8.2×10⁻¹⁶ m |
| 1.55 m · Alvo elevado (rotação local livre) | Concluído | 100% | 0.040 mm | 0.328 rad | ~1.4×10⁻¹⁵ m |
| 1.85 m · Alvo elevado (rotação local livre) | Concluído | 100% | 0.032 mm | 0.283 rad | ~9.4×10⁻¹⁶ m |

- **Verificação**: **138 testes automatizados aprovados**; política de licença em duas faixas definida (gratuito ≤ 10 pessoas; licença comercial > 10 pessoas).

---

## Motion 0.12.4 · Protótipo de Curvas Espaciais e Trajetórias de Pose

Desacoplamento entre caminho geométrico, perfil de velocidade e orientação de ferramenta, permitindo ajustar limites em curvas e paradas sem alterar a geometria.

| Limite Aceleração Lateral | Pico Lateral Amostrado | Velocidade na Curva Fechada | Duração Total |
| :--- | :--- | :--- | :--- |
| 0.4 m/s² | 0.383 m/s² | 0.425 m/s | 4.270 s |
| 1.6 m/s² | 1.504 m/s² | 0.851 m/s | 2.924 s |

- **Verificação**: 132 testes aprovados, verificações desktop/mobile e 5 pacotes validados offline.

---

## Linha de Base Physora 0.2 (Rig 0.7.1 · Motion 0.12.1 · Human 0.12.0 · Surface 0.11.0)

- 20 cadeias a 120 Hz: mediana reduzida de ~2.03 ms para **0.38 ms**;
- Corpo humano de 81 nós a 120 Hz: mediana reduzida de ~1.33 ms para **0.61 ms**;
- Os cinco benchmarks históricos mantiveram resultados idênticos; 123 testes aprovados.

---

## Motion 0.11 · Adaptação Geométrica e Retorno Complacente

Adaptação automática de movimentos conforme estatura, comprimento de braços e proporções mecânicas, separando gestos livres de contatos físicos no espaço do mundo. Em pressão alvo de 12 mm com retorno ativo, o braço cede suavemente para 9.20 mm e 4.94 N (vs. 12.00 mm e 7.05 N sem retorno). 96 testes aprovados.

---

## Resumo de Marcos Anteriores (Motion 0.10 ~ 0.1)

- **Motion 0.10**: Materiais deformáveis multicamada, controle de força constante, distribuição multiponto e acoplamento bidirecional rígido (a 12 N: núcleo macio 13.76 mm vs. firme 6.95 mm); 84 testes.
- **Motion 0.9**: Aceleração ~50× em consultas de malhas grandes (131,072 triângulos: 0.584 ms → **0.0116 ms**), detecção contínua antitunelamento e arrasto em curvas; 72 testes.
- **Motion 0.8**: Coordenação multipista e contato em malhas com skinning (3,560 vértices a 120 Hz, P95 0.956 ms, erro < 0.001 mm); 64 testes.
- **Motion 0.7**: Contato deformável em superfícies planas e curvas rotativas, arrasto multiponto e transições contínuas (11,481 vértices: plano P95 0.113 ms / curva 0.172 ms); 57 testes.
- **Motion 0.6**: Previsão contínua de colisão entre quadros, acionamento suave limitado e desvio ativo; 50 testes.
- **Motion 0.5**: Retargeting GLB local, autocolisão e protótipo de superfície deformável sem dependências; 41 testes.
- **Motion 0.4**: Separação total entre `@physora/rig` (~7 KB) e `@physora/human` (~3 KB); 29 testes.
- **Motion 0.3**: Resolução 3D multiarticular com proteção contra hiperextensão (0 inversões em 1,800 quadros, erro < 1 mm); 23 testes.
- **Motion 0.2**: Movimento contínuo suave, mesclagem multipista, desvio de obstáculos e preensão física (3,000 resoluções: TS 2.863 ms vs. Rust/WASM 2.471 ms); 16 testes.
- **Motion 0.1**: Módulo de movimento independente e benchmark TS vs. Rust/WASM (30,000 trajetórias: TS 128.4 μs vs. Rust/WASM direto 85.1 μs, erro numérico zero); 9 testes.

---

## Visão Fundadora e Princípios

> **Simple things should be simple. Complex things should be possible. New technologies should be pluggable.**

Princípios de design: `Simple First`, `AI Native`, `Physics Aware`, `Motion Native`, `Representation Agnostic`, `Web Native`, `Modular`, `Open by Design`.
