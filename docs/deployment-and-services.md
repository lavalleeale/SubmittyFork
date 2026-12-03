# Deployment configuration and service hosting

This document describes how a Submitty installation is laid out, which processes host the website and autograding, and how those processes are installed and launched. It is derived from the scripts, unit files, and configuration templates in this repository.

Official operator instructions also live at [submitty.org](https://submitty.org/). This file is a map of the code that implements those steps.

Submitty is not deployed as a container platform or a managed PaaS application. A normal installation is one or more Ubuntu (or older Debian) machines. The primary machine runs the website, PostgreSQL, and a set of long-running daemons. Optional worker machines run only the autograding worker and Docker. Student code runs either inside Docker containers or as a restricted local user.

## Machine roles

| Role | What it runs | What it does not run |
| --- | --- | --- |
| Primary | Apache, PHP-FPM, nginx, PostgreSQL, the autograding shipper, a local autograding worker, the daemon-job handler, the WebSocket server, cron, Docker | — |
| Worker | The autograding worker, Docker, the `submitty` supervisor account | Website, PostgreSQL, shipper, WebSocket server, daemon-job handler |
| Development VM | The primary role, plus a local mail catcher and sample data | Production TLS certificates |

A single primary can grade on itself. Extra capacity is added by listing worker machines in `autograding_workers.json`. The shipper on the primary copies jobs to those machines over SSH/SFTP and copies results back.

```text
browser
   |  HTTP (Apache :80, or :1511 on the Ubuntu 22.04 dev VM)
   v
Apache  --->  PHP-FPM (submitty_php)  --->  site/public/index.php
   |                                              |
   | CGI via suexec (submitty_cgi)                | queue files, course data
   v                                              v
git-http-backend / cgi-bin              /var/local/submitty
                                                   |
browser -- wss /ws --> nginx :8443                 v
                         |                 submitty_autograding_shipper
                         v                    (one process per grading slot)
                  unix socket                     |
                  websocket/server.sock           | local copy, or SSH/SFTP
                         ^                        v
                         |                 submitty_autograding_worker
              submitty_websocket_server      (one process per untrusted user)
                         |                        |
                    submitty_php                  v
                                           Docker container
                                           or untrustedNN via untrusted_execute

cron / PHP  -->  daemon_job_queue  -->  submitty_daemon_jobs_handler
```

## Filesystem layout

Two directories are fixed by `install_system.sh` and `CONFIGURE_SUBMITTY.py` unless `--install-dir` or `--data-dir` is passed:

| Path | Purpose |
| --- | --- |
| `/usr/local/submitty` | Installed code, binaries, and configuration. This is `SUBMITTY_INSTALL_DIR`. |
| `/usr/local/submitty/GIT_CHECKOUT/Submitty` | Git checkout of this repository. Install scripts read from here and copy into the install directory. |
| `/usr/local/submitty/GIT_CHECKOUT/<repo>` | Sibling checkouts: AnalysisTools, AnalysisToolsTS, Lichen, RainbowGrades, Tutorial, SysadminTools, Localization. Versions are pinned in `.setup/bin/versions.sh` and cloned by `.setup/bin/update_repos.sh`. |
| `/var/local/submitty` | Runtime data. This is `SUBMITTY_DATA_DIR`. |
| `/usr/local/submitty/config` | JSON configuration read by the website and the daemons. |
| `/usr/local/submitty/.setup` | Generated `INSTALL_SUBMITTY.sh` and `submitty_conf.json`. |

Important data directories under `/var/local/submitty`:

| Directory | Written by | Read by |
| --- | --- | --- |
| `courses/<semester>/<course>` | Website, course build scripts, shipper | Website, daemons |
| `to_be_graded_queue` | Website when a submission needs grading | Shipper |
| `in_progress_grading` | Shipper while a job is assigned | Shipper |
| `autograding_TODO` | Shipper (local copy or SFTP) | Worker |
| `autograding_DONE` | Worker | Shipper |
| `autograding_tmp/untrustedNN` | Installer creates it; worker grades inside `.../tmp` | Worker, `untrustedNN` |
| `daemon_job_queue` | Website and `update_worker_sysinfo.sh` | Daemon-job handler |
| `run/websocket/server.sock` | WebSocket server | nginx |
| `logs/` | Daemons, cron, Docker cleanup | Operators |
| `vcs/` | Git CGI backend | Students and instructors |
| `instructors/valid` | Installer (a sorted list of `/home`) | Course creation |

The install copies repository trees into the install directory rather than serving the git checkout directly:

- `.setup/install_submitty/install_site.sh` rsyncs `site/` to `/usr/local/submitty/site`, then runs Composer and npm as `submitty_php`.
- `.setup/install_submitty/install_bin.sh` rsyncs `bin/`, `sbin/`, and `autograder/` into `/usr/local/submitty`.

Systemd unit `ExecStart` lines point at those installed copies, for example `/usr/local/submitty/autograder/submitty_autograding_shipper.py`.

## Unix accounts

`install_system.sh` creates these accounts and groups. Workers do not get the PHP or CGI users.

| Account or group | Used for |
| --- | --- |
| `submitty_php` | PHP-FPM pool and the WebSocket process. Owns most of the installed site. |
| `submitty_cgi` | Apache suexec identity for CGI, including the git HTTP backend. Member of `shadow` so PAM can read local passwords, and of `docker` so CGI can talk to the Docker API. |
| `submitty_daemon` | Shipper, worker, daemon-job handler, and cron. Member of `docker`. |
| `submitty_daemonphp` | Shared group so PHP can write submissions and the daemon can read them, and the reverse for results. |
| `submitty_daemoncgi` | Shared group for VCS directories (`root:submitty_daemoncgi`). |
| `submitty_daemonphpcgi` | Shared group across PHP, CGI, and the daemon. |
| `submitty_course_builders` | Instructors who may run a few course scripts through sudo. |
| `submitty_dbuser` | PostgreSQL superuser for the master database. Superuser is required for `dblink` between the master and course databases. |
| `submitty_course_dbuser` | Non-superuser role used for per-course databases. The installer aborts if this role is a superuser. |
| `untrusted00` … `untrusted59` | Sandbox users. Created by `.setup/bin/create_untrusted_users.py` with uid and gid `900` through `959`, home `/tmp`, and no home directory created (`-M`). |
| `submitty` | Only on a worker. Password `submitty` in the Vagrant worker install. The primary daemon SSHes in as this user. |

The default umask is set to `027` in `/etc/login.defs` and in the special users' profiles. PHP also calls `umask(0027)` in `site/public/index.php`.

`CONFIGURE_SUBMITTY.py` checks that `untrusted00` through `untrusted59` have sequential uids and gids before it will write configuration. The grading scheduler default is 5 concurrent slots (`num_grading_scheduler_workers`), so a default machine uses `untrusted00` through `untrusted04` even though 60 sandbox users exist. Raising the scheduler count requires that many sandbox users and matching `autograding_tmp` directories.

## How a machine is installed

### Entry points

| Command | When it is used |
| --- | --- |
| `.setup/bootstrap.sh` | Fresh host. Installs `git` if needed, clones `https://github.com/Submitty/Submitty` into the checkout path, then runs `install_system.sh` with no flags (interactive). |
| `.setup/install_system.sh` | Full host provisioning. Must run as root. |
| `.setup/vagrant/setup_vagrant.sh` | Vagrant primary. Optionally writes `.github_actions_ci_flag` when `--ci` is passed, grows the LVM volume, then runs `install_system.sh --vagrant`. |
| `.setup/install_worker.sh` | Vagrant worker. Creates the `submitty` user, then runs `install_system.sh --worker --vagrant`. |
| `.setup/ansible/playbooks/submitty_install.yml` | Unattended primary install. Feeds answers into `install_system.sh` and then finishes the Apache site. |
| `.setup/CONFIGURE_SUBMITTY.py` | Interactive (or piped) configuration. Writes JSON and generates `/usr/local/submitty/.setup/INSTALL_SUBMITTY.sh`. |
| `/usr/local/submitty/.setup/INSTALL_SUBMITTY.sh` | Reinstall of code, migrations, units, and daemons on an already provisioned machine. It only execs `.setup/INSTALL_SUBMITTY_HELPER.sh`. |

`install_system.sh` accepts `--vagrant`, `--utm`, `--worker`, and `--no_submissions`. Anything that is not one of those flags is treated as an extra distro package script (for example `rpi` or `matlab` under `.setup/distro_setup/<distro>/<version>/`).

### What `install_system.sh` does

The script is `set -e` and prints every command. On any failure a trap prints an installation-failure banner.

1. **Distribution packages.** `.setup/distro_setup/setup_distro.sh` selects `.setup/distro_setup/<distro>/<version>/setup_distro.sh` from `lsb_release`. Recognized trees in this repository are Debian 8 and Ubuntu 16.04, 18.04, 20.04, and 22.04. The current development image is Ubuntu 22.04.
2. **Python packages.** `.setup/update_system.sh` installs `libzbar0`, `cloc`, and `.setup/pip/system_requirements.txt`. On a non-worker Vagrant machine it also installs the Vagrant and dev requirements. Notable libraries: `docker` (Python SDK 7.1.0), `paramiko`, `psycopg2-binary`, `sqlalchemy`, `watchdog`, `python-pam`.
3. **Users.** Sandbox users, daemon/PHP/CGI groups, and the daemon user. On a dev primary that has `.vagrant/workers.json`, the daemon user's SSH key is generated and copied to each worker (`sshpass` password `submitty`).
4. **Autograding host tools.** JUnit, Hamcrest, and JaCoCo jars under `/usr/local/submitty/java_tools` when `javac` exists; DrMemory under `/usr/local/submitty/drmemory`; TCLAP installed from source.
5. **Web stack**, only when not `--worker`. Composer is installed to `/usr/local/bin/composer`. Apache modules are enabled. nginx is installed. On Vagrant the Submitty vhost is installed and enabled. PHP-FPM and nginx site files are installed on every primary. PHP settings are rewritten. Details are in [Web hosting](#web-hosting).
6. **PostgreSQL**, only on a primary. On a dev VM the install swaps in `.setup/vagrant/pg_hba.conf`, creates roles from `.setup/vagrant/db_users.sh`, sets the timezone to UTC, sets `listen_addresses = '*'`, and restarts PostgreSQL.
7. **Sibling repositories** via `.setup/bin/update_repos.sh`.
8. **Clang/LLVM 13.0.1** sources under `/usr/local/submitty/clang-llvm` for C++ static analysis, prepared with CMake/Ninja. This is skipped if the source tree already exists. `ninja install` is not run here.
9. **`CONFIGURE_SUBMITTY.py`.** A dev primary gets a piped answer script (`--debug --setup-for-sample-courses --websocket-port`). A dev worker gets `--worker` with the supervisor user name `submitty` on stdin. A production run is interactive unless Ansible pipes the answers.
10. **Database creation**, primary only. Creates the `submitty_dbuser` (superuser) and `submitty_course_dbuser` roles from passwords in `submitty_conf.json`, creates the `submitty` database if it does not exist, and runs `migration/run_migrator.py -e master -e system migrate --initial`.
11. **`INSTALL_SUBMITTY.sh clean skip_web_restart`**, which performs the code install described below.
12. **systemd enable and restart** of the worker, and on a primary also the shipper, daemon-job handler, and WebSocket server.
13. **Sample courses**, dev primary only, through `.setup/bin/setup_sample_courses.py`, `setup_sample_user_data.py`, and `setup_sample_emails.py`. `--no_submissions` skips generated submissions.
14. **nullsmtpd**, dev primary only.
15. **`docker pull submitty/autograding-default:latest`** as `submitty_daemon`.
16. **Service restart**, primary only: `apache2`, `nginx`, `php<version>-fpm`, `postgresql`.

On a non-Vagrant primary, `install_system.sh` does **not** copy `.setup/apache/submitty.conf` into `sites-available` or run `a2ensite`. The comment in the script says a production administrator does that by hand. The Ansible role does it after the script returns. nginx and the PHP-FPM pool are installed either way.

### What `INSTALL_SUBMITTY_HELPER.sh` does

`CONFIGURE_SUBMITTY.py` writes `/usr/local/submitty/.setup/INSTALL_SUBMITTY.sh`, which forwards every argument to `INSTALL_SUBMITTY_HELPER.sh`. Reinstalling Submitty after the first provision means running that generated script (the dev VM aliases it as `submitty_install`).

Accepted arguments include `clean`, `test`, `test_rainbow`, `skip_web_restart`, and `disable_shipper_worker`.

The helper:

1. On a Vagrant or UTM machine that is not the GitHub Actions image, stops NTP, runs `ntpd -gq`, starts NTP, and sets the timezone to `America/New_York`.
2. Updates sibling repositories.
3. On a primary, rsyncs migrations and runs `migration/run_migrator.py -e system -e master -e course migrate`. It then checks that the master database user is a superuser and the course database user is not.
4. Installs the in-repo `python_submitty_utils` package with `pip3` and loosens dist-packages permissions so the restricted umask does not make them unreadable.
5. Builds and installs site, bin, autograder, AnalysisTools, AnalysisToolsTS, and Lichen, and records the git commit in `/usr/local/submitty/config/version.json`.
6. Installs `/etc/cron.d/submitty` from `.setup/submitty_crontab` (`envsubst` is applied; the checked-in file already contains the expanded `/usr/local/submitty` paths).
7. Installs `/etc/sudoers.d/submitty` from `.setup/submitty_sudoers`.
8. Stops every Submitty daemon that is active. On a primary it also SSHes to every enabled remote worker and stops the worker unit, then kills any stray shipper or worker processes.
9. Empties `autograding_TODO` and `autograding_DONE` (preserving `autograding_TODO/autograding_worker.json`), reinstalls the systemd units, and recreates `autograding_tmp/untrustedNN`.
10. Grants `submitty_daemon` passwordless sudo for `/usr/local/submitty/sbin/docker_cleanup.sh` if that sudoers line is missing.
11. On a primary, deletes old sent-email rows and expired sessions.
12. If a migration left `/usr/local/submitty/REBUILD_ALL_FLAG.txt`, rebuilds every gradeable in every course and removes the flag.
13. Restarts Docker when `.github_actions_ci_flag` is present. The comment above that test says "if not in CI"; the condition is the opposite (`CI != 0`).
14. Restarts PHP-FPM, Apache, and nginx unless an argument is `skip_web_restart`. `install_system.sh` passes that argument because it restarts the web stack itself at the end.
15. Runs `systemctl daemon-reload` and restarts the WebSocket server and the daemon-job handler. The shipper and worker are not restarted in this loop.
16. On a primary, runs `sbin/shipper_utils/update_and_install_workers.py` as `submitty_daemon`. That pushes a reinstall to remote workers and pulls the Docker images those workers' capabilities require. Unless the argument is `disable_shipper_worker`, it then runs `sbin/restart_shipper_and_all_workers.py`, which stops and starts the local shipper, the local worker, and every remote worker, in that order, with a five-second pause between the stop and start phases.
17. Enqueues an `UpdateDockerImages` daemon job via `sbin/update_worker_sysinfo.sh`.

## Configuration files

`CONFIGURE_SUBMITTY.py` is the only supported writer of the first-time JSON. Re-running it preserves `autograding_workers.json` and `autograding_containers.json` if they already exist, and preserves any `saml/` directory and `login.md` under the config directory. Other files in `/usr/local/submitty/config` are rewritten.

Questions a production primary answers (defaults in parentheses): database host (`localhost`), port (`5432`), database users, timezone (the host zone), locale, submission URL, VCS URL, institution name and homepage, authentication method, admin username, email on/off and SMTP settings, and the course-material upload limit (`100` MB). Authentication methods, in menu order, are `PamAuthentication`, `DatabaseAuthentication`, `LdapAuthentication`, and `SamlAuthentication`.

| File | Mode | Who can read it | Contents |
| --- | --- | --- | --- |
| `config/submitty.json` | `0444` | anyone | Install, data, and repository paths; submission, VCS, and CGI URLs; timezone; locale; `websocket_port`; `worker` boolean. |
| `config/submitty_users.json` | `0440` | `submitty_daemonphp` (or `submitty_daemon` on a worker) | UIDs, GIDs, user names, `num_untrusted` (60), `num_grading_scheduler_workers` (5). |
| `config/database.json` | `0440` | `submitty_daemonphp` | Host, port, both database roles, passwords, authentication method, debug flag. |
| `config/authentication.json` | `0440` | `submitty_daemonphp` | Method plus LDAP and SAML option objects. |
| `config/email.json` | `0440` | `submitty_daemonphp` | SMTP enablement, credentials, sender, reply-to, host, port, internal domain. |
| `config/submitty_admin.json` | `0440` | `submitty_daemon` | Admin username. |
| `config/secrets_submitty_php.json` | `0440` | `submitty_php` | 64-character session secret. |
| `config/autograding_workers.json` | `0660` | `submitty_php` : `submitty_daemon` | One entry per machine. |
| `config/autograding_containers.json` | `0660` | group `submitty_daemonphp` | Capability name to list of image tags. |
| `config/version.json` | world-readable | anyone | Installed commit and most recent git tag. Written later by the helper. |
| `.setup/submitty_conf.json` | `0500` | root | The same answers, kept for the next configure run. |

A new primary with no workers file gets a single enabled machine:

```json
{
  "primary": {
    "capabilities": ["default"],
    "address": "localhost",
    "username": "",
    "num_autograding_workers": 5,
    "enabled": true
  }
}
```

`--setup-for-sample-courses` adds capabilities `cpp`, `python`, `et-cetera`, and `notebook`. If `.vagrant/workers.json` exists, each entry is added with username `submitty`, the address from that file, and the same capabilities. The localhost username must stay empty. A remote username must be non-empty. At least one enabled machine must list the `default` capability or the shipper exits.

The default container map is written only when `autograding_containers.json` is missing:

| Capability | Images |
| --- | --- |
| `default` | `submitty/autograding-default:latest`, `submitty/python:latest`, `submitty/clang:latest`, `submitty/gcc:latest`, `submitty/java:latest`, `submitty/pdflatex:latest` |

`.setup/data/system_docker_containers.json` lists `submitty/lichen:latest` and `lichen:latest` for the plagiarism stack. It is not the autograding capability map.

On a dev primary the installer also rewrites `authentication.json` so LDAP points at `ldap://localhost` with bind DN `ou=users,dc=vagrant,dc=local`.

## Web hosting

The website is a PHP application served by Apache through PHP-FPM. nginx is used only as the WebSocket reverse proxy. There is no separate application server.

### Apache

`.setup/apache/submitty.conf` is an HTTP virtual host. In the template it is `<VirtualHost *:80>`. The Vagrant installer rewrites that to the distro's `SUBMISSION_PORT` and changes `Require host __your_domain__` to `Require host localhost`.

Ubuntu 22.04 and 20.04 dev VM ports:

| Service | Guest | Host forward (`Vagrantfile`) | Override |
| --- | --- | --- | --- |
| Website | 1511 | 1511 | `VM_PORT_SITE` |
| WebSocket (nginx) | 8443 | 8443 | `VM_PORT_WS` |
| PostgreSQL | 5432 | 16442 | `VM_PORT_DB` |
| SAML test IdP | 7000 | 7001 | `VM_PORT_SAML` |
| SSH | 22 | 2222 | `VM_PORT_SSH` |

`install_system.sh` enables these Apache modules: `include`, `actions`, `cgi`, `suexec`, `authnz_external`, `headers`, `ssl`, `proxy_fcgi`, `rewrite`, `proxy_http`, `proxy_wstunnel`. Packages installed by the Ubuntu 22.04 distro script include `apache2`, `apache2-suexec-custom`, `libapache2-mod-wsgi-py3`, `libapache2-mod-authnz-external`, and `libapache2-mod-authz-unixgroup`.

Request handling inside the vhost:

- `DocumentRoot` is `/usr/local/submitty/site/public`.
- `ScriptAlias /cgi-bin` points at `/usr/local/submitty/site/cgi-bin`.
- `ScriptAlias /git/` points at `git-http-backend` under that cgi-bin.
- `SuexecUserGroup submitty_cgi submitty_cgi`. The suexec document root is set by copying `.setup/apache/www-data` to `/etc/apache2/suexec/www-data`, which lists `/usr/local/submitty/site/` and `cgi-bin`.
- A directory request tries `index.html`, `index.php`, then `index.cgi`.
- `.htaccess` is disabled (`AllowOverride None` on `/`).
- Trailing slashes on non-directories redirect 301.
- A real file is served as-is.
- If `/usr/local/submitty/site/public/index.html` exists, every other URL is rewritten to it. `install_site.sh` drops that file ("Submitty is being updated…") before rsync and removes it afterward, so a reinstall does not serve PHP errors mid-copy.
- Remaining URLs rewrite to `/index.php?url=...`, preserving the query string. `/index.php` itself stays valid.
- `Authorization` is copied to `HTTP_AUTHORIZATION` for API tokens.
- `*.php` files that exist on disk are handled by `proxy:unix:/var/run/php/php-fpm-submitty.sock|fcgi://localhost/`. The matching `<Proxy>` allows 20 reused workers, the same number as `pm.max_children`.
- CGI under `/cgi-bin` is limited to `Require host __your_domain__` (or the Vagrant/Ansible replacement). `git-http-backend` is the exception: Basic auth via `WSGIAuthUserScript /usr/local/submitty/sbin/authentication.py`, `Require valid-user`.
- Dotfiles, backup `*~` files, and `#*` files are denied.
- The error and access log is `${APACHE_LOG_DIR}/submitty.log`.

`site/public/index.php` is the HTTP front controller. It sets the umask, starts a PHP session, builds the `Core` object, and dispatches through `WebRouter`.

### PHP-FPM

`.setup/php-fpm/pool.d/submitty.conf` defines the `submitty` pool:

- User and group `submitty_php`.
- Listen socket `/run/php/php-fpm-submitty.sock` (the Apache config uses `/var/run/php/...`; on Ubuntu `/var/run` is `/run`).
- Socket owner and group `www-data`, so Apache can connect.
- Process manager `dynamic`: `pm.max_children = 20`, `pm.start_servers = 4`, `pm.min_spare_servers = 2`, `pm.max_spare_servers = 6`.

The installer copies this file with `cp -n`, so a later install will not overwrite a local edit.

`install_system.sh` then edits `/etc/php/<version>/fpm/php.ini`:

| Setting | Value |
| --- | --- |
| `max_execution_time` | 60 |
| `upload_max_filesize` | 200M |
| `post_max_size` | 200M |
| `session.gc_maxlifetime` | 86400 |
| `allow_url_fopen` | Off |
| `session.cookie_httponly` | 1 |
| `disable_functions` | A long list of process, mail, syslog, and Apache-control functions. `phpinfo` is included only when this is not a dev VM. |

On a dev VM, OPCache is turned off (`opcache.enable=0`) and Xdebug is enabled (`debug` and `profile` modes, client port 9003, profiler output under the repository's `.vagrant/Ubuntu/profiler`).

`install_site.sh` runs `composer install --no-dev` as `submitty_php` when `composer.json` or `composer.lock` changed, and `npm install` plus `npm run build` when the package manifests changed. Built JavaScript is what Apache serves; the TypeScript sources are not the deployed assets.

### nginx and the WebSocket server

`.setup/nginx/submitty.conf` listens on 8443 and returns 404 for every path except `/ws`. `/ws` is proxied with HTTP/1.1 upgrade headers to `http://unix:/var/local/submitty/run/websocket/server.sock`. On a dev VM the installer replaces `8443` with `WEBSOCKET_PORT` from the distro script (also 8443 on Ubuntu 22.04).

The installer deletes the default nginx site, installs this file in `sites-available`, and symlinks it into `sites-enabled`.

`submitty_websocket_server.service` runs:

```text
User=submitty_php
Group=submitty_php
ExecStart=/usr/bin/env php /usr/local/submitty/site/socket/index.php
Restart=always
```

`site/socket/index.php` boots the same PHP `Core` (master config, database, authentication), then starts a Ratchet `IoServer` on a React `UnixServer` at `<data dir>/run/websocket/server.sock`. The directory is `submitty_php:www-data` mode `2750`, created by `install_site.sh`, so both the PHP process and nginx can use the socket. The socket file itself is created with umask `0117`. An existing socket is unlinked on startup. Ratchet keep-alive runs every 30 seconds.

Apache is not in this WebSocket path. The browser talks to nginx on 8443, and nginx talks to the Unix socket.

### TLS

The stock Apache template is HTTP. `.setup/ansible/roles/submitty_install/files/append_to_submitty.conf` is the production TLS fragment Ansible splices in when `submitty_install_ssl_enabled` is true: port 80 redirects to HTTPS, and port 443 enables `SSLEngine` with certificate paths `/etc/ssl/certs/<domain>.pem` and `/etc/ssl/private/<domain>.key`. Those files are not generated by this repository.

`.setup/dev-upgrade-h2.sh` can rewrite the enabled Apache and nginx sites for local TLS experiments and then restarts Apache, nginx, and the WebSocket unit. It is a development helper, not the production install path.

### Ansible finish-up for Apache

After `install_system.sh`, `.setup/ansible/roles/submitty_install/tasks/main.yml`:

- Rewrites the PHP `disable_functions` line again (the task as written targets `/etc/php/8.1/fpm/php.ini`).
- Copies `.setup/apache/submitty.conf` to `/etc/apache2/sites-available/submitty.conf`.
- When `submitty_install_authentication_method` is `1` (PAM), replaces `Require host __your_domain__` with `Require all granted`. A following, unconditional replace looks for the same `Require host __your_domain__` string and substitutes `Require ip <submitty_install_submitty_ip>`. After the PAM replace, that string is already gone, so the IP restriction is applied only when authentication is not PAM.
- Replaces the remaining `__your_domain__` and `ADMIN@DOMAIN.HERE`.
- Uncomments `ServerName`.
- When SSL is enabled, replaces the `<VirtualHost *:80>` line with the TLS fragment.
- Runs `a2ensite submitty`, restarts `apache2`, and starts `submitty_autograding_shipper`.

Playbook defaults are in `.setup/ansible/roles/submitty_install/defaults/main.yml` (database on localhost, timezone `America/New_York`, PAM authentication, email enabled, SSL off, version `main`). The inventory example `.setup/ansible/inventory/submitty` is `127.0.0.1`. The CI job points Ansible at that inventory over SSH to localhost and then requests `http://localhost/authentication/login`.

## Database

PostgreSQL is installed on the primary only. Ubuntu 22.04 installs `postgresql-14`.

The master database is named `submitty` and owned by `submitty_dbuser`. Course databases are separate and are reached with `submitty_course_dbuser`. Schema changes are not applied by a web migration on boot; `migration/run_migrator.py` runs during install and again on every `INSTALL_SUBMITTY.sh`.

On a dev VM, PostgreSQL listens on all interfaces and the host port forward is 16442, so a laptop can connect to the guest database. The timezone inside PostgreSQL is UTC even though the VM clock is `America/New_York`.

## Long-running services

Unit files live in `.setup/` and are copied to `/etc/systemd/system/` by the install helper. They are mode `0444` and owned by `submitty_daemon`. Each is `Type=simple`, `Restart=always`, `TimeoutSec=1min`, `RuntimeMaxSec=infinity`, and `WantedBy=multi-user.target`.

| Unit | User | ExecStart | Where it runs |
| --- | --- | --- | --- |
| `submitty_autograding_shipper.service` | `submitty_daemon` | `/usr/local/submitty/autograder/submitty_autograding_shipper.py` | Primary |
| `submitty_autograding_worker.service` | `submitty_daemon` | `/usr/local/submitty/autograder/submitty_autograding_worker.py` | Primary and every worker |
| `submitty_daemon_jobs_handler.service` | `submitty_daemon` | `/usr/local/submitty/sbin/submitty_daemon_jobs/submitty_daemon_jobs.py` | Primary |
| `submitty_websocket_server.service` | `submitty_php` | `/usr/bin/env php /usr/local/submitty/site/socket/index.php` | Primary |
| `nullsmtpd.service` | `root` | `/usr/local/bin/nullsmtpd --no-fork --mail-dir /var/local/submitty/logs/emails/mailboxes` | Dev primary only |

`install_system.sh` enables the Submitty units so they start on boot. `nullsmtpd` is enabled only on a dev primary.

Dev VM root shell aliases, appended to `/root/.bashrc` by `install_system.sh`:

| Alias | Effect |
| --- | --- |
| `submitty_install` | `INSTALL_SUBMITTY.sh` |
| `submitty_install_site` | `INSTALL_SUBMITTY_HELPER_SITE.sh` (site only) |
| `submitty_install_bin` | `INSTALL_SUBMITTY_HELPER_BIN.sh` (binaries only) |
| `submitty_restart_autograding` | restart shipper and local worker |
| `submitty_restart_websocket` | restart the WebSocket unit |
| `submitty_restart_services` | the two above, plus the daemon-job handler and nullsmtpd |

Those aliases do not restart remote workers. `sbin/restart_shipper_and_all_workers.py` does. It must run as root. It uses `sbin/shipper_utils/systemctl_wrapper.py` locally, and as `submitty_daemon` over SSH for remote targets.

`systemctl_wrapper.py` accepts `start`, `restart`, `stop`, and `status`. For a remote machine it SSHes in as the worker's configured username and runs `sudo <install>/sbin/shipper_utils/systemctl_wrapper.py <mode> --daemon <daemon>`. The worker install adds a sudoers rule so the supervisor user can run that wrapper, and `INSTALL_SUBMITTY.sh`, as root without a password.

### Autograding shipper

The shipper process must be uid `submitty_daemon` or it exits. Startup:

1. Load `/usr/local/submitty/config` and `autograding_workers.json`.
2. Require a `primary` entry and at least one enabled machine with capability `default`.
3. For every enabled machine, write a one-machine `autograding_worker.json` into that machine's `/var/local/submitty/autograding_TODO/` (local copy, or SFTP). The file is augmented with this host's FQDN, installed commit, and git tag. A machine that cannot be reached is marked down and gets no shipper processes.
4. Move any leftover in-progress jobs back to `to_be_graded_queue`.
5. Start one `multiprocessing.Process` per grading slot on each reachable enabled machine. The thread name is `<machine>_<index>` and the sandbox user is `untrusted<index>`.
6. Run `scheduler.FCFSScheduler` in a loop that calls `update_and_schedule()` once a second.

Each shipper process watches `to_be_graded_queue`, packs the submission, and pushes a queue JSON plus zip files into the worker's `autograding_TODO`. Remote copies use Paramiko SFTP; the address form is `username@host`. Results are pulled from `autograding_DONE` and unpacked into the course directory. Jobs declare `required_capabilities`. A slot will take a job only when that capability is in its machine's list.

The shipper can short-circuit some work without a worker (compilation-free grading paths). If that path fails it falls back to a normal worker job.

### Autograding worker

The worker must also be uid `submitty_daemon`. It reads `/var/local/submitty/autograding_TODO/autograding_worker.json`, which the shipper just wrote, and refuses to start if that file is missing ("Have you registered this worker with a Submitty host yet?").

Before forking, it checks disk usage on `/`. At or above 70% it logs a warning. At or above 93% it exits, so systemd will keep restarting it until space is freed.

It then forks `num_autograding_workers` child processes. Each child blocks on its own queue file:

```text
/var/local/submitty/autograding_TODO/<server>_<address>_<untrustedNN>_queue.json
```

plus matching `_autograding.zip` and `_submission.zip`. When the queue file appears, the child runs `grade_item.grade_from_zip` in `/var/local/submitty/autograding_tmp/<untrustedNN>/tmp` and writes a results zip and a done-queue JSON under `autograding_DONE`. The parent checks every 60 seconds that every child is alive and logs an error if one has died. It does not itself respawn a child; the systemd unit restarts the whole worker when the parent exits.

At the start of each job the child runs `sudo /usr/local/submitty/sbin/docker_cleanup.sh <untrustedNN>` to remove bridge networks left behind by a previous container grade.

### How a testcase is executed

`autograder/autograder/testcase.py` chooses the sandbox from the gradeable's `autograding_method`:

- `docker`: `ContainerNetwork`. The Python Docker SDK (`docker.from_env`, 60 second timeout) creates a container per testcase container spec. The default image, when a testcase does not name one, is `submitty/autograding-default:latest`. The work directory is bind-mounted read-write at the same path. Non-server containers are created with `network='none'`, a hostname, resource ulimits from `rlimit_utils`, and a user argument. Server containers (a database or similar) are created without the student command. If more than one container is required, they are disconnected from `none` and attached to an internal bridge network. Without a router, the subnet is `10.<untrusted+100>.1.0/24`. With a router, each container gets its own internal network and the router is the only other endpoint. Containers are started, attached, and `remove(force=True)`'d after logs are collected.
- anything else: `JailedSandbox`. The command is prefixed with `/usr/local/submitty/sbin/untrusted_execute <untrustedNN>`. That binary is compiled from `.setup/untrusted_execute.c` with `g++ -static` during install, after the installer substitutes the real uids. It is owned `root:submitty_daemon`, mode `4550` (setuid root). It checks that the caller is the daemon, that the target user is `untrustedNN` inside the configured range, then drops to that uid/gid and execs the student program. On an internal error it signals the parent with `SIGUSR2`.

Validation steps inside `grade_item.py` always use a `JailedSandbox`, including for Docker gradeables. The per-testcase execution environment is what changes.

Both sandboxes are skipped in the automated test environment: the test harness runs the script directly instead of `untrusted_execute`.

### Daemon jobs

`submitty_daemon_jobs.py` must run as `submitty_daemon`. It watches `/var/local/submitty/daemon_job_queue` with `watchdog`. Each job is a JSON file whose `job` field names a class in `sbin/submitty_daemon_jobs/submitty_jobs/jobs.py`. On startup it kills any other `submitty_daemon_jobs.py` process, requeues files that were left in the `PROCESSING_` state, and starts a pool of 5 worker processes.

Job classes include `RunAutoRainbowGrades`, `BuildConfig`, `RunGenerateRepos`, `RunLichen`, `DeleteLichenResult`, `BulkUpload`, `GeneratePdfImages`, `CreateCourse`, `UpdateDockerImages`, and `UpdateSystemInfo`. `CreateCourse` sudo-runs `create_course.sh` and `adduser_course.py`. `UpdateDockerImages` runs `update_and_install_workers.py --docker_images`.

The website enqueues work by creating a file in that directory. `sbin/update_worker_sysinfo.sh` is the supported way for cron and the installer to enqueue `UpdateSystemInfo` and `UpdateDockerImages`. It is not meant to be called from PHP.

### Cron

`/etc/cron.d/submitty`, installed from `.setup/submitty_crontab`:

| Schedule | User | Command |
| --- | --- | --- |
| every minute | `submitty_daemon` | `python3 /usr/local/submitty/sbin/send_email.py` |
| 02:00 daily | `submitty_daemon` | `python3 /usr/local/submitty/sbin/auto_rainbow_scheduler.py` |
| hourly | `submitty_daemon` | `/usr/local/submitty/sbin/update_worker_sysinfo.sh UpdateSystemInfo` |
| hourly | `submitty_daemon` | `sudo /usr/local/submitty/sbin/repair_services.sh` |

`repair_services.sh` restarts a unit only when `systemctl is-active` says it is down. The list is nginx, apache2, postgresql, nullsmtpd, the WebSocket server, the worker, the shipper, and the daemon-job handler. It appends the previous `systemctl status` to `/var/log/services/<YYYYMMDD>.txt`. PHP-FPM and Docker are not in that list. On a worker, several of those units are absent; the script still attempts the full list because the crontab is installed on workers too.

### Mail

Production mail uses the SMTP host, port, and credentials in `config/email.json`. `send_email.py` runs every minute from cron.

The dev VM does not use a real SMTP server. It installs `nullsmtpd.service`, which writes captured messages under `/var/local/submitty/logs/emails/mailboxes`. `email.json` on that VM points at `localhost` port 25.

### sudo

`/etc/sudoers.d/submitty` lets `submitty_daemon` run, as root without a password:

- `/usr/local/submitty/sbin/create_course.sh`
- `/usr/local/submitty/sbin/repair_services.sh`
- `/usr/local/submitty/sbin/adduser.py`
- `/usr/local/submitty/bin/generate_repos.py`
- `/usr/local/submitty/sbin/adduser_course.py`

A separate line, appended to `/etc/sudoers` if missing, allows `docker_cleanup.sh`.

Members of `submitty_course_builders` may run `generate_repos.py`, `grading_done.py`, and `regrade.py`. Those three sudoers lines do not set `NOPASSWD`, so sudo still asks for a password. The daemon rules do not.

On a worker, the supervisor user may run `INSTALL_SUBMITTY.sh` and `systemctl_wrapper.py`.

## Docker

Docker Engine is installed from Docker's Ubuntu apt repository (`docker-ce` and `docker-ce-cli`, architectures `amd64` and `arm64` on Ubuntu 20.04 and 22.04). `submitty_daemon` and, on a primary, `submitty_cgi` are in the `docker` group.

Images are not built by the install. They are pulled:

- `submitty/autograding-default:latest` at the end of `install_system.sh`, as `submitty_daemon`.
- On a dev VM, `submitty/docker-test-saml-idp:latest`. `.setup/testing/setup_saml.sh` runs it as `docker run -p 7000:8080`.
- Every image listed in `autograding_containers.json` for a worker's capabilities, via `update_and_install_workers.py`, both at the end of install and when an `UpdateDockerImages` job runs.

If the dev VM has `http_proxy` set, the installer writes a Docker client proxy config for `submitty_daemon` before the pull.

`sbin/docker_cleanup.sh` must run as root. It looks for Docker networks whose names contain an `untrustedNN` id and removes ones that are no longer attached to a live grading directory. The worker invokes it before each job. Stuck networks are the reason the daemon has a dedicated sudoers rule.

## Development VM

`Vagrantfile` defines a primary machine `ubuntu-22.04` and, if `.vagrant/workers.json` exists, one machine per entry. `generate_workers.py` writes that file: `-n` workers, addresses from `--ip-range` (default `192.168.56.0/24`), SSH host ports from `--base-port` (default 2240). `ubuntu-22.04` is marked `primary: true`, which only chooses the default machine for commands such as `vagrant ssh`. It does not keep `vagrant up` from booting the workers.

The default box is `SubmittyBot/ubuntu22-dev`. A normal `vagrant up` on that box does **not** reinstall Submitty. Provision runs `.setup/install_success_from_cloud.sh`, which prints the success banner and exits. The box is expected to already contain a finished install.

A full provision runs when any of these is true: `CI` is set in the environment, `VAGRANT_BOX` is set, `BASE_BOX` or `FROM_SCRATCH` is set, or the host is ARM / Apple Silicon. The from-scratch VirtualBox box is `bento/ubuntu-22.04`. ARM uses `bento/ubuntu-22.04-arm64` or `perk/ubuntu-2204-arm64` depending on the provider. Providers configured in the file are VirtualBox, Parallels, VMware Desktop, libvirt, and QEMU.

VirtualBox gives the guest 2048 MB and 2 CPUs, or 1024 MB and 1 CPU when `CI` is set. The guest clock is forced back into sync if it drifts more than 10 seconds. The repo is mounted at the checkout path. The guest timezone is set to `America/New_York` once.

`NO_SUBMISSIONS=1 vagrant up` is forwarded to `setup_vagrant.sh` and then to `install_system.sh --no_submissions`. `EXTRA=rpi` or `EXTRA=rpi,matlab` selects extra distro scripts.

The checkout mount is owned by `root:vagrant` because `submitty_daemon` does not exist yet at mount time. The Vagrantfile comment says the install adds the Submitty users to the `vagrant` group. The script only does that for `submitty_php`, and only on a dev VM, so that user can write Xdebug profiles onto the share.

Worker machines listed in `.vagrant/workers.json` are extra `config.vm.define` entries. They get a private-network address and an SSH port forward from that file, and they provision with `install_worker.sh` instead of `setup_vagrant.sh`. The comment above that block says non-primary machines should set `autostart: false`. The define block does not, so Vagrant's default applies and `vagrant up` also boots those workers.

## Continuous integration

CI does not ship a production artifact. It boots the same services, or a reduced set of them, on GitHub-hosted runners.

`.github/workflows/ci.yml` runs on pushes to `main`, on pull requests, and on manual dispatch. Most jobs (lint, PHPUnit, JS unit tests) only install language toolchains. Three jobs stand up Submitty itself:

| Job | Host | What it starts |
| --- | --- | --- |
| `Integration` | `ubuntu-22.04` plus a `postgres` service container on port 5432 | `.github/actions/e2e-Setup-Composite`, then `test_suite/integrationTests/run.py` |
| `Cypress` / `Cypress-System` | same composite action | Apache, nginx, PHP-FPM, and the four Submitty daemons, then browser tests |
| `ansible-ci` | `ubuntu-22.04` | SSH to localhost, `submitty_install.yml` and `submitty_course_creation.yml`, then `curl http://localhost/authentication/login` |

The composite action copies the repo to `/usr/local/submitty/GIT_CHECKOUT/Submitty`, installs PHP 8.1, Python 3.10, system pip requirements, Apache, nginx, and PHP-FPM, runs `.setup/testing/autograder.sh` and `.setup/testing/setup.sh`, creates sample courses, and installs the Apache and nginx sites. `testing/setup.sh` creates the same users as a real install, pipes non-interactive answers to `CONFIGURE_SUBMITTY.py`, runs migrations and `INSTALL_SUBMITTY.sh clean skip_web_restart`, and starts the shipper, worker, WebSocket server, and daemon-job handler. Its Apache step copies the vhost and sets `Require all granted`, then restarts PHP-FPM and Apache. nginx is the same WebSocket site as production.

`.github/workflows/vagrant_up.yaml` runs daily on `macos-13`. It installs Vagrant and VirtualBox 7.0.20 and runs `NO_SUBMISSIONS=1 vagrant up ubuntu-22.04`. On that Intel macOS host, without `CI` or `VAGRANT_BOX` set, this uses the prebuilt box and the no-op success script, then checks `http://localhost:1511`.

`.github/workflows/save_vm.yaml` runs weekly. It sets `CI=1`, so Vagrant performs a full `setup_vagrant.sh --ci` install, checks `http://localhost:1511`, runs `vagrant package`, and publishes the box as `SubmittyBot/ubuntu22-dev` on Vagrant Cloud. That published box is what a developer's default `vagrant up` downloads.

## Day-to-day operation

After the first install, code updates are `sudo /usr/local/submitty/.setup/INSTALL_SUBMITTY.sh` (or `submitty_install` on the dev VM). That stops daemons, migrates the database, recopies units, restarts the web stack, updates workers, and restarts the shipper and every worker.

Useful checks:

- `systemctl status` on the four Submitty units, plus `apache2`, `nginx`, `php*-fpm`, `postgresql`, and `docker`.
- `apache2ctl -t` and `nginx -t` after editing vhosts. The installer runs `apache2ctl -t` near the end of a primary install.
- Autograding logs under `/var/local/submitty/logs/autograding/`.
- Daemon-job logs under `/var/local/submitty/logs/daemon_job_queue/`.
- Docker cleanup logs under `/var/local/submitty/logs/docker_cleanup/`.
- Service-repair logs under `/var/log/services/`.
- Apache's `submitty.log`.

The hourly repair cron covers a crashed web server or daemon. It will not fix a bad configuration, a full disk (the worker exits on purpose above 93% usage), or a missing Docker image. Image updates go through `update_worker_sysinfo.sh UpdateDockerImages` or a full reinstall.

Worker machines are registered by editing `autograding_workers.json` (enabled flag, address, username, capability list, and slot count) and restarting the shipper so it rewrites each worker's `autograding_worker.json` and reconnects. The worker unit on the remote machine has to be installed first; `update_and_install_workers.py` can push `INSTALL_SUBMITTY.sh` over SSH when the supervisor account and the checkout are already in place.
