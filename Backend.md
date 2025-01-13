Events and stats are retrieved, updated and stored using a NestJS-based API that takes full advantage of the monorepo-based (Turborepo) structure of the project by caching all its dependencies and dividing the execution of the program in tasks that can be executed on their own.

Its usage is to provide dynamic data to the frontend and make it possible to update resources, all through its different endpoints (which are all documented in an OpenAPI specification that is accessible from the root page).

## Requirements

- Docker and Docker Compose (optionally)
- A MongoDB instance (if not running in a container), managed via Prisma ORM.
- A Redis instance (if not running in a container)
- *pnpm*
- Turborepo

## How to run

### As a container

To run it as a container you just need to execute the following command:
```shell
docker-compose -f docker-compose.yml up -d app
```

This will start a container with both the API and an NGINX reverse proxy that redirectts HTTP traffic.

### Standalone

- You need to create a certificate and its corresponding key and store them as ```{/,/apps/api/}secrets/certs/{cert.crt, key.key}```.

- You need to install the project's dependencies:
```shell
pnpm install
```

- You need to create a file under /apps/api/src/config/config.yaml with the following contents:
```yaml
devtools:
    port: 7000

http:
  host: 'localhost'
  port: 3001
  https:
      cert: 'certs/cert.crt'
      key: 'certs/cert.key'
  parser:
      limit:
          json: 10MB
          text: 10MB
          raw: 10MB
          urlencoded: 10MB
```

- You need to create a *.env* file both under the root of the project and the *packages/db* directory like this one:
```env
DATABASE_URL="mongodb://127.0.0.1:27017/pillsync"
```

- Run the program in production or developer mode:
```shell
turbo start
```
or
```shell
turbo dev
```