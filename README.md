# Ansible Role: postgres

[![Lint](https://github.com/dcjulian29/ansible-role-postgres/actions/workflows/lint.yml/badge.svg)](https://github.com/dcjulian29/ansible-role-postgres/actions/workflows/lint.yml) [![GitHub Issues](https://img.shields.io/github/issues-raw/dcjulian29/ansible-role-postgres.svg)](https://github.com/dcjulian29/ansible-role-postgres/issues)

This an Ansible role to install a container running Postgres.

## Requirements

- Active Internet Connection.

## Installation

To use, use `requirements.yml` with the following git source:

```yaml
---
roles:
- name: dcjulian29.postgres
  src: https://github.com/dcjulian29/ansible-role-postgres.git
  ```

Then download it with `ansible-galaxy`:

```shell
ansible-galaxy install -r requirements.yml
```

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `postgres_data_dir` | `/opt/postgres` | Host directory; the database lives in its `data` subdirectory |
| `postgres_database_name` | `test_<hostname>` | Database created on first start |
| `postgres_database_user` | `postgres_<hostname>` | Superuser created on first start |
| `postgres_database_password` | `abcdefgh12345678!` | That user's password; set your own |
| `postgres_docker_network` | `""` | Docker network to create and attach the container to; empty uses the default bridge |
| `postgres_image` | `postgres` | Container image |
| `postgres_name` | `postgres` | Container name |
| `postgres_port` | `5432` | Host port published when `postgres_port_exposed` is true |
| `postgres_port_exposed` | `false` | Publish the port on the host; containers on the same network reach Postgres without it |
| `postgres_timezone` | `Etc/UTC` | Container time zone, as a zone name; a new database also takes it as its default |
| `postgres_uid` / `postgres_gid` | `999` | Owner of the data directories, matching the image's `postgres` user |
| `postgres_version` | `18` | Image tag; its major version picks the data path in the container |
| `postgres_volumes` | `[]` | Extra `host:container` volumes |

The database name, user and password apply only when the data directory is
empty: the image creates them on first start and ignores them afterward.

## Dependencies

- `dcjulian29.docker`
