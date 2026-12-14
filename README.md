# texzel-updates: the release tool for Texzel

`texzel-release` builds and signs the update repository that Texzel programs check before they install an update. It is for the person who publishes releases, and for anyone who runs their own Texzel and wants their own signed feed.

Texzel has a recorder, a phone app, a desktop tray, a server and a model stack. Each one used to trust whatever sat on its own release page. This tool writes one signed list of every release in the format of The Update Framework (TUF), so a client can prove that a file came from the project, that it is the newest list, and that nobody held back a fix.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/signing-dark.png">
    <img src="docs/img/signing-light.png" alt="The four TUF roles (root, targets, snapshot, timestamp) with their keys and lifetimes, and the five checks an install makes in order. An install refuses a root with one of two signatures, a targets version that went back, a flipped bit in a file and an expired list." width="90%">
  </picture>
</p>

## Highlights

* Four TUF roles: root (2 of 3 keys), targets, snapshot and timestamp, all Ed25519. The tests build a repository with all four and check it with `tuf.ngclient`, the reference Python client.
* Private keys are age encrypted files. They are decrypted in memory for one command and never written back in clear.
* `add` refuses a release whose file does not download yet from its public address. Files go up first, then the signed list.
* The timestamp lives 7 days. The tests show a client failing with "expired" 8 days after the last refresh, and passing at 6 days.
* A client refuses a root with one of two signatures, a targets version that went backwards, and a target file with one flipped bit.
* `revoke-list` publishes the official revocation list inside the signed list, so the nightly refresh keeps it fresh and nobody signs it again.
* `delegate-extensions` keeps the Texzel extension keys in a delegated role of the signed list, with one or two keys so a key can be rotated.
* One `bundle` command packs the metadata and the files into a tar for a machine with no network.
* The signed output is a folder of static files. Any web server, Git host or file mirror can serve it.

## Quick start

