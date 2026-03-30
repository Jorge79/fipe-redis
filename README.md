# FIPE Redis

API REST com o intuito de estudo para a consulta de preços da tabela FIPE com cache em Redis, demonstrando estratégias de cache, Cache Stampede e Cache Warming.

## Stack

- Java 25
- Spring Boot 4.0.5
- PostgreSQL 18
- Redis 8.6

## Pré-requisitos

- Java 25+ (verifique com `java -version` e que o `JAVA_HOME` aponte para o JDK 25)
- Docker e Docker Compose (v2)

## Como executar

A forma recomendada é via Docker Compose, que sobe toda a infraestrutura e a aplicação:

```bash
docker compose -f docker/docker-compose.yaml up -d
```

Isso inicia o PostgreSQL (porta 5432), o Redis (porta 6379) e a aplicação (porta **8081**).

O Hibernate cria as tabelas automaticamente (`ddl-auto=create-drop`) e o `data.sql` popula o banco com dados de simulação.

### Executando localmente (alternativa)

Se preferir rodar a aplicação fora do Docker (útil para debug), suba apenas o banco e o Redis:

```bash
docker compose -f docker/docker-compose.yaml up -d postgres redis
./mvnw spring-boot:run
```

Neste modo a aplicação roda na porta **8080**.

## Endpoints

### Consultar preço FIPE

```
GET /fipe/{modeloId}/{anoModelo}
```

Exemplos:

```bash
# Via Docker Compose (porta 8081)
curl http://localhost:8081/fipe/1/2023

# Via execução local (porta 8080)
curl http://localhost:8080/fipe/1/2023
```

Resposta:

```json
{
  "marca": "Toyota",
  "modelo": "Corolla",
  "anoModelo": 2023,
  "preco": 118095.00,
  "mesReferencia": "2026-03"
}
```

### Invalidar cache

```
DELETE /fipe/{modeloId}/{anoModelo}/cache
```

## Cache

O cache usa Redis com as seguintes configurações em `application.properties`:

| Propriedade | Descrição | Padrão |
|---|---|---|
| `app.cache.name` | Nome do cache no Redis | `fipe` |
| `app.cache.ttl-seconds` | Tempo de vida das entradas | `6` |
| `app.cache.warm` | Habilita pré-carregamento na inicialização | `false` |

- Na primeira requisição ocorre um **cache miss**: a consulta vai ao PostgreSQL e o resultado é salvo no Redis.
- Requisições seguintes (dentro do TTL) retornam direto do Redis (**cache hit**).
- Com `app.cache.warm=true`, 5 registros são pré-carregados ao iniciar a aplicação, com TTL fixo de 35 segundos.

### Cache Stampede

O TTL (Time To Live) define por quanto tempo um dado fica armazenado no cache antes de expirar. Quando o TTL expira durante um momento de alta concorrência, múltiplas threads detectam o cache miss simultaneamente e todas vão ao banco de dados ao mesmo tempo, sobrecarregando o pool de conexões (HikariCP). Esse fenômeno é chamado de **Cache Stampede**.

### Cache Warming

Para evitar o stampede, a estratégia de Cache Warming pré-carrega as chaves mais acessadas (hot keys) na inicialização da aplicação, antes de receber requisições. Com `app.cache.warm=true`, 5 hot keys são carregadas com TTL de 35s, garantindo que o cache já esteja populado quando o tráfego chegar.

## Modelos disponíveis (simulação)

| ID | Marca | Modelo |
|---|---|---|
| 1 | Toyota | Corolla |
| 2 | Toyota | Hilux |
| 3 | Honda | Civic |
| 4 | Honda | HR-V |
| 5 | Honda | Fit |
| 6 | Honda | City |
| 7 | Volkswagen | Gol |
| 8 | Volkswagen | Fox |
| 9 | Volkswagen | Polo |
| 10 | Volkswagen | Saveiro |
| 11 | Volkswagen | Voyage |
| 12 | Chevrolet | Onix |
| 13 | Chevrolet | Celta |
| 14 | Chevrolet | Prisma |
| 15 | Chevrolet | S10 |
| 16 | Chevrolet | Tracker |
| 17 | Fiat | Uno |
| 18 | Fiat | Palio |
| 19 | Fiat | Strada |
| 20 | Fiat | Siena |
| 21 | Fiat | Toro |
| 22 | Fiat | Fiorino |
| 23 | Fiat | Mobi |
| 24 | Hyundai | HB20 |
| 25 | Hyundai | HB20S |
| 26 | Hyundai | Creta |
| 27 | Ford | Ka |
| 28 | Ford | EcoSport |
| 29 | Ford | Fiesta |
| 30 | Jeep | Renegade |
| 31 | Jeep | Compass |
| 32 | Renault | Sandero |
| 33 | Renault | Logan |
| 34 | Renault | Duster |
| 35 | Renault | Kwid |
| 36 | Nissan | Kicks |
| 37 | Citroen | C3 |

## Load Test (POC)

O script `run_poc.sh` executa 3 cenários de carga com [K6](https://k6.io/) (200 VUs, 20s) via Docker:

| Cenário | Cache | TTL | Warm-up | Objetivo |
|---|---|---|---|---|
| 1 - Direct DB | Desabilitado | - | Não | Medir o gargalo do banco sem cache |
| 2 - Cache com TTL | Ativo | 6s | Não | Evidenciar o fenômeno de Cache Stampede |
| 3 - Cache com Warming | Ativo | 35s | Sim | Demonstrar o cenário ideal sem stampede |

```bash
chmod +x run_poc.sh
./run_poc.sh
```

Os resultados são gerados no arquivo `poc-results-live.md`, incluindo tabela de performance e evidências de stampede extraídas dos logs do Spring Boot.

Para derrubar os containers após o teste:

```bash
docker compose -f docker/docker-compose.yaml down
```
