# FIPE Redis

API REST com o intuito de estudo para a consulta de preços da tabela FIPE com cache em Redis.

## Stack

- Java 25
- Spring Boot 4.0.5
- PostgreSQL 18
- Redis 8.6

## Pre-requisitos

- Java 25+
- Docker e Docker Compose

## Subindo a infraestrutura

```bash
docker compose -f docker/docker-compose.yaml up -d
```

Isso inicia o PostgreSQL (porta 5432) e o Redis (porta 6379).

## Executando a aplicação

```bash
./mvnw spring-boot:run
```

O Hibernate cria as tabelas automaticamente (`ddl-auto=create-drop`) e o `data.sql` popula o banco com dados de simulação.

## Endpoints

### Consultar preco FIPE

```
GET /fipe/{modeloId}/{anoModelo}
```

Exemplo:

```bash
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

| Propriedade | Descricao | Padrao |
|---|---|---|
| `app.cache.name` | Nome do cache no Redis | `fipe` |
| `app.cache.ttl-seconds` | Tempo de vida das entradas | `300` |
| `app.cache.warm` | Habilita pre-carregamento na inicializacao | `false` |

- Na primeira requisição ocorre um **cache miss**: a consulta vai ao PostgreSQL e o resultado é salvo no Redis.
- Requisições seguintes (dentro do TTL) retornam direto do Redis (**cache hit**).
- Com `app.cache.warm=true`, 5 registros são pre-carregados ao iniciar a aplicação, com TTL de 35 segundos.

## Modelos disponíveis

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
