# SQS FastAPI Service

A small demo project. A FastAPI app sends random orders to an SQS queue (run locally with
LocalStack), a background process consumes and validates them, Redis keeps per-user, global
and monthly totals, and the API serves those totals.

![Data flow diagram](data_flow.svg)

## How it works

- `POST /produce` generates random orders and sends each one to `orders-queue` with boto3. The
  queue is created if it does not exist.
- When the server starts, `main.py` launches the consumer in a separate process
  (`multiprocessing`). The consumer long-polls the queue and sleeps for
  `SQS_MESSAGE_PROCESSING_DELAY` seconds when it is empty.
- An order is rejected if `order_id` does not start with `ORD`, `user_id` does not start with
  `U`, or `order_value` is missing or not positive. Rejected orders are counted as failed and
  deleted from the queue. If `order_value` differs from the sum of `quantity * price_per_unit`,
  the consumer logs the mismatch and uses the computed sum.
- Accepted orders update Redis, and the message is deleted once all writes succeed. If a Redis
  write fails, the message stays in the queue and comes back after the visibility timeout.
  Messages that are not valid JSON are logged and deleted.
- The consumer logs every step to `sqs-server/consumer_logs.jsonl`, which is cleared when the
  server starts.

The generator uses six user IDs (`U1000` to `U1005`), six products and 1 to 100 items per order.
It marks about 20% of orders for one defect: a bad order ID, a bad user ID, a zero value or a
wrong total. The defect type is drawn twice, independently, so some marked orders get no defect
and some get two; about 1 in 8 orders ends up rejected.

Redis keys:

| Key | Type | Contents |
| --- | --- | --- |
| `user:{user_id}` | hash | `order_count`, `total_spend`, `failed_order_count` |
| `user_ranking:total_spend` | sorted set | user IDs scored by total spend |
| `user_ranking:total_order_count` | sorted set | user IDs scored by order count |
| `global:stats` | hash | `total_orders`, `total_revenue`, `failed_orders` |
| `monthly:{YYYY-MM}:user:{user_id}` | hash | `order_count`, `total_spend`, `failed_order_count` |
| `months:list` | set | months that have data |

## Run with Docker Compose

You need Docker with Compose, and ports 4566, 6379 and 9000 free.

```bash
git clone https://github.com/Akshat-Pandey16/sqs-fastapi-service.git
cd sqs-fastapi-service
docker compose up -d --build
```

This starts LocalStack (SQS only) on port 4566, Redis on 6379 and the API on 9000. The API
image holds only the Python 3.11 runtime and the dependencies; Compose mounts `./sqs-server`
into the container as `/app`. The server creates the queue while starting, so it exits until
LocalStack is ready, and Compose restarts it (`restart: unless-stopped`).

Interactive API docs: <http://localhost:9000/docs>.

```bash
docker compose ps
docker compose logs -f sqs-server
docker compose down
```

Try it:

```bash
curl -X POST http://localhost:9000/produce \
  -H "Content-Type: application/json" \
  -d '{"count": 20}'
curl http://localhost:9000/consumer_logs
curl "http://localhost:9000/users?limit=5"
curl http://localhost:9000/users/U1001/stats
curl http://localhost:9000/stats/global
curl http://localhost:9000/stats/monthly/$(date -u +%Y-%m)   # orders carry the current month
```

## API

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api` | List of endpoints |
| POST | `/produce` | Body `{"count": N}` (default 10). Sends N random orders and returns their IDs, values and SQS message IDs. |
| GET | `/consumer_logs` | The last 100 consumer log entries |
| DELETE | `/clear_redis_db` | Flushes the Redis database |
| GET | `/users?limit=10` | Top users by total spend and by order count |
| GET | `/users/{user_id}/stats` | `order_count`, `total_spend`, `failed_order_count`; 404 for an unknown user |
| GET | `/stats/global` | `total_orders`, `total_revenue`, `failed_orders` |
| GET | `/stats/monthly/{YYYY-MM}` | Totals for the month and per-user rows sorted by spend; 404 if the month has no data |

The `/api` response lists the delete route as `/delete_redis_db`; the real path is
`/clear_redis_db`. On an unexpected error, most endpoints return 500 with `{"error": "..."}`.

## Configuration

`sqs-server/config.py` reads these environment variables. `docker-compose.yml` sets them for
the container.

| Variable | Default in `config.py` | Value in `docker-compose.yml` |
| --- | --- | --- |
| `AWS_REGION` | `ap-south-1` | `ap-south-1` |
| `AWS_ENDPOINT_URL` | `http://localhost:4566` | `http://localstack:4566` |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | dummy values for LocalStack | the same |
| `SQS_QUEUE_NAME` | `orders-queue` | `orders-queue` |
| `SQS_MAX_NUMBER_OF_MESSAGES` | `10` | `10` |
| `SQS_WAIT_TIME_SECONDS` | `5` | `5` |
| `SQS_VISIBILITY_TIMEOUT` | `30` | `30` |
| `SQS_MESSAGE_PROCESSING_DELAY` | `1` | `1` |
| `REDIS_HOST` | `localhost` | `redis` |
| `REDIS_PORT` | `6379` | `6379` |
| `REDIS_DB` | `0` | `0` |
| `FASTAPI_PORT` | `8000` | `9000` |

`config.py` calls `load_dotenv(override=True)`, so a `sqs-server/.env` file overrides these
variables. That includes the container, which mounts `sqs-server/`.

## Run without Docker

```bash
pip install -r requirements.txt
docker compose up -d localstack redis
cd sqs-server
python main.py
```

The defaults in `config.py` point at `localhost`, so no `.env` is needed. The server listens on
port 8000 unless `FASTAPI_PORT` is set. If you copy `sqs-server/.env.example` to `.env`, change
`SQS_MAX_NUMBER_OF_MESSAGES` from 100 to 10 or less (SQS accepts 1 to 10), and delete the file
before you start the full Compose stack.

## Project layout

```
docker-compose.yml   LocalStack, Redis and the API server
requirements.txt     Python dependencies
data_flow.svg        the diagram above
sqs-server/
├── Dockerfile       python:3.11-slim with the dependencies; the code is mounted at run time
├── main.py          FastAPI app; starts and stops the consumer process
├── api.py           routes
├── producer.py      random orders, sent to SQS
├── consumer.py      polling, validation, Redis updates
├── config.py        environment variables
├── schema.py        request model for /produce
├── logger.py        JSONL log helpers
└── .env.example     sample settings for running without Docker
```

## Limitations

- One consumer process, started by the API server, so the API and the consumer start, stop and
  scale together.
- Counting is not idempotent. SQS can deliver a message more than once, and a message whose
  Redis writes failed partway is processed again from the start, so an order can be counted
  twice.
- `GET /stats/monthly/{month}` uses the Redis `KEYS` command, which scans the whole keyspace.
- There are no automated tests.
- Local use only: LocalStack, Redis and the API are published without authentication,
  `DELETE /clear_redis_db` wipes Redis, and the LocalStack container is given the host's Docker
  socket.
- `docker-compose.yml` uses untagged images (`localstack/localstack`, `redis:latest`), so a new
  image release can change behaviour.
