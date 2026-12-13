# Hoja de Ruta de Physora

[English](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ko.md) | **Español** | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ar.md)

[Descripción general](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.es.md) · [Registro de desarrollo](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.es.md) · [Repositorio en GitHub](https://github.com/Paulzhang2023/Physora)

**Physora 0.2 es un hito a nivel de sistema.** Desde el SDK 0.31.0 todos los paquetes comparten una versión. Las entradas anteriores conservan su numeración original.

---

## Physora 0.2 · Movimiento Curvo y Planificación de Trayectorias

| Línea | Etapa y Prioridad | Objetivos Principales |
| :--- | :--- | :--- |
| Desacoplamiento de Ruta y Tiempo | 0.12.4 ~ 0.12.5 · P0 | Curvas espaciales independientes, límite automático de velocidad en curvas, paso suave y paradas explícitas |
| Velocidad Restringida y Replanificación en Vivo | 0.12.5 / 0.12.8 · P0/P1 | Arranque/parada suaves bajo límites estrictos de velocidad y aceleración, sincronización multieje y replanificación en tiempo real |
| Trayectorias de Pose Espacial | 0.12.6 · P0 | Base temporal compartida para traslación y rotación con continuidad en giros amplios y rotaciones puras |
| Suavizado Global Multipunto | 0.12.7 · P1 | Generación de trayectorias globalmente suaves a través de múltiples puntos de paso con soporte progresivo para corredores de seguridad |

---

## Base de Ingeniería y Control Interactivo

| Etapa | Entregables Principales |
| :--- | :--- |
| **0.12.1 ~ 0.12.2** | Optimización de baja asignación de memoria en solvers, estabilidad a alta frecuencia y regresión numérica |
| **0.12.3** | Evaluación de prototipos opcionales de aceleración Rust/WASM para alta concurrencia, manteniendo TypeScript puro por defecto |
| **0.13** | Complianza espacial y control híbrido fuerza/posición (fuerza normal + seguimiento tangencial de trayectoria) |
| **0.14** | Seguimiento continuo de contacto, adaptación a deformación y detección de movimiento relativo en superficies dinámicas |
| **0.15** | Retroalimentación multieje de fuerza/par, respuesta de fricción y distribución de carga multipunto |
| **0.16** | Agarre coordinado bimanual/multiefector, restricciones de lazo cerrado y replanificación ante obstáculos dinámicos |
| **0.17** | Inercia, momento y control de equilibrio dinámico |

---

## Progreso Actual

- **0.12.1 ~ 0.12.2**: Completada la optimización a alta frecuencia y la regresión numérica; tiempos medianos a 120 Hz reducidos drásticamente preservando los resultados históricos. [Ver registro de desarrollo](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.es.md)
- **0.12.3**: La evaluación opcional de lotes nativos/WASM sigue planificada; TypeScript puro sin toolchain sigue siendo el estándar.
- **0.12.4**: Completados los prototipos locales de curvas espaciales, límite automático en curvas, trayectorias de pose y suavizado multipunto.
- **0.12.5**: Completada la verificación de seguimiento de pose en lazo cerrado con el solver multiarticular a 60 / 120 / 240 Hz en múltiples longitudes de brazo y escenarios humanos de pies fijos, con **138 pruebas aprobadas**. [Ver registro de desarrollo](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.es.md)
- **Avatar 0.1 / Expression 0.1** · Adaptación de movimiento y expresiones. Se evaluarán más esqueletos, medidas corporales y deformaciones de la ropa.
- **Avatar 0.2** · Coordinación de hombros y mirada · Cada brazo se adapta a su longitud medida. Los gestos relativos cambian de dirección suavemente y los objetivos en coordenadas globales permanecen fijos. Los ojos se adelantan a la cabeza sin modificar los contactos físicos.
- **Avatar 0.3** · Cambio de personaje durante un paso · Al seleccionar un GLB compatible, el solucionador de cuerpo entero se ajusta a la estatura y la longitud de cada brazo. Se mantienen el objetivo global y la fase del paso. La longitud de las piernas se estima a partir de la estatura.
- **Avatar 0.4** · Calibración corporal y marcha continua · Se usan las medidas del torso y de cada pierna. En terreno llano se puede caminar, cambiar de personaje o cadencia y detenerse con los pies juntos. Las prendas ajustadas pueden heredar los pesos del esqueleto y las formas corporales compatibles.
- **Motion 0.13** · Planificación de poses y control híbrido de fuerza y posición · Una trayectoria se adapta a distintas longitudes de brazo, límites articulares y proporciones corporales. Los gestos relativos admiten amplitudes reducidas autorizadas. El control sigue la tangente de la superficie y regula la fuerza normal.
- **Motion 0.13.1** · Corredores y cambio de objetivo en movimiento · El planificador comprueba la curva completa del centro de la herramienta dentro de cada caja reducida. Al cambiar de objetivo mantiene la continuidad hasta la tercera derivada de la posición y la aceleración angular. Si rechaza el cambio, conserva la trayectoria anterior.
- **Motion 0.14 / 0.15** · Superficies móviles y fuerzas de contacto · 0.14 sigue puntos materiales de una malla deformable. 0.15 añade adherencia y deslizamiento, realimentación de fuerza y par, y reparto de cargas con restricciones.
- **Motion 0.16 / 0.17** · Transporte con dos brazos y equilibrio dinámico · 0.16 coordina dos puntos de agarre y replantea la ruta tras frenar. 0.17 comprueba el equilibrio en cada paso a partir de la inercia de los eslabones, el momento y las reacciones del suelo.
- **Motion 0.18 / 0.19** · Límites de actuadores y transiciones de contacto · 0.18 estima los esfuerzos articulares a partir de la inercia, la gravedad y las fuerzas externas. 0.19 comprueba el barrido de cápsulas de los eslabones y coordina agarre, transporte y liberación.
- **Motion 0.20** · Órdenes de movimiento y ejecución por lotes · Una cola común permite programar el agarre, el transporte y la liberación mediante llamadas encadenadas o JSON. Se comparó el rendimiento de TypeScript, Rust nativo y WebAssembly.
- **Motion 0.21 / 0.22** · Grafos de tareas y transporte cooperativo · La versión 0.21 añade bifurcaciones, esperas con límite de tiempo, pausa y reanudación. En la 0.22 varios mecanismos comparten una carga. Las articulaciones se actualizan juntas tras verificar fuerzas de contacto, límites de los actuadores, equilibrio y colisiones de los eslabones seleccionados.
- **Motion 0.23** · Dinámica de pie y reclutamiento muscular · Se aplican las reacciones del suelo a los pies y se estima la activación según el par articular, la longitud y la velocidad de las fibras. Un paso inviable conserva la postura anterior.
- **Motion 0.24** · Núcleos de Rust y WebAssembly · La cinemática inversa plana reutiliza los pivotes. WASM SIMD permite calcular las transformaciones globales en 3D.
- **Motion 0.25** · Instrucciones en lenguaje natural y validación · Una gramática limitada en chino e inglés o un modelo opcional propone el traslado de una caja. La demostración verifica una simulación independiente antes de habilitar la reproducción.
- **Motion 0.25.1** · Motion DSL v1 e interfaz de planificación · La aplicación proporciona el objetivo, el estado actual y las capacidades disponibles. Un futuro modelo podrá proponer un grafo de acciones o decidir cómo dividir y revisar la tarea.
- **Motion 0.26** · RigidCarry · Tres brazos transportan una carga de 6 kg y la giran 90°. Una colisión en el trayecto detiene el paso de todo el equipo.
- **Motion 0.27** · MotionPlugins · Los complementos por actor validan argumentos DSL, expanden comandos y pueden vetar un paso.
- **Motion 0.28** · MotionScene · Los vecinos y compañeros de equipo se agrupan. Los grupos independientes se procesan en paralelo y el fotograma se confirma en bloque.
- **Motion 0.29** · firstSphereImpact · Las esferas opcionales detectan el primer contacto entre grupos en movimiento lineal y bloquean el paso entero.
- **Motion 0.30** · replayScene · Una instantánea permite abrir otra rama de simulación. La reproducción compara también los pasos rechazados e indica la primera diferencia.
- **SDK 0.31.0** · Las trayectorias, el control, la dinámica, las escenas, el DSL y los núcleos de cálculo tienen paquetes separados. Motion conserva las entradas anteriores y Avatar ya no depende de Motion.

---

## Requisitos de ingeniería

1. Asigne a cada paquete una sola responsabilidad principal y documente su alcance.
2. El cálculo general no debe depender de las capas médicas, de modelos humanos o de renderizado.
3. Antes de implementar una función, identifique el módulo responsable, sus dependencias y la dirección de cada una.
4. Instale el archivo de cada paquete publicable en un proyecto consumidor aislado y pruebe sus entradas públicas sin enlaces al espacio de trabajo.
5. Todo módulo nuevo debe superar las comprobaciones de límites arquitectónicos. Declare las dependencias permitidas. Se prohíben los ciclos y las dependencias de paquetes públicos hacia paquetes privados.
6. Priorice la composición, la sustitución, la facilidad de prueba y la compatibilidad con versiones anteriores. Pruebe los usos existentes y documente el impacto y la migración si la incompatibilidad es inevitable.

---

## Estándares Continuos de Ingeniería

- **Determinismo y reproducibilidad**: Resultados reproducibles bajo la misma versión, runtime y paso temporal, con cotas explícitas entre plataformas.
- **Benchmarks de alta frecuencia**: Cobertura continua a 60 / 120 / 240 Hz desde cadenas individuales hasta escenarios masivos, vigilando latencia de cola y memoria.
- **Desacoplamiento modular**: Los paquetes centrales de movimiento, rig y superficie permanecen sin dependencias de renderizador y empaquetables de forma independiente.

---

## Plan de Licencia y Publicación

- **Uso Gratuito**: Gratuito para desarrolladores individuales, investigación académica y **equipos pequeños de 10 personas o menos (≤ 10 personas)**.
- **Licencia Comercial**: Requerida para **equipos u organizaciones de más de 10 personas (> 10 personas)**. Contacta con [@Paulzhang2023](https://github.com/Paulzhang2023).
- El archivo formal `LICENSE` y los paquetes npm se publicarán junto con el código fuente una vez estabilizados los contratos de API.
