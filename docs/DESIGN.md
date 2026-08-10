# landonkea-gameserver-scripts - Design & Workflow

## High-Level Overview

```mermaid
graph TB
    subgraph "Entry Point"
        A[install.sh] --> B{Game type?}
        B -->|Multi-game| C[multi-game-platform/]
        B -->|Valheim| D[valheim/]
        B -->|Docker| E[docker/]
    end

    subgraph "Multi-Game Platform"
        C --> F[install-game-server.sh]
        F --> G[profiles/*.profile.sh]
        F --> H[lib/common.sh]
        F --> I[scripts/]
    end

    subgraph "Scripts"
        I --> J[status-dashboard.sh]
        I --> K[control-panel.py]
        I --> L[setup-control-panel.sh]
    end

    subgraph "Valheim"
        D --> M[install-valheim-server.sh]
        D --> N[manage-mods.sh]
    end
```

## Instance Lifecycle

```mermaid
sequenceDiagram
    participant U as User
    participant I as Installer
    participant S as systemd
    participant M as Monitor
    participant D as Discord

    U->>I: sudo ./install.sh
    I->>I: Detect game type
    I->>I: Run appropriate installer
    I->>S: Create gameserver@instance.service
    I->>S: Enable + start service
    I->>M: Set up health check cron
    M->>S: Check instance status
    alt Instance healthy
        M-->>U: No action needed
    else Instance crashed
        M->>S: Restart instance
        M->>D: Send Discord alert
    end
```

## Control Panel Flow

```mermaid
flowchart TD
    A[User opens browser] --> B[localhost:8642]
    B --> C{Has admin token?}
    C -->|No| D[Read-only view]
    C -->|Yes| E[Full control]
    D --> F[View instance status]
    E --> G[Start/Stop/Restart instances]
    G --> H[systemctl commands]
    H --> I[Update status display]
```

## File Relationships

| File | Purpose | Used By |
|------|---------|---------|
| `install.sh` | Entry point | User |
| `lib/common.sh` | Shared functions (54) | All scripts |
| `multi-game-platform/install-game-server.sh` | Core installer | `install.sh` |
| `multi-game-platform/profiles/*.profile.sh` | Game configs | Installer |
| `multi-game-platform/scripts/status-dashboard.sh` | Health dashboard | User |
| `multi-game-platform/scripts/control-panel.py` | Web UI | User |
| `valheim/install-valheim-server.sh` | Valheim installer | `install.sh` |
| `docker/` | Containerized option | User |

## draw.io

[Open in draw.io](https://app.diagrams.net/#RGame%20server%20architecture)
