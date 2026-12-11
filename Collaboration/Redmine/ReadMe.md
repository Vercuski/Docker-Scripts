# Redmine
Issue tracking and project management: trackers with configurable workflows, custom fields, roles, Gantt chart,
calendar, time tracking, wiki, forums, repository browser and a REST API.<br>
UI + REST API: http://localhost:8164 (`admin` / `Password123`; from other stacks `http://redmine:3000`)<br>

Requires the **PostgreSQL** stack (`redmine-db-init` creates the `redmine` role and database). Email goes to the
**Mailpit** stack through `config/configuration.yml`, which is copied into the container on start (the image's
entrypoint changes ownership of everything under `config/`, so it can't be mounted there read-only).

The image migrates the database on start. `redmine-init` (same image, `rails runner`) then:
- loads Redmine's default trackers, statuses, priorities and roles on an empty database (`REDMINE_DEFAULT_DATA_LANG`)
- sets the built-in `admin` password from `.env` and clears the forced password change
- enables the REST API and sets the host name and sender address used in emails

REST API: copy your key from *My account > API access key*, then
```sh
curl -H "X-Redmine-API-Key: <key>" http://localhost:8164/issues.json
```
Plugins go in `/usr/src/redmine/plugins` (not persisted here); add a volume and `REDMINE_PLUGINS_MIGRATE=1` if you
need them.

https://www.redmine.org/guide
