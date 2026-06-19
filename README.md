# LifeCo Insurance System

A distributed Java insurance quotation service built as part of the COMP30220/41720 Distributed Systems module at University College Dublin. The system implements a broker-based architecture where multiple insurance providers compete to offer quotes for a given client.

## Architecture

The system follows a service-oriented architecture with the following components:

| Service | Description |
|---------|-------------|
| `BrokerService` | Central broker that aggregates quotes from all providers |
| `LocalBrokerService` | Local implementation of the broker |
| `AuldFellas (AFQService)` | Insurance provider — quotation service |
| `DodgyGeezers (DGQService)` | Insurance provider — quotation service |
| `GirlsAllowed (GAQService)` | Insurance provider — quotation service |
| `ServiceRegistry` | Registry for locating available services |
| `ClientInfo` | Client data model |
| `Quotation` | Quotation data model |

## Requirements

- Java 8+
- Maven
- Docker (optional)

## Running Locally

```bash
mvn clean compile exec:java
```

## Running with Docker

```bash
# Build the image
docker build -t lifeco-basic:latest .

# Run the container
docker run lifeco-basic:latest
```

## Module

**COMP30220/41720 — Distributed Systems**, University College Dublin