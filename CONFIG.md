# CONFIG.md

### TeamSpeak 6 Server: Frequently Used Parameters & Environment Variables

This document outlines the most commonly used command-line parameters and their equivalent environment variables for configuring the TeamSpeak 6 server. You can configure the server using either of the following methods:
- Command-line flags
- Environment variables
- A `tsserver.yaml` configuration file

---

#### General & Core Server Configuration

| Parameter                     | Environment Variable           | Description                                                                                                                                           |
|-------------------------------|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `--config-file <file>`        | `TSSERVER_CONFIG_FILE`         | Specifies the configuration file to load (e.g., `tsserver.yaml`).                                                                                     |
| `--license-path <path>`       | `TSSERVER_LICENSE_PATH`        | Directory path where the server will look for the `licensekey.dat` file.                                                                              |
| `--accept-license`            | `TSSERVER_LICENSE_ACCEPTED`    | Use the `--accept-license` flag or set the environment variable to `accept` to confirm that you have read and accepted the server license agreement.  |
| `--default-voice-port <port>` | `TSSERVER_DEFAULT_PORT`        | Permanently sets the default UDP voice port for the first virtual server created (Default: 9987).                                                     |
| `--log-timezone <zone>`       | `TSSERVER_LOG_TIMEZONE`        | Time zone used for log timestamps, `utc` (default) or `local`. On Windows, `local` requires Windows 10 1903 / Windows Server 2022 or later.           |

---

#### File Transfer

| Parameter                         | Environment Variable           | Description                                            |
|-----------------------------------|--------------------------------|--------------------------------------------------------|
| `--filetransfer-port <port>`      | `TSSERVER_FILE_TRANSFER_PORT`  | The TCP port used for file transfers (Default: 30033). |

---

#### S3 File Transfer

When enabled, the server stores channel files in an S3 compatible bucket and hands clients presigned URLs instead of serving the transfer itself.

| Parameter                              | Environment Variable                     | Description                                                             |
|----------------------------------------|------------------------------------------|-------------------------------------------------------------------------|
| `--s3ft-enabled`                       | `TSSERVER_S3FT_ENABLED`                  | Enables S3 file transfer (Default: off).                                |
| `--s3ft-domain <host>`                 | `TSSERVER_S3FT_DOMAIN`                   | Endpoint domain of the S3 service, for example an AWS or MinIO host.    |
| `--s3ft-bucket <name>`                 | `TSSERVER_S3FT_BUCKET`                   | Bucket the server stores files in.                                      |
| `--s3ft-region <region>`               | `TSSERVER_S3FT_REGION`                   | Region of the bucket.                                                   |
| `--s3ft-access-key <key>`              | `TSSERVER_S3FT_ACCESS_KEY`               | Access key used to authenticate against the S3 service.                 |
| `--s3ft-secret-key <key>`              | `TSSERVER_S3FT_SECRET_KEY`               | Secret key belonging to the access key.                                 |
| `--s3ft-account-id <id>`               | `TSSERVER_S3FT_ACCOUNT_ID`               | Optional account id, required by some providers.                        |
| `--s3ft-presigned-url-expiration <sec>`| `TSSERVER_S3FT_PRESIGNED_URL_EXPIRATION` | Lifetime of a presigned URL in seconds (Default: 300).                  |

---

#### Database

