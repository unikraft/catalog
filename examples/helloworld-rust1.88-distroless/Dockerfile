FROM rust:1.88.0-trixie AS build

WORKDIR /src

COPY ./helloworld.rs /src/helloworld.rs

RUN set -xe; \
    rustc -o /helloworld /src/helloworld.rs

FROM gcr.io/distroless/cc-debian13@sha256:d3060f1f46d2e4b2e11b5dfc1244df4402ec9f3e3cc2ecca5eae6bd1ee76890a

COPY --from=build /helloworld /helloworld
