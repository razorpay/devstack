FROM golang:1.16.8-alpine3.14@sha256:69d613a986635e0ee3f1b351131fa689b0dd3570ef9cab8e619a5f1fb939ec56 as builder
RUN mkdir /build
ADD ./example/apps/webapp /build/
WORKDIR /build
RUN go mod download
RUN apk add build-base && go build -a -o sqs-publisher-consumer .

# generate clean, final image for end users
FROM alpine:3.14@sha256:0f2d5c38dd7a4f4f733e688e3a6733cb5ab1ac6e3cb4603a5dd564e5bfb80eed
ENV SQS_URL http://host.docker.internal:4566
ENV AWS_REGION ap-south-1
ENV AWS_PROFILE localstack

COPY --from=builder /build/sqs-publisher-consumer .

# executable
CMD [ "./sqs-publisher-consumer" ]
