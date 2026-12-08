# gudron.postgresql

Wrapper role that installs **PostgreSQL 16–19** on Debian/Ubuntu with a
single variable-driven interface. It contains **no installation logic
itself** — no PostgreSQL server packages, no Docker management, no
configuration templates — only input validation, orchestration of the
ecosystem's child roles and the database/user post-logic for the
container installation method. The single exception is the
`python3-psycopg2` client driver, which the docker-method post-logic
installs on the target host because `community.postgresql` modules
require it (the app method gets it with the server packages).

## Architecture

```
                    postgresql_install_method: app | docker
                                   |
                       gudron.postgresql  (this role)
              validation + orchestration + docker post-logic
                                   |
              +--------------------+--------------------+
              |                                         |
   gudron.postgresql_config                    (docker method only)
   postgresql.conf, pg_hba.conf,             wait_for + readiness,
   postgresql.env  (docker only)             databases/users over TCP
              |                                         ^
   +----------+----------+                              |
   |                     |                              |
   | app method          | docker method                |
   v                     v                              |
gudron.postgresql   gudron.postgresql_docker            |
   |                  (systemd unit + container,        |
   |                   depends on gudron.docker)         |
   v                     |                              |
databases/users via      +------------------------------+
local unix socket        databases/users created by the wrapper
(peer auth)              (localhost scram-sha-256 over TCP)
```

Flow:

1. The wrapper validates the whole interface (method, version, types,
   database/user definitions, docker prerequisites).
2. `gudron.postgresql_config` renders `postgresql.conf`, `pg_hba.conf`
   and — for the docker method — the env file into
   `postgresql_config_dest`. For the **app** method the Debian cluster
   settings (`data_directory`, `hba_file`, `ident_file`) are injected
   automatically, because a Debian-style cluster keeps the data
   directory outside the configuration directory.
3. The method role is invoked conditionally:
   `gudron.postgresql_app` (native PGDG packages) or
   `gudron.postgresql_docker` (container under systemd, which pulls in
   `gudron.docker` as its own meta dependency).
4. For the **app** method, databases and users are created by the app
   role itself through the local unix socket. For the **docker** method
   the wrapper creates `postgresql_databases` / `postgresql_users`
   after a readiness wait, connecting over TCP localhost with the
   superuser credentials the container received through the env file.

## Requirements

- Ansible >= 2.15.
- Collection `community.postgresql`.
- The three child roles installed **alongside** this role (same
  `roles_path`), resolved by name:

  - `gudron.postgresql_config` — generates the configuration files;
  - `gudron.postgresql_app` — native PGDG installation (app method);
  - `gudron.postgresql_docker` — container installation (docker
    method); it declares `gudron.docker` as its own meta dependency,
    which must be resolvable for the docker method.

  With a directory layout like:

  ```
  roles/
    gudron.postgresql/
    gudron.postgresql_config/
    gudron.postgresql_app/
    gudron.postgresql_docker/
    gudron.docker/
  ```

  no extra configuration is needed. Otherwise point `ANSIBLE_ROLES_PATH`
  (or the `roles_path` setting) at the directories holding the
  checkouts, e.g.:

  ```bash
  ANSIBLE_ROLES_PATH=/path/to/postgresql/roles:/path/to/docker/roles \
    ansible-playbook site.yml
  ```

  The same variable is needed for a clean `ansible-lint` run so the
  `include_role` names resolve.

- Debian OS family target. Note: PGDG no longer publishes a
  `bullseye-pgdg` suite, so the native **app** method cannot install on
  Debian 11; use bookworm/trixie or a supported Ubuntu release. The
  **docker** method works on Debian 11 as well, because the container
  image — not the host packages — provides PostgreSQL.

### Installing dependencies

The wrapper role requires the three child roles (plus `gudron.docker`,
the meta dependency of `gudron.postgresql_docker`) and the
`community.postgresql` collection installed **alongside** this role —
they are not vendored inside the role and are not installed
automatically when the role is installed.

