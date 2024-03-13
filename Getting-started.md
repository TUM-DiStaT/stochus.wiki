This page is meant to guide you through the process of setting up Stochus locally on your machine.

## Prerequisites

You need to have the following tools installed on your machine:

- [Docker](https://docs.docker.com/get-docker/)
- [Node.js](https://nodejs.org/en/download/) (you might want to install this via [nvm](https://github.com/nvm-sh/nvm)

## System overview

Before we get started, let's take a look at the system architecture of Stochus. The system is composed of the following components:

- **Keycloak** (Docker container) - This handles our user authentication and authorization. For more details, please refer to [[Keycloak configuration]].
- **MongoDB** (Docker container) - Our NoSQL database.
- **MongoExpress** (Docker container) - An admin interface for MongoDB, useful for debugging (though it shouldn't be necessary thanks to integration tests with an in-memory DB).
- **Backend** - Our monolithic Nest.js backend
- **Frontend** - Our monolithic Angular frontend

## First-time only setup

After installing the dependencies above and cloning the repository, you will first need to set up the environment variables for the project. To do this, you can copy the `.env.template` and fill it with appropriate values. The following values should be set in order for other configuration to work:

```env
KEYCLOAK_DB_NAME=keycloak_db
KEYCLOAK_DB_USER=postgres
KEYCLOAK_DB_PASSWORD=postgres
KEYCLOAK_ORIGIN=http://localhost:8080
KEYCLOAK_REALM=stochus

KEYCLOAK_BACKEND_CLIENT_ID=stochus-backend
KEYCLOAK_BACKEND_CLIENT_SECRET=LnhgXGiBrlvXbMWRNo8I6E4ha9u58yBv

NG_APP_KEYCLOAK_URL=http://localhost:8080/
NG_APP_KEYCLOAK_REALM=stochus
NG_APP_KEYCLOAK_CLIENT_ID=stochus-frontend

KEYCLOAK_INITIAL_ADMIN_NAME=admin
KEYCLOAK_INITIAL_ADMIN_PASSWORD=admin

MONGO_DB_URI='mongodb://localhost:27017'
```

> [!NOTE]
> Some of these values should ideally be changeable within your local environment. However, they are currently duplicated in the [`docker/keycloak/realms/stochus.json`](https://github.com/TUM-DiStaT/stochus/blob/main/docker/keycloak/realms/stochus.json), so they should be kept in sync. This is considered a bug and is being tracked in [#45](https://github.com/TUM-DiStaT/stochus/issues/45).

Next, you will need to install all the npm dependencies by running `npm ci` in the root of the project. This covers both the backend and the frontend.

## Running the project

First, you will need to start the dependencies by running

```bash
docker-compose up -d
```

Next, you can start the backend by running

```bash
npx nx run backend:serve
```

and the frontend by running

```bash
npx nx run frontend:serve
```

All services and applications should now be up and running. For a list of links to them, please refer to the project's [README.md](https://github.com/TUM-DiStaT/stochus#useful-links).
