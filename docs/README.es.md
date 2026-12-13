# Physora

**Motor 3D headless e independiente del renderizador para movimiento, cinemática y contacto blando en TypeScript.**

[English](https://github.com/Paulzhang2023/Physora/blob/main/.github/README.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ko.md) | **Español** | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ar.md)

[Hoja de ruta Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) · [Registro de desarrollo Development Log](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md)

---

## ¿Qué es Physora?

Physora no es otro motor de renderizado 3D. Es el núcleo faltante de **control de movimiento, cinemática inversa (IK) y simulación de contacto blando** para aplicaciones Web 3D e ingeniería.

Permite describir brazos robóticos, esqueletos humanos, mecanismos de lazo cerrado y superficies deformables con una sola arquitectura TypeScript headless y determinista—ejecutándose offline en **Node.js** para validación masiva o impulsando **Three.js / WebGPU** y otros renderizadores en tiempo real.

* **Sin acoplamiento al renderizador**: Los paquetes centrales (`rig`, `surface`, `motion`, `human`) no dependen de APIs del navegador ni de motores gráficos.
* **Orientado a ingeniería real**: Ideal para robótica web y teleoperación, verificación ligera headless para IA encarnada (Embodied AI), gemelos digitales industriales y simulación médica o de wearables con contacto blando.

---

## Arquitectura y Módulos

| Módulo | Capacidades Principales |
| :--- | :--- |
| **`@physora/motion`** | Desacoplamiento de trayectoria geométrica y ley temporal (splines cúbicos / Bézier / arcos, inversión de longitud de arco, límites por curvatura), perfiles S-curve de 7 segmentos y sincronización de fase multieje, trayectorias de pose SE(3) (splines SO(3) / interpolación helicoidal), optimización Minimum-Jerk/Snap, `PoseFollower`, planificación en espacio de configuración y eje implícito de control de fuerza |
| **`@physora/rig`** | Rigs genéricos en árbol y lazo cerrado sin dependencias, QP-IK en espacio de tareas de 6-DOF, apuntado con giro libre, prioridades de tareas, barreras de amortiguación por distancia y barrido continuo de colisión de cápsulas (`sweepCapsules`) |
| **`@physora/human`** | Presets independientes de esqueleto humano (81 nodos cuerpo completo / 25 nodos simplificado), proporciones paramétricas de cuerpo y extremidades, y alcance de cuerpo completo con pies fijos o un paso |
| **`@physora/surface`** | Consultas espaciales BVH en mallas triangulares dinámicas y barrido continuo anti-túnel sin dependencias, arrastre tangencial stick-slip (`MeshDrag`), almohadillas viscoelásticas multicapa Kelvin–Voigt (`LayeredPad`) y reacciones de contacto en sólidos deformables |
| **`@physora/core` & Adapters** | Bucle de simulación de paso fijo, `@physora/rapier` (acoplamiento de impulsos rígidos con Rapier WASM) y `@physora/three` (vinculación de esqueletos GLB e interpolación de render) |

---

## Línea Base Verificada (Physora 0.2 en Desarrollo)

El desarrollo actual se centra en **Physora 0.2** (trayectorias curvas desacopladas, seguimiento en lazo cerrado con `TaskRig` y control híbrido fuerza/posición):

* **Verificación automatizada**: **138 pruebas unitarias aprobadas** (trayectorias, seguimiento de pose, QP-IK global, restricciones de lazo cerrado, mallas dinámicas y materiales blandos multicapa), además de pruebas interactivas en escritorio y móvil.
* **Rendimiento de alta frecuencia** (Apple M5 Pro · Node.js 24.24.0 · simulación por software):
  * **0.38 ms** de mediana por tick a 120 Hz para 20 cadenas seriales en extensión máxima;
  * **0.61 ms** de mediana por tick a 120 Hz para QP-IK de cuerpo completo humano de 81 nodos;
  * **`PoseFollower` + `TaskRig`** (60 / 120 / 240 Hz): error pico de posición **< 0.5 mm** en brazos robóticos y alcance humano con pies fijos (1.55 m / 1.85 m), con deriva de pies a nivel de precisión de punto flotante (~10⁻¹⁵ m).

Consulta [DEVELOPMENT.md](https://github.com/Paulzhang2023/Physora/blob/main/DEVELOPMENT.md) para ver las tablas detalladas de benchmarks y [ROADMAP.md](https://github.com/Paulzhang2023/Physora/blob/main/ROADMAP.md) para los próximos hitos.

> Nota: Este repositorio publica actualmente la descripción del proyecto, la hoja de ruta y los registros de validación local. La publicación del código fuente y los paquetes npm está en preparación. Todas las mediciones provienen de simulaciones por software.

---

## Licencia y Uso Comercial

Physora adopta un modelo de licencia de dos niveles pensado para equipos pequeños (el texto formal de `LICENSE` se publicará junto con el código fuente):

* **Uso Gratuito (Free Tier)**: Gratuito para desarrolladores individuales, investigación académica y **equipos pequeños de 10 personas o menos (≤ 10 personas)**.
* **Licencia Comercial (Commercial License)**: Requerida para **equipos u organizaciones de más de 10 personas (> 10 personas)** para uso en producción, integración en productos comerciales o despliegue interno a gran escala.

Para licencias comerciales, solvers a medida o soporte empresarial, contacta directamente con el autor en GitHub: **[@Paulzhang2023](https://github.com/Paulzhang2023)** (o abre un Issue en este repositorio).
