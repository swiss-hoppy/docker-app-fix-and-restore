# nas-apps: Docker apps for a NAS with OpenMediaVault

Installs Docker apps on your NAS, takes over apps that you installed another way,
and brings all of them back after a new installation of the system. It shows what
it is going to do and asks first.

```text
    #  APP       PORT   ACCOUNT          STATE
    1  firefly   8090   firefly (801)    running
    2  heimdall  8085   -                older installation: Heimdall (take over)
    3  ittools   8080   -                not installed (install)
    4  tandoor   8095   -                older installation: Tandoor (take over)
[?] Number of an app (q: quit, Enter: look again) []:
```

## Jump start

You need a NAS with Debian 13, OpenMediaVault 8, Docker, and OMV's Compose plugin with
a folder on the pool ([Requirements](nas-apps/README.md#requirements)). A NAS made with
the [NAS setup](https://github.com/swiss-hoppy/Debian-ZFS-NAS_OMV-Photostructure) has all
of it, if you said yes to Docker there. On such a NAS, type `nas internet on` before
step 2, because its firewall blocks the download otherwise.

1. **Log in to the NAS as `root`,** with its address:

   ```sh
   ssh root@192.168.1.20
   ```

2. **Paste this line.** It downloads the newest version to `/root/nas-apps` and shows
   the list of the apps. Nothing else is changed:

   ```sh
   wget -qO- https://github.com/swiss-hoppy/docker-app-fix-and-restore/releases/latest/download/nas-apps.tar.gz | tar -xz -C /root && bash /root/nas-apps/nas-apps.sh status
   ```

3. **Open a window that survives a broken connection.** (If `tmux` is missing:
   `apt-get install tmux`. After a broken connection, `tmux attach -t apps` brings you
   back.)

   ```sh
   tmux new -s apps
   ```

4. **Start nas-apps in it,** type the number of an app and read what it is going to do:

   ```sh
   bash /root/nas-apps/nas-apps.sh
   ```

- **A newer version:** the same steps. Your apps and your own catalogue stay.
- **You would rather look first?** The zip file is under
  [Releases](https://github.com/swiss-hoppy/docker-app-fix-and-restore/releases/latest).

> [!WARNING]
> **Begin with an app that you could lose,** and have a copy of your data outside the
> NAS. nas-apps ran on two systems so far: on a real NAS it installed all seven apps;
> takeovers and restores were tested in a virtual machine. There is no warranty.
> [What was tested, and what was not](nas-apps/README.md#what-was-tested-and-what-was-not)

## What it does

- **Install:** an app from the catalogue, with an account of its own (in place of root
  wherever the app allows it), its data in a folder of its own on the pool, and secrets
  made on the spot.
- **Take over:** an app that was installed another way gets the same. Its data, the
  logins and the port stay, and the plan names what does not. If the app does not come
  up afterwards, nas-apps offers to put everything back.
- **Restore:** after a new installation of the system, step 2 again and then
  `bash /root/nas-apps/nas-apps.sh restore` brings back every app that is on the pool,
  with its data.

On a ZFS pool it takes a snapshot first. It deletes none of your folders and volumes.
Once an app that it took over runs, the older containers are removed, **with files that
are only inside them** and that the new app has no folder for: the plan says so before.

**The catalogue:**
[Firefly III](https://github.com/firefly-iii/firefly-iii) (personal finances),
[Heimdall](https://github.com/linuxserver/Heimdall) (start page),
[IT-Tools](https://github.com/CorentinTh/it-tools) (converters and generators),
[PairDrop](https://github.com/schlagmichdoch/PairDrop) (files between devices),
[Tandoor Recipes](https://github.com/TandoorRecipes/recipes) (recipes and meal plans),
[TREK](https://github.com/liketrek/TREK) (trip planner) and
[tududi](https://github.com/chrisvel/tududi) (tasks and projects). You can
[add your own](nas-apps/README.md#a-new-app-an-example).

**Read [the manual](nas-apps/README.md) before you take over an app:** it says what is
changed and how to get back.

## Questions and problems

This is a hobby project. Questions and reports are welcome under **Issues**, but
nobody can promise an answer. Never post passwords, `.env` files or the logs of your
apps there.

The script and the manual were written with the help of AI assistants Claude and Codex. The
project does not belong to OpenMediaVault or to the makers of the apps.

What happens to your data: [privacy notice](PRIVACY.md).

## Licence

Copyright (C) 2026 The Swiss_Hoppy contributors. Free software under the GNU General
Public License, version 3 or (at your option) any later version
(`GPL-3.0-or-later`), without any warranty: see [`LICENSE`](LICENSE). The apps
themselves have licences of their own.
