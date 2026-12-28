# 🌌 ARA 5835 · Planificador · Cielo Profundo

[![CI](https://github.com/allyxzs/ara5835/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5835/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5835/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5835/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5835/)

## Acerca de
Agente local-first y trilingüe de cielo nocturno para **Cielo Profundo** en el rol de **Planificador**. **Función:** Catálogo de nebulosas y galaxias para principiantes. Planifica fechas, objetivos, tareas y recordatorios para el cielo nocturno.

- 🌌 Catálogo de nebulosas y galaxias para principiantes
- 🌌 Cielo Profundo: define la fecha objetivo y trabaja hacia atrás
- 🌌 Registra lo que viste y revisa la sesión después
- 🌌 Prepara linterna roja, ropa abrigada y tu lista

## Captura
![ARA 5835 screenshot](docs/screenshot.png)

## Demostración
![ARA 5835 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad, seguridad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Seguridad del cielo: nunca mires directo al Sol; observación solar solo con filtro solar certificado. Herramienta educativa, sin sustituir pronósticos oficiales ni orientación de observatorios.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5835.cr` with specs in `spec/ara5835_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
