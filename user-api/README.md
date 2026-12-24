# User Management API (Spring Boot + Supabase Postgres)

A small demo backend API for teaching. It adds, reads, updates, and deletes users in a Postgres table on Supabase.

## What you need

- Java 17 or newer
- Maven 3.9 or newer
- Your Supabase database password

## How it is built

| File | Job |
|---|---|
| `pom.xml` | Maven project and dependencies (Web, JPA, Validation, Postgres driver) |
| `src/main/resources/application.properties` | Database connection. Reads settings from environment variables |
| `src/main/resources/schema.sql` | Creates the `users` table at startup if it does not exist |
| `User.java` | JPA entity that maps to the `users` table |
| `UserRepository.java` | Spring Data JPA interface for database queries |
| `UserRequest.java` | Request body model with validation rules |
| `UserService.java` | Business logic: check email, save, update, delete |
| `UserController.java` | REST endpoints |
| `ApiExceptionHandler.java` | Turns errors into clean JSON responses |

## Setup

Set these environment variables in your terminal (or in Freebuff under Settings → Project settings → Secrets):

| Variable | Default | Notes |
|---|---|---|
| `DB_PASSWORD` | none | Supabase database password. Required |
| `DB_HOST` | `aws-0-eu-central-1.pooler.supabase.com` | Supabase IPv4 pooler for project `ogkdvawwlmjmmclxgdvy` |
| `DB_PORT` | `5432` | Session pooler port |
| `DB_NAME` | `postgres` | |
| `DB_USER` | `postgres.ogkdvawwlmjmmclxgdvy` | Pooler needs `postgres.<project-ref>` as the user |
| `DB_SSLMODE` | `require` | Supabase needs SSL |

Do not put the password in `application.properties` or commit it to git.

## Run

```bash
cd user-api
mvn spring-boot:run
```

The API starts on `http://localhost:8080`. On the first start, it creates the `users` table.

## API endpoints

| Method | Path | Action | Success |
|---|---|---|---|
| GET | `/users` | List all users | 200 |
| GET | `/users/{id}` | Get one user | 200 |
| POST | `/users` | Create a user | 201 |
| PUT | `/users/{id}` | Update a user | 200 |
| DELETE | `/users/{id}` | Delete a user | 204 |

Errors:
- `400` when the body is not valid (for example, missing name or bad email)
- `404` when the user id does not exist
- `409` when the email is already used by another user

## Example requests

Create a user:

```bash
curl -X POST http://localhost:8080/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Ada Lovelace", "email": "ada@example.com"}'
```

List users:

```bash
curl http://localhost:8080/users
```

Get one user:

```bash
curl http://localhost:8080/users/1
```

Update a user:

```bash
curl -X PUT http://localhost:8080/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name": "Ada Byron", "email": "ada.byron@example.com"}'
```

Delete a user:

```bash
curl -X DELETE http://localhost:8080/users/1
```

## Deploy to Render (free)

The repo has a pipeline in two files:
- [`render.yaml`](../render.yaml) at the repo root: Render Blueprint. It builds the Docker image from `user-api/`, runs one free service in `frankfurt` (near your Supabase `eu-central-1` region), and redeploys on every push to `main`.
- [`Dockerfile`](./Dockerfile): builds the jar with Maven, then runs it on a small Java 17 runtime.

Steps:
1. Push the `user-api/` folder and `render.yaml` to the `main` branch of the GitHub repo.
2. In the Render dashboard, click **New → Blueprint** and pick the repo.
3. Render reads `render.yaml`. When it asks for `DB_PASSWORD`, enter your Supabase database password. Do not put the password in the repo.
4. Click **Apply**. Render builds the image and starts the service.
5. Your API is at `https://<service-name>.onrender.com`, for example `https://user-api-demo.onrender.com/users`.

Notes:
- Free services sleep after 15 minutes with no traffic. The next request takes about 1 minute to wake it.
- To change `DB_PASSWORD` later, open the service in Render and edit it under **Environment**.
- A push to `main` starts a new deploy automatically.

## Build a jar

```bash
mvn clean package
java -jar target/user-api-1.0.0.jar
```
