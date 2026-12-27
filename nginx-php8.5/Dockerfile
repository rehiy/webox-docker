FROM alpine:3.25

LABEL version="15.7.0" \
      maintainer="wang@rehiy.com"

ARG WEBOX_ALPINE_REF=ee34e8702c1e0661badb18016500969e800df6ed

ADD deploy /tmp/deploy

RUN sh /tmp/deploy

ENTRYPOINT ["/sbin/init"]

EXPOSE 80 443
