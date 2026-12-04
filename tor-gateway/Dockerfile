# Pinned by multi-arch index digest (alpine 3.24.4)
FROM alpine:3.24.4@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf

RUN apk add --no-cache tor iptables dnsmasq

COPY torrc /etc/tor/torrc
COPY start.sh /start.sh
RUN chmod +x /start.sh

CMD ["/start.sh"]
