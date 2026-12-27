# Guía de Diseño de Niveles · ARA 5128

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5128/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5128/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Diseño de Niveles logo">

**Guía interactiva de diseño de niveles con orientación educativa, mitos y verdades y preguntas frecuentes.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía interactiva de diseño de niveles con orientación educativa, mitos y verdades y preguntas frecuentes. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Enseña el primer paso jugable, no todo el juego: quien llega aprende terminando un nivel bien hecho, con la guía abierta junto a la pantalla.
- El diseño de niveles es enseñar sin palabras: primer salto seguro, una idea nueva por sala y líneas de visión hacia donde ya mira la curiosidad.
- El progreso es información, no presión: una semana de juego más lenta es un dato para el plan, y el descanso de manos, ojos y espalda va antes que la prisa por el plazo.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus partidas, notas, referencias o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:51280> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Temas por aprender (niveles)** = `22.0`
- **Temas ya cubiertos** = `5.5`
- **Temas por semana** = `1.0`
- **Semanas de estudio** = `6.0`

Salidas:

- **Temas restantes**: `16.5`
- **Necesario por semana**: `2.75`
- **Proyección de cubiertos**: `11.5`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara5128 demo
Level Design Guide
{"agent": "ara5128", "name": "Level Design Guide", "inputs": [22.0, 5.5, 1.0, 6.0], "result": [16.5, 2.75, 11.5, 25.0]}
$ ./bin/ara5128 calculate 22.0 5.5 1.0 6.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara5128","port":51280}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus páginas, escenas y notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo. Sin apuestas y sin dinero real: registros, rankings y récords personales son solo notas de juego. Contenido de juegos protegidos solo como referencia breve; juega y comparte solo lo tuyo o licenciado para ti. El diseño de niveles es enseñar sin palabras: primer salto seguro, una idea nueva por sala y líneas de visión hacia donde ya mira la curiosidad.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (51xx · Videojuegos, Mundos Digitales y Juego).
