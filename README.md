# Cookbook Backend

A Dart HTTP API for managing meals and favorites, stored in PostgreSQL

## Requirements

- Dart SDK
- OrbStack or Docker Desktop with Docker Compose

## Configuration

- Commands run from `cookbook_backend` directory.
- Copy example configuration 

```sh
cp .env.example .env
```

- Open `.env` and set `DB_USER`, `DB_PASSWORD` and `API_TOKEN`
- The same `API_TOKEN` must be used when launching frontend

Keep `.env` local; never commit it.

## Start the database

- Start OrbStack/Docker and run `docker compose up -d db`

## Start the API

- Database must be ready before running API.
- API runs on port 8080 by default
- From the `cookbook_backend` directory run:

```sh
dart pub get 
dart run bin/cookbook_backend.dart
```

- Keep this terminal open while using the frontend.