The role repository ships a `requirements.yml` file (in the root of
the repository) declaring the exact dependency versions this role is
developed and tested against: the `community.postgresql` collection
is pinned to a galaxy release, while all roles are pinned to exact git
commit hashes (they have no galaxy releases). The following fragment
can be added to the consumer playbook `requirements.yml` file as is:

```yaml
roles:
  - name: gudron.postgresql_config
    scm: git
    src: 'https://github.com/ansible-looma/gudron.postgresql_config.git'
    version: 'fa12e7afd8f38a8815c3bcc018dc307313a86d96'

  - name: gudron.postgresql_app
    scm: git
    src: 'https://github.com/ansible-looma/gudron.postgresql_app.git'
    version: '40ef99b7d8e88d5beb69fe0c4fb658dc0147f743'

  - name: gudron.postgresql_docker
    scm: git
    src: 'https://github.com/ansible-looma/gudron.postgresql_docker.git'
    version: '9bc9d93d3880e0114a21da5e21fa53bfe2c76ad9'

  - name: gudron.docker
    scm: git
    src: 'https://github.com/gudron/gudron.docker.git'
    version: 'e1d01dc5ab53e584549ac8d65e32f7118a3d7320'

collections:
  - name: community.postgresql
    version: '5.1.4'
```

Install them at the playbook level before the role is used:

```bash
ansible-galaxy role install -p roles -r requirements.yml
ansible-galaxy collection install -p collections -r requirements.yml
```

#### Installing dependencies via Makefile

The role repository ships a `Makefile` that automates installation of
the dependencies declared in `requirements.yml`:

  * `make update_roles` - removes the local `roles/` content and
    installs the roles declared in `requirements.yml` into `roles/`
    (if no `roles:` section is declared, the target is a no-op);
  * `make clean_roles` - removes the local `roles/` content without
    installing anything;
  * `make update_collections` - removes the local `collections/`
    content and installs the collections declared in
    `requirements.yml` into `collections/` (if no `collections:`
    section is declared, the target is a no-op);
  * `make clean_collections` - removes the local `collections/`
    content without installing anything;
  * `make update` - runs both update targets.

The `roles/` and `collections/` directories are excluded from version
control via `.gitignore`.

## Role variables

### Core

| Variable | Default | Description |
|---|---|---|
| `postgresql_install_method` | `app` | Installation method: `app` (native PGDG packages) or `docker` (container managed by a systemd unit). Assert-validated. |
| `postgresql_version` | `17` | PostgreSQL major version. Integer, one of `16`, `17`, `18`, `19`. Anything else fails validation. |
| `postgresql_config_dest` | `/opt/postgresql/config` | Directory the config role writes the generated files to and the method roles read them from. |

### Configuration interface (passed to `gudron.postgresql_config`)

| Variable | Default | Description |
|---|---|---|
| `postgresql_config_parameters` | `{}` | Map of `postgresql.conf` settings overriding the built-in version-aware defaults. For the **app** method the wrapper injects the Debian cluster settings (`data_directory`, `hba_file`, `ident_file`) as presets below your values — your values win on conflicts. |
| `postgresql_config_extra_parameters` | `{}` | Map of arbitrary additional `postgresql.conf` settings. |
| `postgresql_config_hba_rules` | `[]` | Additional `pg_hba.conf` rules (see the config role README for the rule format). |
| `postgresql_config_hba_default_rules_enabled` | `true` | Prepend the default rules (`local all all peer`, localhost `scram-sha-256`). The defaults are required by the post-logic of both methods — keep them enabled unless you replicate equivalent rules. |
| `postgresql_config_env_file_enabled` | `false` | Generate the env file with `POSTGRES_*` variables. Ignored for the docker method: the wrapper forces the env file generation there (`postgresql_config_env_file_required`), because the container receives its superuser credentials through it. |

### Databases and users

