FROM alpine:3.18

RUN apk add --no-cache bash curl ca-certificates

# version de kubectl
ARG KUBECTL_VERSION=v1.28.0

RUN curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl" \
    && chmod +x kubectl \
    && mv kubectl /usr/local/bin/

ENTRYPOINT ["kubectl"]
CMD ["version", "--client"]
