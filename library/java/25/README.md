# Java 25

This entry packages a headless Temurin Java 25 runtime for Unikraft's ELF
loader, with a small HTTP server as the default application. It is built for
x86_64. The runtime includes the Java SE modules, `jdk.httpserver` and
`jdk.crypto.ec`.

## Run the published image

After the runtime is published, run it with:

```console
kraft run --rm -M 1024M -p 8080:8080 --plat qemu --arch x86_64 unikraft.org/java:25
```

## Build and run locally

From this directory, build and run with:

```console
kraft build --plat qemu --arch x86_64
kraft run --rm -M 1024M -p 8080:8080 --plat qemu --arch x86_64 .
```

From another terminal, run `curl --fail http://localhost:8080/`. The server
returns `Hello, World!`.

Use at least 512 MiB of memory (`-M 512M`). With 256 MiB, the runtime crashes at
boot.

See [httpserver-java25](../../../examples/httpserver-java25/) for an example
that uses this runtime with an application root filesystem.
