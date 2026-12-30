# Simulador de Corridas do Mario Kart com Node.js

Desafio de projeto da formação **Node.js Fundamentals (DIO)**: simulador de corridas inspirado em Mario Kart executado no terminal com **Node.js**.

## Funcionalidades

- Em construção aula a aula (lógica de corrida, personagens, atributos, rodadas, blocos de pista e pontuação no terminal).

## Estrutura

```text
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