| Parameter                         | Environment Variable              | Description                                                                           |
|----------------------------------|------------------------------------|---------------------------------------------------------------------------------------|
| `--db-plugin <plugin>`           | `TSSERVER_DATABASE_PLUGIN`         | Specifies the database plugin to use (e.g., `sqlite3`, `mariadb`).                    |
| `--db-host <host>`               | `TSSERVER_DATABASE_HOST`           | The hostname or IP address of your database server.                                   |
| `--db-port <port>`               | `TSSERVER_DATABASE_PORT`           | The port used to connect to your database server (Default: 5432). Set it to 3306 for a default MariaDB installation. |
| `--db-name <name>`               | `TSSERVER_DATABASE_NAME`           | The name of the database to use.                                                      |
| `--db-username <user>`           | `TSSERVER_DATABASE_USERNAME`       | The username for database authentication.                                             |
| `--db-password <pass>`           | `TSSERVER_DATABASE_PASSWORD`       | The password for database authentication.                                             |
| `--db-connections <num>`         | `TSSERVER_DATABASE_CONNECTIONS`    | Number of connections to establish to the database (Default: 10).                     |
| `--db-sql-create-path <path>`    | `TSSERVER_DATABASE_SQL_CREATE_PATH`| Folder with the database creation scripts. When it is not set, the server takes `create_sqlite` or `create_mariadb` to match the plugin. The Docker image presets the SQLite folder, so set `create_mariadb` there when you use MariaDB. |

---

#### Server Query

| Parameter                       | Environment Variable             | Description                                                                 |
|---------------------------------|----------------------------------|-----------------------------------------------------------------------------|
| `--query-http-enable`           | `TSSERVER_QUERY_HTTP_ENABLED`    | Enables the HTTP query interface.                                           |
| `--query-http-port <port>`      | `TSSERVER_QUERY_HTTP_PORT`       | The port for the HTTP query interface (Default: 10080).                     |
| `--query-ssh-enable`            | `TSSERVER_QUERY_SSH_ENABLED`     | Enables the SSH query interface.                                            |
| `--query-ssh-port <port>`       | `TSSERVER_QUERY_SSH_PORT`        | The port for the SSH query interface (Default: 10022).                      |
| `--query-admin-password <pass>` | `TSSERVER_QUERY_ADMIN_PASSWORD`  | Sets a password for the serveradmin query account, overriding the database. |
| `--query-ip-allow-list <file>`  | `TSSERVER_QUERY_ALLOW_LIST`      | Path to a file listing IPs exempt from query flood protection.              |
| `--query-ip-block-list <file>`  | `TSSERVER_QUERY_DENY_LIST`       | Path to a file listing IPs that are blocked from the query interface.       |
| `--query-admin-api-key <key>`   | `TSSERVER_QUERY_ADMIN_API_KEY`   | Sets the Web Query API key of the serveradmin account.                      |
| `--query-ssh-allow-guest <0/1>` | `TSSERVER_QUERY_SSH_ALLOW_GUEST` | Allow unauthenticated guest sessions on SSH (user `guest`), (Default: 1).   |
| `--query-http-allow-guest <0/1>`| `TSSERVER_QUERY_HTTP_ALLOW_GUEST`| Allow unauthenticated guest requests on Web Query, (Default: 1).            |

---

#### Guest ServerQuery Access

Since 6.0.0-beta13 the query interfaces accept guests, meaning sessions without a query login or API key. Guest access is **enabled by default** on every query interface that is enabled.

**SSH query**

- Connect as user `guest`, no password is asked: `ssh -p 10022 guest@<host>`.
- The session has the permissions of the Guest Server Query group. By default that allows `help`, `version`, `whoami`, `use` to select a virtual server and `login` to switch to a regular query account. Every other command is checked against the permission system as usual, so `serverlist`, `channellist` or `clientlist` are refused until the group has the permission.
- Disable with `--query-ssh-allow-guest=0` or `TSSERVER_QUERY_SSH_ALLOW_GUEST=0`.

**Web Query (HTTP and HTTPS)**

- A request without an API key runs in the `guest` scope instead of being refused.
- Only these commands are available in the guest scope: `channelgrouplist`, `channellist`, `clientlist`, `hostinfo`, `instanceinfo`, `permissionlist`, `version`, `whoami`. Any other command answers with "command not allowed for guest access".
- The Guest Server Query group permissions apply on top, so a command from the list still fails when the group lacks the permission for it. With the default group, `version` and `whoami` work and `channellist` is refused.
- Disable with `--query-http-allow-guest=0` or `TSSERVER_QUERY_HTTP_ALLOW_GUEST=0`.