| Variable | Default | Description |
|---|---|---|
| `postgresql_databases` | `[]` | Databases to create. Each entry is either a name (string) or a map: `name` (required), `owner`, `encoding`, `lc_collate`, `lc_ctype` (optional). |
| `postgresql_users` | `[]` | Users to create. Each entry is a map: `name` (required), `password` (required, non-empty — from ansible-vault), `role_attr_flags` (optional, e.g. `'LOGIN'`), `databases` (optional list of databases to grant privileges on), `privs` (optional, privileges for the listed databases, default `'ALL'`). |
| `postgresql_admin_user` | `postgres` | Superuser name. Written to the env file as `POSTGRES_USER` (docker method) and used by the wrapper's docker post-logic. |
| `postgresql_admin_password` | `''` | Superuser password. Written to the env file as `POSTGRES_PASSWORD` and used by the docker post-logic. **Required (non-empty) for the docker method.** Fill from ansible-vault. |
| `postgresql_database` | `''` | Initial database written to the env file as `POSTGRES_DB` (docker method: created by the container entrypoint on first start). When empty, `POSTGRES_DB` is omitted. |

### Explicit variable mapping to the child roles

The wrapper passes every wrapper-owned input explicitly into the
child role's own namespace on each `include_role` call:

| Include | Wrapper variable | Child input |
|---|---|---|
| `gudron.postgresql_config` | `postgresql_version` | `postgresql_config_version` |
| | `postgresql_install_method` | `postgresql_config_env_file_required` (`true` for the docker method — the container receives its superuser credentials through the env file) |
| | Debian cluster settings (app method) | `postgresql_config_preset_parameters` (merged below `postgresql_config_parameters`, so your values win on conflicts) |
| `gudron.postgresql_app` | `postgresql_version` | `postgresql_app_version` |
| | `postgresql_config_dest` | `postgresql_app_config_dest` |
| | `postgresql_databases` | `postgresql_app_databases` |
| | `postgresql_users` | `postgresql_app_users` |
| `gudron.postgresql_docker` | `postgresql_version` | `postgresql_docker_version` |
| | `postgresql_config_dest` | `postgresql_docker_config_dest` |

All remaining child-role inputs are set directly from play/group vars
(standard Ansible variable precedence applies) and are validated by
the child roles themselves. In particular the config-role inputs —
`postgresql_config_parameters`, `postgresql_config_extra_parameters`,
`postgresql_config_hba_rules`,
`postgresql_config_hba_default_rules_enabled`,
`postgresql_config_env_file_enabled` and the like — are validated by
`gudron.postgresql_config`; the wrapper neither re-declares nor
re-validates them.

Method-specific variables worth knowing (see the child role READMEs
for the full list):

- `gudron.postgresql_config` — e.g. `postgresql_config_env_file_name`,
  `postgresql_config_env_extra`, `postgresql_config_dest_owner`,
  `postgresql_config_file_mode`;
- `gudron.postgresql_app` — e.g. `postgresql_app_repo_url`,
  `postgresql_app_repo_key_url`, `postgresql_app_extra_packages`;
- `gudron.postgresql_docker` — e.g. `postgresql_docker_dir`,
  `postgresql_docker_data_dir`, `postgresql_docker_image`,
  `postgresql_docker_image_tag`, `postgresql_docker_host_port`,
  `postgresql_docker_service_name`, `postgresql_docker_restart_policy`,
  `postgresql_docker_wait_for_ready`.

Two notes when overriding file names:

- the docker method expects the config role's
  `postgresql_config_env_file_name` and the docker role's
  `postgresql_docker_env_file_name` to match — override both;
- the docker post-logic connects through the published host port; it
  honors `postgresql_docker_host_port` (or a top-level variable) and
  defaults to `5432`.

## Secrets

- `postgresql_admin_password` and every `password` entry of
  `postgresql_users` must come from **ansible-vault** — use the
  `vault_`-prefixed pattern: store `vault_postgresql_admin_password`
  (and friends) in an encrypted `group_vars/*/vault` file and reference
  them from plain variables, e.g.
  `postgresql_admin_password: "{{ vault_postgresql_admin_password }}"`.
