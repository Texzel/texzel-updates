# Commands, keys and settings

## Usage

Every command takes `--config`, `--repo`, `--passphrase-file` and `--now`. `--now` signs as if it were another UTC time, like `2026-12-01T00:00:00`. The tests use it to move the clock. Do not use it on a real repository.

| Command | What it does |
|---|---|
| `keygen NAME...` | Makes an Ed25519 key. Writes `NAME.key.age` (encrypted) and `NAME.pub.json` (public). Refuses to overwrite a key. |
| `init` | Creates the repository: root, targets, snapshot, timestamp. A root with too few signatures waits in `pending/`. |
| `sign --key K` | Adds a root signature to the pending root. It goes live when both thresholds are met. |
| `stage FILE` | Copies a release file into `targets/` under its hash name. |
| `add FILE` | Lists a release in `targets.json` after the file downloads from its public address and matches. |
| `renew --role root\|targets` | New version and expiry, same keys. Targets expire after 90 days, root after a year. |
| `rotate --role R --add PUB --remove KEYID` | A new root that swaps a key of a role. Needs 2 root signatures. |
| `delegate-extensions` | Sets the Texzel extension keys (the `extensions-verified` role) in `targets.json` from minisign public key files. See [Extension keys](extensions.md#extension-keys). |
| `revoke-list` | Publishes the revocation list as `ext/revoked.yaml` of the `extensions-verified` role. See [The revocation list](extensions.md#the-revocation-list). |
| `refresh` | Signs snapshot and timestamp with the online key. Refuses if targets have expired. |
| `bundle OUT.tar` | Verifies the folder, then packs the metadata and every listed file. Refuses stale metadata. |
| `verify` | Checks the folder (or `--url`) with `tuf.ngclient`, downloading every target. |
| `status [--json]` | Versions, days left, pending root and the listed releases. |

Exit code 0 means done. Exit code 1 prints `error:` and a reason on stderr.

### The Texzel fields of a target

`add` and `stage` take these fields and write them under `custom.texzel` in `targets.json`.

| Option | Rule |
|---|---|
| `--part` | `fw`, `app`, `tray`, `server`, `ms` or `lib`. Decides the folder: `fw/<board>/<channel>/`, `<part>/<channel>/` or `lib/<name>/`. |
| `--version`, `--channel` | `stable` has no suffix, `beta` needs `-beta.N`, `dev` needs `-dev.N`. The file name must contain the version. |
| `--board`, `--name` | The board of a `fw` target. The library name of a `lib` target. |
| `--security`, `--floor` | A security release needs a floor, the lowest firmware version a recorder may keep. |
| `--requires K=V` | `proto=1`, `server_api=>=1.2`, `relay_app=>=0.3.0`. |
| `--commit` | The git commit of the release tag, in lower case hex. |
| `--released`, `--notes` | The date (default today) and the release notes address. |

A release never changes. Adding the same path with other content, or the same part, board, channel and version under another path, is refused. Publish a new version instead.

## The output folder

The tool writes the repository into a folder of its own, `repo/` by default. That folder is what you publish. It is not part of this tool's Git history, because the timestamp changes every day and would bury the code history under daily commits. Make the output folder a separate Git repository, or a web root, and publish from there.

```
repo/metadata/1.root.json  N.targets.json  N.snapshot.json  timestamp.json
repo/targets/<dir>/<sha256>.<file name>
repo/pending/root.json        a root that still waits for signatures; do not publish this
```

Targets are stored under their hash (consistent snapshots), so an old and a new release can sit side by side on a mirror. Serve `repo/metadata/` and `repo/targets/` under one base address.

## Keys

Every key is Ed25519. A private key is an [age](https://age-encryption.org) file locked with a passphrase, written by `keygen` through pyrage. The standard `age --decrypt` tool opens the same file, so you can reach a key without this tool. The public half sits beside it in `.pub.json`, and its key id is the fingerprint to record.

The passphrase comes from the first of these:

1. `--passphrase-file` or `TEXZEL_UPDATES_PASSPHRASE_FILE`, a file such as a systemd credential.
2. The `TEXZEL_UPDATES_PASSPHRASE` environment variable.
3. A prompt, once for each key file.

Opening a key takes about a second, because age uses a deliberately slow key derivation. `docs/key-ceremony.md` lists the steps to make the keys, store them and test the copies.

## Configuration

Settings come from a TOML file, then environment variables, then flags. A flag wins.

| Setting | TOML key | Environment | Default |
|---|---|---|---|
| Output folder | `repo` | `TEXZEL_UPDATES_REPO` | `repo` |
| Where `targets/` is served | `target_base_url` | `TEXZEL_UPDATES_TARGET_BASE_URL` | none |
| Passphrase file | `passphrase_file` | `TEXZEL_UPDATES_PASSPHRASE_FILE` | none |
| Days each role stays valid | `[expiry_days]` `root`, `targets`, `snapshot`, `timestamp` | none | 365, 90, 30, 7 |
| Settings file | none | `TEXZEL_UPDATES_CONFIG` | none |

```toml
repo = "~/texzel-releases"
target_base_url = "https://updates.example.com/targets"

[expiry_days]
timestamp = 7
```