**Security note:** if the query ports are reachable from the internet, anyone can open a guest session. Set both options to `0` if you do not want that, or limit what guests can see through the Guest Server Query group permissions. In the configuration file the keys are `query.ssh.allow-guest` and `query.http.allow-guest`.

---

#### Metrics

The server can expose its monitoring data as Prometheus metrics, without a ServerQuery admin
key. The endpoint is disabled by default, and when enabled it is unauthenticated.

| Parameter                  | Environment Variable        | Description                                                                                               |
|----------------------------|-----------------------------|-----------------------------------------------------------------------------------------------------------|
| `--metrics-enable`         | `TSSERVER_METRICS_ENABLED`  | Enables the Prometheus metrics endpoint, scraped at `GET /metrics`.                                       |
| `--metrics-port <port>`    | `TSSERVER_METRICS_PORT`     | Port for the metrics endpoint (Default: 9187).                                                            |
| `--metrics-ip <ip>`        | `TSSERVER_METRICS_IP`       | Address(es) to bind the endpoint to (Default: localhost only).                                            |
| `--metrics-voice`          | `TSSERVER_METRICS_VOICE`    | Adds per-packet voice diagnostics. This instruments the hot path, so benchmark before enabling under load. |

---

#### Performance Tuning

The defaults suit most servers. Change these only when you have measured a reason to.

| Parameter                        | Environment Variable             | Description                                                                            |
|----------------------------------|----------------------------------|----------------------------------------------------------------------------------------|
| `--threads-voice-udp <n>`        | `TSSERVER_VOICE_UDP_THREADS`     | Threads for UDP socket send/receive, shared by all packet types and virtual servers (Default: 0, derived from the CPU cores). |
| `--threads-pool-voice <n>`       | `TSSERVER_VOICE_POOL_THREADS`    | Threads for voice packets, shared by all virtual servers (Default: 0, derived from the CPU cores). |
| `--threads-pool-command <n>`     | `TSSERVER_COMMAND_POOL_THREADS`  | Threads for command packets, shared by all virtual servers (Default: 0, see the note below). |
| `--threads-pool-ack <n>`         | `TSSERVER_ACK_POOL_THREADS`      | Threads for acknowledge packets, shared by all virtual servers (Default: 0, derived from the CPU cores). |
| `--threads-pool-ping <n>`        | `TSSERVER_PING_POOL_THREADS`     | Threads for ping and pong packets, shared by all virtual servers (Default: 0, derived from the CPU cores). |
| `--threads-pool-init <n>`        | `TSSERVER_INIT_POOL_THREADS`     | Threads for connection initialization packets, shared by all virtual servers (Default: 0, derived from the CPU cores). |
| `--threads-voice <n>`            | `TSSERVER_VOICE_THREADS`         | Most voice tasks of one virtual server that run at once (Default: 0, the pool is shared out over the running virtual servers). |
| `--threads-command <n>`          | `TSSERVER_COMMAND_THREADS`       | Most command tasks of one virtual server that run at once (Default: 0).                |
| `--threads-ack <n>`              | `TSSERVER_ACK_THREADS`           | Most acknowledge tasks of one virtual server that run at once (Default: 0).            |
| `--threads-ping <n>`             | `TSSERVER_PING_THREADS`          | Most ping tasks of one virtual server that run at once (Default: 0).                   |
| `--threads-init <n>`             | `TSSERVER_INIT_THREADS`          | Most init tasks of one virtual server that run at once (Default: 0).                   |
| `--socket-read-depth <n>`        | `TSSERVER_SOCKET_READ_DEPTH`     | Concurrent receives per UDP socket, only worthwhile at high packet rates (Default: 4). |
| `--socket-receive-buffer <bytes>`| `TSSERVER_SOCKET_RECEIVE_BUFFER` | UDP receive buffer, clamped by the kernel to `net.core.rmem_max` (Default: 4194304).   |
| `--socket-send-buffer <bytes>`   | `TSSERVER_SOCKET_SEND_BUFFER`    | UDP send buffer, clamped by the kernel to `net.core.wmem_max` (Default: 4194304).      |

