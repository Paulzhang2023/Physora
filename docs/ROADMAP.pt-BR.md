# Roteiro do Physora

[English](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.es.md) | **Português** | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ar.md)

[Visão geral](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.pt-BR.md) · [Registro de desenvolvimento](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.pt-BR.md) · [Repositório no GitHub](https://github.com/Paulzhang2023/Physora)

**Physora 0.2 é um marco em nível de sistema.** A partir do SDK 0.31.0 todos os pacotes usam a mesma versão. Os registros anteriores mantêm a numeração original.

---

## Physora 0.2 · Movimento Curvo e Planejamento de Trajetórias

| Frente | Etapa e Prioridade | Objetivos Principais |
| :--- | :--- | :--- |
| Desacoplamento de Caminho e Tempo | 0.12.4 ~ 0.12.5 · P0 | Curvas espaciais independentes, limite automático de velocidade em curvas, passagem suave e paradas explícitas |
| Velocidade Restrita e Replanejamento Online | 0.12.5 / 0.12.8 · P0/P1 | Partida/parada suaves dentro de limites estritos de velocidade e aceleração, sincronização multieixo e replanejamento contínuo em execução |
| Trajetórias de Pose Espacial | 0.12.6 · P0 | Base temporal compartilhada entre translação e rotação, garantindo continuidade em grandes ângulos e rotações puras |
| Suavização Global Multiponto | 0.12.7 · P1 | Geração automática de trajetórias globalmente suaves entre múltiplos pontos de passagem, com suporte progressivo a corredores de segurança |

---

## Base de Engenharia e Controle Interativo

| Etapa | Entregas Principais |
| :--- | :--- |
| **0.12.1 ~ 0.12.2** | Otimização de baixa alocação nos solvers, estabilidade em alta frequência e regressão de consistência numérica |
| **0.12.3** | Avaliação de protótipos opcionais de aceleração Rust/WASM para alta concorrência, mantendo TypeScript puro como padrão |
| **0.13** | Complacência espacial e controle híbrido força/posição (força normal + rastreamento tangencial de caminho) |
| **0.14** | Rastreamento contínuo de contato, adaptação à deformação e detecção de movimento relativo em superfícies dinâmicas |
| **0.15** | Retorno multieixo de força/torque, resposta de atrito e distribuição de carga multiponto |
| **0.16** | Preensão coordenada bimanual/multiefetor, restrições de malha fechada e replanejamento diante de obstáculos dinâmicos |
| **0.17** | Inércia, momento e controle de equilíbrio dinâmico |

---

## Progresso Atual

- **0.12.1 ~ 0.12.2**: Otimização em alta frequência e regressão numérica concluídas; tempos medianos a 120 Hz reduzidos drasticamente mantendo consistência com resultados históricos. [Ver registro de desenvolvimento](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.pt-BR.md)
- **0.12.3**: A avaliação opcional em lote nativo/WASM segue planejada; TypeScript puro sem toolchain permanece como padrão.
- **0.12.4**: Protótipos locais de curvas espaciais, limite automático em curvas, trajetórias de pose e suavização multiponto concluídos.
- **0.12.5**: Validação de seguimento de pose em malha fechada com o solver multiarticular a 60 / 120 / 240 Hz em diferentes comprimentos de braço e cenários humanos de pés fixos concluída, com **138 testes aprovados**. [Ver registro de desenvolvimento](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.pt-BR.md)
- **Avatar 0.1 / Expression 0.1** · Adaptação de movimentos e expressões. As próximas etapas incluem mais esqueletos, medidas corporais e deformação de roupas.
- **Avatar 0.2** · Coordenação dos ombros e do olhar · Cada braço usa sua própria medida. Os gestos relativos mudam suavemente de direção e os alvos globais permanecem fixos. Os olhos se movem antes da cabeça sem alterar os contatos físicos.
- **Avatar 0.3** · Troca de personagem durante um passo · Ao selecionar um GLB compatível, o solucionador de corpo inteiro se ajusta à altura e ao comprimento de cada braço. A troca preserva o alvo global e a fase do passo. O comprimento das pernas é estimado pela altura.
- **Avatar 0.4** · Calibração corporal e caminhada contínua · Usamos as medidas do tronco e de cada perna. Em piso plano é possível caminhar, mudar de personagem ou cadência e parar com os pés juntos. Roupas justas podem herdar os pesos do esqueleto e as formas corporais compatíveis.
- **Motion 0.13** · Planejamento de poses e controle híbrido de força e posição · Uma trajetória se adapta a diferentes comprimentos de braço, limites articulares e proporções corporais. Gestos relativos admitem amplitudes menores autorizadas. O controle segue a tangente da superfície e regula a força normal.
- **Motion 0.13.1** · Corredores e mudança de alvo em movimento · O planejador verifica toda a curva do centro da ferramenta dentro de cada caixa reduzida. A mudança de alvo mantém a continuidade até a terceira derivada da posição e a aceleração angular. Se a mudança for rejeitada, a trajetória anterior permanece ativa.
- **Motion 0.14 / 0.15** · Superfícies móveis e forças de contato · A versão 0.14 acompanha pontos materiais da malha deformável. A 0.15 inclui aderência e deslizamento, realimentação de força e torque e distribuição de cargas com restrições.
- **Motion 0.16 / 0.17** · Transporte com dois braços e equilíbrio dinâmico · A versão 0.16 coordena dois pontos de preensão e replaneja após a frenagem. A 0.17 verifica o equilíbrio a cada passo com a inércia dos elos, o momento e as reações do solo.
- **Motion 0.18 / 0.19** · Limites dos atuadores e transições de contato · A versão 0.18 estima os esforços articulares a partir da inércia, da gravidade e das forças externas. A 0.19 verifica a varredura das cápsulas dos elos e coordena a preensão, o transporte e a liberação.
- **Motion 0.20** · Comandos de movimento e execução em lote · Uma fila comum permite programar a preensão, o transporte e a liberação por chamadas encadeadas ou JSON. Comparamos o desempenho de TypeScript, Rust nativo e WebAssembly.
- **Motion 0.21 / 0.22** · Grafos de tarefas e transporte cooperativo · A versão 0.21 inclui ramificações condicionais, espera com prazo, pausa e retomada. Na 0.22, mecanismos independentes compartilham uma carga. As juntas são atualizadas em conjunto após verificar forças de contato, limites dos atuadores, equilíbrio e colisões dos elos selecionados.
- **Motion 0.23** · Dinâmica em pé e recrutamento muscular · O modelo aplica as reações do solo aos pés e estima a ativação pelo torque articular, comprimento e velocidade das fibras. Um passo inviável preserva a postura anterior.
- **Motion 0.24** · Núcleos Rust e WebAssembly · A cinemática inversa plana reutiliza os pivôs. WASM SIMD permite calcular transformações globais em 3D.
- **Motion 0.25** · Instruções em linguagem natural e validação · Uma gramática limitada em chinês e inglês ou um modelo opcional propõe o transporte de uma caixa. A demonstração valida uma simulação independente antes de liberar a reprodução.
- **Motion 0.25.1** · Motion DSL v1 e interface de planejamento · O aplicativo fornece o objetivo, o estado atual e os recursos disponíveis. Um futuro modelo poderá propor um grafo de ações ou decidir como decompor e revisar a tarefa.
- **Motion 0.26** · RigidCarry · Três braços transportam uma carga de 6 kg e a giram 90°. Uma colisão no trajeto impede o avanço de toda a equipe.
- **Motion 0.27** · MotionPlugins · Plugins por ator validam argumentos DSL, expandem comandos e podem vetar um passo.
- **Motion 0.28** · MotionScene · Vizinhos e colegas de equipe ficam juntos. Grupos independentes são processados em paralelo e o quadro é confirmado por inteiro.
- **Motion 0.29** · firstSphereImpact · Esferas opcionais detectam o primeiro contato entre grupos em movimento linear e bloqueiam o passo inteiro.
- **Motion 0.30** · replayScene · Uma captura do estado permite ramificar a simulação. A reprodução também compara os passos rejeitados e indica a primeira divergência.
- **SDK 0.31.0** · Trajetórias, controle, dinâmica, cenas, DSL e núcleos de cálculo têm pacotes separados. Motion mantém os pontos de entrada anteriores e Avatar deixou de depender de Motion.

---

## Requisitos de engenharia

1. Defina uma única responsabilidade principal por pacote e documente seu escopo.
2. A camada de cálculo geral não pode depender das camadas médica, de modelos humanos ou de renderização.
3. Antes de implementar uma funcionalidade, identifique o módulo responsável, suas dependências e a direção de cada uma.
4. Instale o arquivo de cada pacote publicável em um projeto consumidor isolado e teste suas entradas públicas sem vínculos com o espaço de trabalho.
5. Todo módulo novo deve passar nas verificações de limites arquiteturais. Declare as dependências permitidas. Proíba ciclos e dependências de pacotes públicos em pacotes privados.
6. Priorize a composição, a substituição, a facilidade de teste e a compatibilidade com versões anteriores. Valide os usos existentes e documente o impacto e a migração se a incompatibilidade for inevitável.

---

## Padrões Contínuos de Engenharia

- **Determinismo e reprodutibilidade**: Resultados reproduzíveis na mesma versão, runtime e passo temporal, com margens explícitas entre plataformas.
- **Benchmarks de alta frequência**: Cobertura contínua em 60 / 120 / 240 Hz de cadeias simples a cenários massivos, monitorando latência de cauda e memória.
- **Desacoplamento modular**: Pacotes centrais de movimento, rig e superfície mantêm zero dependência de renderizador e empacotamento independente.

---

## Plano de Licenciamento e Lançamento

- **Uso Gratuito**: Gratuito para desenvolvedores individuais, pesquisa acadêmica e **equipes pequenas de até 10 pessoas (≤ 10 pessoas)**.
- **Licença Comercial**: Necessária para **equipes ou organizações com mais de 10 pessoas (> 10 pessoas)**. Entre em contato com [@Paulzhang2023](https://github.com/Paulzhang2023).
- O arquivo formal `LICENSE` e os pacotes npm serão publicados junto com o código-fonte assim que os contratos de API estabilizarem.
