FROM alpine:3.25.1

RUN apk add --no-cache openssl

WORKDIR /certs

COPY generate-certs.sh /usr/local/bin/generate-certs.sh

RUN chmod +x /usr/local/bin/generate-certs.sh

ENTRYPOINT ["/usr/local/bin/generate-certs.sh"]
