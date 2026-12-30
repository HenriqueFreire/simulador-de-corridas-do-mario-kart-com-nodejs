# Simulador de Corridas do Mario Kart com Node.js

Desafio de projeto da formação **Node.js Fundamentals (DIO)**: simulador de corridas inspirado em Mario Kart executado no terminal com **Node.js**.

<p align="center">
  <img src="./assets/header.gif" alt="Mario Kart" width="220">
</p>

## Personagens

| Personagem | Imagem | Velocidade | Manobrabilidade | Poder |
| --- | :---: | :---: | :---: | :---: |
| Mario | <img src="./assets/mario.gif" alt="Mario" width="56" height="56"> | 4 | 3 | 3 |
| Peach | <img src="./assets/peach.gif" alt="Peach" width="56" height="56"> | 3 | 4 | 2 |
| Yoshi | <img src="./assets/yoshi.gif" alt="Yoshi" width="56" height="56"> | 2 | 4 | 3 |
| Bowser | <img src="./assets/bowser.gif" alt="Bowser" width="56" height="56"> | 5 | 2 | 5 |
| Luigi | <img src="./assets/luigi.gif" alt="Luigi" width="56" height="56"> | 3 | 4 | 4 |
| Donkey Kong | <img src="./assets/dk.gif" alt="Donkey Kong" width="56" height="56"> | 2 | 2 | 5 |

## Regras e mecânicas

- **Jogadores:** dois personagens disputam a corrida (um objeto para cada jogador).
- **Pista:** 5 rodadas com um bloco sorteado aleatoriamente a cada rodada:
  - **Reta:** dado de 6 lados + `Velocidade` — quem vencer ganha 1 ponto.
  - **Curva:** dado de 6 lados + `Manobrabilidade` — quem vencer ganha 1 ponto.
  - **Confronto:** dado de 6 lados + `Poder` — quem perder perde 1 ponto.
- **Pontuação:** nenhum jogador pode ficar com pontuação negativa (mínimo `0`).
- **Vitória:** ao final das 5 rodadas, vence quem acumulou mais pontos.

## Funcionalidades

- Dois personagens disputam uma corrida aleatória de **5 rodadas** no terminal.
- A cada rodada, um bloco de pista é sorteado (`RETA`, `CURVA` ou `CONFRONTO`).
- Rolagem de dado de 6 lados (`async function rollDice`) somada ao atributo correspondente:
  - `RETA` → `VELOCIDADE` (+1 ponto para quem vencer)
  - `CURVA` → `MANOBRABILIDADE` (+1 ponto para quem vencer)
  - `CONFRONTO` → `PODER` (-1 ponto para quem perder, respeitando o mínimo de `0` ponto)
- Exibição detalhada de cada rodada e declaração automática do vencedor (ou empate) ao final.

## Estrutura

```text
├── assets/
│   └── *.gif
├── Dockerfile
├── package.json
├── src/
│   └── index.js
└── README.md
```

## Referência do desafio

- [digitalinnovationone/formacao-nodejs — `03-projeto-mario-kart`](https://github.com/digitalinnovationone/formacao-nodejs/tree/main/03-projeto-mario-kart)

## Como executar

Com Node.js instalado localmente:

```bash
node src/index.js
```

Ou com Docker (Node 26):

```bash
docker build -t mario-kart-node .
docker run --rm mario-kart-node
```
