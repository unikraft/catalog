# NATS 2.14

### Build

To build and run this image, [install Unikraft's companion command-line toolchain `kraft`](https://unikraft.org/docs/cli) and then you can run:

```console
kraft build --no-cache --no-update --log-type basic --log-level debug --plat qemu --arch x86_64 .
```

### Run

As `root`, create a network interface bridge

```console
kraft net create -n 172.44.0.1/24 virbr0
```

Run as `root`

```console
kraft run --network virbr0 --log-type basic --log-level debug -M 256M .
```

The line `[ERR] Address "0.0.0.0" can not be resolved properly` at boot is harmless, the server still listens on all interfaces.

### Test

Connect to the server using `netcat`:

```console
$ nc -zv 172.44.0.2 4222
Connection to 172.44.0.2 4222 port [tcp/*] succeeded!
```

or query the http server

```console
curl 172.44.0.2:8222
```
