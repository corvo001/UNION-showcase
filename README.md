# UNION

**Experimental environment for creating, transporting, and exploring fractal
structures in real time.**

Developed by [Daniel Cuervo](https://corvo01.com/es/sobre-mi/), through his [CORVO technology workshop](https://corvo01.com/).

[UNION en CORVO (ES)](https://corvo01.com/es/proyectos/union/) ·
[UNION on CORVO (EN)](https://corvo01.com/en/work/union/)

[Cómo funciona UNION](https://corvo01.com/es/proyectos/union/#union-architecture) ·
[How UNION works](https://corvo01.com/en/work/union/#union-architecture)

<p align="center">
  <img src="https://github.com/user-attachments/assets/57c2e177-81f2-4448-9508-6cdc842f2171" alt="UNION fractal editor in motion" width="800" />
</p>

## Español

UNION es un proyecto de I+D que conecta generación visual, transporte de
definiciones y análisis matemático dentro de un mismo flujo de trabajo. Permite
crear, transformar y estudiar geometrías fractales interactivas sin tratar la
imagen renderizada como la única fuente de verdad.

### Componentes

| Componente | Tecnología | Función |
| --- | --- | --- |
| **FractalCreator** | C++17 + GLSL | Creación y deformación interactiva en GPU. |
| **Nexo** | Rust | Validación y transporte de definiciones y resultados. |
| **FractalExplorer** | Python 3.10+ | Reproducción, exploración y análisis matemático. |

El proyecto se encuentra en desarrollo activo. Este repositorio es un
**escaparate técnico**: contiene documentación pública y material visual, pero
no contiene el código fuente ni los detalles de implementación del motor.

Consulta [la arquitectura pública](docs/ARCHITECTURE.md) para conocer el flujo
general del sistema.

## English

UNION is an R&D project connecting visual generation, definition transport,
and mathematical analysis in a single workflow. It creates, transforms, and
studies interactive fractal geometries without treating the rendered image as
the system's only source of truth.

This is a **technical showcase repository**. It contains public documentation
and visual material, but no engine source code or private implementation
details.

See the [public architecture overview](docs/ARCHITECTURE.md) for the general
system flow.

## Contact

For research, collaboration, or licensing enquiries:
[danielcuervor01@gmail.com](mailto:danielcuervor01@gmail.com).

## Rights

Copyright © 2025-2026 Daniel Cuervo. All rights reserved. See
[`LICENSE`](LICENSE).
