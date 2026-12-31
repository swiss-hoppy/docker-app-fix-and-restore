# nas-apps - your Docker apps from your own catalogue (Version 2026-12_10)

nas-apps looks after the Docker apps of a home NAS with OpenMediaVault 8 (OMV). It
installs the apps of a catalogue, takes over apps that were installed another way, and
brings all of them back after the operating system was installed again. It shows what it
is going to do and asks first.

In this manual, `/tank/Appdata` is the Compose Files folder of the NAS, `192.168.1.10`
its address, `trek` any app, and `<date>` the date and time of a run, for example
`20261219-201500`. "The NAS setup" is
[Debian-ZFS-NAS_OMV-Photostructure](https://github.com/swiss-hoppy/Debian-ZFS-NAS_OMV-Photostructure).

## TL;DR

1. **Log in as root and start `tmux`,** so that a dropped connection does not stop the
   work: `ssh root@192.168.1.10`, then `tmux new -s apps` (if it is missing:
   `apt-get install tmux`). After a dropped connection: `tmux attach -t apps`.
2. **Download the newest version** to `/root/nas-apps` (with the NAS setup, type
   `nas internet on` first):

   ```sh
   wget -qO- https://github.com/swiss-hoppy/docker-app-fix-and-restore/releases/latest/download/nas-apps.tar.gz | tar -xz -C /root
   ```

   It holds `nas-apps.sh`, `README.md` (this manual), `LICENSE` and `apps/` (the
   catalogue). Or copy the folder from your PC: it is in the package
   `nas-apps-<version>.zip` under
   [Releases](https://github.com/swiss-hoppy/docker-app-fix-and-restore/releases/latest)
   (there in the folder `nas-apps-<version>/`). In a terminal, in the folder above it:
   `scp -r nas-apps root@192.168.1.10:`
3. **Look first:** `bash nas-apps/nas-apps.sh status` shows the list of the apps and
   changes nothing.
4. **Start it:** `bash nas-apps/nas-apps.sh`. The first start copies nas-apps and the
   catalogue to the pool. From then on, use that copy:
   `bash /tank/Appdata/.nas-apps/nas-apps.sh`
5. **Type the number of an app,** read what is shown, answer the questions. Then the
   list comes back for the next app. `q` ends nas-apps.

```
    #  APP       PORT   ACCOUNT          STATE
    1  firefly   8090   firefly (801)    running
    2  heimdall  8085   -                older installation: Heimdall (take over)
    3  ittools   8080   -                not installed (install)
    4  tandoor   8095   -                older installation: Tandoor (take over)
[?] Number of an app (q: quit, Enter: look again) []: 4
```

Enter takes the answer in the brackets: with `[Y/n]` it is a yes, with `[y/N]` a no.
Ctrl+D is a no as well. Ctrl+C at a question ends nas-apps. While nas-apps works, Ctrl+C
stops that work; a takeover can then be [undone](#when-it-does-not-work-the-undo). If
you named several apps, those after it are left as they are.

The commands, with `/tank/Appdata/.nas-apps/` in front of `nas-apps.sh`:

| Command | What it does |
|---|---|
| `bash nas-apps.sh` | the list; choose the apps one after the other |
| `bash nas-apps.sh trek tududi` | only these apps, one after the other; then it ends |
| `bash nas-apps.sh restore` | after an OS reinstall: every app that is on the pool goes back into OMV and is started |
| `bash nas-apps.sh status` | only the list; changes nothing |
| `bash nas-apps.sh --help` | a short help |

## Contents

- [Requirements](#requirements) ·
  [The rules every app follows](#the-rules-every-app-follows) ·
  [The states and what nas-apps offers](#the-states-and-what-nas-apps-offers) ·
  [Installing an app](#installing-an-app)
- [Taking over an older installation](#taking-over-an-older-installation):
  [before you start](#before-you-start) · [the plan](#the-plan) ·
  [PLEASE CHECK](#please-check) · [the steps](#the-steps) ·
  [the undo](#when-it-does-not-work-the-undo) · [afterwards](#afterwards) ·
  [back by hand](#back-to-the-older-installation-by-hand)
- [The catalogue](#the-catalogue): [compose.yml](#composeyml) · [app.env](#appenv) ·
  [a new app](#a-new-app-an-example) · [changing an app](#changing-an-app)
- [After an OS reinstall](#after-an-os-reinstall) · [Everyday](#everyday) ·
  [Data from a snapshot](#data-from-a-snapshot) ·
  [Removing an app](#removing-an-app) ·
  [A new version of nas-apps](#a-new-version-of-nas-apps) · [Safety](#safety)
- [Blocked: what the messages mean](#blocked-what-the-messages-mean) ·
  [Notes per app](#notes-per-app)
- [What was tested, and what was not](#what-was-tested-and-what-was-not) ·
  [Files](#files) · [Version history](#version-history) · [Licence](#licence)

## Requirements

- Debian 13 with OpenMediaVault 8, Docker, and OMV's Compose plugin
  (`openmediavault-compose`, from omv-extras) in version 8.2.0 or newer. nas-apps does not
  check the version; `dpkg -s openmediavault-compose` shows it.
- A folder on the pool for the apps: Services > Compose > Settings, "Compose Files",
  "Shared folder", for example `Appdata`.
- root in a terminal (SSH or the console).
- Docker on this NAS. The caller and root's Docker context must both point at
  the usual local socket (`/var/run/docker.sock` or `/run/docker.sock`). Check
  `docker context inspect`, `DOCKER_CONTEXT` and `DOCKER_HOST` if refused.
- ZFS is not a must, but without it there are no snapshots to go back to.

A NAS that was made with the NAS setup has all of this. The commands `nas ...` in this
manual belong to that setup. nas-apps is not for a computer that only has Docker: it
works through OMV.

If something is missing, nas-apps says at its start what it is, and ends
([the messages](#at-the-start)).

## The rules every app follows

- **Its own account:** a system account with the app's name, without a login and without
  a home folder. Its number is the `id` of the catalogue, or the next free one from 800
  to 899. The app's containers run as this account wherever the image allows it.
- **Its data on the pool:** in `/tank/Appdata/<app>`, which only that account and root
  can open (mode 0750). Not in Docker volumes: they are usually on the OS disk, and in
  no snapshot.
- **Its project:** `<app>-compose` in Services > Compose > Files. OMV keeps its files in
  `/tank/Appdata/<app>-compose`, also on the pool. The settings and secrets are in the
  project's `.env`, which only root and OMV's administrator can read. The secrets are
  random and made at the installation.
- **As few rights as the app can do with,** as its `compose.yml` sets it: no new
  privileges, no capabilities and a read-only file system where the app allows it, and a
  database in a network that only its app can reach.
- **Its address:** `http://192.168.1.10:<port>`, in the home network.

## The states and what nas-apps offers

| State in the list | What it means | What nas-apps offers |
|---|---|---|
| `not installed (install)` | nothing of the app is on the NAS | [install it](#installing-an-app) |
| `not installed; /tank/Appdata/<app> holds data (install)` | the app's data folder has files, but no project uses them | install the app with this data, or move the data away and install it empty |
| `older installation: X (take over)` | X, a project that nas-apps did not make, runs this app | [take it over](#taking-over-an-older-installation) |
| `older installations: X, Y (take over)` | more than one project runs it | asks which one has the data to keep; the others stay as they are |
| `running` | the app runs and is healthy | a restart, if you want one (Enter is a no) |
| `running, but not healthy (restart)` | it runs, but its own health check fails | a restart: its containers are made anew, the data stays |
| `starting: wait for its health checks and look again` | it runs, but a health check has not answered yet | a restart, if you want one (Enter is a no): for an app that never gets further |
| `installed, not running (start)` | it is stopped, or a part of it is | start it |
| `running; the catalogue has changed (update)`, also with `not running`, `starting` or `not healthy` | the app's `compose.yml` in the catalogue is not the installed one, or its `app.env` has a new setting | [an update](#changing-an-app), with the files to compare privately (Enter is a no); after a no, a restart or a start |
| `on the pool, not set up here (restore)` | the app's project is on the pool, but OMV does not know it | [restore it](#after-an-os-reinstall) |
| `known to OMV, but its files are missing` | the project's folder or file was deleted | nothing; in OMV, Files > `<app>-compose` > Edit, change the tick "Show environment file" (without a change Save stays grey), Save: this writes the files again |
| `blocked: ...` | something else uses a name or a folder that the app needs | nothing; see [Blocked](#blocked-what-the-messages-mean) |
| `catalogue entry not usable: ...` | the app's folder in the catalogue has a mistake, which the message names | nothing, until the mistake is corrected |

- `[not in the catalogue]` or `[its catalogue entry is not usable: ...]` behind a state:
  nas-apps installed this app, but its folder in the catalogue is gone or has a mistake.
  A start, a restart and a restore work all the same.
- `r` at the question for a number restores all apps that are `on the pool`.
- ACCOUNT is the app's account with its number, or `-` if there is none yet.

## Installing an app

Choose an app that is `not installed`. nas-apps first asks what it has to know:

- settings that only you know, such as the e-mail address of the first administrator.
  The same question is asked once in a run, also if several apps have it (but again after
  a no, and after an app that did not work);
- `Address the apps are opened at`: the IP address of the NAS (it is proposed), or a
  name that your other devices know. Also once in a run;
- `Port for trek on the NAS`, if something else uses the app's port. The next free one
  is proposed.

If a project on the NAS cannot be read, it says so first: perhaps that one already runs
the app. Then answer no and [repair it](#in-the-list), so that you can take it over.

Then it shows the plan and asks `Go ahead?`. After your yes it downloads the images,
takes a snapshot, makes the account, the folders and the secrets, adds the project to
OMV, starts the app and waits until it is healthy, at most 15 minutes. At the end it
shows the address, how to log in, and the first administrator with the password, if the
app has one. (Both are in the project's `.env` as well.)

If the plan has a line `removed`, there are still containers of an earlier installation
of this app by nas-apps. They are removed first; the app's data is not touched. But if the
project's `.env` is gone, they can be the last place with the secrets of that data: note
these first (`docker inspect X`, below `Env`).

If it does not get to the end: correct what the message says, then choose the app again.
It offers what is left to do. If it asks then whether the app may start empty, a yes is
right: there is no data yet.

**The data folder already has files.** You choose:

1. **Install the app with this data.** The files go to the app's account. nas-apps asks
   for each secret of that data, because a database opens only with its old password,
   and encrypted data only with its old key. The secrets are in the `.env` of the
   project that made the data. Enter makes a new one. If the folder, or one in it, is a
   link to another place, the plan names it under PLEASE CHECK: what the app uses there
   goes to the app's account, too.
2. **Move the folder** to `/tank/Appdata/.nas-apps/old/<date>/trek-data` and install the
   app empty.
3. **Nothing** (Enter).

If you still have the project folder `trek-compose` that belongs to the data, for
example in a [snapshot](#data-from-a-snapshot), copy it back into `/tank/Appdata/`
instead: nas-apps then offers a restore, with all its secrets.

## Taking over an older installation

An older installation is an app that runs from a project which nas-apps did not make: a
project in Services > Compose > Files, or a folder with a Compose file in
`/tank/Appdata`. nas-apps finds it by its image (also if it comes from another maker,
such as `linuxserver/pairdrop`) or by the name of a container.

A takeover gives the app [the rules above](#the-rules-every-app-follows). Its data, its
logins, its secrets and its port are kept; the exceptions are [below](#the-plan). If the
new app does not come up, nas-apps offers to put the older one back.

### Before you start

- **Open the app and look:** does it work, is your data there?
- **Leave the project and its containers as they are.** The app may be stopped, but do
  not delete the project, and do not use Down or Prune. nas-apps needs the project's
  files to find the data and the secrets, and the containers to find data that is in no
  folder and in no volume with a name.
- **Was the Compose file changed after the last Up?** Do not press Up now: it makes a
  new container, without the data that the old one has only inside itself. nas-apps goes
  by the file, and looks into the container for data that is nowhere else. If the
  container has its data in another place than the file says, the plan tells you
  ([PLEASE CHECK](#please-check)).
- **Did you put something into a container yourself,** such as an add-on? nas-apps takes
  over what is in the folders that the new app has. What is only inside an older
  container at another place is gone with it, once the new app runs. Copy it out before:
  `docker cp NAME:/path /tank/Appdata/`.
- **Have a copy of your data** outside the NAS, and begin with an app that you could
  lose: only one real OMV has seen a takeover so far, a
  [test machine](#what-was-tested-and-what-was-not).
- **Use `tmux` over SSH.** The app is off while its data is copied. That can take long.

### The plan

Choose the app. First come the questions, the same as at an
[installation](#installing-an-app). Then nas-apps looks at the older app's data; with
much data this takes some minutes. After that comes the plan:

```
  The plan for tandoor (Tandoor Recipes - recipes and meal plans):
    take over   the older installation Tandoor (Services > Compose > Files)
                app <- web_recipes (vabene1111/recipes, same image)
                db <- db_recipes (postgres:16, its database)
    account     tandoor 806:806 (new, no login, no home)
    address     http://192.168.1.10:8095 (the port as before)
    data        /tank/Appdata/tandoor (2.9MB to copy)
                  mediafiles   copy of /tank/Appdata/Tandoor/mediafiles
                  postgres     a new database, loaded from a dump of the old one (PostgreSQL 16 -> 17)
    .env        kept from the older installation: DB_PASSWORD PORT SECRET_KEY
    downloads   postgres:17
    snapshot    tank/Appdata@nas-apps-20261219-201500, first
    afterwards  Tandoor is stopped and removed from OMV; its folder is moved to
                /tank/Appdata/.nas-apps/old/20261219-201500/Tandoor with everything in it.
                Its folders and volumes are not deleted. Once tandoor runs, the old containers are
                removed, with files that are only inside them and that tandoor has no folder for.
                If tandoor does not come up, nas-apps offers to undo all of this.
    left alone  (not needed by the new tandoor):
                the Docker volume tandoor_staticfiles (web_recipes: /opt/recipes/staticfiles)

[?] Go ahead? [Y/n]
```

Until you say yes, nothing is changed. What to look at:

- **take over:** which service of the older project becomes which one of the new app.
- **address:** without the words `(the port as before)` the app gets another port, and
  your bookmarks need the new one. This is so when another container published the older
  port (for example an nginx in front of Tandoor), or when something else uses it now.
- **data:** where each piece of data comes from.
  - `copy of ...`: the app gets a copy. The old data is not changed; what is in the
    older project's folder moves with this folder.
  - `copy of the files inside the old container`: this data is nowhere else. Do not
    press Up or Down in the older project before the new app has it.
  - `stays where it is`: the data is already in the place where the new app keeps it.
    The new app works on this data itself; its owner and the mode of its folder change.
  - `a new database, loaded from a dump of the old one`: the new database cannot use the
    old files; the reason is in the brackets.
  - `new, empty`: the older app had nothing there.
- **.env:** which settings are `kept from the older installation`, and which are
  `made new`.
- **note:** something to know, mostly
  `settings of the old ... that the new ... does not have`. They are not taken over;
  their values stay in the old project's files. If you need one, add it to the project's
  override afterwards ([Everyday](#everyday)).
- **left alone:** volumes and folders of the older project that the new app does not
  need.

What the apps of the catalogue take over:

| App | Taken over from | Data | Database | Kept in the new `.env` |
|---|---|---|---|---|
| firefly | `fireflyiii/core` | the uploaded files -> `firefly/upload` | MariaDB or MySQL -> `firefly/db` | `APP_KEY`, `DB_PASSWORD`, `STATIC_CRON_TOKEN`, `PORT` |
| heimdall | `linuxserver/heimdall` | `/config` -> `heimdall/config` | - | `PORT` |
| ittools | `corentinth/it-tools` | none | - | `PORT` |
| pairdrop | `schlagmichdoch/pairdrop`, `linuxserver/pairdrop` | none | - | `PORT` |
| tandoor | `vabene1111/recipes` | the pictures -> `tandoor/mediafiles` | PostgreSQL -> `tandoor/postgres` | `SECRET_KEY`, `DB_PASSWORD`, `PORT` |
| trek | `mauriceboe/trek` | `/app/data` (with TREK's key) -> `trek/data`, `/app/uploads` -> `trek/uploads` | in its data (SQLite) | `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `PORT` |
| tududi | `chrisvel/tududi` | uploads and backups -> `tududi/uploads`, `tududi/backups` | PostgreSQL -> `tududi/postgres` | `SESSION_SECRET`, `ENCRYPTION_KEY` (if there was a `TUDUDI_ENCRYPTION_KEY`), `DB_PASSWORD`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `PORT` |

A database is copied if the new one can work with its files. If not, for example because
of another main version or another name, it is dumped (written out as a text file) and
loaded into the new one.

Not taken over:

- **A database of another kind,** for example SQLite when the new app has PostgreSQL.
  The plan names it under [PLEASE CHECK](#please-check).
- **Other services of the older project.** A web server or a cache that the new app does
  not need is stopped (`the new app has no such service`). Any other one, such as a
  second app, is named under PLEASE CHECK; it is stopped, too.
- **All else in the older Compose file.** Labels, the network of a reverse proxy, and
  ports that the new app does not have are in a `note`. The new app is opened at its
  port.

### PLEASE CHECK

If the plan ends with `PLEASE CHECK (Enter is a no here):`, there is something that you
have to decide. Say yes only if you know what it means for your data.

- **for /app/data its container uses ..., its Compose file says ...:** the Compose file
  was changed after the last Up. What you see in the app is in the place that the
  container uses, but nas-apps takes over what the file says. Answer no. Then write the
  container's place into the file, or press Up and look whether the app still has its
  data.
- **its container also has ... at ..., which its Compose file does not say:** the same
  reason. If the app needs this folder or volume, answer no and write it into the Compose
  file again.
- **the files in /app/data are only inside its container, its Compose file says ...,
  where there are files as well:** the same, but with Up the container's files would be
  lost. If you want those: answer no, take the folder out of the Compose file, Save (not
  Up), and choose the app again. nas-apps then copies them out of the container.
- **the old ... has SOME_KEY, which the new ... does not have:** a secret that the new
  app has no setting for. If the app has encrypted data with it, nobody can read this
  data without it. Look into the app's documentation. If it is needed, answer no and add
  it to both files of the app in [the catalogue](#the-catalogue). In `compose.yml`:
  `SOME_KEY: ${SOME_KEY}` below `environment:` of the service that is named as the new
  one. In `app.env`: `SOME_KEY=@random:32@`. With exactly this behind the `=`, nas-apps
  puts in the old value. With nothing there, the plan does not warn any more, but the
  app starts without the value. Then choose the app again. This warning must be gone,
  and the plan must name SOME_KEY under `kept from the older installation`. For TREK and
  tududi see the [notes](#notes-per-app).
- **the old installation has no database like the new ..., which starts EMPTY:** the
  older app keeps its data in another kind of database, for example SQLite, or its
  settings do not name the database. This data is not taken over. Say yes only if you
  want to start anew, or if the app can export its data and import it again, as
  [tududi](#notes-per-app) can.
- **the old data for ... is not there; it starts empty** or **what it may have had there
  is not found:** is everything mounted? Was the container removed? If it names a link,
  the place that the link leads to is missing. A yes starts this part empty.
- **the new app has no folder for what else is in ...:** the older app had one folder or
  Docker volume for several things, and the new one takes only a part of it. The files and
  folders that are named stay in the old place. (Only if that is in the older project's
  folder, they move with it to `old/<date>/`.) If the app needs them, answer no and give
  it a folder for them in the `compose.yml` of the catalogue.
- **SECRET_KEY: ...; a new one is made, which may not fit the old data** (or another
  name): the old value cannot be kept. Answer no, unless you know that the app can do
  without it. If it is in a file, write the value itself into the older Compose file
  (`SECRET_KEY` in place of `SECRET_KEY_FILE`), Save, and choose the app again.
- **... also runs ...: it is stopped, not removed, and its data is not taken over:** the
  project runs something else, too. If you need that, answer no and give it a project of
  its own first.
- **the old installation still has a container of ..., which its Compose file does not
  have any more:** a service that was taken out of the file. Is something in it that you
  need? It is stopped, but not removed.
- **... (docker compose run) is at work in the old installation right now:** somebody, or
  a schedule, has started a single command there. Answer no and wait until it is done.
- **... is the older installation of ..., too:** two apps of the catalogue in one
  project. Only one of them can be taken over. Answer no and give each a project of its
  own first.
- **... uses ... as well, and may not find it there any more:** another container or
  project, which does not run now, uses a folder that is moved. Write the new place into
  its Compose file afterwards. If it says `it must not run again`, the data stays where it
  is, and two apps must not write to the same files.
- **the old ... answered on port ... only on the NAS itself:** until now, other devices
  could not open the app at this port. The new app can be opened by everybody in the
  home network.
- **the new version works on the data that stays where it is, and there is no snapshot
  of it:** an undo could not bring the old state of this data back. Answer no and make a
  copy first.
- **... is a link to ...: what the app uses there is given to the account ... as well:** a
  folder of the new app is a link, and the app's account gets the place that it leads to.
  If something else uses that place, answer no and take the link away first.
- **the new ... keeps ... in a Docker volume** and **... would come from two places:**
  only with entries that you wrote yourself: correct the `compose.yml` in the catalogue.
- **the new app needs the name or the addresses of the old network:** also only with your
  own entries. The older network has to go first, and without it the older containers do
  not start any more: an undo makes them anew, without the files that were only inside
  them. Give the network in your `compose.yml` another name or other addresses, and choose
  the app again.

### The steps

After your yes, nas-apps works on its own. It asks again only if something goes wrong:

1. It downloads the images that are missing. If one cannot be downloaded, nothing is
   changed. An image that is on the NAS already is used as it is: the new app then
   usually has the same version as the older one.
2. It takes a snapshot and makes the app's account.
3. The older app stops. A database that has to be dumped goes on until the dump is
   written.
4. The older project's folder moves to `/tank/Appdata/.nas-apps/old/<date>/`, and the
   project leaves Services > Compose > Files. (If this folder is a link to another place,
   only the link moves.) Its containers stay, stopped. If the new app needs the name of
   one, that one is called `<name>-old-<date>` from then on.
5. The data is copied to `/tank/Appdata/<app>`. If that folder already has other files,
   it moves to `old/<date>/<app>-data` first.
6. The new project goes into OMV, the dump into the new database, and the app starts.
   nas-apps waits until it is healthy, at most 15 minutes.
7. Only now the older containers are removed, and their networks if nobody else is in
   them. Their volumes stay, and so does each container that can hold something which the
   new app did not get.

Each step is written to `old/<date>/steps-<app>` on the pool before it is done. That is
how nas-apps can undo the work even after a power cut.

### When it does not work: the undo

If a step fails, if the app does not come up, or after Ctrl+C, nas-apps asks:

```
[?] Undo it: put Tandoor back as it was? [Y/n]
```

- **Yes** puts everything back: the folder, the project in OMV, owners and permissions,
  and the same older containers, which start again if they ran before. The message is
  `Undone: Tandoor is as it was before`. (Only if the plan had warned of it because of a
  network, it adds `but in new containers`.)
- **`Undone as far as possible; see the warnings above.`** Something was in the way. Do
  what the warnings say and choose the app again: nas-apps goes on with the undo. If a
  warning says `Something has made ... again`, there is a new folder where the old one
  belongs: look into it and move it to another place first. The older app is started when
  everything is back in its place and nothing of the new app runs any more.
- **`As long as tandoor can still run, nothing else is undone`:** Docker did not answer, or
  it could not remove the containers of the new app. When `docker ps` works again, choose
  the app again: nas-apps goes on with the undo.
- **`The step list ... is incomplete. ... Nothing was undone.`** The power failed, or the
  pool was full, while nas-apps wrote the last line of this list. Make room on the pool,
  take that line away with `sed -i '$d' FILE`, and start nas-apps again: it asks once more.
- **`The step list ... cannot be read or written. ... Nothing was undone.`** The pool is full,
  or a disk has errors: `zfs list` and `zpool status` show it. When that is solved, start
  nas-apps again.
- **No** leaves everything as it is at this moment, and nas-apps does not ask again.
  This is for people who want to go on by hand: `README.txt` and `steps-<app>` in
  `old/<date>/` say what was moved, and which restart rule each older container had: they
  do not start by themselves any more. **Do not delete the date folder then:** the whole
  data can be only there. If you choose the app later and a part of its data was copied
  already, nas-apps warns that this can be half a copy; Enter is a no there. If nothing
  was copied yet, the plan says `install` and not `take over`: the app would start
  empty. If you said no by mistake, take the last line out of the step list and start
  nas-apps again; it asks once more:
  `sed -i '/^END/d' /tank/Appdata/.nas-apps/old/<date>/steps-<app>`

**After a closed window, a dropped connection or a power cut,** start nas-apps again. It
says `The takeover of Tandoor by tandoor (<date>) did not finish.` and asks the same
question. If the new app has come up in the meantime, it asks whether you want to keep
it. If you have used the new app since then, think before you undo: what was entered
there goes to `failed-<app>`. If the new app `is still starting, or it ends and is started
again and again`, it asks whether to undo without waiting for it. Enter is a no: the older
containers stay, and nas-apps asks again at its next start.

After an undo these things stay, and they do no harm: the app's account, the downloaded
images, the snapshot, and in `old/<date>/` the dumps and what the new app had made
(`failed-<app>`). In OMV, the older project is a new entry with the same files:

- placeholders of OMV, such as `CHANGE_TO_COMPOSE_DATA_PATH`, are filled in, the
  description is one line, and the ticks "Show environment file" and "Show override" are
  off;
- assign its files in Services > Compose > Configs again, if it had any.

Data that `stays where it is` may have been changed by the new app. If the older app has
trouble with it, put it back [from the snapshot](#data-from-a-snapshot); nas-apps shows
the path (`As it was before: ...`).

### Afterwards

Log in to the app and look whether everything is there. If the takeover ended with
`PLEASE CHECK: ...`, something was not taken over, such as a second service or a second
database. Its data is only in the old files and volumes: keep them until you have it
elsewhere. If it says `stopped, but not removed: NAME`, look into that container before
you remove it (`docker rm NAME`).

Some days later, when you are sure:

1. **The old files:** `ls /tank/Appdata/.nas-apps/old/`. A date folder is from one run
   of nas-apps and can have files of several apps; its `README.txt` says what is in it.
   Delete it with `rm -r /tank/Appdata/.nas-apps/old/<date>`, but not while nas-apps
   still asks about a takeover of this date at its start, and not if you answered no
   there: then the app's data can be only in this folder.
2. **The old volumes:** at the end, nas-apps names those whose data the new app has now.
   If it says that one `may hold more than ... got from it`, look into it first. One that
   `stays`, because another project uses it as well, must not be removed. Others are in
   the plan under `left alone`. `docker volume ls` lists all,
   `docker volume rm NAME` removes one.
3. **The old images:** `docker image prune -a` removes all images that no container
   uses. An app that is down at that time needs the Internet at its next Up.
4. **The snapshots:** `zfs list -t snapshot | grep nas-apps`, then
   `zfs destroy -r tank/Appdata@nas-apps-<date>`. The snapshot jobs of the NAS do not
   delete them. As long as they are there, deleted files do not give their space back.

What can be in a date folder (a second one of a kind ends in `-2`):

| Name | What it is |
|---|---|
| `Tandoor/` | the older project's folder with everything in it |
| `dumps/<app>-<service>.sql` | the dump of an older database. Another attempt in the same run adds `-2`, `-3` and so on before `.sql` |
| `<app>-data/` | what was in the app's data folder before. Look into it before you delete it |
| `<app>-from-container/` | files that were only inside an older container (the new app has a copy) |
| `<app>-<name>` | files that were hidden, because the older container had something else at their place |
| `failed-<app>/` | the new project and its data, after an undo |
| `logs-<app>.txt` | the logs of an app that did not come up. They can hold secrets: only root can read them |
| `<app>-compose/` | the project's files from before an update |
| `steps-<app>`, `owners-<app>` | the steps and the former owners, for the undo |

`photostructure-compose` is not from nas-apps: PhotoStructure belongs to the NAS setup,
and nas-apps does not touch it.

### Back to the older installation by hand

Once the new app runs, nas-apps has no undo any more. You can still go back, as long as
the date folder is there. What was entered in the new app is not in the older one.

1. Services > Compose > Files > `trek-compose`: Down.
2. `mv /tank/Appdata/trek /tank/Appdata/trek-new`, then
   `cp -a /tank/Appdata/trek-compose /tank/Appdata/trek-new/`. This keeps the new app's
   data with its secrets. If there is a `trek-new` already, take another name in both
   commands: the secrets in it would be overwritten. (An app that keeps no data, such as
   IT-Tools, has no data folder: leave this step out.)
3. Services > Compose > Files > `trek-compose`: Delete.
4. `mv /tank/Appdata/.nas-apps/old/<date>/Trek /tank/Appdata/`
5. Only if the date folder has a `trek-data`:
   `mv /tank/Appdata/.nas-apps/old/<date>/trek-data /tank/Appdata/trek`
6. Only if the plan said `stays where it is`, take that data from the snapshot that the
   plan named: `cp -a /tank/Appdata/.zfs/snapshot/nas-apps-<date>/trek /tank/Appdata/`
7. Files > Add > Import one, choose the folder `Trek`, Import. Apply the change in OMV's
   yellow banner, then Up.
8. Only if the takeover had ended with `stopped, but not removed: NAME`: this container
   does not start with the NAS any more. To change that:
   `docker update --restart unless-stopped NAME`, then `docker start NAME`

If the plan had a `copy of the volume without a name` or a
`copy of the files inside the old container`, the older app starts without this data.
The newest copy of it is in `trek-new`.

## The catalogue

| App | What it is | Port | Account number |
|---|---|---|---|
| firefly | Firefly III - personal finances | 8090 | 801 |
| heimdall | Heimdall - start page for all apps | 8085 | 802 |
| ittools | IT-Tools - converters and generators | 8080 | 803 |
| pairdrop | PairDrop - files between devices | 4000 | 805 |
| tandoor | Tandoor Recipes - recipes and meal plans | 8095 | 806 |
| trek | TREK - trip planner | 3000 | 807 |
| tududi | tududi - tasks and projects | 3002 | 808 |

On the NAS the catalogue is `/tank/Appdata/.nas-apps/apps/`, with one folder for each
app. It is yours: a new folder is a new app in the list, and a removed folder leaves the
installed app alone. A new version of nas-apps does not change an entry that is there.

The folder's name is the name of the app, its account, its data folder and its project:

- lowercase letters, digits and `-`, beginning with a letter, at most 31 characters, not
  ending in `-compose`;
- not the name of an account or a group that Debian or the NAS already has (`backup`,
  `docker`, `games`, `mail`, `news`, `proxy`, `users`, `video` ...);
- for an installed app, never change it.

Each folder has a `compose.yml` and, if the app needs settings, an `app.env`. Save them
as UTF-8. OMV drops emoji.

### compose.yml

A normal Compose file. These values come from the project's `.env`:

| Variable | Value |
|---|---|
| `${APP_UID}`, `${APP_GID}` | the numbers of the app's account: for `user:`, for `PUID`/`PGID`, for `uid=`/`gid=` of a tmpfs |
| `${APP_DATA}` | the app's data folder, `/tank/Appdata/<app>` |
| `${NAS_ADDRESS}` | the address the apps are opened at, for example `192.168.1.10` |
| `${TZ}` | the time zone of the NAS |
| `${PORT}` and all others | as `app.env` sets them |

What to keep to:

- **Data goes below `${APP_DATA}`,** one folder for each mount:
  `- ${APP_DATA}/data:/app/data`. Mount folders, not single files.
- **nas-apps makes these folders** at an installation, a takeover, an update and a
  restore, and when it starts the app - not when you press Up in OMV. Docker then makes
  a missing folder for root, and the app cannot write to it. Owner and mode of a folder
  that is there are only set at an installation or a takeover, and when you let an app
  without its data start empty.
- **No Docker volumes for data.** A volume works, but the plan warns about it.
- **Another folder of the NAS** can be mounted, too, with its full path, for example
  `/tank/Music:/music:ro`. The plan names it (`also uses`). nas-apps does not make it
  and does not change its owner: the app's account needs the right to read it.
- **An `image:` for each service.** No `build:`, and no line `name:` at the top: the
  project's name is `<app>-compose`.
- **A fixed `container_name:` and a healthcheck.** nas-apps finds older installations by
  the images and these names, and waits until the app is healthy.
- **`${SECRET:?missing in the .env}`** for a value that the app cannot start without,
  and `$$` for a `$` that the container should see. No `env_file:`.
- **A service that runs once and ends** needs `restart: "no"`. If another service needs
  what it does, that one waits for its end
  (`condition: service_completed_successfully`).

### app.env

The app's settings. Every line begins with `KEY=` or with `#` (a comment), or is empty.
The settings and the comments go into the project's `.env` at the installation. Two
kinds of values are filled in then:

- `KEY=@random:32@` becomes a secret of 32 random characters (`0-9`, `a-f`). The number
  can be 1 to 999.
- `KEY=@ask:Question|default@` becomes your answer. The default may be missing
  (`@ask:Question@`); `{hostname}` in it is the name of the NAS.

Such a marker is the whole value: no quotes, and nothing before or after it. For
questions:

- no `@` and no `|` in the question itself;
- an empty answer is not accepted. If the key ends in `EMAIL`, the answer must be an
  e-mail address. A question for a port needs a number as its default;
- the answers are shown in the plan. Do not ask for secrets.

**The port** goes into `app.env` (`PORT=8090`), with `${PORT}` in `compose.yml`: then
nas-apps can offer another one if it is taken. The address that nas-apps shows has the
port from `PORT`, or else the first TCP port that the app publishes. `${PORT}` can also be
in the app's own address (`http://${NAS_ADDRESS}:${PORT}`). Where something inside the
project asks for a port, write the number itself: `db:5432`, or the one in a health check.

**`TZ`, `NAS_ADDRESS`, `APP_UID`, `APP_GID` and `APP_DATA`** are set by nas-apps: lines
with them in `app.env` are left out. `COMPOSE_PROJECT_NAME` is not allowed.

Lines that begin with `# nas-apps:` tell nas-apps about the app (other words than these
are a mistake):

| Line | What it does |
|---|---|
| `# nas-apps: title TREK - trip planner` | what the app is: shown when you choose it, in its plan, and as its description in OMV |
| `# nas-apps: id 807` | the number for its account, 100 to 59999. Without this line, or if the number is taken, it is the next free one from 800 to 899 |
| `# nas-apps: folder db 0700` | the mode of a data folder (without the line: 0750). Write the folder exactly as in `compose.yml` behind `${APP_DATA}/`; a line for another folder does nothing |
| `# nas-apps: folder upload 0750 33` | the same with an owner: this number, as user and as group, for an image that needs it |
| `# nas-apps: login Register the first account.` | shown after the installation |
| `# nas-apps: note Exchange rates need the Internet.` | shown after an installation and a takeover |

### A new app: an example

`/tank/Appdata/.nas-apps/apps/myapp/compose.yml` (the image and its paths are made up:
take them from the app's documentation):

```yaml
# MyApp, what it is for
services:
  app:
    image: example/myapp:1.4
    container_name: myapp
    user: "${APP_UID}:${APP_GID}"
    environment:
      TZ: ${TZ}
      BASE_URL: http://${NAS_ADDRESS}:${PORT}
      SECRET_KEY: ${SECRET_KEY:?missing in the .env}
    volumes:
      - ${APP_DATA}/data:/data
    ports:
      - "${PORT}:8080"
    healthcheck:
      test: ["CMD", "wget", "-q", "-O", "/dev/null", "http://127.0.0.1:8080/"]
      interval: 1m
      timeout: 10s
      retries: 3
      start_period: 30s
    security_opt:
      - no-new-privileges=true
    cap_drop:
      - ALL
    restart: unless-stopped
```

`/tank/Appdata/.nas-apps/apps/myapp/app.env`:

```
# nas-apps: title MyApp - what it is for
# nas-apps: login Create the first account on the start page.

# The port on the NAS.
PORT=8100

# Signs the logins. Never change it.
SECRET_KEY=@random:64@
```

Then start nas-apps: `myapp` is in the list, or the list says what is wrong with it. An
image that cannot run as a normal user often has the settings `PUID` and `PGID` in place
of `user:` (see `heimdall` and `tududi` in the catalogue).

### Changing an app

Change its files in the catalogue. If `compose.yml` is different then, or `app.env` has
a new key, the list says `the catalogue has changed (update)`. Choose the app: nas-apps
names both files to compare privately and lists new settings. Check them before
answering (Enter is a no). An update

- downloads what is missing, takes a snapshot, and copies the project's files to
  `old/<date>/trek-compose/` first;
- keeps all values of the project's `.env` and adds the new keys;
- replaces the Compose file, also what you changed in it in OMV's editor. Put changes
  that you want to keep into the catalogue, or into the project's override
  ([Everyday](#everyday)), which an update keeps;
- makes missing data folders and new containers. The data stays.

Another value, title, note or folder line in `app.env` is only for new installations. To
change a value of an installed app, such as its port, change the project's `.env`
([Everyday](#everyday)).

For an app that is installed, do not rename a key or a data folder, and do not write
another major version of a database: an update does not move or convert data.

If the app's data is on another disk or pool than `/tank/Appdata`, nas-apps says before
the question that the snapshot does not have it. Make a copy of it first.

**An update has no undo.** If the app does not come up, read its log, correct the
catalogue and choose the app again. This puts the Compose file from before the update
back into the catalogue:

```bash
cd /tank/Appdata/.nas-apps
sed '0,/^# nas-apps:/d' old/<date>/trek-compose/trek-compose.yml > apps/trek/compose.yml
```

If the newer version has already changed the app's data, put the data back
[from the snapshot](#data-from-a-snapshot). Then choose the app and answer yes to the
update.

## After an OS reinstall

Everything that the apps need is on the pool: their data, their projects with the
secrets, and nas-apps with the catalogue.

1. Run the NAS setup and answer IMPORT. Without the NAS setup: install OMV, its Compose
   plugin and Docker, mount the pool, and choose the same folder as before in Services >
   Compose > Settings, "Compose Files".
2. `bash /tank/Appdata/.nas-apps/nas-apps.sh status` shows the apps as
   `on the pool, not set up here (restore)`.
3. `bash /tank/Appdata/.nas-apps/nas-apps.sh restore` restores all of them after one
   question (`r` in the list does the same). For a single app, choose its number.

Each app gets its account back, with the numbers that its data has. Its project goes
back into Services > Compose > Files as it was, with its override. Then its images are
downloaded and it starts. nas-apps asks only:

- whether to use the new address, if the NAS had another IP address before. Once for all
  apps that are restored together;
- for another port, if something else uses the app's port;
- `Use what is in ... from now on?` if the apps had their data in another folder before,
  for example because the pool has another name now. Once for all apps of that folder.
  Enter is a no: look first whether everything is mounted, and whether this is the newest
  data;
- whether the app should run as a system account of its name that is there already, and
  that nas-apps did not make;
- `Start it empty?` if the app's data is not there, and `Go on?` if another folder is
  missing that the app uses. Enter is a no: perhaps a part of the pool is not mounted.
  Even when other files are there, nas-apps asks before starting with an empty
  PostgreSQL or MariaDB data folder under `APP_DATA`. Check the mount and your
  backup before answering yes. A start and an update ask the same.

If another account has the app's number, an app that keeps data is left out, with a
message ([what to do](#a-restore-leaves-an-app-out)); an app without data gets a new
number.

What OMV itself had for a project is not on the pool: its schedules, and the entries in
Services > Compose > Configs (the files that they made are still in the project's
folder). OMV also replaces the file `/tank/Appdata/global.env` with an empty one. If you
used it, copy its text from a snapshot into Files > "Edit global environment file"
before you restore the apps.

## Everyday

- **Start, stop:** Services > Compose > Files, select the project, then Up or Down. On
  the command line: `omv-compose-run trek-compose up -d`, or `down`, `ps`,
  `logs --tail 50`.
- **The log:** Services > Compose > Services > logs, or in Files under Tools > logs.
- **Change a setting** (the port, the address): Files > the project > Edit, tick "Show
  environment file", change it under "Environment", Save, then Up.
- **Add something to the Compose file** of one app: on the same page, tick "Show
  override", write it there as in a Compose file, Save, then Up. An update from the
  catalogue keeps the override, but not a change under "File". An example, where `app`
  is the name of the service in the Compose file:
  ```yaml
  services:
    app:
      environment:
        SETTING: value
  ```
- **Do not edit the files on the disk** (`trek-compose.yml`, `.env`,
  `compose.override.yml`, `global.env`): OMV writes its own version over them. What is
  meant for all projects goes into Files > "Edit global environment file".
- **Never change** the database passwords, Firefly's `APP_KEY`, or tududi's
  `SESSION_SECRET` and `ENCRYPTION_KEY`. The data depends on them. TREK has its key in
  its data (`trek/data/.encryption_key`).
- **A new version of an app:** Files > the project > Pull, then Up (with the NAS setup:
  `nas internet on` before, `nas internet off` afterwards). nas-apps itself downloads an
  image only if it is missing.
- **If a new version breaks an app:** in the catalogue's `compose.yml`, write the
  version that worked in place of `latest`. Put the data back
  [from a snapshot](#data-from-a-snapshot) from before the new version. Then choose the
  app in nas-apps and answer yes to the update.
- **PostgreSQL** (Tandoor, tududi) stays at version 17: a new major version cannot read
  the old files, and neither Pull nor an update converts them. **MariaDB** (Firefly)
  converts its files by itself.
- **Backups:** `/tank/Appdata` has everything. The snapshots of the NAS keep earlier
  versions, but you still need a copy outside the NAS. Copy from a snapshot, so that all
  files are from the same moment:
  `rsync -a --numeric-ids /tank/Appdata/.zfs/snapshot/<snapshot>/ <destination>/`. The
  copy has the secrets in it: keep it where nobody else can read it.

### Data from a snapshot

This puts an app's data back as it was at an earlier time. What was entered since then
is only in `trek-new` afterwards.

1. `ls /tank/Appdata/.zfs/snapshot/` shows the snapshots, with date and time in their
   names. Those of nas-apps are called `nas-apps-<date>`, with `-2`, `-3` for the next
   apps of the same run. (If `/tank/Appdata` is not a ZFS file system of its own, they
   are in the one above it: `/tank/.zfs/snapshot/<snapshot>/Appdata/trek`.)
2. Services > Compose > Files > the app's project: Stop.
3. `mv /tank/Appdata/trek /tank/Appdata/trek-new` (or another name, if there is a
   `trek-new` already)
4. `cp -a /tank/Appdata/.zfs/snapshot/<snapshot>/trek /tank/Appdata/`
5. Up. But if you go back to an older version of the app, too, let the update in
   nas-apps start it: the newer version would change the data again.

### Removing an app

To switch an app off, Down is enough. To remove it:

1. **Keep its project folder.** Delete in OMV removes the `.env`, and without the
   secrets in it nobody can open the app's data any more:
   `mkdir -p /tank/Appdata/.nas-apps/old`, then
   `cp -a /tank/Appdata/trek-compose /tank/Appdata/.nas-apps/old/`. If a copy from an
   earlier time is there, give that one another name first: it would be overwritten.
2. Services > Compose > Files > `trek-compose`: Down, then Delete.

The data, the account and the entry in the catalogue stay. The list says
`not installed; /tank/Appdata/trek holds data (install)`, or `not installed (install)`
for an app without data.

- **To bring it back:** `cp -a /tank/Appdata/.nas-apps/old/trek-compose /tank/Appdata/`.
  The list then says `on the pool, not set up here (restore)`.
- **To delete it for good:** `rm -r` for `/tank/Appdata/trek`,
  `/tank/Appdata/trek-compose` and `/tank/Appdata/.nas-apps/old/trek-compose`, then
  `userdel trek`. The snapshots still have it until they are deleted.
- **To take it off the list:** delete its folder in the catalogue,
  `rm -r /tank/Appdata/.nas-apps/apps/trek`.

## A new version of nas-apps

1. Get the new folder `nas-apps/` onto the NAS, as in the [TL;DR](#tldr).
2. `bash nas-apps/nas-apps.sh status` shows the list as the new version sees it. Nothing
   is changed.
3. `bash nas-apps/nas-apps.sh`, read the first lines, `q`.

The installed apps are not touched. What the first lines say:

- **nas-apps ... copied to ... (the one before: nas-apps.sh.previous):** the script, the
  manual and `LICENSE` on the pool are new.
- **Added to the catalogue ...:** these apps were not in your catalogue. Apps whose
  folder you deleted or gave another name come back, too. They are only in the list;
  nothing is installed. If you have `trek` under another name, such as `trek2`, delete
  the folder `trek` again: `rm -r /tank/Appdata/.nas-apps/apps/trek`.
- **Kept yours (the download has another version) ...:** these entries are different in
  the new version. Yours stay, and so do the installed apps. To take the new one, look
  at the difference and copy it. If the list then offers an update, choose the app and
  answer yes:

  ```bash
  diff -r /tank/Appdata/.nas-apps/apps/trek nas-apps/apps/trek
  cp nas-apps/apps/trek/* /tank/Appdata/.nas-apps/apps/trek/
  ```

- **The pool has a newer nas-apps (...); that one runs:** the folder that you copied is
  older.

**Back to the version before:**
`cp -p /tank/Appdata/.nas-apps/nas-apps.sh.previous /tank/Appdata/.nas-apps/nas-apps.sh`.
To start the older script itself does not help: it finds the newer one on the pool and
hands over to it. If a takeover was cut off, let the newer version finish the undo
first: an older one may not know about it.

## Safety

- **Your data is not deleted.** What is in the way is moved to
  `/tank/Appdata/.nas-apps/old/<date>/`, and a `README.txt` there says what it was. Only
  the older app's stopped containers and networks are removed, once the new app runs. A
  container that can hold something which the new app did not get is kept. What another
  one had only inside itself, in places that the new app does not know, goes with it.
- **Links:** an app can put a link into its own data that leads anywhere on the NAS.
  nas-apps works as root, so it does not copy what such a link leads to, and does not
  change its owner.
- **Questions first:** each action shows what it will do and asks. After that it asks
  only if the snapshot fails, or whether it should undo a takeover. (An update also asks
  for the value of a new setting. If data is missing, an update and a start ask whether
  to go on. A restore of all apps asks for each app what is not clear, such as a port
  that is taken. All this comes before anything of the app is changed.)
- **Downloads before changes:** if an image cannot be downloaded, or after Ctrl+C during
  the download, an installation, a takeover or an update has changed nothing.
- **A snapshot for each app,** before its first change: `tank/Appdata@nas-apps-<date>`.
  A restore of all apps takes one; a start or a restart takes none. If `/tank/Appdata`
  is not on ZFS, nas-apps says so and goes on without. If it cannot check the
  filesystem, or ZFS is unavailable, continuing without a snapshot requires a
  separate yes. Do not use `zfs rollback` for one
  app: it takes back everything in `/tank/Appdata`.
- **The Internet:** if the firewall of the NAS setup blocks it, nas-apps opens it for
  the downloads, at most 60 minutes, and blocks it again.
- **Secrets** are in the project's `.env`, in OMV's database, in `old/` and in the
  snapshots. Only root can read them there, and OMV's administrator in the web page.
  Type an existing generated secret at the prompt without expecting to see it
  echoed. Keep raw Compose files and application logs out of support messages.
  The first
  administrator's password is shown once, after the installation. Everybody who may use
  Docker on the NAS can read an app's secrets with `docker inspect`: that is root, and
  the members of the group `docker`.
- **One at a time:** a second nas-apps does not start while one is running.

## Blocked: what the messages mean

[In the list](#in-the-list) · [when you choose an app](#when-you-choose-an-app) ·
[a takeover is refused](#a-takeover-is-refused) ·
[a takeover does not finish](#a-takeover-does-not-finish) ·
[a restore leaves an app out](#a-restore-leaves-an-app-out) ·
[at any time](#at-any-time) · [at the start](#at-the-start)

The words in bold are from the messages; `trek` stands for the app.

### In the list

- **a container named X exists (no Compose project):** somebody started it with
  `docker run`, and the app needs its name. The three commands in the message stop it
  and give it another name; nothing is deleted. If it is the app itself and you want to
  keep its data, it needs a project first: Files > Add > Autocompose makes one from the
  running container. Apply the change in OMV's yellow banner: only this writes the
  Compose file to the disk. Read it through, stop and rename the container, press Up for
  the new project, and look at the app. The list then says `older installation`.
- **the container X of the project P has the same name:** if P is your own app under
  another name (`trek2-compose`, because you renamed `trek` in the catalogue), delete
  the folder `trek` in the catalogue. Otherwise nas-apps does not know the Compose file
  of P. If P is named below the list, correct this file first. If not, P was started in
  a folder outside of `/tank/Appdata`, which this shows:
  `docker inspect -f '{{index .Config.Labels "com.docker.compose.project.working_dir"}}' X`.
  If it is the app itself: `docker compose stop` there, move the folder to
  `/tank/Appdata/`, Files > Add > Import one, apply the change in OMV's yellow banner
  (this writes the files that Up needs), Up, and look at the app. Up can make new
  containers: before it, copy out what is only inside the old ones
  ([how](#before-you-start)). The list then says `older installation`. If it is another
  app: change the `container_name:` in one of the two Compose files.
- **OMV's project trek-compose was not made by nas-apps,** or **the folder
  /tank/Appdata/trek-compose exists and was not made by nas-apps,** or
  **/tank/Appdata/trek is the folder of another project,** or **the folder
  /tank/Appdata/trek is used by ...:** something else has a name that nas-apps needs.
  Give the app another name in the catalogue:
  `mv /tank/Appdata/.nas-apps/apps/trek /tank/Appdata/.nas-apps/apps/trek2`. The app's
  account, data folder and project are then called `trek2`. If the other project runs
  this same app, the list now offers to take it over. A folder that nobody needs you can
  move away instead.
- **a project in ... is called trek-compose as well:** somebody runs a project of this
  name from a folder outside of `/tank/Appdata`. Docker knows projects only by their
  names and would mix the two. Give the app another name in the catalogue, as above.
- **Docker does not say who uses the folder ...,** or **Docker does not say whether
  another project is called trek-compose:** Docker is busy, or it was just started.
  Press Enter to look again.
- **The services of trek-compose cannot be checked. Try again later:** Docker does not
  answer, or the project's Compose file cannot be read. Press Enter to look again.
- **The project X cannot be read: ...** (below the list): Docker Compose does not accept
  its Compose file; the words at the end say why. Correct it in OMV. Before that,
  nas-apps cannot see whether the project runs one of your apps.

### When you choose an app

- **The NAS already has an account trek (...). Should trek run as it?** It is a system
  account without a login. Yes, if it was made for this app. If not, give the app
  another name in the catalogue, as above.
- **Debian itself has an account ...,** **Debian itself, or a package, has a group ...,**
  **the NAS has a login account named ...,** or **the NAS has a group ... of its own:**
  give the app another name in the catalogue, as above. That is easier than to rename a
  user or a group.
- **a group trek (...) exists without its account, and ... is taken as a user number:**
  it is left over from an earlier account. Remove it with the command in the message.
- **port 8080 (fixed in its compose.yml) is used by ...:** the number is in
  `compose.yml` itself. Write `${PORT}` in its place and `PORT=8080` into `app.env`;
  then nas-apps asks for another one. "The NAS itself" stands for SSH, shared folders,
  OMV's web page and the like. "A program on the NAS" has its name behind it;
  `ss -tulpn | grep :8080` shows more.
- **PORT does not control port ... unambiguously:** with another number in this line,
  something else would change as well (perhaps the address at which the app looks for its
  database), nothing would tell the app of it, or the port would stay as it is. Correct
  the entry (see [app.env](#appenv)), or write a free number there yourself (before
  a restore: into the project's `.env`).
- **... is not saved as UTF-8:** a program on your PC saved this file with another
  encoding, and OMV would store nothing of it. Open it in an editor, and save it as
  UTF-8.
- **docker compose does not take its compose.yml with these values: ...:** the words at
  the end say why. Look at your answers, and at the global environment file.
- **there is a container X ... Give it another name first:** use the commands in the
  message.

### A takeover is refused

Nothing was changed. Correct the cause, then choose the app again.

- **Docker does not say ... Try again:** Docker is busy, or it was just started. `docker ps`
  shows whether it answers. If the message names `docker diff`, stop the older app first
  (Stop, not Down).
- **the container X uses ... as well. Stop it first:** another container works with the
  same data. Stop it. After the takeover, write the new place of the data into its
  Compose file. A file manager or a backup that can write to the whole pool counts as
  well: stop it until the takeover is through.
- **the data of the old database ... is in no folder and no named volume, and its
  container is gone:** perhaps Down or Prune removed the container. The data may still
  be in a volume without a name (`docker volume ls`). If not, take it from a backup.
- **the Docker volume ... is not on this NAS's disks:** it is on another computer (NFS,
  SMB), or belongs to a plugin. Copy the data into a folder on the NAS, write this
  folder into the older Compose file, press Up, and look at the app.
- **... is a file system of its own (a ZFS dataset?):** nas-apps would have to move this
  folder, and a file system cannot be moved like a folder. Stop the app. Give the file
  system another mount point (`zfs set mountpoint=...`), make a normal folder in the old
  place, and copy the data back into it (`cp -a`). Then start the app and look at it.
- **... is on another file system than ...: nas-apps cannot move ... there** (also at an
  installation): `/tank/Appdata/.nas-apps` or the folder `old` in it is on another disk,
  or a ZFS file system of its own. They have to be normal folders in `/tank/Appdata`.
- **... holds files that the older app does not see: it has something else mounted
  there:** nas-apps would have to move these files to another disk. Look whether you need
  them, and move them to another place yourself.
- **... is a link to ..., which is not there (a disk that is not mounted?):** a folder of
  the new app is a link, and the place it leads to is missing. Mount the disk, or take
  the link away.
- **... leads out of the old app's folder, over a link to ...:** inside the container the
  same link leads to another place than on the NAS. Write the folder that has the data
  into the older Compose file in place of the link, press Up, and look at the app.
- **the old installation has more than one service that could be the new ...:** take the
  one that you do not need out of the older Compose file, and Save.
- **the takeover needs about ..., ... has ... free:** make room. A takeover makes a second
  copy of the data.
- **the project ... is called trek-compose in Docker (the line 'name:' ...):** give the
  app another name in the catalogue, as the message says. The older project stays as it
  is: without that line its Docker volumes would get other names, and the app would
  start empty.
- **its compose.yml has the folder ... inside of ..., into which the older data would be
  copied:** only with entries that you wrote yourself: give both a folder of their own in
  the `compose.yml` of the catalogue.
- **the project ... could not be compared with the catalogue:** the lines above say why.

### A takeover does not finish

nas-apps offers [the undo](#when-it-does-not-work-the-undo). Say yes, then look for the
cause in the lines above the question.

- **trek-compose did not come up healthy:** nas-apps shows the container states. The logs
  are in `old/<date>/logs-trek.txt`, also after the undo, which removes the new
  containers. Only root can read this file: it can hold secrets. If it is about the version
  or about converting the data, the step from the older version to the new one may be too
  big: bring the older app up to date first (Pull, Up), then try again. It can also be the
  other way round, if there was an old image of the new app on the NAS: `docker pull IMAGE`,
  then try again. Both need the Internet: with the NAS setup, `nas internet on` first.
- **The old database ... did not start** or **does not answer:** its own log says why
  (`docker logs NAME`).
- **The new database did not start:** its logs are in the same file.
- **The dump of ... is incomplete:** the lines above say why. The old database may be
  damaged.
- **The old database ... has no tables:** the app keeps its data somewhere else. Look
  into the older Compose file; nas-apps cannot take this app over as it is.
- **The container ... uses the same data now:** it was started in the meantime, perhaps
  by a schedule. Stop it and try again.
- **... runs again: something else has started it (a backup?):** a schedule stops and
  starts the older project, perhaps the backup of OMV's Compose plugin. Try again when it
  is done.
- **The data to copy is gone: ...:** is a disk or a shared folder not mounted any more?
- **The data to copy is behind a link now,** **... is a link now,** **A folder of ...
  leads to another place than before,** or **... leads out of the app's folder, over a
  link:** since the plan, a link has taken the place of a folder. nas-apps does not follow
  it. If it was not you, look closely at the older app: perhaps somebody else has got into
  it.
- **Docker does not say ...:** Docker was restarted, or is busy. Try again when it answers.
- **OMV refused the project (...)** or **OMV did not remove ... (...):** the words in
  the brackets are OMV's own.
- **The container ... of ... does not stop:** stop the older app yourself (in OMV: Stop,
  not Down; or `docker stop` with the ID in the message), then try again.

### A restore leaves an app out

Nothing was changed for this app. OMV does not know its project yet, so here you may
change the files in `/tank/Appdata/trek-compose/` on the disk.

- **its data folder ... belongs to 810:810, its .env says 807:807. Make them match:** if
  the folder has the number of an app's account, such as 810, the data is right: write
  its numbers behind `APP_UID=` and `APP_GID=` in `trek-compose.env`. If it has 0 (root)
  or 1000 and more (a user), the data was copied without its owners: copy it again with
  `rsync -a --numeric-ids` ([Backups](#everyday)). If you cannot, give it to the app:
  `find /tank/Appdata/trek -uid 0 -exec chown -h 807:807 {} +` (0 is the wrong number),
  and Firefly's folder `upload` to 33:33.
- **its files need the account number 807:807, held on this NAS by ...:** stop the
  program that has this number, and give it a free one, for example 850
  (`getent passwd 850` and `getent group 850` show nothing then). For a user:
  `usermod -u 850 NAME`, then `find / -xdev -uid 807 -exec chown -h 850 {} +`. For a
  group: `groupmod -g 850 NAME`, then `find / -xdev -gid 807 -exec chgrp -h 850 {} +`.
  Do this before the app is restored.
- **the account trek has ..., the app's files need ...:** somebody made an account of
  this name after the reinstall. Establish who uses it before changing the account.
  Restore refuses login accounts and asks before adopting an unmarked system account.
- **its port ... is used by ... Nothing is done:** no single line of the `.env` sets
  this port. Change it in `trek-compose.yml`, or stop what uses it.
- **its .env (...) has no APP_UID/APP_GID numbers:** the file is damaged. Take it from a
  snapshot.

### At any time

- **... could not be downloaded:** Docker's reason is above. Is the Internet open, is
  the image's name right?
- **... changed in the meantime:** while nas-apps waited for an answer or downloaded, the
  project's files were changed, by you or in OMV. Nothing was done, and the change stays.
  Choose the app again.
- **A Compose input changed,** **A folder of ... has changed since the plan,** or **A folder
  of ... changed while stopping its containers:** the same for the catalogue, the global
  environment file and the links in the app's folder. Choose the app again.
- **Cannot write ...,** **Cannot sync ...,** **Cannot inspect ...,** or **The pool could not
  be synced:** the pool is full, or a disk has errors: `zfs list` and `zpool status` show
  it. When that is solved, choose the app again.
- **The snapshot ... failed. Go on without a snapshot?** Enter is a no. Is the pool
  full?
- **OMV refused the project (...)** after an installation or a restore: the project's
  files are in `/tank/Appdata/trek-compose`. Choose the app again, or use Files > Add >
  Import one, then Up.
- **OMV apply pending:** OMV accepted the change but did not confirm applying it.
  Check Services > Compose > Files before retrying. If there is a yellow banner, Apply it
  (after an update there is none: choose the app again). An update keeps the accepted files.
  A takeover that stopped there does not go on: start nas-apps again, and it offers the undo.

### At the start

- **Required command not found: ...:** is this the NAS? If it is, OMV or Docker is
  missing, or the program in the message.
- **Docker is not running** or **docker compose is missing:** Services > Compose >
  Settings shows under "Docker info" what is there. Docker also needs the pool, if its
  files are there.
- **OMV's settings cannot be read, or its Compose plugin ... is not installed:** look
  whether Services > Compose is there in OMV. The words at the end are the command that
  failed: as root in a terminal, it says why.
- **OMV's Compose plugin has no Compose Files folder:** Services > Compose > Settings,
  choose the folder for the apps under "Compose Files", Save, Apply.
- **The Compose Files folder ... does not exist** or **... is on the OS disk, not on the
  pool:** the pool is not mounted. Unlock it if it is encrypted, then `zfs mount -a`.
- **OMV's list of projects cannot be read:** OMV is perhaps being updated. Wait until it
  is done.
- **Select the local Docker socket ...:** `DOCKER_HOST` or a Docker context leads to
  another computer: `unset DOCKER_HOST DOCKER_CONTEXT`, then `docker context use default`.
- **nas-apps is already running:** look for it in another window, or with
  `tmux attach -t apps`.

## Notes per app

- **Firefly III**
  - The image runs only as its own `www-data` (UID 33), so the upload folder belongs to
    this number. The folder above it belongs to `firefly` with mode 0750, which keeps
    the NAS's own `www-data` out.
  - The database and the cron container run as `firefly`. The cron container asks
    Firefly every hour whether a daily job is due; Firefly runs each job once a day, so
    a NAS that was off at night catches up within the hour. Its token
    (`STATIC_CRON_TOKEN`) can do nothing but start these jobs. curl reads the token
    from the environment so it stays out of the command line. Firefly's NGINX
    access log is disabled because the URL contains the token. Keep the environment
    and any other logs that record URLs private.
  - `TRUSTED_PROXIES` is not set: without a reverse proxy it would let anyone in the LAN
    fake their address. The web server listens on IPv4 only.
- **Heimdall:** no Heimdall image runs without root. The linuxserver image keeps its
  supervisor as root and runs everything that serves pages or touches files as
  `heimdall`. Its HTTPS port is not published.
- **IT-Tools:** nginx runs directly as `ittools`, on a read-only file system; its
  working folders are in memory.
- **PairDrop:** the official image, fixed at `v1.11.3`, because `latest` kept restarting in
  the tests: Pull brings no newer one. It runs without root, read-only, and keeps nothing.
- **Tandoor:** everything runs as `tandoor`: nginx, the app and PostgreSQL. It makes its
  static files anew at every start; they are kept in memory (about 100 MB).
  `ALLOWED_HOSTS` is `*`, so the IP address and the NAS's name both work.
- **TREK**
  - It runs as `trek`, read-only. `COOKIE_SECURE=false` lets the login work over plain
    http in the LAN; `TRUST_PROXY=0`, as there is no proxy. `ADMIN_EMAIL` and
    `ADMIN_PASSWORD` are used at the very first start only.
  - Takeover: if PLEASE CHECK names `ENCRYPTION_KEY`, you can say yes. TREK 2.9.0 and
    newer keeps this key in its data. Bring an older TREK up to date first.
- **tududi**
  - It needs PostgreSQL. Its start-up script runs as root only to give its folders to
    `tududi`, then switches to that account. It encrypts the secrets that it stores
    (webhooks, calendar feeds, two-factor sign-in) with `ENCRYPTION_KEY`, and reads
    older ones with a key made from `SESSION_SECRET`: keep both. The administrator from
    the `.env` is made once; a password that you change in tududi is kept.
  - `DB_POOL_MAX` lets it open up to 30 connections to its database: its own limit of
    10 is too low for the jobs that start together at the full hour (a test counted 18).
  - Takeover of a version before 2.0, which has its data in SQLite: export the data
    there first, and import it into the new tududi, on the page Backup & Restore
    ([its guide](https://github.com/chrisvel/tududi/blob/main/docs/30-moving-to-postgres.md)).
  - Takeover with other keys: if the older Compose file has
    `TUDUDI_OIDC_SECRET_ENCRYPTION_KEY` and no `TUDUDI_ENCRYPTION_KEY`, change the first
    name to the second, so that nas-apps keeps the value. Other keys, such as
    `ENCRYPTION_KEY` for the passwords of calendars, go into the new project's override.
- **IPv6:** Heimdall and Tandoor do not start on a kernel with `ipv6.disable=1`. The NAS
  setup does not use this: its step 04 turns IPv6 off for the network only.

## What was tested, and what was not

**On a NAS in use:** version 2026-12_08 installed all seven apps of the catalogue on a
real NAS on 2026-12-28 (OMV 8.9.6, made with the NAS setup), and they run there side by
side.

**On a real OpenMediaVault 8 in a virtual machine** with the NAS setup (OMV 8.9.4, its
Compose plugin 8.2.10 and 8.2.11, Docker 29.10), on 2026-12-22:

- installations, updates, and all seven apps side by side;
- takeovers of a tududi with PostgreSQL 16, a TREK with 60,000 files and a Heimdall;
- the undo: of an app that did not start, after Ctrl+C, and after the window was closed;
- a start while an app's data was missing, and an OMV that needed more than three minutes;
- the restore after an OS reinstall, with a new address and a port that was taken.

**Automatic tests** run before every version is released. They are not part of this folder,
and OMV is only reproduced there, from the source of its Compose plugin:

- **Tests of the script** with stand-ins for Docker and OMV. A takeover is cut off
  before and after every single step and then undone. Each time everything must be as it
  was: the files, their owners, the containers, the projects. The tests also
  simulate failed disk writes, a full pool, a database folder missing beside other files,
  changed links and containers still waiting for their first health check.
- **A test of the whole tool** on a throwaway machine, with the real Docker, Docker
  Compose, PostgreSQL, MariaDB and a ZFS pool. It uses small test apps: an installation
  with a port that is taken, takeovers of databases (PostgreSQL 16 to 17 and MariaDB 10.11
  to 11.8), an app that does not come up and its undo, Ctrl+C, a missing image, an update,
  an OS reinstall with a number that is taken, and a new version of nas-apps over an older
  one and back.
- **A test of the seven apps of the catalogue** on such a machine, with their real images
  (last passed on 2026-12-28). All are installed, used, and restored after an OS
  reinstall, and must still work when the Internet is blocked. Each is also taken over from
  an installation as its own documentation describes it: the login and the file that were in
  it must still be there.

Not tested on a real OMV, only in the automatic tests: takeovers of Firefly, IT-Tools,
PairDrop and Tandoor, a NAS that was not made with the NAS setup, and a pool without ZFS.
Not tested at all: an older app that was really in use (those of the tests were made for
them), much data, other versions of the plugin, and a network that only has IPv6.

**What that means for you:** begin with an app that you could lose, read the plan, and
have a copy of `/tank/Appdata` outside the NAS.

## Files

| File | What it is |
|---|---|
| `nas-apps.sh` | the tool |
| `README.md` | this manual |
| `LICENSE` | the licence |
| `apps/<app>/compose.yml` | the catalogue: the Compose file of each app |
| `apps/<app>/app.env` | its settings |

On the NAS they are in `/tank/Appdata/.nas-apps/`, which only root can open, together
with:

| File | What it is |
|---|---|
| `nas-apps.sh.previous` | the script that the last new version replaced |
| `old/<date>/` | what was moved out of the way ([what can be in it](#afterwards)) |

## Version history

Newest first. A version is named after its month and its number in that month:
`YYYY-MM_NN`.

### 2026-12_10 (2026-12-31)

- **tududi's jobs at the full hour:** on a NAS in use, tududi's log showed `Operation
  timeout` at full hours. Its jobs start at the same time there and need more connections
  to the database than the 10 that tududi allows itself; reminders could be missed. A new
  installation now allows 30.

Copy the folder and start the script once as in
[A new version of nas-apps](#a-new-version-of-nas-apps). If you have tududi from an earlier
version, copy the changed entry, then choose tududi and accept the update:

```bash
cp nas-apps/apps/tududi/compose.yml /tank/Appdata/.nas-apps/apps/tududi/
```

If you had set `DB_POOL_MAX` in the project's override, you can take it out there afterwards.

### 2026-12_09 (2026-12-28)

The first version that is open to everybody. For an installed NAS nothing changes but
some texts. nas-apps says `Kept yours` for Tandoor, because a note and a comment have other
words there: nothing has to be copied.

## Licence

Copyright (C) 2026 The nas-apps contributors

nas-apps is free software: you can redistribute it and/or modify it under the terms of
the GNU General Public License as published by the Free Software Foundation, either
version 3 of the License, or (at your option) any later version (`GPL-3.0-or-later`).

It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without
even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See
the GNU General Public License for more details.

The file `LICENSE` holds the licence; if it is missing, see
<https://www.gnu.org/licenses/>. In short: use, change and share nas-apps freely;
whoever passes it on, changed or not, does so under the same licence, with its text
(`LICENSE`) and with the source.

The licence covers the script, this manual and the catalogue. The files of the catalogue
have no line about it, because that line would land in every project. The Compose file
and the `.env` that nas-apps writes for a project are copies of them; the values in them
and the data of your apps are yours. The apps and their images have licences of their
own.
