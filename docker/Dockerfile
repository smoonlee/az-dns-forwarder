FROM alpine:3.25.1

LABEL com.azure.containerizationassist.createdby="containerization-assist"

RUN apk add --no-cache bind bind-tools libcap-setcap \
    && setcap cap_net_bind_service=ep /usr/sbin/named \
    && rm /etc/bind/rndc.key \
    && adduser -D -H -u 10001 -G named forwarder \
    && mkdir -p /var/cache/bind /run/named \
    && chown forwarder:named /var/cache/bind /run/named

COPY named.conf /etc/bind/named.conf

WORKDIR /var/cache/bind
USER 10001
RUN named-checkconf /etc/bind/named.conf

EXPOSE 53/udp 53/tcp

HEALTHCHECK --interval=30s --timeout=5s --start-period=5s \
    CMD dig @127.0.0.1 hostname.bind CH TXT +short +tries=1 +time=2 | grep -Fx '"az-dns-forwarder"' || exit 1

ENTRYPOINT ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf"]
