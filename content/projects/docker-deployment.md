---
title: "Deploying the API with Docker"
date: 2026-12-10
description: "One command builds and starts nginx, PHP-FPM and MySQL in Docker"
draft: false
---

In Project 1 the API ran behind NGINX on my computer and I typed every step by hand: MySQL setup, PHP-FPM pool, NGINX site. In Project 2 one command, `bash setup.sh`, builds and starts the whole stack in Docker.

## The three containers

```
Browser :8000 -> nginx :80 -> php (PHP-FPM) :9000 -> mysql :3306
```

| Service | Image | Role |
|---|---|---|
| `nginx` | `nginx:1.27` | Serves the Laravel `public/` folder and passes PHP requests to `php` |
| `php` | `php:8.4-fpm` with `pdo_mysql` and Composer | Runs the Laravel application |
| `mysql` | `mysql:8.0` | Stores the data in a named volume and has a healthcheck |

The `php` container waits until the MySQL healthcheck passes before it starts.

## Start everything

Requirements: Docker Desktop. On Windows run the commands from WSL2.

```bash
cd code
bash setup.sh
```

## What setup.sh does

1. Checks that Docker and Docker Compose are available.
2. Copies `env.example` to `code/.env` so Compose can read the `MYSQL_*` values.
3. Builds the images and creates a Laravel `^13.0` project in `code/laravel/`.
4. Writes the Laravel `.env` so its `DB_*` values match the `MYSQL_*` values, and generates the app key.
5. Installs Sanctum and copies my own files from `api-src/` into the project.
6. Starts nginx, php and mysql and waits until they are running and MySQL is healthy.
7. Runs the migrations and the seeder.
8. Prints the API URL and how to stop.

The script uses `set -e`, so it stops at the first error. Running it again on a running stack is safe: it skips creating the project and the seeder only adds data when the tables are empty.

## Check it works

```bash
docker compose ps
curl -s http://localhost:8000/api/tanks -H 'Accept: application/json'
```

![docker compose ps and an API response](/images/deployment.png)

## Stop and reset

```bash
docker compose down        # stop, keep the database
docker compose down -v     # stop and delete the database
```

## Publishing this site

The documentation is a Hugo site. A GitHub Actions workflow runs `hugo --minify` on every push to `main` and deploys the result to GitHub Pages.

![Successful GitHub Actions run](/images/actions-run.png)

![Published site](/images/published-site.png)
