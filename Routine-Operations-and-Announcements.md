## Weekly Restore
**When to do this:** Weekly at Sunday 0:00 AM Eastern Time

**How to do this:** See [Restore: Step‐by‐Step Guide](https://github.com/GT-Drehmal/drehmal-temporal-stasis/wiki/Restore:-Step‐by‐Step-Guide).

### Announcement Templates
**24 Hour Notice**
> Get the timestamp from https://hammertime.cyou or using the [Vencord](https://vencord.dev) plugin.
```
🔔 <@&1236150062883672115> **__Notice from avSYS__**: The next *restore* is estimated to be <TIMESTAMP>. Use the Runic Hourglass <:runic_hourglass:1376651138249527477> to ensure the integrity of personal and Avsohmic properties. The avSYS remote recipe lookup system may be accessed with the command `/trigger sts_tg_menu`.
-# ↳ Learn more about the stasis system: <#1384211535395688469>
```

**Restore Complete Notice**
```
<:runic_hourglass:1376651138249527477> Restore has been completed. Enjoy your fresh new world!
```

## Rollback (Scoreboard Only)
**When to do this:** An `@Admin` ping is sent by the server indicating a scoreboard corruption.

_Minecraft stores all scoreboard data in a single NBT-structured file, `data/scoreboard.dat`. For unknown reasons, if the server had crashed unexpectedly due to power cycling or a JVM crash, then this file may be completely wiped._
_The Drehmal datapack that our server uses includes a naive health check, which sends a warning if any tower other than Mt. Yavhlix does not appear unlocked in the scoreboard._
_The built-in scoreboard wipe detection is also modified to use `/say` instead of `/tellraw` and ping `@Admin` upon being triggered._

**How to do this**
> First, check if a full rollback is actually needed.

In the world directory (`2.2.2/`), run `ls -1sh data/scoreboard.dat` and confirm its file size.
A healthy scoreboard file should be around 5,900,000 bytes or 5.9 MB.
If it is orders of magnitude smaller than that, then a rollback is necessary.

> Then, find a healthy scoreboard snapshot to reset to.

If there is a recent server crash, then the last snapshot before the crash is likely usable. Use `git branch` in the world directory to get its branch name. Snapshot branches follow the naming pattern `u8rw/<timestamp>`.
Otherwise, you will want to use `git-worktree` and `git-sparse-checkout` to check each recent snapshot and find one that contains a usable `scoreboard.dat`.

> Once a healthy snapshot is found, perform the following steps.

1. Stop the server
2. In the world directory (`2.2.2/`), run
```bash
git restore --source=<branch> --worktree data/scoreboard.dat
```
3. Start the server and observe if any more ping is issued.

### Additional Notes
- If the scoreboard is completely wiped, then **forceload** data will likely be wiped as well. Double check the file size of `chunks.dat` and if needed, restore this file using the same techniques as above.
- If *NO* rollback is necessary but the server is still complaining about corruption, it is likely a scoreboard desync of some sorts. Look at the scoreboard value reported and fix the underlying problem.

## Rollback (Full Server)
**When to do this**
- The server is completely and irrevocably corrupted for any reason,
- Outstanding grief behavior that should be undone,
- Any other incidents for which the damage cannot be properly estimated, and a rollback is deemed favorable.

**How to do this**
> If you _don't_ have access to the server machine:
1. Let online players know that a rollback is underway.
2. Run `/console backup list` and find the ideal snapshot timestamp.
3. Ping an admin with access with the timestamp to perform the following steps.

> If you _have_ access to the server machine:
1. Stop the server, don't forget to `Ctrl-C`
2. Go to the world directory. For Drehmal 2.2.2, this is `/home/server/server/d2.2.2/2.2.2/`
3. Do `git branch` to list all snapshots
4. Do `git checkout <branch_name>` with the chosen branch
5. Start the server.
6. Join the server to check that the incident is recovered, and that nothing is broken.
7. Send an announcement to inform people about the rollback. Optional template below:
```
@everyone The server has been reset to a backup around [time] ago ([optional timestamp]). As a reminder of the #rules, [nature of the incident]. If you have any questions or concerns and would like to speak with an admin privately, please contact us using the #mod-mail channel or the @[DM 4 Help] Runic Bot#4959.
```
### Additional Notes
- Do *NOT* use the fastback mod's own `backup restore` command. This command creates a *copy* of the entire world repository in a folder in `/tmp`, which is an in-RAM file system.
  - If you had to use this command for any reason (e.g. to check multiple snapshots and find a usable one), **delete the restored folder before restarting the server**, as leaving it there drastically increases the odds of crashes due to OOM.