### Example `tsserver.yaml` Configuration

The file below holds the default values of the options described here, in the form the server writes them with `--write-config-file`. The written file has a comment for each entry and a few more entries that are reserved for internal use; leave those unchanged. In the Docker image `sql-path`, `sql-create-path` (SQLite) and `documentation-path` are preset through environment variables.

```yaml
server:
  license-path: .
  default-voice-port: 9987
  voice-ip:
    - 0.0.0.0
    - "::"
  machine-id: ""
  threads-voice-udp: 0
  log-path: logs
  log-append: 0
  log-timezone: utc
  no-default-virtual-server: 0
  filetransfer-port: 30033
  filetransfer-ip:
    - 0.0.0.0
    - "::"
  clear-database: 0
  no-permission-update: 0
  http-proxy: ""
  accept-license: accept
  crashdump-path: crashdumps
  daemon: 0
  pid-file: ""
  hints-enabled: 0
  maxmind-db-path: ""
  database:
    plugin: sqlite3
    sql-path: sql
    sql-create-path: ""
    client-keep-days: 30
    config:
      skip-integrity-check: 0
      host: 127.0.0.1
      port: 5432
      socket: ""
      timeout: 10
      name: teamspeak
      username: ""
      password: ""
      connections: 10
      log-queries: 0
  query:
    pool-size: 0
    log-timing: 0
    ip-allow-list: query_ip_allowlist.txt
    ip-block-list: query_ip_denylist.txt
    admin-password: ""
    admin-api-key: ""
    log-commands: 0
    skip-brute-force-check: 0
    buffer-mb: 20
    documentation-path: serverquerydocs
    timeout: 300
    ssh:
      enable: 0
      port: 10022
      ip:
        - 0.0.0.0
        - "::"
      rsa-key: ssh_host_rsa_key
      allow-guest: 1
    http:
      enable: 0
      port: 10080
      ip:
        - 0.0.0.0
        - "::"
      allow-guest: 1
    https:
      enable: 0
      port: 10443
      ip:
        - 0.0.0.0
        - "::"
      certificate: ""
      private-key: ""
net:
  socket-receive-buffer: 4194304
  socket-send-buffer: 4194304
threads:
  command: 0
  voice: 0
  ack: 0
  ping: 0
  init: 0
  pool-command: 0
  pool-voice: 0
  pool-ack: 0
  pool-ping: 0
  pool-init: 0
  socket-read-depth: 4
metrics:
  enable: 0
  port: 9187
  ip:
    - 127.0.0.1
    - ::1
  voice: 0
s3ft:
  enabled: 0
  access-key: ""
  secret-key: ""
  bucket: ""
  domain: ""
  account-id: ""
  region: ""
  presigned-url-expiration: 300
```

When an option is set in more than one way, the command line wins over the configuration file, and the configuration file wins over the environment. An environment variable therefore has no effect for an option that is set in `tsserver.yaml`.

Options that take several addresses (`voice-ip`, `filetransfer-ip`, the query `ip` options) take them as a comma separated list (`--voice-ip 0.0.0.0,::`), on the command line, in the file and in an environment variable. On the command line they may also be separate values (`--voice-ip 0.0.0.0 ::`), in the file also a YAML list.

### Further Parameters and Environment Variables

#### General Options

* **`-h, --help`**

  * Prints the help message and exits.
  * **Type:** `BOOLEAN FLAG`

* **`--accept-license`**

  * Confirms you have read and accepted the server license agreement.
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_LICENSE_ACCEPTED`, the only accepted value is `accept`

* **`--write-config-file`**

  * Writes the current configuration to the config file.
  * **Type:** `BOOLEAN FLAG`

* **`--config-file [tsserver.yaml]`**

  * Configuration file to load.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_CONFIG_FILE`

* **`-v, --version`**

  * Displays program version information and exits.
  * **Type:** `BOOLEAN FLAG`

