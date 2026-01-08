# putsieve.sh

Upload a Sieve script via ManageSieve and `expect`.

Pairs nicely with [Stalwart](https://github.com/stalwartlabs/stalwart).

## Usage

Make sure you have `expect` installed:

```shell
apt install expect
dnf install expect
pacman -S expect
apk add expect
```

Then the only required argument is what file to upload.  `putsieve.sh` will prompt for everything else it needs:

```shell
putsieve.sh my_sieve_script.txt
```

That said, it's far nicer to use something like [direnv](https://direnv.net/) or [mise](https://mise.jdx.dev/) to drive all the configuration via environment variables:

```shell
SIEVE_FILENAME=foo.sieve \
    SIEVE_HOSTNAME=mail.yay.wow \
    SIEVE_PORT=4190 \
    SIEVE_USERNAME=foo \
    SIEVE_PASSWORD=hunter2 \
    putsieve.sh
```

