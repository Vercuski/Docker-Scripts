# Taiga
Agile project management for Scrum and Kanban: backlog, sprints, user stories, tasks, issues, epics, swimlanes, wiki
and a REST API.<br>
UI: http://localhost:8163 (`admin` / `Password123`) · Django admin: http://localhost:8163/admin/ · API: http://localhost:8163/api/v1/<br>

Requires the **PostgreSQL** stack (`taiga-db-init` creates the `taiga` role and database). Email goes to the
**Mailpit** stack.

The stack mirrors the official taiga-docker layout: `taiga-back` (Django API; migrates the database and loads the
project templates on every start), `taiga-async` (Celery worker), `taiga-front`, `taiga-events` (websockets),
`taiga-protected` (signed attachment URLs) and `taiga-gateway` (nginx, `config/taiga.conf`). Taiga's own compose
uses two RabbitMQ containers; here a single `taiga-mq` (RabbitMQ 3.13, vhost `taiga`) carries both aliases the
images expect, `taiga-async-rabbitmq` and `taiga-events-rabbitmq`. It is pinned to 3.x like Plane's broker because
RabbitMQ 4.x (the Messaging/RabbitMQ stack) refuses Celery's transient control queues.

`taiga-init` creates the superuser on an empty database; later runs only check it exists. Self-registration is off
(`TAIGA_PUBLIC_REGISTER=False`); invite users from a project or create them in the Django admin.

API login:
```sh
curl -s -H "Content-Type: application/json" http://localhost:8163/api/v1/auth \
  -d '{"type":"normal","username":"admin","password":"Password123"}'
```
`TAIGA_SECRET_KEY` is shared by back, events and protected; change it in one place (`.env`).

https://docs.taiga.io/
