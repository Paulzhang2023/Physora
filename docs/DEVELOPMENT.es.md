# Registro de Desarrollo de Physora

[English](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ko.md) | **Español** | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ar.md)

[Descripción general](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.es.md) · [Hoja de ruta](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.es.md) · [Repositorio en GitHub](https://github.com/Paulzhang2023/Physora)

Este registro documenta la evolución por versiones de Physora y los resultados de simulación local por software (medidos en Apple M5 Pro, Node.js 24; sin calibración en hardware físico).

---

## SDK 0.31.0

Se comprueban los eslabones móviles de ambos brazos durante el traslado. En una prueba local separada, un modelo de lenguaje recibió información sobre una colisión y una indicación de desvío. La nueva ruta pasó la simulación. La demo pública usa reglas locales.

La prioridad es el control de precisión con realimentación de contacto. Los resultados proceden de simulaciones sin calibración física. El agarre y la liberación se pausan si los puntos de acoplamiento se desalinean. Entre 60 y 240 Hz, el error de fuerza tras la estabilización fue inferior al 2 % para un objetivo de 12 N.

Desde el SDK 0.31.0 todos los paquetes comparten una versión. Las entradas anteriores conservan su numeración original.

Las trayectorias, el control, la dinámica, las escenas, el DSL y los núcleos de cálculo tienen paquetes separados. Motion conserva las entradas anteriores y Avatar ya no depende de Motion.

Se comprobaron las dependencias de 16 paquetes. Los 13 paquetes públicos se instalaron por separado sin conexión y pasaron las <!-- tests -->311<!-- /tests --> pruebas locales.

---

## Motion 0.29 / 0.30

**Motion 0.29** · Las esferas opcionales detectan el primer contacto entre grupos en movimiento lineal y bloquean el paso entero.

**Motion 0.30** · Una instantánea permite abrir otra rama de simulación. La reproducción compara también los pasos rechazados e indica la primera diferencia.

Dos hilos reprodujeron la ejecución en serie, incluido el contacto al 31,25 % del paso rechazado y el reintento exitoso con un paso más corto.

---

## Motion 0.26 / 0.27 / 0.28

**Motion 0.26** · Tres brazos transportan una carga de 6 kg y la giran 90°. Una colisión en el trayecto detiene el paso de todo el equipo.

**Motion 0.27** · Los complementos por actor validan argumentos DSL, expanden comandos y pueden vetar un paso.

**Motion 0.28** · Los vecinos y compañeros de equipo se agrupan. Los grupos independientes se procesan en paralelo y el fotograma se confirma en bloque.

Con 2048 actores, los 8 fotogramas medidos tras el calentamiento coincidieron. Mediana en ms por fotograma para 1 y 32 cálculos de cinemática inversa plana por actor (serie → cuatro hilos) · `1 × IK  11.88 → 12.42 ms` · `32 × IK  86.30 → 30.83 ms`

---

## Motion 0.25.1 · Motion DSL v1 e interfaz de planificación

La aplicación proporciona el objetivo, el estado actual y las capacidades disponibles. Un futuro modelo podrá proponer un grafo de acciones o decidir cómo dividir y revisar la tarea.

Un ejemplo de cámara sin conexión rechazó una ruta obstruida y validó otra. Las dos propuestas eran datos de prueba. El SDK comprueba la solicitud y la versión de la escena. La aplicación elige el modelo y los reintentos.

---

## Motion 0.25 · Instrucciones en lenguaje natural y validación

Una gramática limitada en chino e inglés o un modelo opcional propone el traslado de una caja. La demostración verifica una simulación independiente antes de habilitar la reproducción.

De 48 casos de gramática, 24 se completaron y reprodujeron, 8 superaron los límites de los actuadores y 16 excedieron la altura disponible. Se probó el adaptador con un servicio simulado. Falta evaluar la precisión de un modelo real.

---

## Motion 0.24 · Núcleos de Rust y WebAssembly

Se compara la velocidad del cálculo del movimiento en distintos entornos.

Con 1024 personajes de 64 huesos, la mediana fue de 851 µs en TypeScript, 239 µs con datos en WASM y 424 µs con copias. Para 1024 objetivos de tres articulaciones, TypeScript optimizado superó a WASM. Se excluyó el renderizado.

---

## Motion 0.23 · Dinámica de pie y reclutamiento muscular

Se aplican las reacciones del suelo a los pies y se estima la activación según el par articular, la longitud y la velocidad de las fibras. Un paso inviable conserva la postura anterior.

Se completaron 27 elevaciones simuladas de la palma de 8 cm con tres cuerpos, fuerzas descendentes de 0–80 N y frecuencias de 60–240 Hz. El margen mínimo superó 44 mm. Se usaron una base fija y grupos musculares sintéticos sin calibración clínica.

---

## Motion 0.21 / 0.22 · Grafos de tareas y transporte cooperativo

La versión 0.21 añade bifurcaciones, esperas con límite de tiempo, pausa y reanudación. En la 0.22 varios mecanismos comparten una carga. Las articulaciones se actualizan juntas tras verificar fuerzas de contacto, límites de los actuadores, equilibrio y colisiones de los eslabones seleccionados.

Dos plataformas cartesianas completaron los 54 traslados simulados con cargas de 3, 8 o 14 kg, tres posiciones del centro de masa, dos destinos y frecuencias de 60 a 240 Hz. Tras una interrupción y un paso rechazado, la trayectoria coincidió con la ejecución continua. La carga se mantuvo horizontal y se comprobaron las colisiones entre las almohadillas de apoyo.

---

## Motion 0.20 · Órdenes de movimiento y ejecución por lotes

Una cola común permite programar el agarre, el transporte y la liberación mediante llamadas encadenadas o JSON. Se comparó el rendimiento de TypeScript, Rust nativo y WebAssembly.

Se completaron 27 ciclos. La posición final, el número de pasos y las cargas máximas coincidieron en serie y en paralelo.

| IK × 1,024 | p50 (µs) | p95 (µs) |
| --- | ---: | ---: |
| TypeScript | 1009.2 | 1091.1 |
| Rust → WASM (direct) | 880.6 | 929.5 |
| Rust → WASM (copy) | 845.6 | 1012.5 |
| Rust (native) | 708.2 | 759.7 |

---

## Motion 0.18 / 0.19 · Límites de actuadores y transiciones de contacto

0.18 verifica las cargas y 0.19 comprueba colisiones durante el agarre, transporte y liberación.

Los 27 ciclos con 3, 8 o 14 kg a 60–240 Hz se completaron con un máximo por brazo inferior a 78,88 N de elevación. Al limitar cada brazo a 40 N, el caso de 14 kg se detuvo durante la transferencia de carga. Se supone un acoplamiento ideal y se excluyen los contactos previstos.

---

## Motion 0.16 / 0.17 · Transporte con dos brazos y equilibrio dinámico

0.16 coordina dos puntos de agarre y replantea la ruta tras frenar. 0.17 comprueba el equilibrio en cada paso a partir de la inercia de los eslabones, el momento y las reacciones del suelo.

Las 27 simulaciones con cargas de 3, 8 y 14 kg a 60–240 Hz completaron el desvío. El margen mínimo del centro de presión por fotograma superó 25 mm. La separación durante el barrido del disco de carga frente al obstáculo móvil superó 20 mm. El barrido excluye los eslabones.

---

## Motion 0.14 / 0.15 · Superficies móviles y fuerzas de contacto

0.14 sigue puntos materiales de una malla deformable. 0.15 añade adherencia y deslizamiento, realimentación de fuerza y par, y reparto de cargas con restricciones.

En nueve barridos de 12 N a 60–240 Hz, el error máximo de fuerza tras iniciar el recorrido fue inferior a 0,121 N. En dos plataformas independientes con un objetivo total de 24 N, tras 0,5 s los errores máximos de fuerza normal total y de su momento fueron inferiores a 0,234 N y 0,078 N·m. Se excluyó el momento de fricción.

---

## Motion 0.13.1 · Corredores y cambio de objetivo en movimiento

El planificador comprueba la curva completa del centro de la herramienta dentro de cada caja reducida. Al cambiar de objetivo mantiene la continuidad hasta la tercera derivada de la posición y la aceleración angular. Si rechaza el cambio, conserva la trayectoria anterior.

En nueve simulaciones de pórtico a 60, 120 y 240 Hz se cambió de salida en movimiento. La distancia mínima medida por fotograma entre el borde de la herramienta y el límite asignado fue de 16,34 mm. Solo se evaluó la herramienta.

---

## Motion 0.13 · Planificación de poses y control híbrido de fuerza y posición

Una trayectoria se adapta a distintas longitudes de brazo, límites articulares y proporciones corporales. Los gestos relativos admiten amplitudes reducidas autorizadas. El control sigue la tangente de la superficie y regula la fuerza normal.

En siete simulaciones con superficie móvil y objetivo de 12 N, el error máximo de fuerza fue inferior a 0,242 N y el del centro de la sonda a 0,020 mm tras iniciar el recorrido. Se usó un modelo concentrado de dos capas. Se excluyó el contacto inicial y no hubo calibración física.

---

## Avatar 0.4 · Calibración corporal y marcha continua

Se usan las medidas del torso y de cada pierna. En terreno llano se puede caminar, cambiar de personaje o cadencia y detenerse con los pies juntos. Las prendas ajustadas pueden heredar los pesos del esqueleto y las formas corporales compatibles.

Dos modelos avanzaron y volvieron con cada pie. El error de altura de la suela fue inferior a 0,001 mm en 320 lecturas de la malla deformada. Solo se midió la geometría simulada. La marcha sigue un patrón predefinido sin equilibrio dinámico ni adaptación al terreno.

---

## Avatar 0.3 · Cambio de personaje durante un paso

Al seleccionar un GLB compatible, el solucionador de cuerpo entero se ajusta a la estatura y la longitud de cada brazo. Se mantienen el objetivo global y la fase del paso. La longitud de las piernas se estima a partir de la estatura.

Cuatro personajes alcanzaron el mismo objetivo en el navegador. En 18 simulaciones de avance y retorno en terreno plano, el tobillo de apoyo se desplazó menos de 0,001 mm. La medición solo abarca las articulaciones del esqueleto. Se superaron las 160 pruebas locales.

---

## Avatar 0.2 · Coordinación de hombros y mirada

Cada brazo se adapta a su longitud medida. Los gestos relativos cambian de dirección suavemente y los objetivos en coordenadas globales permanecen fijos. Los ojos se adelantan a la cabeza sin modificar los contactos físicos.

En un modelo de 1,70 m con el objetivo a 0,68 m delante del hombro, la asistencia redujo el error de la palma de 25,02 a 4,09 mm tras 1,5 s a 120 Hz. Se superaron 151 pruebas locales.

---

## Avatar 0.1 · Expression 0.1 · Human 0.13 — Adaptación de movimiento y expresiones

Ambas demos permiten elegir dos personajes Rocketbox, Walker o el esqueleto, y abrir archivos MPFB compatibles en local. El primer plano muestra mirada, parpadeo, sonrisa, mandíbula y ocho formas de boca. La respiración y el balanceo son efectos visuales.

Se superaron 145 pruebas locales.

[Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) · MIT · Male Adult 04 / Female Adult 07

---

## Motion 0.12.6 & Rig 0.7.3 · Personaje 3D y seguimiento del eje de la herramienta

Las demos de ambos brazos y de cuerpo completo animan un personaje vestido a partir de las articulaciones en tiempo real. Desactiva **Show character** para ver el esqueleto. El contacto y el error de alcance se calculan sobre el esqueleto del solucionador.

El seguimiento con cinco grados de libertad mantiene la dirección de la herramienta y permite el giro axial. Se superaron las 140 pruebas locales.

[Casual Walker · tevy](https://tevy.dev/models/casual-walker) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)

---

## Motion 0.12.5 & Rig 0.7.2 · Seguimiento Multiarticular en Lazo Cerrado

Se conectaron las trayectorias de pose espacial con el solver multiarticular para que brazos robóticos y esqueletos humanos sigan trayectorias 3D bajo límites articulares, límites de velocidad/aceleración y guardas de seguridad.

- **Seguimiento en lazo cerrado y aislamiento de fallos**: Si el límite de velocidad articular genera retraso, el reloj de referencia frena o se pausa automáticamente e informa bloqueo tras agotar el tiempo; ante guardas de seguridad o tareas inviables se preservan intactos el estado y el reloj.
- **Restricciones flexibles de orientación**: Permite liberar la rotación local cuando prioriza la posición, evitando bloqueos por sobre-restricción.

### Benchmarks de Seguimiento (tolerancia: 1 mm posición / 0.003 rad rotación)

**Brazo robótico (120 Hz)**

| Caso (longitud / límite inferior / velocidad máx.) | Estado | Progreso | Error Pico Posición | Error Pico Rotación | Velocidad Pico |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Brazo estándar (0.31 m / 0.1 / 2.0 rad/s) | Completo | 100% | 0.170 mm | 8.3×10⁻⁶ rad | 0.966 rad/s |
| Brazo largo (0.39 m / 0.1 / 2.0 rad/s) | Completo | 100% | 0.069 mm | 6.7×10⁻⁶ rad | 0.720 rad/s |
| Baja velocidad (0.31 m / 0.1 / 0.55 rad/s) | Completo | 100% | 1.664 mm | 5.1×10⁻⁴ rad | 0.550 rad/s |
| Límite ajustado (0.31 m / 1.2 / 2.0 rad/s) | Detenido | 58.2% | 1.175 mm | 8.3×10⁻⁶ rad | 0.919 rad/s |
| Brazo corto (0.26 m / 0.1 / 2.0 rad/s) | Detenido | 61.8% | 2.010 mm | 1.2×10⁻⁵ rad | 2.000 rad/s |

Verificado también a 60 / 120 / 240 Hz: el error pico converge monótonamente al aumentar la frecuencia (brazo estándar: 0.243 mm → 0.134 mm).

**Cuerpo humano completo con pies fijos (120 Hz)**

| Altura / Caso | Estado | Progreso | Error Pico Posición | Error Pico Rotación | Deriva de Pies |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1.55 m · Ruta estándar | Completo | 100% | 0.499 mm | 2.7×10⁻⁴ rad | ~1.0×10⁻¹⁵ m |
| 1.85 m · Ruta estándar | Completo | 100% | 0.379 mm | 2.5×10⁻⁴ rad | ~9.8×10⁻¹⁶ m |
| 1.55 m · Objetivo elevado (orientación estricta) | Detenido | 52.6% | 1.114 mm | 7.1×10⁻⁴ rad | ~8.1×10⁻¹⁶ m |
| 1.85 m · Objetivo elevado (orientación estricta) | Detenido | 53.9% | 1.153 mm | 8.1×10⁻⁴ rad | ~8.2×10⁻¹⁶ m |
| 1.55 m · Objetivo elevado (rotación local libre) | Completo | 100% | 0.040 mm | 0.328 rad | ~1.4×10⁻¹⁵ m |
| 1.85 m · Objetivo elevado (rotación local libre) | Completo | 100% | 0.032 mm | 0.283 rad | ~9.4×10⁻¹⁶ m |

- **Verificación**: **138 pruebas automatizadas aprobadas**; política de licencia de dos niveles establecida (gratis ≤ 10 personas; licencia comercial > 10 personas).

---

## Motion 0.12.4 · Prototipo de Curvas Espaciales y Trayectorias de Pose

Desacoplamiento entre ruta geométrica, ley de velocidad y orientación de herramienta, permitiendo ajustar límites en curvas y paradas sin modificar la geometría.

| Límite Aceleración Lateral | Pico Lateral Muestreado | Velocidad en Curva Cerrada | Duración Total |
| :--- | :--- | :--- | :--- |
| 0.4 m/s² | 0.383 m/s² | 0.425 m/s | 4.270 s |
| 1.6 m/s² | 1.504 m/s² | 0.851 m/s | 2.924 s |

- **Verificación**: 132 pruebas aprobadas, comprobación en escritorio/móvil y 5 paquetes verificados offline.

---

## Línea Base Physora 0.2 (Rig 0.7.1 · Motion 0.12.1 · Human 0.12.0 · Surface 0.11.0)

- 20 cadenas a 120 Hz: mediana reducida de ~2.03 ms a **0.38 ms**;
- Cuerpo humano de 81 nodos a 120 Hz: mediana reducida de ~1.33 ms a **0.61 ms**;
- Los cinco benchmarks históricos mantuvieron resultados idénticos; 123 pruebas aprobadas.

---

## Motion 0.11 · Adaptación Geométrica y Retroalimentación Complaciente

Adaptación automática de movimientos según estatura, longitud de brazos y proporciones mecánicas, separando gestos libres de contactos físicos en coordenadas del mundo. En presión objetivo de 12 mm con retroalimentación activa, el brazo cede suavemente a 9.20 mm y 4.94 N (frente a 12.00 mm y 7.05 N sin retroalimentación). 96 pruebas aprobadas.

---

## Resumen de Hitos Anteriores (Motion 0.10 ~ 0.1)

- **Motion 0.10**: Materiales blandos multicapa, control de fuerza constante, reparto multipunto y acople bidireccional rígido (a 12 N: núcleo blando 13.76 mm vs. firme 6.95 mm); 84 pruebas.
- **Motion 0.9**: Aceleración ~50× en consultas de mallas grandes (131,072 triángulos: 0.584 ms → **0.0116 ms**), detección continua antitúnel y arrastre en curvas; 72 pruebas.
- **Motion 0.8**: Coordinación multipista y contacto en mallas con skinning (3,560 vértices a 120 Hz, P95 0.956 ms, error < 0.001 mm); 64 pruebas.
- **Motion 0.7**: Contacto blando en superficies planas y curvas rotatorias, arrastre multipunto y transiciones continuas (11,481 vértices: plano P95 0.113 ms / curva 0.172 ms); 57 pruebas.
- **Motion 0.6**: Predicción continua de colisión entre fotogramas, accionamiento suave acotado y evasión activa; 50 pruebas.
- **Motion 0.5**: Retargeting GLB local, detección de autocolisión y prototipo de superficie blanda sin dependencias; 41 pruebas.
- **Motion 0.4**: Separación total entre `@physora/rig` (~7 KB) y `@physora/human` (~3 KB); 29 pruebas.
- **Motion 0.3**: Resolución 3D multiarticular con prevención de hiperextensión (0 inversiones en 1,800 fotogramas, error < 1 mm); 23 pruebas.
- **Motion 0.2**: Movimiento continuo suave, mezcla multipista, evasión de obstáculos y agarre físico (3,000 resoluciones: TS 2.863 ms vs. Rust/WASM 2.471 ms); 16 pruebas.
- **Motion 0.1**: Módulo de movimiento independiente y benchmark TS vs. Rust/WASM (30,000 trayectorias: TS 128.4 μs vs. Rust/WASM directo 85.1 μs, error numérico cero); 9 pruebas.

---

## Visión Fundacional y Principios

> **Simple things should be simple. Complex things should be possible. New technologies should be pluggable.**

Principios de diseño: `Simple First`, `AI Native`, `Physics Aware`, `Motion Native`, `Representation Agnostic`, `Web Native`, `Modular`, `Open by Design`.
