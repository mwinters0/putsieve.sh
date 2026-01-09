# putsieve.sh

Upload a Sieve script via ManageSieve and `expect`.

Pairs nicely with [Stalwart](https://github.com/stalwartlabs/stalwart).  GitOps your email filters.

## Interactive Usage

Install the dependencies:

```shell
apt install bash expect openssl dos2unix coreutils
dnf install bash expect openssl dos2unix coreutils
pacman -S   bash expect openssl dos2unix coreutils
apk add     bash expect openssl dos2unix coreutils
```

Then just specify the filename to upload and `putsieve.sh` will prompt for everything else:

```shell
putsieve.sh my_sieve_script.txt
```

The script will be named `my_sieve_script` on the server and will be set to active.

### Recommended usage
It's far nicer to drive all the configuration via environment variables:

```shell
SIEVE_FILENAME=foo.sieve \
    SIEVE_HOSTNAME=mail.yay.wow \
    SIEVE_PORT=4190 \
    SIEVE_USERNAME=foo \
    SIEVE_PASSWORD=$(op read "op://Private/abcefg/password") \
    putsieve.sh
```

