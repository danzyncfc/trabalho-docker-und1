# Trabalho prático da Unidade 1 — Docker Compose

Este projeto executa o [jogo de adivinhação fornecido na disciplina](https://github.com/fams/guess_game/tree/2c15943) com Docker Compose. O NGINX entrega o frontend React e distribui as chamadas da API entre duas instâncias Flask. As duas consultam e gravam no mesmo Postgres.

## Instalação e uso

Instale o Git, o Docker Engine com suporte a containers Linux e o Docker Compose v2 ou superior. No Windows, inicie o Docker Desktop. Clone este repositório e execute o comando abaixo na pasta que contém `docker-compose.yml`. O primeiro build baixa as imagens e as dependências.

```sh
docker compose up --build -d --wait
```

Abra **<http://localhost:8090>**. Crie um jogo, copie seu `game_id` e use esse identificador na tela de adivinhação. O parâmetro `APP_PORT` permite escolher outra porta se a 8090 já estiver ocupada.

Em caso de falha na inicialização, consulte o estado dos serviços e depois os logs.

```sh
docker compose ps
```

```sh
docker compose logs --tail=100
```

Para encerrar os serviços e conservar os jogos gravados:

```sh
docker compose down
```

## Como os serviços se comunicam

```mermaid
flowchart LR
    Browser["Navegador"] -->|"localhost:8090"| Nginx["NGINX e React"]
    Nginx -->|"/api/*"| A["Flask backend-a"]
    Nginx -->|"/api/*"| B["Flask backend-b"]
    A --> DB["Postgres"]
    B --> DB
    DB --- Volume["Volume pgdata"]
```

O `Dockerfile-backend` instala as dependências do Flask em Python 3.12 e copia o código original. O `Dockerfile-frontend` usa Node 18.17.0 para compilar o React com `REACT_APP_BACKEND_URL=/api` e copia os arquivos gerados para a imagem NGINX. Assim, o navegador solicita página e API pelo mesmo endereço.

O `nginx.conf` retira o prefixo `/api/` antes de encaminhar a chamada ao Flask. O bloco `upstream` distribui requisições por *round robin*, alternando entre os backends disponíveis. A resolução de nomes usa o DNS interno do Docker para acompanhar trocas de endereço dos containers. Somente o NGINX publica uma porta no computador, limitada ao acesso local. A rede `edge` liga o proxy ao Flask e a rede interna `data` liga o Flask ao Postgres.

O Compose aguarda o Postgres aceitar conexões antes de iniciar o primeiro Flask. A segunda instância aguarda a primeira responder a `/health`, o que evita que as duas tentem criar a tabela inicial ao mesmo tempo. A política `unless-stopped` reinicia o container quando seu processo sai, salvo parada manual. O volume nomeado `pgdata` retém os arquivos do Postgres quando o container é removido e recriado. O comando `docker compose down -v` remove também o volume e apaga os jogos.

## Como atualizar

As variáveis abaixo podem ser definidas em um arquivo local `.env`, ao lado de `docker-compose.yml`. Na primeira execução, o Compose usa as versões padrão quando esse arquivo está ausente.

| Componente | Versão padrão | Variáveis de versão |
| --- | --- | --- |
| Flask | `guess-game-backend:1.0.0` sobre `python:3.12-slim` | `BACKEND_IMAGE`, `PYTHON_IMAGE` |
| React e NGINX | `guess-game-frontend:1.0.0`, compilado com Node 18.17.0 e servido com NGINX 1.28 | `FRONTEND_IMAGE`, `NODE_IMAGE`, `NGINX_IMAGE` |
| Postgres | `postgres:16` | `POSTGRES_VERSION` |

Para atualizar uma imagem do projeto, ajuste a variável do componente e execute `docker compose up --build -d --wait`. O Compose compila e aplica a configuração com a nova versão. Para aplicar uma imagem do backend ou do frontend já disponível localmente, defina sua referência em `BACKEND_IMAGE` ou `FRONTEND_IMAGE` e execute `docker compose up --no-build -d --wait`.

Para aplicar uma atualização compatível do Postgres 16, altere `POSTGRES_VERSION` para uma tag da série 16 e baixe a imagem antes de subir os serviços.

```sh
docker compose pull db
```

```sh
docker compose up -d --wait
```

Uma troca da versão principal do Postgres requer backup e migração dos dados antes de reutilizar a instalação com a nova versão.

## Validação local

Executamos os testes em Windows com Docker Desktop 4.98.0, Docker Engine 29.9.2 para Linux e Docker Compose 5.6.1. Os containers usaram Python 3.12.16, NGINX 1.28.3 e Postgres 16.16. O frontend foi compilado com Node 18.17.0.

| Teste | Evidência observada |
| --- | --- |
| Frontend e API pelo NGINX | O HTML e o JavaScript responderam com HTTP 200. O JavaScript compilado continha o prefixo `/api`. |
| Criação, adivinhação e balanceamento | Um POST para `/api/create` criou um jogo de teste. Seis consultas à rota de adivinhação retornaram `Correct`. Os logs do Flask registraram três em cada instância. |
| Reinício automático | Encerramos à força o processo Flask em `backend-a`. O contador de reinícios do mesmo container passou de 0 para 1, e seu estado de saúde voltou a `healthy`. |
| Persistência | Após `docker compose down` e uma nova subida, o Postgres tinha outro ID de container, montava o mesmo volume e o jogo anterior ainda retornava `Correct`. |

Os testes foram executados por PowerShell, com requisições HTTP reais e dados de jogo sintéticos.
