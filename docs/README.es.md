# Physora

**Motor 3D headless e independiente del renderizador para movimiento, cinemática y contacto blando en TypeScript.**

[English](https://github.com/Paulzhang2023/Physora/blob/main/.github/README.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ko.md) | **Español** | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.pt-BR.md) | [العربية](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ar.md)

[Hoja de ruta Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.es.md) · [Registro de desarrollo Development Log](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.es.md)

**[Ver los experimentos](https://paulzhang2023.github.io/Physora/?lang=es)** · [Transporte con dos brazos](https://paulzhang2023.github.io/Physora/?dual) · [Validación de planes](https://paulzhang2023.github.io/Physora/?plan)

Pruébalo en el navegador. El repositorio publica documentación y registros de validación. El código y los paquetes npm están en preparación.

| [Mano adaptativa](https://paulzhang2023.github.io/Physora/adaptive-hand-lab/) | [Marcha humana](https://paulzhang2023.github.io/Physora/?scene=walk&cadence=105&rate=1&lang=es) | [Elevación conjunta](https://paulzhang2023.github.io/Physora/?scene=team&lang=es) |
| --- | --- | --- |
| [![Mano adaptativa](https://paulzhang2023.github.io/Physora/demo-natural.jpg)](https://paulzhang2023.github.io/Physora/adaptive-hand-lab/) | [![Marcha humana](https://paulzhang2023.github.io/Physora/demo-walk.jpg)](https://paulzhang2023.github.io/Physora/?scene=walk&cadence=105&rate=1&lang=es) | [![Elevación conjunta](https://paulzhang2023.github.io/Physora/demo-team.jpg)](https://paulzhang2023.github.io/Physora/?scene=team&lang=es) |
| Cambia el objeto y observa los dedos. | Ajusta la cadencia y observa los pasos. | Mueve el centro de masa y compara las cargas. |

---

## ¿Qué es Physora?

Physora es un motor ligero e independiente del renderizador para **control de movimiento 3D, cinemática y simulación de contacto blando** en TypeScript.

Permite controlar brazos robóticos, esqueletos humanos, mecanismos industriales y superficies deformables bajo una arquitectura headless y determinista—ejecutándose offline en **Node.js** para validación por lotes o impulsando **Three.js / WebGPU** y otros renderizadores en tiempo real.

* **Sin acoplamiento al renderizador**: Los módulos centrales de movimiento, rig y superficie no dependen de APIs del navegador ni de motores gráficos.
* **Orientado a ingeniería real**: Ideal para robótica web y teleoperación, verificación headless ligera para IA encarnada (Embodied AI), gemelos digitales industriales y simulación interactiva de contacto blando.

---

## Arquitectura Básica

| Módulo | Resumen |
| :--- | :--- |
| **`@physora/motion`** | Trayectorias curvas espaciales suaves, limitación automática de velocidad en curvas, coordinación de pose, sincronización multieje, seguimiento en lazo cerrado, evasión de obstáculos y control de fuerza |
| **`@physora/rig`** | Rigs genéricos sin dependencias para estructuras en árbol y lazo cerrado, cinemática inversa (IK) multi-DOF, prioridades de tareas, límites articulares y prevención continua de colisiones |
| **`@physora/human`** | Presets independientes de esqueleto humano (cuerpo completo y simplificado), proporciones paramétricas de cuerpo y extremidades, y alcance coordinado de cuerpo completo |
| **`@physora/surface`** | Consultas de contacto en mallas dinámicas sin dependencias, detección antitúnel, arrastre tangencial, materiales blandos multicapa y retroalimentación de fuerza de contacto |
| **`@physora/core` & Adapters** | Bucle de simulación de paso fijo, integración con física rígida y adaptadores de renderizado (como Three.js y retargeting GLB) |

---

## Verificación local

La prioridad es el control de precisión con realimentación de contacto. Los resultados proceden de simulaciones sin calibración física.

**SDK 0.31.0 · 311/311 ✓**

* **Rendimiento de alta frecuencia** (Apple M5 Pro · Node.js 24.24.0 · simulación por software):
  * **0.38 ms** de mediana por tick a 120 Hz para 20 cadenas seriales en extensión máxima;
  * **0.61 ms** de mediana por tick a 120 Hz para resolución de restricciones de cuerpo completo humano de 81 nodos;
  * **Seguimiento de pose en lazo cerrado** (60 / 120 / 240 Hz): error pico de posición **< 0.5 mm** en brazos robóticos y alcance humano con pies fijos (1.55 m / 1.85 m), con deriva de pies a nivel de precisión de punto flotante (~10⁻¹⁵ m).

Consulta [DEVELOPMENT.md](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.es.md) para ver el historial de versiones y benchmarks, y [ROADMAP.md](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.es.md) para los próximos hitos.

> Nota: Este repositorio publica actualmente la descripción del proyecto, la hoja de ruta y los registros de validación local. La publicación del código fuente y los paquetes npm está en preparación. Todas las mediciones provienen de simulaciones por software.

---

## Licencia y Uso Comercial

Physora adopta un modelo de licencia de dos niveles pensado para equipos pequeños (el texto formal de `LICENSE` se publicará junto con el código fuente):

* **Uso Gratuito (Free Tier)**: Gratuito para desarrolladores individuales, investigación académica y **equipos pequeños de 10 personas o menos (≤ 10 personas)**.
* **Licencia Comercial (Commercial License)**: Requerida para **equipos u organizaciones de más de 10 personas (> 10 personas)** para uso en producción, integración en productos comerciales o despliegue interno a gran escala.

Para licencias comerciales, solvers a medida o soporte empresarial, contacta directamente con el autor en GitHub: **[@Paulzhang2023](https://github.com/Paulzhang2023)** (o abre un Issue en este repositorio).
