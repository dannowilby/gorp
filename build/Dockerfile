FROM golang:1.24-alpine AS build

WORKDIR /src

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /out/gorp .

FROM alpine:3.20

WORKDIR /app

COPY --from=build /out/gorp /app/gorp
COPY build/config.docker.json /app/config.docker.json

EXPOSE 4234 4235 4236

ENTRYPOINT ["/app/gorp"]