- Never put real values into `defaults/`, playbooks or inventory in
  plain text.
- Password-bearing tasks run with `no_log: true`; the env file is
  rendered by the config role with mode `0600`, and secrets never
  appear in the systemd unit (it references the env file by path).

## Example playbooks

Native installation from the PGDG apt repository:

```yaml
---
- name: Install PostgreSQL
  hosts: postgresql_servers
  become: true
  vars:
    postgresql_install_method: app
    postgresql_version: 17
    postgresql_config_parameters:
      listen_addresses: '*'
      max_connections: 200
      shared_buffers: 512MB
    postgresql_config_hba_rules:
      - type: host
        database: appdb
        user: app
        address: 10.0.0.0/8
        method: scram-sha-256
    postgresql_databases:
      - name: appdb
        owner: app
    postgresql_users:
      - name: app
        password: "{{ vault_postgresql_app_password }}"
        role_attr_flags: LOGIN
        databases:
          - appdb
  roles:
    - role: gudron.postgresql
```

PostgreSQL in Docker under systemd:

```yaml
---
- name: Install PostgreSQL in Docker
  hosts: postgresql_servers
  become: true
  vars:
    postgresql_install_method: docker
    postgresql_version: 17
    postgresql_config_parameters:
      max_connections: 200
    # The env file is generated automatically for this method.
    postgresql_admin_user: postgres
    postgresql_admin_password: "{{ vault_postgresql_admin_password }}"
    postgresql_database: appdb
    postgresql_users:
      - name: app
        password: "{{ vault_postgresql_app_password }}"
        role_attr_flags: LOGIN
        databases:
          - appdb
    postgresql_docker_image_tag: '17-alpine'
    postgresql_docker_container_uid: 70
    postgresql_docker_container_gid: 70
  roles:
    - role: gudron.postgresql
```

## Why `dependencies: []`?

The child roles are orchestrated with `include_role`, so the method
role can be selected conditionally at runtime from
`postgresql_install_method`. Meta dependencies run unconditionally for
every role application and cannot express that choice (e.g. requiring
`gudron.docker` on app-method hosts), which is why `meta/main.yml`
declares no dependencies and the child roles are simply required to be
installed alongside this role.

## Testing

Two molecule scenarios (Docker driver) ship with the role:

- `molecule/app` — applies only `gudron.postgresql` with
  `postgresql_install_method: app` across Debian 12/13 and Ubuntu
  22.04/24.04/26.04, each with PostgreSQL 16 and 19. Verifies the
  service/cluster state, the server version, that the deployed
  configuration matches the generated files (checksum), and that the
  test database/user work. Debian 11 is intentionally absent: PGDG no
  longer publishes a `bullseye-pgdg` suite.
- `molecule/docker` — same platform and version coverage with
  `postgresql_install_method: docker` (privileged
  Docker-in-Docker, local registry mirror scaffolding in `prepare.yml`;
  see the `gudron.postgresql_docker` README for the one-time host
  registry setup). Verifies the systemd unit, the container image tag
  and mounts, connectivity, the test database and the absence of
  secrets in the unit file.

The child roles are resolved as sibling checkouts via
`ANSIBLE_ROLES_PATH` in each `molecule.yml`
(`${MOLECULE_PROJECT_DIRECTORY}/..` plus the directory holding the
`gudron.docker` checkout).

```bash
molecule test --scenario-name app
molecule test --scenario-name docker
```

Notes for running on Docker Desktop (macOS), baked into the
scenarios: the platforms use `override_command: false` +
`cgroupns_mode: host` so systemd boots properly, share one
molecule-managed network whose MTU defaults to 1400 (app scenario;
override with `MOLECULE_DOCKER_MTU`), and converge with `forks: 3` to
avoid exhausting the Docker NAT table with parallel apt runs.

## License

MIT
