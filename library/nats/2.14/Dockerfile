FROM golang:1.27.5-alpine AS build

WORKDIR /src
ADD --checksum=sha256:22b067f4e6a18d2050260d7d8776cd0762d3d3db0efd5cbd1e6a640040ae0e1a \
    https://github.com/nats-io/nats-server/archive/refs/tags/v2.14.11.tar.gz /src.tar.gz

RUN tar -xzf /src.tar.gz --strip-components=1 && \
    CGO_ENABLED=0 go build -trimpath -buildmode=pie -ldflags "-s -w" \
      -o /usr/bin/nats-server .

FROM scratch

COPY --from=build /lib/ld-musl-x86_64.so.1 /lib/ld-musl-x86_64.so.1
COPY --from=build /usr/bin/nats-server /usr/bin/nats-server