You need Python 3.11 or newer and [uv](https://docs.astral.sh/uv/). The package is not on PyPI yet, so install it from the release tag.

```
uv tool install "git+https://github.com/Texzel/texzel-updates@v0.2.0"
```

The commands below make a throwaway repository in a scratch folder. Every key in it is for the demo. The passphrase comes from an environment variable here so the example runs without prompts. Normally you type it.

```
export TEXZEL_UPDATES_PASSPHRASE="throwaway demo passphrase"
mkdir -p demo/keys && cd demo
texzel-release keygen keys/root-a keys/root-b keys/root-c keys/targets keys/online
```

```
keys/root-a.key.age  key id 07d44f600da4a7cba0e17eeef845fff8713f14bed79d641432f7280d295cd985
keys/root-b.key.age  key id 4c34386cc7215692febaf94aa03ef436215eb328522b0304645d434413332595
keys/root-c.key.age  key id 68a3c4ab89bbba74957ee0e1eb3333ac4c6ee7424393c6a2670d8aac3249c010
keys/targets.key.age  key id c128e2870a226809964f4334ff229f108e2206c23f7e6c1d35a579c4724a4b9f
keys/online.key.age  key id 07daab88755f4abf4dd349b9e108a6bef5a420b36e3f49fbead85fc2c00cbe99
```

Make the repository. Only one root key signs here, so the root waits for a second signature.

```
texzel-release init --repo repo \
  --root-pub keys/root-a.pub.json --root-pub keys/root-b.pub.json --root-pub keys/root-c.pub.json \
  --targets-pub keys/targets.pub.json --online-pub keys/online.pub.json \
  --key keys/root-a.key.age --key keys/targets.key.age --key keys/online.key.age
```

```
created repo: targets, snapshot and timestamp are signed.
root version 1 has 1 of 2 signatures and waits in pending/root.json. Run sign with another root key.
```

```
texzel-release sign --repo repo --key keys/root-b.key.age
```

```
root version 1 is signed by enough keys and is live.
```

Release a file. `stage` copies it into `repo/targets/` under its hash name. Serve that folder, then `add` fetches the file back and refuses if it is not there.

```
echo "firmware image" > texzel-fw-4.1.0.bin
texzel-release stage --repo repo --part fw --board cv1 --version 4.1.0 --channel stable \
  --commit 0123456789abcdef0123456789abcdef01234567 --security --floor 4.1.0 \
  --requires proto=1 --requires 'server_api=>=1.2' texzel-fw-4.1.0.bin
python3 -m http.server 8765 -d repo &
```

```
repo/targets/fw/cv1/stable/c39ec4dbbcf8c1898f0ed7bb51117f5e71ae4531cabe86156e7d7f2a01c394e8.texzel-fw-4.1.0.bin
```

Run `add` with the same options as `stage`, plus where `targets/` is served and the targets key. The first run points at a port with no server, to show the refusal.

```
texzel-release add --repo repo --target-base-url http://127.0.0.1:9/targets --key keys/targets.key.age \
  --part fw --board cv1 --version 4.1.0 --channel stable --commit 0123456789abcdef0123456789abcdef01234567 \
  --security --floor 4.1.0 --requires proto=1 --requires 'server_api=>=1.2' texzel-fw-4.1.0.bin
```

```
error: http://127.0.0.1:9/targets/fw/cv1/stable/c39ec4db...texzel-fw-4.1.0.bin does not download yet (<urlopen error [Errno 111] Connection refused>). Upload the file first, then run add again.
```

With the right address it lists the release. Then `refresh` signs the snapshot and the timestamp, and `verify` checks the whole folder like a client.

```
texzel-release add --repo repo --target-base-url http://127.0.0.1:8765/targets --key keys/targets.key.age \
  --part fw --board cv1 --version 4.1.0 --channel stable --commit 0123456789abcdef0123456789abcdef01234567 \
  --security --floor 4.1.0 --requires proto=1 --requires 'server_api=>=1.2' texzel-fw-4.1.0.bin
texzel-release refresh --repo repo --key keys/online.key.age
texzel-release verify --repo repo
texzel-release status --repo repo
```

```
checked http://127.0.0.1:8765/targets/fw/cv1/stable/c39ec4db...texzel-fw-4.1.0.bin: it downloads and matches. Release added to targets.json. Run refresh next.
snapshot version 2 and timestamp version 2 signed.
verified: root version 1, 1 targets download and match.
root       version 1    expires 2027-12-10T22:46:09+00:00  365.0 days left
targets    version 2    expires 2027-03-10T22:46:20+00:00  90.0 days left
snapshot   version 2    expires 2027-01-09T22:46:23+00:00  30.0 days left
timestamp  version 2    expires 2026-12-17T22:46:23+00:00  7.0 days left
  fw/cv1/stable/texzel-fw-4.1.0.bin  4.1.0 (stable)
```

Last, the offline bundle. Stop the demo server with `kill %1`.

```
texzel-release bundle --repo repo texzel-updates.tar
```

```
wrote texzel-updates.tar with 7 files.
```

## How it works

TUF splits trust into roles that use different keys, so one stolen key cannot ship a bad update. Texzel uses the four standard roles.

| Role | What it signs | Key | Expires |
|---|---|---|---|
| root | which keys hold each role | 3 keys, 2 must sign, offline | 365 days |
| targets | every release: path, hash, size and the Texzel fields | 1 key plus a spare, offline | 90 days |
| snapshot | which version of targets is current | online key | 30 days |
| timestamp | which snapshot is current, re-signed daily | the same online key | 7 days |

A client holds a copy of `root.json` that shipped with it. It follows later root versions by itself, then reads the timestamp, the snapshot and the targets, and downloads a file only if the hash and size match. Version numbers stop a rollback to an older signed list. The short timestamp expiry stops a freeze, where a mirror keeps showing an old list so a client never learns of a fix.

```mermaid
flowchart LR
    S[stage: copy file to targets/] --> U[upload the output folder]
    U --> A[add: file must download, then sign targets.json]
    A --> R[refresh: sign snapshot and timestamp]
    R --> P[publish the folder to the mirrors]
    P --> C[clients check with TUF]
```

The files go up first, and the signed list that names them goes up last. So clients never see a release that they cannot download.

## Documentation

| Page | What is in it |
|---|---|
| [Commands, keys and settings](docs/commands.md) | Every command, the fields of a release, the output folder, keys and settings |
| [Extension keys and the revocation list](docs/extensions.md) | How extension keys and revoked extensions get into the signed list |
| [Daily refresh on a server](docs/daily-refresh.md) | How to sign the timestamp again every day with systemd |
| [Failures, limits and speed](docs/limits.md) | What happens when something fails, what the tool does not do, and how fast it is |
| [Key ceremony](docs/key-ceremony.md) | How to make the root keys offline, step by step |

## Where it fits in Texzel

Texzel is a recorder, an app, a tray program, a server and a speech stack on a GPU machine. This tool is the publisher's side of its update system. It also works alone, because the output folder is a plain TUF repository and any TUF client reads it.

| Repository | What it does here |
|---|---|
| texzel-updates (this one) | Makes and signs the repository |
| [texzel-updater](https://github.com/Texzel/texzel-updater) | The signed repository that this tool writes for Texzel itself |
| [texzel-ext](https://github.com/Texzel/texzel-ext) | The extension SDK. Reads the extension keys and the revocation list from it |
| texzel (server) | Mirrors it and installs server updates after checking it (coming soon) |
| [texzel-tray](https://github.com/Texzel/texzel-tray), [texzel-app](https://github.com/Texzel/texzel-app) | Check releases against it |
| [texzel-ms](https://github.com/Texzel/texzel-ms) | The speech stack. Its `stack update` checks the signed commit of a release |

## Development

```
uv run pytest -q
bash tools/ci.sh
```

The tests of `delegate-extensions` and `revoke-list` read the result back with texzel-ext's `tufkeys` module. They look for the sibling checkout `../texzel-ext/src` (or the folder in `TEXZEL_EXT_SRC`) and skip those tests when it is not there (in CI they fail instead). They load only `tufkeys` (and its `signing` and `revokedlist` modules), so texzel-ext and its other dependencies are not installed. The one extra development dependency is `httpx`, which `tufkeys` imports. The revoke-list tests make their extension key with texzel-ext's `keygen` in a temporary folder.

`tools/ci.sh` runs the tests, the scrub check, a build of the wheel, a clean install and a start of the command line. The scrub check fails on secrets, home paths, private host names and personal data in tracked files. All keys in the tests are made in memory for the test and are thrown away.

## Versioning, licence, credits, contributing

Versions follow SemVer and the `v*` tag. A change to the folder layout or to the custom fields is breaking, because every client reads them. See `CHANGELOG.md`.

Apache License 2.0. See `LICENSE`, `NOTICE` and `CREDITS.md`. Built on python-tuf, securesystemslib and pyrage. The name Texzel and its logo are not open licensed (see `TRADEMARKS.md`).

Contributions are welcome. Read `CONTRIBUTING.md` first. Each contributor signs `CLA.md` once.
