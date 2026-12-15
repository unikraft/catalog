# Java 25 HTTP server using the base runtime

This example packages a Temurin Java 25 runtime and a simple HTTP server in its
root filesystem. It uses the catalog's `base:latest` runtime, which must be
built with `CONFIG_LIBPOSIX_PROCESS_SIGNAL` and `CONFIG_LIBPOSIX_PROCESS_BRK`.

From this directory, build and run on x86_64 with QEMU:

```console
kraft build --plat qemu --arch x86_64
kraft run --rm -M 1024M -p 8080:8080 --plat qemu --arch x86_64 .
```

From another terminal, run:

```console
curl --fail http://localhost:8080/
```

The server returns `Hello, World!`.

See [the Java 25 runtime](../../library/java/25/) for the version packaged as
a reusable runtime image.
