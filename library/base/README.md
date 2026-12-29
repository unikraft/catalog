# Base runtime

This directory defines the `unikraft.org/base:latest` image for QEMU and
Firecracker. It uses an ELF loader to run Linux binaries on Unikraft.

The `-base` examples, such as the
[Java 25 HTTP server](../../examples/httpserver-java25-base/), use this image
by setting `runtime: base:latest` in their Kraftfiles.

## Requirements

Building this runtime requires `kraft` v0.12.15 or newer. Run `kraft version`
to check your installed version.

The [Kraftfile](Kraftfile) lists `app-elfloader` as a library. Older versions of
`kraft` download it to `.unikraft/apps/` but look for it in `.unikraft/libs/`.

```text
could not complete build: cannot determine library "app-elfloader" path without component source
```
