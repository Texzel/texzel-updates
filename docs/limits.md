# Failures, limits and speed

## Behaviour on failure and limits

* A command that cannot finish prints `error:` and exits with code 1. A failed `init` can leave files behind. Delete the output folder and run it again.
* `add` fails if the address is unreachable, returns an error, or serves other bytes than the file you give.
* `refresh` fails if `targets.json` has expired or is not signed by a key that root trusts.
* `bundle` fails if the metadata has expired, a listed file is missing from `targets/`, or the folder does not verify.
* A root version waits in `pending/` until both its own keys and the keys of the root before it have signed enough. A key that is not a root key is refused.
* The only delegated role is `extensions-verified`. It holds the Texzel extension keys and, once `revoke-list` ran, one target: `ext/revoked.yaml`.
* The tool does not publish. It does not upload files, push to a Git host or send anything over the network except the check in `add`.
* The tool does not install anything on a client. The server, the app, the tray and the speech stack each check the repository in their own code.

## Performance

With Python 3.13 on a laptop, the tests run in about 30 seconds. Most of that time goes to age, which needs 1 to 1.5 seconds to make or open one key file. Signing and verifying a small repository take well under a second.
