Stochus uses Keycloak for authentication, RBAC, managing study cohorts and user metadata. This document describes how Keycloak is configured and how to perform a persisted update to the configuration.

## Keycloak configuration

Keycloak is used as a docker container within our docker-compose setup. This repository contains a keycloak configuration that works together with the current code base. You can find it under [`docker/keycloak/realms/stochus.json`](https://github.com/TUM-DiStaT/stochus/blob/main/docker/keycloak/realms/stochus.json).

This configuration file is mounted into the keycloak container twice: once at the import file location and once at an export location. This means that at the first start-up, keycloak will import this configuration file. From there on, the configuration is persisted in the database. If you want to make changes to the configuration, you can do so in the keycloak admin interface. After you have made your changes, you need to export the configuration so that it can be persisted in the repo (see below for further instructions).

### Pre-configured users

The current configuration contains some users that have proven useful for testing purposes. You may find it convenient to save these credentials in your browser for quick switching between users. Using a dedicated browser profile may be useful to avoid conflicts with other projects.

| Username               | Password   | Roles                              | Groups                        |
| ---------------------- | ---------- | ---------------------------------- | ----------------------------- |
| `admin`                | `admin`    | Keycloak admin, not a stochus user |                               |
| `student`              | `password` | student                            |                               |
| `mathmagician-student` | `password` | student                            | `mathmagicians`               |
| `multi-group-student`  | `password` | student                            | `mathmagicians`, `studie-abc` |
| `researcher`           | `password` | researcher                         |                               |

## Updating the configuration

Once you've made a change to keycloak inside the admin interface, you'll have to export the realm so the changes can be shared with other
developers. You can do this by running

```shell
./scripts/export-keycloak-realm.sh
```

This will update the JSON file in `./docker/keycloak/realms`, which must then be comitted. In order to ensure that the
export worked correctly, I strongly recommend you completely re-create your keycloak container as this will force an
import of the realm on startup. In order to do this, (while the docker containers are running) execute

```shell
./scripts/reset-keycloak-containers.sh
```

Alternatively, you can recreate all docker containers using the commands below. But watch out: this will also delete
your database!

```shell
docker compose down
docker compuse up -d
```
