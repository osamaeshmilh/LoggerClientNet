# SDDP-LoggerClientNet

[![NuGet](https://img.shields.io/nuget/v/SDDP-LoggerClientNet.svg)](https://www.nuget.org/packages/SDDP-LoggerClientNet)
[![Downloads](https://img.shields.io/nuget/dt/SDDP-LoggerClientNet.svg)](https://www.nuget.org/packages/SDDP-LoggerClientNet)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Centralized HTTP logging for microservices.**

Microservice architectures spread logs across many applications, which makes it hard to see what happened across the system. SDDP-LoggerClientNet is ASP.NET Core middleware that captures every HTTP request and response in your service and publishes it to [Apache Kafka](https://kafka.apache.org/), so logs from all your services can be searched and processed in one place.

It's part of a set of logging clients that publish to the same Kafka format, so you can use the same pipeline across different technologies.

## Features

- Captures each request's method, path, query string, status code, client IP, duration, headers, and cookie names
- Captures request bodies, and response bodies for `application/json` responses
- Publishes each entry to a Kafka topic
- Authenticates each application with a token
- Redacts sensitive headers (`Authorization`, `Cookie`, `Set-Cookie`, `X-Api-Key`) and cookie values
- Passes requests through unchanged when logging fails, so your application's responses are not affected

## Requirements

- .NET 8.0, .NET 9.0, or .NET 10.0
- ASP.NET Core
- A reachable Kafka broker
- A reachable authentication endpoint that accepts your application token

## Installation

```bash
dotnet add package SDDP-LoggerClientNet
```

## Quick start

**1. Add the configuration** to `appsettings.json`:

```json
{
  "LoggerClient": {
    "AppToken": "your-application-token",
    "KafkaBootstrapServers": "localhost:9092",
    "KafkaTopic": "http-logs",
    "AuthEndpoint": "https://your-auth-server"
  }
}
```

**2. Register the services and middleware** in `Program.cs`:

```csharp
using LoggerClient.Authentication;
using LoggerClient.Configurations;
using LoggerClient.Kafka;
using LoggerClient.Middleware;

var builder = WebApplication.CreateBuilder(args);

var section = builder.Configuration.GetSection("LoggerClient");

var loggerConfig = new LoggerClientConfiguration(
    appToken: section["AppToken"] ?? throw new InvalidOperationException("LoggerClient:AppToken is missing."),
    kafkaBootstrapServers: section["KafkaBootstrapServers"] ?? throw new InvalidOperationException("LoggerClient:KafkaBootstrapServers is missing."),
    kafkaTopic: section["KafkaTopic"] ?? throw new InvalidOperationException("LoggerClient:KafkaTopic is missing."),
    authEndpoint: section["AuthEndpoint"] ?? throw new InvalidOperationException("LoggerClient:AuthEndpoint is missing."));

builder.Services.AddSingleton(loggerConfig);
builder.Services.AddSingleton<ApplicationAuthenticator>();
builder.Services.AddSingleton<IKafkaProducer, KafkaProducer>();

var app = builder.Build();

app.UseMiddleware<HttpLoggingMiddleware>();

app.MapGet("/", () => "Hello World");

app.Run();
```

Register the middleware before the endpoints it should log.

## Configuration

| Setting | Description |
|---|---|
| `AppToken` | Token identifying your application. Sent to the authentication endpoint. |
| `KafkaBootstrapServers` | Kafka broker address, for example `localhost:9092`. |
| `KafkaTopic` | Kafka topic that receives the log entries. |
| `AuthEndpoint` | Base URL of the authentication service. Use HTTPS in production. |

All four settings are required. The application fails at startup with a clear error if one is missing.

> **Do not commit real tokens to source control.** In development, use [user secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets). In production, use environment variables or your secret manager. Environment variables use double underscores for nested keys, for example `LoggerClient__AppToken`.

## Log entry fields

Each request produces one JSON entry with these fields:

| Field | Description |
|---|---|
| `request_timestamp` | UTC time the request was received |
| `application_id` | ID of the application, returned by the authentication endpoint |
| `http_method` | HTTP method, such as `GET` or `POST` |
| `request_url` | Request path |
| `request_url_parameters` | Query string |
| `http_status_code` | Response status code |
| `remote_ip_address` | Client IP address |
| `duration` | Time spent handling the request, in milliseconds |
| `request_headers` | Request headers as JSON, with sensitive values redacted |
| `response_headers` | Response headers as JSON, with sensitive values redacted |
| `request_cookies` | Cookie names, with values redacted |
| `request_body` | Full request body |
| `response_body` | Response body, only for `application/json` responses |
| `response_cookies` | Always empty. Kept for compatibility with earlier versions. |

## Security considerations

- **Request bodies are logged in full.** If a request contains passwords, tokens, or personal data, that data is sent to Kafka. Exclude those endpoints from logging, or avoid sending secrets to them.
- **Redaction covers only the headers listed above.** If your services use other sensitive headers, redact them in your own copy of the middleware.
- **Send the token over HTTPS.** The application token is sent to `AuthEndpoint` in an `Authorization: Bearer` header.
- **Entries are not encrypted by this package.** Secure the Kafka connection and topic access according to your organization's policy.

## Behavior

- **Authentication.** The application ID is looked up on the first request and cached for the life of the process. A revoked token keeps working until the application restarts.
- **Authentication failures.** If the endpoint is unavailable or rejects the token, requests pass through unlogged. The middleware retries authentication at most once every 30 seconds.
- **Logging failures.** Errors while building or publishing an entry are written to the console. They do not change the response.
- **Kafka publishing.** Entries are published from the request pipeline. If your Kafka cluster is slow or unavailable, requests may take longer. Test this under your expected load before relying on it in production.

## Roadmap

These are planned for future versions:

- **Correlation IDs.** Read or generate an `X-Correlation-Id` for each request, so one user action can be followed across services.
- **Service identity.** `ServiceName` and `Environment` fields, so entries from many services can be told apart in one topic.
- **Schema version.** A `schema_version` field, so consumers can handle changes to the format.
- **Body size limits.** A `MaxBodyBytes` setting to truncate large bodies.
- **Shared log schema.** A documented schema, so clients in other languages can publish the same format.

## Contributing

Issues and pull requests are welcome at [github.com/osamaeshmilh/LoggerClientNet](https://github.com/osamaeshmilh/LoggerClientNet).

## License

Released under the [MIT License](LICENSE). Copyright (c) 2023-2026 Osama Eshmilh, Nitish Kumar Gupta.