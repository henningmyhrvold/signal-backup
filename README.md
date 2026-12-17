# signal-backup

Backs up Signal Desktop on Debian 13 to a `.tar.gz` that can be restored on any
Debian machine.

Signal encrypts its database key with a password from the machine's keyring, so
a plain copy of the folder is useless elsewhere. This script puts the decrypted
key in the archived `config.json`. Your Signal folder is not modified.

## Back up

Quit Signal (File > Quit), then run this in a terminal in the same desktop session:

```sh
./signal-backup                      # ./signal-backup-DATE.tar.gz
./signal-backup /path/to/name.tar.gz
```

There is nothing to install. The keyring may ask for its password. The key is
checked against the database before anything is archived.

The Signal folder is found automatically for the Debian package and for Flatpak;
use `--source DIR` for any other location. KWallet is not supported.

**The archive contains the decrypted key: anyone who has it can read your
messages.** Store it somewhere encrypted, or encrypt it:

```sh
gpg -c signal-backup-DATE.tar.gz     # then delete the unencrypted file
```

## Restore

Install Signal, make sure it is not running, then:

```sh
mkdir -p ~/.config
mv ~/.config/Signal ~/.config/Signal.old    # only if it exists
tar -xzf signal-backup-DATE.tar.gz -C ~/.config
```

For Flatpak, use `~/.var/app/org.signal.Signal/config` instead of `~/.config`.

Signal encrypts the key with the new machine's keyring when it starts. If there
is no keyring, it leaves the key in plain text.

The backup is the same linked device as the original, so do not use both copies.
Once you start the restored one, stop using the old one.