* **`--license-path [.]`**

  * Path where the server will look for the server license.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_LICENSE_PATH`

---

#### Server Configuration

* **`--default-voice-port [9987]`**

  * Permanently sets the default voice port for the first virtual server created.
  * **Type:** `INTEGER in [1 - 65535]`
  * **Environment Variable:** `TSSERVER_DEFAULT_PORT`

* **`--voice-ip [[0.0.0.0,::]]`**

  * IP address for the server to bind the voice port to.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_VOICE_IP`

* **`--machine-id`**

  * A string to distinguish this instance from other instances using the same database.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_MACHINE_ID`

* **`--threads-voice-udp [0]`**

  * Threads for UDP socket send/receive, shared by all packet types and virtual servers.
    `0` derives the number from the CPU cores.
  * **Type:** `INTEGER in [0 - 32]`
  * **Environment Variable:** `TSSERVER_VOICE_UDP_THREADS`

---

#### Logging

* **`--log-path [logs]`**

  * Path to the directory where log files are stored.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_LOG_PATH`

* **`--log-append`**

  * Write one ever-growing log file per virtual server.
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_APPEND_LOGS`

* **`--log-timezone [utc]`**

  * Time zone used for log timestamps. Valid values are `utc` and `local`.
  * On Windows, `local` requires Windows 10 1903 / Windows Server 2022 or later.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_LOG_TIMEZONE`

---

#### Virtual Server Management

* **`--no-default-virtual-server`**

  * If specified, no default server is created even if no server exists in the database.
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_NO_DEFAULT_SERVER`

---

#### File Transfer

* **`--filetransfer-port [30033]`**

  * Port on which to listen and advertise for file transfer connections.
  * **Type:** `INTEGER in [1 - 65535]`
  * **Environment Variable:** `TSSERVER_FILE_TRANSFER_PORT`
  * **Docker Note:** When running inside a Docker container, ensure that the **internal container port matches the external host port**. File transfers rely on clients connecting directly to this port, mismatches between the container's listening port and the published port will cause connectivity issues.

* `--filetransfer-ip [[0.0.0.0,::]]`

  * The address on which to listen for file transfer connections
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_FILE_TRANSFER_IP`

---

#### S3 File Transfer Options

* **`--s3ft-enabled`**

  * Enable S3 file transfer.
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_S3FT_ENABLED`

* **`--s3ft-domain`**

  * Endpoint domain of the S3 service, for example an AWS endpoint or a self-hosted MinIO host.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_S3FT_DOMAIN`

* **`--s3ft-bucket`**

  * Name of the bucket the server stores files in.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_S3FT_BUCKET`

* **`--s3ft-region`**

  * Region the bucket lives in.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_S3FT_REGION`

* **`--s3ft-access-key`**

  * Access key used to authenticate against the S3 service.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_S3FT_ACCESS_KEY`

* **`--s3ft-secret-key`**

  * Secret key belonging to the access key. Prefer the environment variable or the
    configuration file over the command line, so the value does not show up in the process list.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_S3FT_SECRET_KEY`

* **`--s3ft-account-id`**

  * Optional account id, required by some S3 providers.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_S3FT_ACCOUNT_ID`

* **`--s3ft-presigned-url-expiration [300]`**

  * How long a presigned URL stays valid, in seconds.
  * **Type:** `INTEGER`
  * **Environment Variable:** `TSSERVER_S3FT_PRESIGNED_URL_EXPIRATION`

---

#### Database Configuration

* **`--clear-database`**

  * ⚠️ WARNING: Resets the database completely (deletes all servers, clients, etc.).
  * **Type:** `BOOLEAN FLAG`

* **`--no-permission-update`**

  * Do not apply permission changes during server updates.
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_SKIP_PERMISSION_UPDATE`

* **`--db-plugin [sqlite3]`**

  * Specifies the database plugin to use.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_DATABASE_PLUGIN`

* **`--db-sql-path [sql]`**

  * Path to folder containing SQL queries used by the server.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_DATABASE_SQL_PATH`

