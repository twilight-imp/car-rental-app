# car-rental-app

Микросервисное приложение для аренды автомобилей: REST и GraphQL API, расчёт стоимости через gRPC, асинхронные события в RabbitMQ, WebSocket-уведомления, мониторинг и CI.

## Возможности

- каталог автомобилей с фильтрацией по бренду, модели, цвету и доступности, с пагинацией;
- клиенты и бронирования: создание, оплата, отмена;
- расчёт стоимости аренды отдельным gRPC-сервисом по параметрам аренды и клиента;
- публикация событий в RabbitMQ и их обработка сервисами;
- уведомления в реальном времени по WebSocket;
- REST API с HATEOAS и OpenAPI (Swagger UI), GraphQL API;
- трассировка Zipkin, метрики Prometheus, Grafana;
- Jenkins-пайплайн сборки и запуск через Docker Compose.

## Сервисы

| Компонент | Назначение | Доступ |
|---|---|---|
| `car-rental` | основное приложение: REST/GraphQL API, бизнес-логика бронирований, публикация событий | http://localhost:8080 |
| `car-rental-api` | модуль контрактов: интерфейсы REST-контроллеров, DTO, GraphQL-схема | — |
| `grpc-pricing` | gRPC-сервис расчёта стоимости | localhost:9090 (gRPC) |
| `analytics-service` | обработка событий бронирований: логирование, идемпотентность, dead-letter очередь | внутри Docker-сети, :8082 |
| `notification-service` | подписка на события и рассылка уведомлений по WebSocket | ws://localhost:8083/ws/notifications |
| `events-contract` | общие события | – |

Инфраструктура из `docker-compose.yml`: PostgreSQL 15 (`:5433`), RabbitMQ (`:5672`, консоль `:15672`), Zipkin (`:9411`), Prometheus (`:9091`), Grafana (`:3000`, `admin`/`admin`), Jenkins (`:8088`).

## Как это работает

Создание, оплата и отмена брони публикуют события в RabbitMQ. `analytics-service` обрабатывает их с ручным подтверждением, защитой от дублей и dead-letter очередью для ошибок; `notification-service` рассылает уведомления по WebSocket. Стоимость аренды считает отдельный gRPC-сервис.

Для наглядной демонстрации в репозитории есть страница `car-rental/index.html`: она подключается к `ws://localhost:8083/ws/notifications` и показывает уведомления.

## Стек

Java 21, Spring Boot, Spring Data JPA, Spring Web, Spring HATEOAS, Spring AMQP (RabbitMQ), Spring WebSocket, gRPC (grpc-spring-boot-starter), Netflix DGS GraphQL, PostgreSQL, Maven, Docker Compose, Jenkins, Prometheus, Grafana, Zipkin, springdoc OpenAPI.

## Запуск

```bash
git clone https://github.com/twilight-imp/car-rental-app.git
cd car-rental-app
docker compose up --build -d
```
После запуска: API – http://localhost:8080/api, Swagger – http://localhost:8080/swagger-ui.html, GraphQL – http://localhost:8080/graphql, WebSocket – ws://localhost:8083/ws/notifications.


