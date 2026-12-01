# Sistema de Gerenciamento de Pedidos (Microsserviços + Kafka + MongoDB + Actuator)

Arquitetura de microsserviços orientada a eventos:

1. **order-service** (`porta 8081`): Recebe pedidos via REST (`POST /orders`), valida, envia para o tópico `pedidos` no Kafka e consulta/atualiza pedidos no MongoDB (`GET /orders`, `GET /orders/{id}`, `PATCH /orders/{id}/status`).
2. **processing-service** (`porta 8082`): Consome eventos do tópico `pedidos` (`group-id: processing-group`) e persiste os pedidos no MongoDB com status inicial `PROCESSADO`.
3. **print-service** (`porta 8083`): Segundo consumidor independente do tópico `pedidos` (`group-id: print-group`), exibindo os detalhes de cada pedido no console.

## Pré-requisitos
- Java 17+
- Maven 3.8+
- Apache Kafka rodando em `localhost:9092` e MongoDB em `localhost:27017` (ou suba via `docker-compose up -d`)

## Executando os microsserviços
```bash
cd order-service && mvn spring-boot:run
cd processing-service && mvn spring-boot:run
cd print-service && mvn spring-boot:run
```

## Endpoints Principais
- `POST http://localhost:8081/orders` — Cria e publica um novo pedido
- `GET http://localhost:8081/orders` — Lista todos os pedidos
- `GET http://localhost:8081/orders/{id}` — Busca pedido por ID
- `PATCH http://localhost:8081/orders/{id}/status` — Atualiza status do pedido
- `GET http://localhost:8081/actuator/health` (e portas `8082`, `8083`) — Monitoramento Actuator
