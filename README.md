# mks-backend-challenge-ber_valim

Backend challenge project: a NestJS API for a condominium cinema, where users can browse movies and make reservations. The repository contains the data model and module structure for users, movies, genres, posters, reservations and authentication.

> Status: work in progress. The modules and entities are defined, but the services still return the default NestJS scaffold messages, and there are no migration files in the repository yet.

## Tech stack

- Node.js and TypeScript
- NestJS
- TypeORM with PostgreSQL
- bcryptjs for password hashing
- Docker Compose (PostgreSQL and pgAdmin)
- Jest for tests
- ESLint and Prettier

## Data model

| Entity | Main fields | Relations |
|---|---|---|
| User | name, email (unique), password, admin, created, updated and deleted timestamps | One user has many reservations |
| Movie | title (unique), description | Many movies belong to one genre; one movie has one poster; one movie has many reservations |
| Genre | name (enum: comedy, drama, action, horror, science fiction) | One genre has many movies |
| Poster | image, director name, rating (1 to 10), age rating (G, PG, PG-13, R, NC-17) | One poster belongs to one movie |
| Reservation | date, hour, reservation code | Many reservations belong to one user and one movie |

![DER](./DER.png)

## Modules and routes

Each module has the five standard REST handlers (create, list, get by id, update, delete).

| Module | Base route |
|---|---|
| Users | /users |
| Movies | /movie |
| Genres | /genre |
| Posters | /poster |
| Reservations | /reservation |
| Auth | /auth |

The auth module is still the NestJS scaffold and does not issue tokens yet.

## Getting started

Prerequisites: Node.js, Docker and Docker Compose.

```bash
git clone https://github.com/bervalim/mks-backend-challenge-ber_valim.git
cd mks-backend-challenge-ber_valim
npm install
```

Create a `.env` file with the database variables read by the project:

```
DB_HOST=
DB_PORT=5432
DB_USERNAME=
DB_PASSWORD=
DB_NAME=
DB_ADMIN_EMAIL=
```

Start PostgreSQL and pgAdmin with Docker Compose, then start the API:

```bash
docker compose up -d
npm run start:dev
```

The API listens on port 3000 and pgAdmin is available on port 8081.

Migration scripts available in `package.json`: `npm run migration:generate`, `npm run migration:run` and `npm run migration:revert`.

## Tests

```bash
npm run test
npm run test:e2e
```
