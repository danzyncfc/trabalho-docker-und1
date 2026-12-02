# Conteinerização e Orquestração com Kubernetes
## Trabalho prático da Unidade 1 — Docker Compose

Esta é uma atividade da disciplina que executa o [jogo](https://github.com/fams/guess_game/tree/2c15943) de adivinhação com Docker Compose. 
Usa-se o NGINX para a entrega do frontend React e distribuir as chamadas da API entre duas instâncias Flask. 
Ambas consultam e gravam no mesmo Postgres.

## Docker Engine

```sh
docker compose up --build -d --wait
```

Ao abrir **<http://localhost:8090>**, o parâmetro `APP_PORT` permite escolher outra porta se a 8090 já estiver ocupada.

## Serviços

Backend: Python 3.12 e Flask
Frontend: Node.js 18.17.0 e React
Servidor web e proxy reverso: NGINX

## Versões usadas na validação
- Windows
- Docker Desktop 4.98.0
- Docker Engine 29.9.2 (Linux)
- Docker Compose 5.6.1
- Python 3.12.16
- NGINX 1.28.3
- PostgreSQL 16.16
- Node.js 18.17.0

```mermaid
flowchart LR
    Browser["Navegador"] -->|"localhost:8090"| Nginx["NGINX e React"]
    Nginx -->|"/api/*"| A["Flask backend-a"]
    Nginx -->|"/api/*"| B["Flask backend-b"]
    A --> DB["Postgres"]
    B --> DB
    DB --- Volume["Volume pgdata"]
```

O NGINX publica uma porta, limitada ao acesso local e a rede interna `data` liga o Flask ao Postgres. O Compose aguarda o Postgres aceitar conexões antes de iniciar o primeiro Flask. A segunda instância aguarda a primeira responder a `/health`, o que evita que as duas tentem criar a tabela inicial ao mesmo tempo. 

Os arquivos do React e do Flask vieram do projeto original. Criei Dockerfile-backend para empacotar o Flask as dependências e Dockerfile-frontend para compilar o React com Node.js e servir o resultado pelo NGINX. 
Em nginx.conf, configurei o encaminhamento de /api/ e o balanceamento _round robin_ entre as instâncias Flask.

O _docker-compose.yml_ usa _restart: unless-stopped_ para reiniciar o container quando o processo encerra, salvo se parada manualmente. O Postgres grava no volume _pgdata_ para conservar as partidas quando o container do banco é recriado.

## Atualizar Imagens

Abaixo temos as variáveis definidas em `.env`.

| Componente | Versão padrão | Variáveis de versão |
| --- | --- | --- |
| Flask | `guess-game-backend:1.0.0` sobre `python:3.12-slim` | `BACKEND_IMAGE`, `PYTHON_IMAGE` |
| React e NGINX | `guess-game-frontend:1.0.0`, compilado com Node 18.17.0 e servido com NGINX 1.28 | `FRONTEND_IMAGE`, `NODE_IMAGE`, `NGINX_IMAGE` |
| Postgres | `postgres:16` | `POSTGRES_VERSION` |

Para atualizar uma imagem do projeto, ajusta-se a variável do componente e roda-se `docker compose up --build -d --wait`. O Compose compila e aplica a configuração com a nova versão. 

Para aplicar uma imagem do backend ou do frontend, define-se sua referência em `BACKEND_IMAGE` ou `FRONTEND_IMAGE` e execute `docker compose up --no-build -d --wait`.

## Validação

Executei os testes, usando IA, com PowerShell, com requisições HTTP reais e dados de jogo fictícios, no ambiente listado.

| Teste | Evidência observada |
| --- | --- |
| Frontend e API pelo NGINX | O HTML e o JavaScript responderam com HTTP 200. O JavaScript compilado continha o prefixo `/api`. |
| Criação, adivinhação e balanceamento | Um POST para `/api/create` criou um jogo de teste. Seis consultas à rota de adivinhação retornaram `Correct`. Os logs do Flask registraram três em cada instância. |
| Reinício automático | Encerramos à força o processo Flask em `backend-a`. O contador de reinícios do mesmo container passou de 0 para 1, e seu estado de saúde voltou a `healthy`. |
| Persistência | Após `docker compose down` e uma nova subida, o Postgres tinha outro ID de container, montava o mesmo volume e o jogo anterior ainda retornava `Correct`. |