* **`--db-sql-create-path`**

  * Subdirectory in SQL path to use for DB creation scripts. When it is not set, the server
    takes the folder that belongs to the selected plugin (`create_sqlite` or `create_mariadb`).
  * The Docker image presets this option to the SQLite folder. With MariaDB in Docker set it to
    `create_mariadb`, as in the compose example, otherwise the database cannot be created.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_DATABASE_SQL_CREATE_PATH`

* **`--db-client-keep-days [30]`**

  * Number of days to keep clients in the database.
  * **Type:** `INTEGER`
  * **Environment Variable:** `TSSERVER_DATABASE_CLIENT_KEEP_DAYS`

* **`--db-skip-integrity-check`**

  * SQLite only: skip DB integrity check at startup.
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_DATABASE_SKIP_INTEGRITY_CHECK`

* **`--db-log-queries`**

  * Enable logging of SQL queries.
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_DATABASE_LOG_QUERIES`

#### Database Connection Options
* **`--db-host [127.0.0.1]`**

  * Database hostname or IP.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_DATABASE_HOST`

* **`--db-port [5432]`**

  * Database port. The default does not fit MariaDB, which usually listens on 3306.
  * **Type:** `INTEGER in [1 - 65535]`
  * **Environment Variable:** `TSSERVER_DATABASE_PORT`

* **`--db-socket`**

  * Socket file to use for database connection.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_DATABASE_SOCKET`

* **`--db-timeout [10]`**

  * Timeout in seconds when connecting to DB.
  * **Type:** `INTEGER in [1 - 432000]`
  * **Environment Variable:** `TSSERVER_DATABASE_TIMEOUT`

* **`--db-name [teamspeak]`**

  * Name of the database to use.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_DATABASE_NAME`

* **`--db-username`**

  * The username to use for database authentication.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_DATABASE_USERNAME`

* **`--db-password`**

  * The password to use for database authentication.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_DATABASE_PASSWORD`

* **`--db-connections [10]`**

  * Number of connections to establish to the database.
  * **Type:** `INTEGER in [2 - 100]`
  * **Environment Variable:** `TSSERVER_DATABASE_CONNECTIONS`

---

#### Query Options

* **`--query-pool-size [0]`**

  * How many threads to use for query command processing. `0` uses one thread.
  * **Type:** `INTEGER in [0 - 32]`
  * **Environment Variable:** `TSSERVER_QUERY_POOL_SIZE`

* **`--query-log-timing [0]`**

  * Interval in seconds after which to log query statistics, `0` disables them.
  * **Type:** `INTEGER in [0 - 31556952]`
  * **Environment Variable:** `TSSERVER_QUERY_LOG_TIMING`

* **`--query-ip-allow-list [query_ip_allowlist.txt]`**

  * File path listing IPs exempt from query flood protection.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_QUERY_ALLOW_LIST`

* **`--query-ip-block-list [query_ip_denylist.txt]`**

  * File path listing IPs blocked from the query interface.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_QUERY_DENY_LIST`

* **`--query-admin-password`**

  * Override the query password for the built-in serveradmin account.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_QUERY_ADMIN_PASSWORD`

* **`--query-admin-api-key`**

  * Sets the Web Query API key of the built-in serveradmin account. The first run creates the
    key, later starts replace the existing manage-scope key.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_QUERY_ADMIN_API_KEY`

* **`--query-log-commands`**

  * Log every command received on the query interface.
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_QUERY_LOG_COMMANDS`

* **`--query-skip-brute-force-check`**

  * Skip brute force checking on query interface connections.
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_QUERY_SKIP_BRUTE_FORCE_CHECK`

* **`--query-buffer-mb [20]`**

  * How much memory (in MB) to allocate for query connection buffering.
  * **Type:** `INTEGER in [20 - 100]`
  * **Environment Variable:** `TSSERVER_QUERY_BUFFER_MB`

* **`--query-documentation-path [serverquerydocs]`**

  * Path to the query documentation files.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_QUERY_DOCUMENTATION_PATH`

* **`--query-timeout [300]`**

  * Timeout in seconds before query connections expire.
  * **Type:** `INTEGER`
  * **Environment Variable:** `TSSERVER_QUERY_TIMEOUT`

---

#### Query SSH Options

* **`--query-ssh-enable`**

  * Enable the SSH query interface.
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_QUERY_SSH_ENABLED`

