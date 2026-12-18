# ARA 2041 · Laboratorio de Robots de Descontaminación

[English](README.md) · [Português](README.pt-BR.md)

![demo](assets/demo.gif)

<img src="assets/logo.svg" width="96" alt="logo">

**Mapea la zona caliente antes de que entre cualquier robot.**

Un agente ARA local-first. Se ejecuta solo en tu máquina, con cero dependencias y sin red externa.

## Qué hace

Planifica misiones de robots de limpieza peligrosa zona a zona: contaminación, cobertura, batería y blindaje se convierten en un índice de preparación con alertas de exclusión.

## Cómo funciona la puntuación

Cada elemento recibe 0–100 como media ponderada de sus cuatro métricas (las invertidas cuentan como `100 − valor`). Bandas: ≥80 excelente, ≥65 bueno, ≥50 atención, por debajo crítico. Toda métrica con valor efectivo bajo 40 se marca.

Contaminación 30% (inv.), Cobertura 30%, Batería 20%, Blindaje 20%.

## Demo (determinista, sin conexión)

`./bin/ara2041 demo` — fixed fictional data, same output every run:

| Zonas de limpieza | Contaminación | Cobertura | Batería | Blindaje | Score | Band |
|---|---|---|---|---|---|---|
| North Bay | 82 | 64 | 71 | 58 | **50.4** | Atención |
| Solvent Store | 64 | 78 | 83 | 72 | **65.2** | Bueno |
| Reactor Annex | 91 | 52 | 66 | 49 | **41.3** | Crítico |
| Loading Dock | 38 | 88 | 90 | 81 | **79.2** | Bueno |
| Waste Pit | 76 | 59 | 54 | 63 | **48.3** | Crítico |
| Clean Corridor | 22 | 94 | 95 | 88 | **88.2** | Excelente |

## Captura de pantalla

![print](assets/print.png)

## Gráfico

![grafico](assets/grafico.svg)

## Cómo ejecutarlo

```sh
./bin/ara2041 demo
./bin/ara2041 assess exemplo/items.json
./bin/ara2041 grafico assets/grafico.svg
./bin/ara2041 serve          # http://127.0.0.1:20410
./bin/ara2041 --version
```

The web interface is trilingual (EN/PT/ES) with a visible selector; English is
the default and your choice is saved in `localStorage`.

## API

- `GET /api/health` → `{"ok":true,"agente":"ara2041","porta":20410}`
- `GET /api/demo` → scored demo items as JSON
- `POST /api/assess` with `{"items":[{"name":"…", …metrics 0–100}]}` → scored result

## Pruebas

```sh
make check   # tests (incl. EN/PT/ES i18n) + deterministic chart diff + demo + example
```

## Privacidad

El servidor escucha solo en `127.0.0.1`. Sin cuenta, sin telemetría, sin CDN, sin solicitudes externas: tus entradas nunca salen de esta máquina.

## Límites honestos

Límites honestos: este laboratorio solo razona sobre números que escribes. No mide radiación ni químicos, no reemplaza a profesionales de materiales peligrosos ni reglas oficiales de zona de exclusión, y las zonas de la demo son ficticias.

## Licencia

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
