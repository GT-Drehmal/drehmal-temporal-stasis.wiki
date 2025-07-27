Before you start, double check that you have:

- [ ] Access to the server machine via SSH
- [ ] Access to a usable Minecraft instance and able to connect to the GT Drehmal server
- [ ] Committed and pushed the up-to-date `player-claims` and `player-configs` folders to the `restore` branch.
- [ ] A `tmux` session called `"Drehmal"` that is running the server.

## Performing a Restore

> **Note:** This step-by-step guide uses several `sh` scripts. These scripts contain several hardcoded paths.
> When setting up or migrating to a new instance, you must review these scripts and ensure that all values reflect the new environment.

1. Stop server (make sure to `Ctrl-C` when the script prompts to restart in 10 seconds)
2. Backup the server using `rsync -avP --exclude='DistantHorizons.sqlite' --exclude='lod.*.*.xz' <world_folder>/ /home/server/server/temporal_stasis/d2.2.2_backup`
3. Go to the local clone of the restore folder, `/home/server/server/temporal_stasis/restore`
4. Run `git pull`
5. `cd ..` (cwd would be `/home/server/server/temporal_stasis/`)
6. Run `./sync_claims.sh <world_folder>`
7. Run `./world_restore.sh <world_folder>`
8. Open server on test port `25568`
9. Run `/function stasis:restore`
10. Check that restoration has indeed been done (e.g. areas surrounding towers) and that claimed areas are intact
11. If everything looks good, stop server
12. Open server on production port `25565`

### Commands & Sample Output - logged in as `server`

```sh
$ tmux a -t "Drehmal"
```

```sh
stop
[!!!] [start.sh] Server crashed or stopped. Restarting in 10 seconds...
Press CTRL + C to stop.^C
^BD
```

```sh
$ rsync -avP --exclude='DistantHorizons.sqlite' --exclude='lod.*.*.xz' ~/server/d2.2.2/ ~/server/temporal_stasis/d2.2.2_backup
$ cd "~/server/temporal_stasis/restore"
$ git pull
$ cd ..
$ ./sync_claims.sh "~/server/d2.2.2/2.2.2"
$ ./world_restore.sh "~/server/d2.2.2/2.2.2"
$ micro "~/server/d2.2.2/server.properties"
<Change port to 25568>
$ tmux a -t "Drehmal"
```

```sh
$ ./start.sh
function stasis:restore
<Check that everything looks good>
stop
[!!!] [start.sh] Server crashed or stopped. Restarting in 10 seconds...
Press CTRL + C to stop.^C
^BD
```

```sh
$ micro "~/server/d2.2.2/server.properties"
<Change port to 25565>
$ tmux a -t "Drehmal"
```

```sh
$ ./start.sh
```

## Advanced & Troubleshooting

### Can I fly around in the test server to check integrity, but not unlock any advancements e.g. from exploration?
You can make a backup of your player data file (`2.2.2/playerdata/<uuid>.dat`). After you're done, move the backup back to the `playerdata` folder.

### I made a mistake and now the world folder is corrupted!
Simply restore it from the backup you created at the start. Command (if file structure never changed):
```sh
rsync -avP ~/server/temporal_stasis/d2.2.2_backup/ ~/server/d2.2.2/
```

### I forgot to make a backup
To recover the world folder (`2.2.2/`), run `git branch` then `git checkout <latest branch name>` in the world folder.

To recover the server folder (`d2.2.2/`), use https://github.com/GT-Drehmal/d2.2.2