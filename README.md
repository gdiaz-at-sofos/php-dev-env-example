# PHP Docker Development Environment

## Installation

### Requirements

- Docker

### Environment Variables

Copy the example environment file and customize it as needed:

```bash
cp .env.example .env
```

### Setup

Build the Docker images:

```bash
docker compose build
```

## Usage

### Start Containers

Start all services in the background:

```bash
docker compose up
```

Access the application at `http://localhost:8000`.

### Running Composer Commands

To run Composer commands inside the running PHP container, for example, to dump the autoload files, use:

```bash
docker compose exec app composer dump-autoload
```