* **`--query-ssh-port [10022]`**

  * Port on which to listen for SSH query connections.
  * **Type:** `INTEGER in [1 - 65535]`
  * **Environment Variable:** `TSSERVER_QUERY_SSH_PORT`

* **`--query-ssh-ip [[0.0.0.0,::]]`**

  * Address to listen on for SSH query connections.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_QUERY_SSH_IP`

* **`--query-ssh-rsa-key [ssh_host_rsa_key]`**

  * Path to the SSH RSA host key file.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_QUERY_SSH_RSA_KEY`

* **`--query-ssh-allow-guest [1]`**

  * Allow unauthenticated guest sessions on the SSH query interface, by connecting as user
    `guest` without a password. What a guest may do is governed by the Guest Server Query
    group permissions. Set to `0` to require authentication.
  * **Type:** `BOOLEAN`
  * **Environment Variable:** `TSSERVER_QUERY_SSH_ALLOW_GUEST`

---

#### Query HTTP Options

* **`--query-http-enable`**

  * Enable the HTTP query interface.
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_QUERY_HTTP_ENABLED`

* **`--query-http-port [10080]`**

  * Port on which to listen for Web Query connections.
  * **Type:** `INTEGER in [1 - 65535]`
  * **Environment Variable:** `TSSERVER_QUERY_HTTP_PORT`

* **`--query-http-ip [[0.0.0.0,::]]`**

  * Address to listen on for Web Query connections.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_QUERY_HTTP_IP`

* **`--query-http-allow-guest [1]`**

  * Allow requests without an API key on the http and https query interfaces. They run in the
    `guest` scope, governed by the Guest Server Query group permissions. Set to `0` to require
    an API key.
  * **Type:** `BOOLEAN`
  * **Environment Variable:** `TSSERVER_QUERY_HTTP_ALLOW_GUEST`

---

#### Query HTTPS Options

* **`--query-https-enable`**

  * Enable the HTTPS query interface.
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_QUERY_HTTPS_ENABLED`

* **`--query-https-port [10443]`**

  * Port on which to listen for secure Web Query connections.
  * **Type:** `INTEGER in [1 - 65535]`
  * **Environment Variable:** `TSSERVER_QUERY_HTTPS_PORT`

* **`--query-https-ip [[0.0.0.0,::]]`**

  * Address to listen on for secure Web Query connections.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_QUERY_HTTPS_IP`

* **`--query-https-certificate`**

  * Path to certificate file for HTTPS Web Query.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_QUERY_HTTPS_CERT` (`TSSERVER_QUERY_HTTPS_CERTIFICATE` is accepted as well)

* **`--query-https-private-key`**

  * Path to private key file used with the certificate.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_QUERY_HTTPS_PRIVATE_KEY`

---

#### Additional Options

* **`--http-proxy`**

  * Proxy server used for external connections.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_HTTP_PROXY`

* **`--crashdump-path [crashdumps]`**

  * Path where crash dumps should be written.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_CRASHDUMP_PATH`

* **`--daemon`**

  * Run the server in the background (daemon mode).
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_DAEMON`

* **`--pid-file`**

  * File to write the process ID to.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_PID_FILE`

* **`--hints-enabled`**

  * Enable permission hints (can impact performance on large servers).
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_HINTS_ENABLED`

* **`--maxmind-db-path`**

  * Path to the MaxMind GeoIP database.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_MAXMIND_DB_PATH`

---

#### Metrics Options

