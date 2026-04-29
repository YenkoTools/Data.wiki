# SEQ

Seq is a centralized structured log server from Datalust. It ingests logs, traces, and events from applications and provides a powerful query interface for searching and analyzing them.

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Installation](#installation)
4. [Managing the Service](#managing-the-service)
5. [Management Script Commands](#management-script-commands)
6. [Running with Docker Compose](#running-with-docker-compose)
7. [Accessing Seq](#accessing-seq)
8. [Sending Logs to Seq](#sending-logs-to-seq)
9. [Health Checks](#health-checks)
10. [Troubleshooting](#troubleshooting)
11. [Additional Resources](#additional-resources)

---

## Overview

| Property | Value |
|----------|-------|
| Container image | `docker.io/datalust/seq:latest` |
| Container name | `seq` |
| Service user | `seq` |
| Ingestion API port | `5341` |
| Dashboard port | `8081` → container port `80` |
| Data path | `/home/seq/.local/share/seq-data` |

---

## Prerequisites

- Docker installed and running on your system
- Root / sudo access (for systemd installation)

---

## Installation

Run the install script once to set up the service:

```bash
cd /path/to/Data/seq
sudo ./install.sh
```

**What the install script does:**

1. Creates a `seq` system user with home directory at `/opt/seq`
2. Adds the `seq` user to the `docker` group
3. Enables user lingering (`loginctl enable-linger seq`)
4. Copies `seq.sh` to `/opt/seq/` with execute permissions
5. Copies `seq.service` to `/etc/systemd/system/`
6. Runs `systemctl daemon-reload` and enables the service to start on boot

After installation, start the service manually for the first time:

```bash
sudo systemctl start seq.service
```

---

## Managing the Service

```bash
# Start
sudo systemctl start seq.service

# Stop
sudo systemctl stop seq.service

# Check status
sudo systemctl status seq.service

# Enable auto-start on boot (done by install script)
sudo systemctl enable seq.service

# Disable auto-start
sudo systemctl disable seq.service

# View logs
sudo journalctl -xeu seq.service

# Follow real-time logs
sudo journalctl -fu seq.service
```

---

## Management Script Commands

The `seq.sh` script can be called directly as the `seq` user:

```bash
# Start the container
sudo -u seq /opt/seq/seq.sh start

# Stop the container
sudo -u seq /opt/seq/seq.sh stop

# Check container status
sudo -u seq /opt/seq/seq.sh status

# Run health check
sudo -u seq /opt/seq/seq.sh health
```

The script:
1. Removes any existing container before starting a fresh one
2. Creates the `seq-network` Docker network if it does not exist
3. Generates a password hash for the admin account
4. Starts the Seq container with data persisted at `~/.local/share/seq-data`

---

## Running with Docker Compose

As an alternative to the systemd service, you can run Seq with Docker Compose:

```bash
cd /path/to/Data/seq

# Set the password hash environment variable
export SEQ_FIRSTRUN_ADMINPASSWORDHASH=$(echo 'P@ssword92' | docker run --rm -i datalust/seq config hash)

# Start Seq
docker compose up -d
```

Or run directly with Docker:

```bash
PH=$(echo 'P@ssword92' | docker run --rm -i datalust/seq config hash)

docker run -d \
  --name seq \
  -p 5341:5341 \
  -p 8081:80 \
  --restart unless-stopped \
  -e ACCEPT_EULA=Y \
  -e SEQ_FIRSTRUN_ADMINPASSWORDHASH="$PH" \
  -v $HOME/.local/share/seq-data:/data \
  datalust/seq
```

---

## Accessing Seq

Once running, open the Seq dashboard at:

**[http://localhost:8081](http://localhost:8081)**

Default credentials:
- **Username:** `admin`
- **Password:** `P@ssword92`

The ingestion API is available at:

**`http://localhost:5341`**

---

## Sending Logs to Seq

### .NET with Serilog

Install the Serilog Seq sink:

```bash
dotnet add package Serilog.Sinks.Seq
```

Configure in code:

```csharp
using Serilog;

Log.Logger = new LoggerConfiguration()
    .WriteTo.Seq("http://localhost:5341")
    .CreateLogger();

Log.Information("Application started");
Log.Warning("This is a warning with {Value}", 42);
Log.CloseAndFlush();
```

Or via `appsettings.json`:

```json
{
  "Serilog": {
    "WriteTo": [
      {
        "Name": "Seq",
        "Args": {
          "serverUrl": "http://localhost:5341"
        }
      }
    ]
  }
}
```

### Python with requests

```python
import requests
import json
from datetime import datetime, timezone

def send_to_seq(message, level="Information", **properties):
    event = {
        "Events": [{
            "Timestamp": datetime.now(timezone.utc).isoformat(),
            "Level": level,
            "MessageTemplate": message,
            "Properties": properties
        }]
    }
    requests.post(
        "http://localhost:5341/api/events/raw",
        data=json.dumps(event),
        headers={"Content-Type": "application/vnd.serilog.clef"}
    )

send_to_seq("Hello from Python {Lang}", Lang="Python")
```

### curl (raw CLEF)

```bash
curl -X POST http://localhost:5341/api/events/raw \
  -H "Content-Type: application/vnd.serilog.clef" \
  -d '{"@t":"2024-01-01T00:00:00Z","@mt":"Hello from curl","@l":"Information"}'
```

---

## Health Checks

```bash
# Check service status
sudo systemctl status seq.service

# Run the built-in health check
sudo -u seq /opt/seq/seq.sh health

# Check the dashboard endpoint
curl -I http://localhost:8081

# View container logs
docker logs seq
```

Expected: HTTP `2xx` response from the dashboard endpoint.

---

## Troubleshooting

### Container fails to start

- Confirm the data directory exists and is writable by the `seq` user
- Check Docker is running: `sudo systemctl status docker`
- View container logs: `docker logs seq`
- View service logs: `sudo journalctl -xeu seq.service`

### Dashboard not accessible

- Verify the container is running: `docker ps | grep seq`
- Ensure nothing else is using port 8081: `sudo lsof -i :8081`
- Check port mappings: `docker port seq`

### Logs not appearing in Seq

- Confirm your application is sending to `http://localhost:5341`
- Test the ingestion API with curl (see Health Checks above)
- Verify the `ACCEPT_EULA` environment variable is set to `Y`

---

## Additional Resources

- [Datalust Seq Documentation](https://docs.datalust.co/docs)
- [Seq Docker Hub](https://hub.docker.com/r/datalust/seq)
- [Serilog.Sinks.Seq](https://github.com/serilog/serilog-sinks-seq)
- [Datalust Website](https://datalust.co/)
