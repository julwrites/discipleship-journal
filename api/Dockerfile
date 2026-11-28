# Dockerfile for Go Backend

# Build Stage
FROM golang:1.26-alpine AS builder

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .

RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o main .

# Certificates Stage
FROM alpine:latest AS certificates
RUN apk --no-cache add ca-certificates

# Run Stage (minimal scratch image to reduce Artifact Registry storage costs)
FROM scratch

WORKDIR /root/

COPY --from=certificates /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/ca-certificates.crt
COPY --from=builder /app/main .
COPY --from=builder /app/migrations ./migrations

EXPOSE 8080

CMD ["./main"]
