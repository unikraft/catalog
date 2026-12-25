FROM golang:1.25.12-alpine AS build

WORKDIR /src
ADD --checksum=sha256:e52606786923a346de676ae238889a79f55df61680f492ee5e2b1353b58418b5 \
    https://github.com/nats-io/nats-server/archive/refs/tags/v2.14.5.tar.gz /src.tar.gz

RUN tar -xzf /src.tar.gz --strip-components=1 && \
    CGO_ENABLED=0 go build -trimpath -buildmode=pie -ldflags "-s -w" \
      -o /usr/bin/nats-server .

FROM nats:2.14.5-alpine AS conf

FROM scratch

COPY --from=build /lib/ld-musl-x86_64.so.1 /lib/ld-musl-x86_64.so.1
COPY --from=build /usr/bin/nats-server /usr/bin/nats-server
COPY --from=conf /etc/nats/nats-server.conf /etc/nats-server.conf
