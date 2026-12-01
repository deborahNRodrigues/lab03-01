# lab03_01 – TypeScript com Jest

Exercício de configuração de um ambiente de testes com **TypeScript** e **Jest**, incluindo relatório de cobertura de código.

## Pré-requisitos

- [Node.js](https://nodejs.org/) (versão LTS)
- npm (instalado junto com o Node.js)

## Passo a passo

### 1. Criar o diretório do exercício

```bash
mkdir lab03_01
cd lab03_01
npm init -y
```

> O `npm init -y` cria o `package.json`, necessário para instalar as dependências.

### 2. Instalar o TypeScript

```bash
npm install typescript --save-dev
```

### 3. Criar o arquivo `tsconfig.json`

```bash
npx tsc --init
```

O Jest usa esse arquivo para compilar o código TypeScript.

### 4. Instalar o Jest

```bash
npm install --save-dev jest
```

### 5. Inicializar a configuração do Jest

```bash
npx jest --init
```

Isso cria o arquivo `jest.config.ts`, usado pelo Jest para executar os testes.

Durante a inicialização, responda **sim** a todas as perguntas e configure:

| Pergunta                              | Resposta |
| ------------------------------------- | -------- |
| Usar TypeScript no arquivo de config  | Sim      |
| Ambiente de teste                     | `node`   |
| Relatórios de cobertura de código     | Sim      |
| Provedor de cobertura                 | `v8`     |

### 6. Instalar as bibliotecas utilizadas

```bash
npm install --save-dev ts-jest @types/jest ts-node
```

> ⚠️ **Confirmar:** o enunciado do exercício foi cortado neste passo. As bibliotecas acima são as usuais para rodar Jest com TypeScript. Ajuste a lista caso o enunciado peça outras.

## Estrutura esperada do projeto

```
lab03_01/
├── node_modules/
├── coverage/            # gerado ao rodar os testes com cobertura
├── jest.config.ts
├── package.json
├── package-lock.json
└── tsconfig.json
```

## Executando os testes

```bash
npx jest
```

Com relatório de cobertura:

```bash
npx jest --coverage
```

O relatório é gerado na pasta `coverage/`. Abra `coverage/lcov-report/index.html` no navegador para ver o resultado detalhado.

## Tecnologias

- TypeScript
- Jest
- Node.js

## Autora

Déborah Rodrigues
