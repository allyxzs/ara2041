# ARA 2041 · Laboratório de Robôs de Descontaminação

[English](README.md) · [Español](README.es.md)

![demo](assets/demo.gif)

<img src="assets/logo.svg" width="96" alt="logo">

**Mapeie a zona quente antes de qualquer robô entrar.**

Um agente ARA local-first. Roda só na sua máquina, com zero dependências e sem rede externa.

## O que faz

Planeje missões de robôs de limpeza perigosa zona a zona: contaminação, cobertura, bateria e blindagem viram um índice de prontidão com alertas de exclusão.

## Como funciona a pontuação

Cada item recebe 0–100 como média ponderada das quatro métricas (métricas invertidas contam como `100 − valor`). Faixas: ≥80 excelente, ≥65 bom, ≥50 atenção, abaixo disso crítico. Qualquer métrica com valor efetivo abaixo de 40 é sinalizada.

Contaminação 30% (inv.), Cobertura 30%, Bateria 20%, Blindagem 20%.

## Demo (determinística, offline)

`./bin/ara2041 demo` — fixed fictional data, same output every run:

| Zonas de limpeza | Contaminação | Cobertura | Bateria | Blindagem | Score | Band |
|---|---|---|---|---|---|---|
| North Bay | 82 | 64 | 71 | 58 | **50.4** | Atenção |
| Solvent Store | 64 | 78 | 83 | 72 | **65.2** | Bom |
| Reactor Annex | 91 | 52 | 66 | 49 | **41.3** | Crítico |
| Loading Dock | 38 | 88 | 90 | 81 | **79.2** | Bom |
| Waste Pit | 76 | 59 | 54 | 63 | **48.3** | Crítico |
| Clean Corridor | 22 | 94 | 95 | 88 | **88.2** | Excelente |

## Print da interface

![print](assets/print.png)

## Gráfico

![grafico](assets/grafico.svg)

## Como rodar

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

## Testes

```sh
make check   # tests (incl. EN/PT/ES i18n) + deterministic chart diff + demo + example
```

## Privacidade

O servidor escuta só em `127.0.0.1`. Sem conta, sem telemetria, sem CDN, sem requisições externas: suas entradas nunca saem desta máquina.

## Limites honestos

Limites honestos: este laboratório só raciocina sobre números que você digita. Não mede radiação nem químicos, não substitui profissionais de materiais perigosos nem regras oficiais de zona de exclusão, e as zonas da demo são fictícias.

## Licença

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
