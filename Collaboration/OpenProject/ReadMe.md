# OpenProject
Open-source project management (Community Edition): work packages with types, workflows and custom fields, Gantt
charts, Scrum/Kanban boards and backlogs, time and cost tracking, wiki, forums, meetings and a REST API (v3).<br>
UI + API: http://localhost:8162 (`admin` / `Password123`; from other stacks `http://openproject:80`)<br>

Requires the **PostgreSQL** stack (`openproject-db-init` creates the `openproject` role and database). Email goes to
the **Mailpit** stack. This uses the all-in-one image (web, background worker, cron, memcached and its Caddy proxy
under supervisord); because `DATABASE_URL` points at `postgresql`, the image's bundled PostgreSQL is not started.

On an empty database the first start migrates and seeds it (demo projects included) and creates the admin from
`OPENPROJECT_SEED__ADMIN__USER__*` without a forced password change. The first start takes a few minutes; the
healthcheck allows for that. Attachments live in the `assets` volume.

API: create an API token under *My account > Access tokens*, then
```sh
curl -u apikey:<token> http://localhost:8162/api/v3/projects
```
`OPENPROJECT_HOST__NAME` must match the address in the browser (`localhost:8162`); change it together with
`OPENPROJECT_PORT`. The image also declares a volume for its unused bundled PostgreSQL, so Docker creates an empty
anonymous volume for it.

https://www.openproject.org/docs/
