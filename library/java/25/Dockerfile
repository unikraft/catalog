FROM --platform=linux/amd64 eclipse-temurin:25.0.5.1_2-jdk-noble AS build

WORKDIR /src
COPY SimpleHttpServer.java .
RUN javac -d /rootfs/usr/src SimpleHttpServer.java

# Keep the Java and loader paths the same when generating the cache and at boot.
RUN set -eux; \
    jlink --add-modules java.se,jdk.httpserver,jdk.crypto.ec \
        --strip-debug --no-header-files --no-man-pages \
        --output /rootfs/opt/java; \
    for lib in libc.so.6 libm.so.6 libstdc++.so.6 libgcc_s.so.1 libz.so.1 \
        libpthread.so.0 libdl.so.2 librt.so.1; do \
        install -D "/lib/x86_64-linux-gnu/$lib" "/rootfs/lib/x86_64-linux-gnu/$lib"; \
    done; \
    install -D /lib64/ld-linux-x86-64.so.2 /rootfs/lib64/ld-linux-x86-64.so.2; \
    install -Dm644 /etc/ssl/certs/ca-certificates.crt /rootfs/etc/ssl/certs/ca-certificates.crt; \
    install -Dm644 /usr/share/zoneinfo/Etc/UTC /rootfs/etc/localtime; \
    install -d -m 1777 /rootfs/tmp; \
    printf '%s\n' /opt/java/lib /opt/java/lib/server > /rootfs/etc/ld.so.conf; \
    ldconfig -r /rootfs

FROM scratch
COPY --from=build /rootfs/ /
