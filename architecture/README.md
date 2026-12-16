# System Architecture 
## Overview
The self-hosted infrastructure environment uses a centralized physical server running Unraid to provide network storage, containerized applications, and locally hosted services.

The architecture separates application execution from persistent storage, allowing application containers to access data stored in directories managed by the host operating system. 

## Logical Architecture Diagram
```mermaid
flowchart TD
    A[Desktop and Laptop Clients]
    B[Mobile Clients]

    A --> C[Local Area Network]
    B --> C

    C --> D

    subgraph SERVER["Physical Unraid Server"]
        D --> E[Network File Services]
        D --> F[Docker Environment]

        E --> G[SMB / NFS]
        E --> H[User Access Permissions]

        F --> I[Jellyfin]
        F --> J[Immich]

        G --> K[Centralized Storage]
        H -. Access Control .-> K

        I <-->|Volume Mapping| K
        J <-->|Volume Mapping| K
    end
```
