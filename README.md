# GodUser APT Repository

Host repository for `goduser` (`gu` / `gudo` / `gudoers`).

## Termux (`aarch64`)

```bash
echo "deb [trusted=yes] https://abdulazizhassenkwt59-eng.github.io/goduser-apt-repo stable main" > $PREFIX/etc/apt/sources.list.d/goduser.list
pkg update && pkg install goduser
```

## Debian / Ubuntu (`arm64`)

```bash
echo "deb [trusted=yes] https://abdulazizhassenkwt59-eng.github.io/goduser-apt-repo stable main" > /etc/apt/sources.list.d/goduser.list
apt update && apt install goduser
```
