# Base runtime for Hyperlight

This directory defines the `unikraft.org/base:latest` image for Hyperlight.
It uses an ELF loader to run Linux binaries on Unikraft.

The [C HTTP server](../../examples/hyperlight/httpserver-gcc13.2/) uses this
image by setting `runtime: base:latest` in its Kraftfile.

## Requirements

Building this runtime requires `kraft` v0.12.15 or newer. Run `kraft version`
to check your installed version.

The [Kraftfile](Kraftfile) lists `app-elfloader` as a library. Older versions of
`kraft` download it to `.unikraft/apps/` but look for it in `.unikraft/libs/`.

```text
could not complete build: cannot determine library "app-elfloader" path without component source
```