* **`--metrics-enable`**

  * Enable the Prometheus metrics endpoint, scraped at `GET /metrics`.
  * The endpoint is unauthenticated. Keep it on the default loopback bind address, or
    restrict access with a firewall or reverse proxy.
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_METRICS_ENABLED`

* **`--metrics-port [9187]`**

  * Port for the Prometheus metrics endpoint.
  * **Type:** `INTEGER in [1 - 65535]`
  * **Environment Variable:** `TSSERVER_METRICS_PORT`

* **`--metrics-ip [[127.0.0.1,::1]]`**

  * Address(es) to bind the metrics endpoint to.
  * **Type:** `STRING`
  * **Environment Variable:** `TSSERVER_METRICS_IP`

* **`--metrics-voice`**

  * Add per-packet voice diagnostics, such as forwarding latency, queueing, drops and
    admission. This instruments the voice hot path, so benchmark before enabling it on a
    busy server.
  * **Type:** `BOOLEAN FLAG`
  * **Environment Variable:** `TSSERVER_METRICS_VOICE`

---

#### Performance Tuning Options

The defaults suit most servers. Change these only when measurements call for it.

Packet processing threads are shared by all virtual servers of the instance. The number of
threads no longer grows with every virtual server.

* **`--threads-pool-voice [0]`**, **`--threads-pool-command [0]`**, **`--threads-pool-ack [0]`**,
  **`--threads-pool-ping [0]`**, **`--threads-pool-init [0]`**

  * Size of the shared pool for voice, command, acknowledge, ping/pong and connection
    initialization packets. `0` derives the size from the CPU cores.
  * The command pool is the exception: commands wait on the database, so with `0` it also
    grows with the number of running virtual servers, up to twice the number of database
    connections (`--db-connections`). The server logs a warning when the growth stops at
    that limit, and when a fixed value is higher than the advised limit, because commands
    then wait for a free database connection. The server never refuses a value: raise
    `--db-connections` or set `--threads-pool-command` to pick the size yourself.
  * **Type:** `INTEGER in [0 - 64]`, for `--threads-pool-command` `INTEGER in [0 - 255]`
  * **Environment Variables:** `TSSERVER_VOICE_POOL_THREADS`, `TSSERVER_COMMAND_POOL_THREADS`,
    `TSSERVER_ACK_POOL_THREADS`, `TSSERVER_PING_POOL_THREADS`, `TSSERVER_INIT_POOL_THREADS`

* **`--threads-voice [0]`**, **`--threads-command [0]`**, **`--threads-ack [0]`**,
  **`--threads-ping [0]`**, **`--threads-init [0]`**

  * The most tasks of one virtual server that run at once in each pool, so that one busy
    virtual server cannot occupy a whole pool. `0` shares the pool out over the running
    virtual servers.
  * **Type:** `INTEGER in [0 - 64]`, for `--threads-command` `INTEGER in [0 - 255]`
  * **Environment Variables:** `TSSERVER_VOICE_THREADS`, `TSSERVER_COMMAND_THREADS`,
    `TSSERVER_ACK_THREADS`, `TSSERVER_PING_THREADS`, `TSSERVER_INIT_THREADS`

* **`threads.virtual-servers`** (config file only)

  * Own limits for single virtual servers, by virtual server ID. Each entry may set
    `voice`, `command`, `ack`, `ping` and `init` (1 to 64, `command` up to 255). `--write-config-file` keeps an
    existing list; it does not create an empty one.

    ```yaml
    threads:
      virtual-servers:
        - id: 1
          command: 4
          voice: 6
    ```

* **`--socket-read-depth [4]`**

  * Concurrent receives per UDP socket. Only worthwhile at high packet rates.
  * **Type:** `INTEGER in [1 - 32]`
  * **Environment Variable:** `TSSERVER_SOCKET_READ_DEPTH`

* **`--socket-receive-buffer [4194304]`** and **`--socket-send-buffer [4194304]`**

  * UDP socket buffers in bytes. The kernel clamps them to `net.core.rmem_max` and
    `net.core.wmem_max`; when that happens the server logs a warning at startup naming the
    value it actually received.
  * **Type:** `INTEGER in [65536 - 67108864]`
  * **Environment Variables:** `TSSERVER_SOCKET_RECEIVE_BUFFER`, `TSSERVER_SOCKET_SEND_BUFFER`
