# Planejador de Automação Residencial DIY · ARA 4650

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4650/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4650/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Automação Residencial DIY logo">

**Planejador local de automação residencial diy com metas, tarefas, prazos e lembretes no aparelho.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planejador local de automação residencial diy com metas, tarefas, prazos e lembretes no aparelho. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Plano com prazo vira número semanal: o que falta dividido pelas semanas restantes. Ajuste o ritmo, não a segurança.
- Automatize primeiro o que é baixa tensão: sensores, luzes a bateria e relés USB. Qualquer coisa dentro da parede ou na rede elétrica é trabalho de eletricista habilitado, não experimento de fim de semana.
- Progresso é informação, não pressão: uma semana mais lenta é dado para o plano, e a checagem de segurança vem antes da pressa na bancada.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus projetos ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:46500> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Projetos de automação residencial planejadas** = `20.0`
- **Já feito** = `5.0`
- **Feito por semana** = `1.0`
- **Semanas do plano** = `6.0`

Saídas:

- **Falta fazer**: `15.0`
- **Necessário por semana**: `2.5`
- **Projeção no prazo**: `11.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4650 demo
DIY Home Automation Planner
{"agent": "ara4650", "name": "DIY Home Automation Planner", "inputs": [20.0, 5.0, 1.0, 6.0], "result": [15.0, 2.5, 11.0, 25.0]}
$ ./bin/ara4650 calculate 20.0 5.0 1.0 6.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4650","port":46500}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus dados maker nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: eletrônica só em baixa tensão (bateria e USB), sem contas e sem rastreamento. Nunca mexa na rede elétrica da casa: isso é trabalho de profissional habilitado, e voo de drone segue as regras locais. Automatize primeiro o que é baixa tensão: sensores, luzes a bateria e relés USB. Qualquer coisa dentro da parede ou na rede elétrica é trabalho de eletricista habilitado, não experimento de fim de semana.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (46xx · Robótica, Eletrônica & Cultura Maker).
