# Valkey 9.1

This example runs [Valkey](https://valkey.io), an open-source in-memory key-value store, as a cache.
It uses the [`valkey:9.1`](../../library/valkey/9.1) runtime and only replaces its configuration file.

## Set Up

To run this example, [install Unikraft's companion command-line toolchain `kraft`](https://unikraft.org/docs/cli), clone this repository and `cd` into this directory.

## Run and Use

Use `kraft` to run the image and start a Unikraft instance:

```bash
kraft run --rm -p 6379:6379 --plat qemu --arch x86_64 -M 512M .
```

If the `--plat` argument is left out, it defaults to `qemu`.
If the `--arch` argument is left out, it defaults to your system's CPU architecture.

Then use `valkey-cli` (or `redis-cli`) to test the connection:

```console
$ valkey-cli set a 1
OK
$ valkey-cli get a
"1"
```

The custom `valkey.conf` limits the memory used for data and evicts the least recently used keys when the limit is reached:

```console
$ valkey-cli config get maxmemory-policy
1) "maxmemory-policy"
2) "allkeys-lru"
```

Data is kept in memory only and is lost when the instance stops.
Background saves need `fork()`, which is not supported, so `valkey.conf` disables them with `save ""`.

## Inspect and Close

To list information about the Unikraft instance, use:

```bash
kraft ps
```

To close the Unikraft instance, close the `kraft` process (e.g., via `Ctrl+c`) or run the command below, using the instance name shown by `kraft ps`:

```bash
kraft rm <instance-name>
```

## `kraft` and `sudo`

Mixing invocations of `kraft` and `sudo` can lead to unexpected behavior.
Read more about how to start `kraft` without `sudo` at [https://unikraft.org/sudoless](https://unikraft.org/sudoless).

## Learn More

- [How to run unikernels locally](https://unikraft.org/docs/cli/running)
- [Building `Dockerfile` Images with `BuildKit`](https://unikraft.org/guides/building-dockerfile-images-with-buildkit)
