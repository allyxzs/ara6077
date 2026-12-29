# Organizador de Trabajo e Ingresos en la Ciudad · ARA 6077

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6077/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6077/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Trabajo e Ingresos en la Ciudad logo">

**Registro de currículos enviados y entrevistas.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Registro de currículos enviados y entrevistas. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Registra empresa, puesto, fecha y canal de cada currículo: cuando suene el teléfono, sabrás exactamente qué puerta se abre.
- Las entrevistas también son datos: anota qué preguntaron y qué responderías mejor la próxima vez, mientras está fresco.
- El progreso es información, no presión: una semana más lenta es un dato para el plan, y la vida real marca el ritmo antes que cualquier plazo.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:60770> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Postulaciones por enviar** = `30.0`
- **Currículos ya enviados** = `12.0`
- **Postulaciones por semana** = `3.0`
- **Semanas de postulaciones** = `4.0`

Salidas:

- **Falta enviar**: `18.0`
- **Necesario por semana**: `4.5`
- **Proyección de enviados**: `24.0`
- **Progreso hasta aquí (%)**: `40.0`

```console
$ ./bin/ara6077 demo
Organizador de Trabajo e Ingresos en la Ciudad
{"agent": "ara6077", "name": "City Work & Income Organizer", "inputs": [30.0, 12.0, 3.0, 4.0], "result": [18.0, 4.5, 24.0, 40.0]}
$ ./bin/ara6077 calculate 30.0 12.0 3.0 4.0 1
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6077","port":60770}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números. Ruta desconocida responde JSON 404, método incorrecto en ruta conocida JSON 405, entrada inválida JSON 400.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus datos nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, y ningún dato de ingresos o búsqueda de empleo sale de este dispositivo. No garantiza empleo ni ingresos y no es asesoría financiera personalizada; las cifras son tus propias estimaciones. Las entrevistas también son datos: anota qué preguntaron y qué responderías mejor la próxima vez, mientras está fresco.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de variante, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (60xx · Barrio, Ciudad y Vida Urbana).
