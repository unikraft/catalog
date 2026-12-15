# Java 25 HTTP server using the Java runtime

This example adds a compiled HTTP server to the
[Java 25 runtime](../../library/java/25/). The `unikraft.org/java:25` image
must be available locally or published in the Unikraft registry before building.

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
