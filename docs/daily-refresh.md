# Daily refresh on a server

The timestamp lives 7 days, so a machine that is always on must sign it again every day. Only the online key lives there, and that key cannot add a release. It can only re-sign the snapshot and the timestamp. A thief who takes it can hold clients on an older list until `targets.json` expires (90 days), and root can replace the key before that.

The unit files are in `deploy/`. Nothing here is installed by the tool. To install them, as the user that will own the key:

```
mkdir -p ~/.config/systemd/user ~/.config/texzel-updates
cp deploy/texzel-updates-refresh.service deploy/texzel-updates-refresh.timer ~/.config/systemd/user/
cp online.key.age ~/.config/texzel-updates/
printf '%s' 'THE PASSPHRASE' > ~/.config/texzel-updates/online.passphrase
chmod 600 ~/.config/texzel-updates/online.passphrase
```

Write `~/.config/texzel-updates/config.toml` with `repo` set to the output folder, a clone of the published repository. Install the tool for that user with `uv tool install`. Then:

```
systemctl --user daemon-reload
systemctl --user enable --now texzel-updates-refresh.timer
loginctl enable-linger "$USER"
systemctl --user list-timers texzel-updates-refresh.timer
```

The passphrase file is a plain file on that machine. Anyone who can read it can use the online key, but cannot add a release. Keep the file mode at 600. `systemd-creds encrypt` can seal it to the machine, with `LoadCredentialEncrypted` in the unit instead of `LoadCredential`.

The service only refreshes. To publish, add an `ExecStartPost` script that commits `metadata/` and pushes it to the mirrors. The unit has a commented line for it. Before each run, pull the folder, so it signs over the newest `targets.json` from the release machine.

If the timer fails, `systemctl --user status texzel-updates-refresh.service` shows the error. The most common one is expired targets. Run `renew --role targets` on the release machine.
