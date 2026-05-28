# Containerização - FESF SUS

Repositório referente ao **Item 02 - Formação Complementar**, com containerização funcional da aplicação Full Stack usando **Docker** e **Docker Compose**.

O projeto contém uma API FastAPI, uma interface React e a configuração necessária para inicialização integrada do ambiente por meio de containers.

## Objetivo

Disponibilizar a aplicação em ambiente containerizado, permitindo executar backend e frontend de forma integrada e automatizada.

Com o Docker Compose, a aplicação sobe com:

- container do backend FastAPI;
- container do frontend React servido pelo Nginx;
- volume Docker para persistência do banco SQLite;
- comunicação entre frontend e API via HTTP.

## Tecnologias Utilizadas

### Containerização

- Docker
- Docker Compose
- Dockerfile
- Nginx

### Aplicação

- Python
- FastAPI
- SQLite
- React
- Vite

## Estrutura Relacionada ao Docker

```text
backend/
  Dockerfile
  .dockerignore
  app/
    main.py
  requirements.txt

frontend/
  Dockerfile
  .dockerignore
  nginx.conf
  src/
    App.jsx
    main.jsx
    styles.css
  package.json
  package-lock.json

docker-compose.yml
README.md
```

## Serviços do Docker Compose

O arquivo `docker-compose.yml` define dois serviços principais:

| Serviço | Função | Porta local |
| --- | --- | --- |
| `backend` | Executa a API FastAPI | `8000` |
| `frontend` | Serve a aplicação React com Nginx | `3000` |

Também é criado o volume:

| Volume | Função |
| --- | --- |
| `backend-data` | Persistir o arquivo SQLite usado pela API |

## Como Executar com Docker

Pré-requisitos:

- Docker instalado;
- Docker Compose disponível.

Clone o repositório:

```bash
git clone https://github.com/GabrielXavier0220/Selecao-FESF-SUS-2F-C.git
```

Entre no diretório criado pelo clone:

```bash
cd Selecao-FESF-SUS-2F-C
```

Execute a aplicação:

```bash
docker compose up --build
```

Após a inicialização dos containers, acesse:

```text
Frontend: http://localhost:3000
Backend: http://localhost:8000
Documentação da API: http://localhost:8000/docs
```

Para parar a aplicação:

```bash
docker compose down
```

## Validação dos Containers

Após executar `docker compose up --build`, verifique se os containers estão ativos:

```bash
docker compose ps
```

O resultado deve apresentar os serviços `backend` e `frontend` em execução.

Também é possível validar pelos endpoints:

```text
http://localhost:3000
http://localhost:8000
http://localhost:8000/health
http://localhost:8000/docs
```

## Dockerfile do Backend

O Dockerfile do backend usa a imagem `python:3.12-slim`.

Principais etapas:

- define o diretório de trabalho `/app`;
- copia o arquivo `requirements.txt`;
- instala as dependências Python;
- copia o código da API;
- define a variável `DATABASE_PATH`;
- expõe a porta `8000`;
- inicia o servidor com Uvicorn.

Arquivo:

```text
backend/Dockerfile
```

## Dockerfile do Frontend

O Dockerfile do frontend usa build em duas etapas:

1. etapa com Node.js para instalar dependências e gerar o build do React;
2. etapa com Nginx para servir os arquivos estáticos gerados.

Arquivo:

```text
frontend/Dockerfile
```

## docker-compose.yml

O `docker-compose.yml` integra os serviços:

- constrói o backend a partir de `./backend`;
- constrói o frontend a partir de `./frontend`;
- configura as portas de acesso;
- define variáveis de ambiente;
- cria volume para persistência do banco;
- garante que o frontend dependa da inicialização do backend.

## Fluxo de Inicialização

```text
docker compose up --build
  |
  |-- constrói imagem do backend
  |-- instala dependências Python
  |-- inicia FastAPI na porta 8000
  |
  |-- constrói imagem do frontend
  |-- instala dependências Node
  |-- gera build React
  |-- serve arquivos com Nginx na porta 3000
```

## Aplicação Disponibilizada

O ambiente containerizado disponibiliza uma aplicação Full Stack de tarefas com:

- API REST em FastAPI;
- frontend em React;
- persistência em SQLite;
- execução integrada por Docker Compose.

Rotas principais da API:

| Método | Rota | Descrição |
| --- | --- | --- |
| GET | `/` | Retorna informações gerais da API |
| GET | `/health` | Verifica se a API está em execução |
| GET | `/tasks` | Lista todas as tarefas |
| POST | `/tasks` | Cria uma tarefa |
| PUT | `/tasks/{task_id}` | Atualiza uma tarefa |
| DELETE | `/tasks/{task_id}` | Remove uma tarefa |

## Observação sobre Execução

Este repositório contém todo o código necessário para o Docker Compose realizar a inicialização completa e integrada da aplicação, incluindo API e frontend.
