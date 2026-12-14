FROM --platform=linux/amd64 eclipse-temurin:25.0.5.1_2-jdk-noble AS build

WORKDIR /src
COPY SimpleHttpServer.java .
RUN javac SimpleHttpServer.java

FROM scratch
COPY --from=build /src/SimpleHttpServer.class /usr/src/SimpleHttpServer.class
