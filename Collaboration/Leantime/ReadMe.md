# Leantime
Project management aimed at small teams: to-dos with Kanban, table and list views, milestones on a timeline (Gantt),
goals, idea boards, timesheets, retrospectives, docs and a JSON-RPC API.<br>
UI: http://localhost:8165 (`admin@example.com` / `Password123`; from other stacks `http://leantime:8080`)<br>

Requires the **MariaDB** stack (`leantime-db-init` creates the `leantime` user and database). Email goes to the
**Mailpit** stack.

`leantime-init` runs Leantime's console installer (`bin/leantime db:migrate`) with the admin from `.env`, so the web
installer at `/install` is skipped and a first project is created. On an existing database the same command only
applies pending migrations, which also covers image upgrades.

The image runs as UID 1000, so the `userfiles` and `public-userfiles` folders are in the `own` list of
`CreateVolumes.sh`. Plugins (`/var/www/html/app/Plugins`) are not persisted.

API: create an API key under *Company Settings > API* and send it as the `x-api-key` header to the JSON-RPC
endpoint `http://localhost:8165/api/jsonrpc` (method names are in the API docs).

https://docs.leantime.io/
