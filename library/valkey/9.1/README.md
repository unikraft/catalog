# Valkey 9.1

This directory contains the definition for the `unikraft.org/valkey:9.1` image starting a Valkey instance.

To run this image, [install Unikraft's companion command-line toolchain `kraft`](https://unikraft.org/docs/cli) and then you can run:

```console
kraft run -M 512M -p 6379:6379 unikraft.org/valkey:9.1
```

Query the server using `valkey-cli` (or `redis-cli`) with a set of commands such as below:

```console
$ valkey-cli -h localhost
localhost:6379> ping
PONG
localhost:6379> set a 1
OK
localhost:6379> get a
"1"
```

## Limitations

Data is kept in memory only and is lost when the instance stops.
Background saves (`BGSAVE`) need `fork()`, which is not supported, so `valkey.conf` disables automatic snapshots with `save ""`.

## See also

- [How to run unikernels locally in Unikraft's Documentation](https://unikraft.org/docs/cli/running).
