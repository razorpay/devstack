FROM golang:1.16.8-alpine3.14 as builder
RUN mkdir /build
WORKDIR /build
ADD ./example/apps/webapp /build/
RUN apk add build-base && go build -a -o crud-webapp .


# generate clean, final image for end users
FROM alpine:3.14
COPY --from=builder /build/crud-webapp .
COPY --from=builder /build/config/conf.default.toml /config/conf.default.toml

# executable
EXPOSE 9090
# SBB autofix (T2): run as a non-root user (home /home/appuser); files added above stay root-owned
RUN addgroup -S -g 10001 appuser && adduser -S -D -u 10001 -G appuser -s /sbin/nologin appuser
USER 10001:10001
# SBB autofix (T2): health probe from code:example/apps/webapp/main.go
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 CMD wget -q -O /dev/null http://127.0.0.1:9090/status || exit 1
CMD [ "./crud-webapp" ]
