# Extension keys and the revocation list

## Extension keys

A Texzel server checks Verified extensions and `revoked.yaml` against minisign keys (minisign is a small tool that signs files). The signed list carries those keys, so a key can change without a new server release. They sit in `targets.json` as one delegated role, `extensions-verified` (threshold 1, paths `ext/*`). Each key is an Ed25519 TUF key with an extra `minisign_id` field: the minisign key id, 16 hex characters, as `texzel ext keygen` prints it. texzel-ext (`tufkeys.keys_from_targets` and `fetch_keys`) reads the role back into minisign public key lines.

`delegate-extensions` changes the role and signs `targets.json` with the targets key. It reads the minisign public key files (`.pub`) that `texzel ext keygen` writes, and never touches a secret minisign key.

| Option | Meaning |
|---|---|
| `--add PUB` | Lists the key in this minisign public key file. Repeat for two keys. |
| `--remove KEYID` | Takes out the key with this minisign key id. Repeat to remove more. |
| `--replace` | Lists only the `--add` keys and drops the others. |
| `--key K` | The targets key file. |

The role always holds one or two keys. The command refuses a change that would leave it empty or give it three, and it refuses a key id that is already listed with another key. A change that leaves the role as it is writes nothing and does not raise the version. Like `add`, it stops after `targets.json` and asks for `refresh`, so the publish order is the same: upload, then sign targets, then refresh, then publish.

Rotate a key in three signed versions, with `refresh` and a publish after each:

```
texzel-release delegate-extensions --key keys/targets.key.age --add old.pub
texzel-release delegate-extensions --key keys/targets.key.age --add new.pub
texzel-release delegate-extensions --key keys/targets.key.age --remove 4F2A9C07B13D58E6
```

The first line starts the role, the second lists both keys so that either one verifies, and the third drops the old one once the new key signs everything. `status` shows the listed key ids. `renew --role targets` keeps the role. A targets key that is lost is replaced through `rotate` and root, and `renew --role targets` with the new targets key signs the role again.

## The revocation list

The official list of revoked extension versions travels inside this signed list, as the target `ext/revoked.yaml` of the delegated role `extensions-verified`. The role's keys are the Texzel extension keys (see "Extension keys").

* Nobody and no extra job signs the list again to keep it fresh. The role metadata lists the file's hash. The snapshot lists the role metadata, and the nightly `refresh` (the online key) signs a new snapshot and timestamp. A client that checks the chain with `tuf.ngclient` refuses a frozen or replayed list. texzel-ext reads it with `tufkeys.fetch_revoked`: a chain that is expired or replayed gives a "could not confirm the latest list" status, never a stop of installed extensions.
* Changing the list (adding a revocation) needs the Texzel extension key, because the role metadata is signed with it. The online key cannot do that.

```
texzel-release revoke-list --file revoked.yaml --key keys/texzel-ext.key
texzel-release refresh --key keys/online.key.age
```

| Option | Meaning |
|---|---|
| `--file F` | The list. It has `version` (a whole number, higher than the published one), `revoked` (entries with `id` and a 64 character `sha256`), and optionally `signed` and `expires`. texzel-ext writes it with `index.new_revoked(entries, version=, now=, days=None)`. |
| `--key K` | The Texzel extension key: the minisign secret key file that `texzel ext keygen` writes (its passphrase comes from the same places as every key passphrase), or an age encrypted TUF key ending in `.key.age`. It must be a key of the role. |
| `--role-days N` | How long the role metadata is valid (default 730). This is not the list's freshness, which the timestamp gives, but a client refuses a role that ran out, so renew it with `revoke-list` before then. |

* `expires` is optional in the list here. When it is there it must be in the future and at most 90 days after `signed` (or now). A list that texzel-ext would refuse is refused before it is signed.
* The same text again changes nothing. A list with a `version` that is not higher than the published one is refused, so the list never goes back.
* The file is written to `targets/ext/<sha256>.revoked.yaml`. Upload it before the metadata, as for a release.
* After a key rotation (`delegate-extensions --remove`), the role metadata is signed by a key that is gone. `refresh` still lists the role (a client refuses a snapshot that drops a role) and prints a warning. Run `revoke-list` again with the new key and a higher `version`.
* `verify` and `bundle` include `ext/revoked.yaml`. `status` shows the role's expiry and the list version.
