This manual is for the person who installs, runs, updates, backs up and repairs the server of the
«Ηλεκτρονικό Πρωτόκολλο ΘΗΣΕΑΣ» application.

Everyday use of the application is in the [user manual](User-manual). The administration pages inside the
application (*Διαχείριση*: users, settings, backups, logs) are in the [administrator manual](Administrators-manual).

## Questions and where they are answered

| Question | Page |
|---|---|
| Which command do I type for …? Every command of this manual on one page, to print | [Cheat-sheet: the terminal commands](Cheat-sheet-–-the-terminal-commands) |
| How do I install the new version on a new PC? | [Install a new server](Install-a-new-server) |
| Do I need Ubuntu (WSL)? Is Docker Desktop alone enough? | Both are needed: [Install → Why Ubuntu](Install-a-new-server#1-docker-desktop-and-ubuntu) |
| How do I keep the data on a larger second drive (the old version's junction), and get disk space back? | [Keep the data on another drive](Keep-the-data-on-another-drive) |
| How do the administrators see the drives' free space, and get a message before one is full? | [The `ops.sh` tool → disk-report](ops-sh-–-the-system-operators-tool#disk-report-the-drives-free-space) (`./ops.sh disk-report --install`, once) |
| SSD or HDD: which layout is faster, which is safer, and what does it cost? A worked example | [Where to put the data: an example](Where-to-put-the-data-–-an-example-with-an-SSD-and-an-HDD) |
| How do I move the data (database, files, settings) from the old version to the new one? | [Move from the old version](Move-from-the-old-version) (step by step, or `./ops.sh import-old` in one command) |
| How do I go back to the old version with the latest data, if the new one has a bug that stops the work? | [Back to the old version](Back-to-the-old-version,-and-forward-again) (`./ops.sh export-old`) |
| And forward again when it is fixed? | [Back to the old version → Old → new](Back-to-the-old-version,-and-forward-again#old--new-forward-again) (`./ops.sh import-old`) |
| Where do the old years go (the archive ΑΡΙΑΔΝΗ reads), and how do I set its folder? | [The archive of old years](The-archive-of-old-years) (`ARCHIVE_DIR`) |
| The search does not show what ΑΡΙΑΔΝΗ finds: how does the server reach ΑΡΙΑΔΝΗ? | [ΑΡΙΑΔΝΗ's address](The-archive-of-old-years#ariadnes-address) (`ARIADNE_INTERNAL_URL`) |
| Can the users type a name (`theseus.protokollo.local`) instead of the server's IP address, even with the internet down? | [The office's names](The-offices-names-–-theseus-protokollo-local-and-ariadne-protokollo-local) (each PC's hosts file) |
| How do I back up all the data, and copy it off the PC? | [Backups and restore](Backups-and-restore) (`./ops.sh backup`) |
| What do the application's full backups hold, and where are they? | [Backups and restore → The full backup](Backups-and-restore#the-full-backup-in-the-application) (not `.env`) |
| How does someone get a full backup's files as normal folders, with or without the application (no system operator at hand)? | [Backups and restore → One backup as ordinary folders](Backups-and-restore#normal-folders-without-the-application) (the page's *Εξαγωγή σε φακέλους*, `convert-to-folders.cmd` / `.py` next to the backups, `./ops.sh export-full`) |
| The administrators want the full backups encrypted: how do I make the key, and where do I keep it? | [The `ops.sh` tool → backup-key](ops-sh-–-the-system-operators-tool#backup-key-the-key-of-the-encrypted-full-backups) (`./ops.sh backup-key`) |
| How do I put a backup back? | [Backups and restore → Restore with one command](Backups-and-restore#restore-with-one-command) (`./ops.sh restore`) |
| The server is lost: how do I set everything up again on another PC (Windows or Linux) from a backup? | [Backups and restore → A whole new PC](Backups-and-restore#a-whole-new-pc) (`./ops.sh backup` folder) or [from the application's full backups](Backups-and-restore#a-whole-new-pc-from-the-applications-full-backups) (`./ops.sh restore-full --recover`) |
| What does `./ops.sh` do, command by command, and what do its messages mean? | [The `ops.sh` tool](ops-sh-–-the-system-operators-tool) |
| Which command-line tools are there, and how are they used? | [Command-line tools](Command-line-tools) |
| How do I install a new version of the application, or go back if it went wrong? | [Updates](Updates) (`./ops.sh update`, `./ops.sh update --back`) |
| How do I open the server's terminal from another computer (SSH), and copy files to it? | [Remote terminal (SSH)](Remote-terminal-–-SSH) (Windows' OpenSSH server, a key, Ubuntu as the shell) |
| Something does not work. | [Troubleshooting](Troubleshooting) |

## What the server is made of

The application runs with **Docker** on one PC of the office. On Windows 11 this is **Docker Desktop** with the
**WSL 2** back end and an **Ubuntu** system inside WSL. Four containers work together:

| Container | What it does | Image |
|---|---|---|
| `nginx` | The web server. It receives the browsers' requests on port 80 (or `APP_PORT`) and passes them to `app`. | `nginx:stable` |
| `app` | The application: PHP 8.5 (PHP-FPM) with Laravel. It also builds the pages' styles and scripts when they change. | `electronic-protocol-app`, built from the `Dockerfile` (Ubuntu 26.04) |
| `db` | The database: MySQL 8.4. Only the other containers can reach it (`app` and `scheduler` use it); it has no port open to the network. | `mysql:8.4` |
| `scheduler` | The timed jobs: the daily and the full backups, the nightly clean-ups, the year packages and, when turned on, the download of the Inbox, the later moving of e-mails and the later sending of receipts. The same code and folders as `app`. | `electronic-protocol-app` (the same image as `app`) |

All four restart by themselves (`restart: unless-stopped`) when Docker Desktop starts.

## Where things live

All paths are inside the **code folder** (except the `ops.sh` backups), normally `~/electronic_protocol` in Ubuntu. From Windows the same folder is
`\\wsl$\Ubuntu\home\<your user>\electronic_protocol`.

| What | Where | Notes |
|---|---|---|
| The code | the code folder (a `git` copy) | The `app`, `scheduler` and `nginx` containers see this folder directly (it is mounted, not copied). |
| The settings of the server | `.env` in the code folder | Passwords, addresses, mail accounts. Never share it. See [Configuration](Configuration). |
| The attachment files | `storage/app/arxeio` | One folder per protocol folder. |
| Deleted files (the trash) | `storage/app/trash` | Kept for the days set in *Ρυθμίσεις → Κάδος*. |
| The full backups | `storage/app/arxeio/backups/full-backups`, or `full-backups` in the folder of `OFFSITE_BACKUP_DIR` | The database and every file, each file once; made by the `scheduler` container on schedule or when an administrator asks; a `README.txt` and the converters `convert-to-folders.*` next to them, the page's exports in `exports/`. Not `.env`. See [Backups and restore](Backups-and-restore#the-full-backup-in-the-application). |
| The drives' free space, for the application | `storage/conf/host-disks.json` | Written every 30 minutes by `./ops.sh disk-report` from this user's cron; shown on *Αντίγραφα ασφαλείας*. See [`disk-report`](ops-sh-–-the-system-operators-tool#disk-report-the-drives-free-space). |
| The daily backups | `storage/app/arxeio/backups/daily`, or the folder of `OFFSITE_BACKUP_DIR` | `daily-<day>_<time>.zip`, made by the `scheduler` container. See [Backups and restore](Backups-and-restore#the-daily-backup-in-the-application). |
| The `ops.sh` backups | `~/protocol-backups` (outside the code folder), or the folder of `OPS_BACKUP_DIR` | `protocol-backup-…` from `./ops.sh backup`, `before-…` made before each update, way back, restore and move. Each holds a copy of `.env` (`env.txt`, the passwords): keep it private. See [The `ops.sh` tool](ops-sh-–-the-system-operators-tool). |
| The archive of old years | the folder of `ARCHIVE_DIR` (empty: `storage/archive`) | One folder per year, written from *Παλαιά έτη (ΑΡΙΑΔΝΗ)* by the `scheduler` container; opens with no application. Not in the backups: keep a second copy. See [The archive of old years](The-archive-of-old-years). |
| The stamp's picture | `storage/app/stamp` | |
| The logs | `storage/logs` | One file per day, kept 30 days ([how long](Daily-operation#how-long-the-logs-are-kept)). |
| The database itself | the Docker volume `dbdata` | Its full name is `electronic_protocol_dbdata` (the folder name + `_dbdata`). It is not a folder you can open. |
| The web server's settings | `docker/nginx/conf.d/app.conf` | |
| PHP's limits | `docker/php/local.ini` | Upload size 64 MB. |
| MySQL's settings | `docker/mysql/my.cnf` | |

**Important:** the database lives only in the Docker volume. `docker compose down -v` deletes it. Never use `-v` on
a working server.

## How to type the commands

Unless a page says otherwise, open the **Ubuntu** window (Start menu → *Ubuntu*) and go to the code folder first:

```bash
cd ~/electronic_protocol
```

Commands of the application are run inside the `app` container, for example:

```bash
docker compose exec app php artisan about
```

To see whether the four containers are running:

```bash
docker compose ps
```

## Pages of this manual

1. [Install a new server](Install-a-new-server): Docker Desktop, Ubuntu, the code, `.env`, the first administrator.
2. [Move from the old version](Move-from-the-old-version): from XAMPP to Docker on the same PC, with the
   data and a rehearsal.
3. [Keep the data on another drive](Keep-the-data-on-another-drive): Ubuntu's disk on a larger drive (instead of the old junction), free space, compacting the virtual disks.
4. [Back to the old version](Back-to-the-old-version,-and-forward-again): the way back with the latest data, and forward again.
5. [Configuration](Configuration): every value of `.env`, its meaning and its default.
6. [Backups and restore](Backups-and-restore): what a backup holds, how to copy it off the PC, how to restore.
7. [Updates](Updates): a new version of the application, security updates of the images, versions.
8. [Daily operation](Daily-operation): what runs by itself, the logs, disk space, the history's retention.
9. [Troubleshooting](Troubleshooting): the page does not open, errors 502 / 504, e-mail, uploads, sign-in.
10. [Command-line tools](Command-line-tools): `ops.sh` (backup, restore, the moves both ways), the `artisan` commands, `docker compose`, the database; which of them change data.
11. [The `ops.sh` tool](ops-sh-–-the-system-operators-tool): every command step by step, with examples, the settings, everyday situations and what its messages mean.
12. [Security](Security): what the application does by itself and what the operator must do.
13. [The archive of old years](The-archive-of-old-years): the folder of the year packages (`ARCHIVE_DIR`), checking a package from the command line, ΑΡΙΑΔΝΗ and its address (also the address the server uses for the search), years moved to the archive and restores, the second copy.
14. [Where to put the data: an example](Where-to-put-the-data-–-an-example-with-an-SSD-and-an-HDD): one server with an SSD and an HDD, four layouts compared (speed, backups, a failing drive), the one chosen and why, a checklist.
15. [Remote terminal (SSH)](Remote-terminal-–-SSH): the server's Ubuntu terminal from another computer: Windows' OpenSSH server, keys, copying files, what works differently, from outside the office.
16. [Cheat-sheet: the terminal commands](Cheat-sheet-–-the-terminal-commands): the commands of this manual on one page, by question (install, move, update, backups, folders, way back, disk space, sign-in), each with a line on what it does and a link to its page.

## See also

- [User manual](User-manual)
- [Administrator manual](Administrators-manual)
