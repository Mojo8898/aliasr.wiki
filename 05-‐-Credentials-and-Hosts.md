Credentials and hosts are shared **two ways** with both [Exegol-history](https://github.com/ThePorgs/Exegol-history) and [NetExec](https://github.com/Pennyw0rth/NetExec), and are managed from a single in-app menu.

## Exegol-history

Credentials are stored in an Exegol-history SQLite database (default `~/.exegol_history/exh.db`), so they're shared with Exegol. Point `[creds].db` elsewhere, or override it with `ALIASR_CREDS_DB`, to use a different file.

### Current credential

Building a command records the credential you used as Exegol-history's *current credential* - the `USER`/`PASSWORD`/`NT_HASH`/`DOMAIN` exports in its `profile.sh` buffer. On the next build aliasr defaults the credential fields to whatever is set there, so the cred follows you across runs and syncs both ways with Exegol. The profile path is auto-detected from `~/.exegol_history/config.toml`; override it with `[creds].profile` or the `ALIASR_PROFILE` env var.

Writing `profile.sh` cannot change the environment of the shell already running aliasr - a process can't mutate its parent's env. It takes effect the next time a shell sources the profile: a new shell, or an `exec zsh`. Exegol's own `exh` wrapper does this with `exegol-history "$@" && exec zsh`; to get the same live refresh for aliasr, wrap its launch the same way in your shell rc:

```zsh
function a { aliasr "$@" && exec zsh }
```

> [!NOTE]
> This is optional - the current-credential default works regardless, because aliasr reads it from the `profile.sh` file (a single shared location), not from the environment of whichever pane launched it.

### Hosts

Host globals are shared with Exegol-history the same way. On a build that uses them, aliasr upserts the values into Exegol's shared `hosts` table (in `exh.db`) and sets the matching `profile.sh` variables:

| aliasr global | Exegol `hosts` row     | profile.sh var(s)  |
| ------------- | ---------------------- | ------------------ |
| `ip`          | target row `ip`        | `IP`, `TARGET`     |
| `fqdn`        | target row `hostname`  | `DB_HOSTNAME`      |
| `dc_ip`       | DC row `ip` (role=DC)  | `DC_IP`            |
| `dc_fqdn`     | DC row `hostname` (DC) | `DC_HOST`          |

The DC is stored as a separate `hosts` row with `role = "DC"`, which drives Exegol's `DC_IP` / `DC_HOST`. Only the host fields a command actually uses are written, so building against a target leaves the DC pinned - matching Exegol's own set-host behavior. Host writes **upsert** (keyed on `ip` + `hostname`) and never delete, so hosts you added in Exegol are preserved. When Exegol has a host set, aliasr seeds those build fields from it, just like the current credential. (`DOMAIN` is a credential field in Exegol, so it syncs with the credential, not here; `domain_sid` has no Exegol equivalent.)

## NetExec (nxcdb) sync

Aliasr also integrates with NetExec's database. On startup it reads NetExec's current workspace (`~/.nxc/workspaces/<workspace>/*.db`, with the workspace taken from `~/.nxc/nxc.conf`) and pulls every credential and host it finds into the shared store. NetExec records a credential's secret as a plaintext password or an NT hash; hosts become aliasr hosts (short name + domain joined into an FQDN, with `smb.db`'s DC flag becoming `role = "DC"`). NetExec's databases are only ever opened read-only during the pull.

Deletions propagate **back** to NetExec: deleting a NetExec-sourced credential or host from the menu deletes it from every protocol database in the workspace too, keeping the two stores in sync. The `clear creds` / `clear hosts` / `clear all` commands likewise empty NetExec's store by default.

> [!WARNING]
> Set `[nxc].block_bulk_delete = true` to forbid the `clear` commands from touching NetExec. Individual deletions from the menu still propagate, as they're explicit and confirmed.

## The credentials and hosts menu

Open it from the main screen with the `Creds/Hosts` binding (`Ctrl+L` by default). It has two tabs - **Credentials** and **Hosts** - switched with `alt+left` / `alt+right`:

* Add, edit, and delete rows; deleting asks for confirmation first (toggle with `[creds].confirm_delete`).
* The per-column copy keys adapt to the active tab - on Credentials they copy user / password / hash / domain; on Hosts they copy ip / hostname / role.
