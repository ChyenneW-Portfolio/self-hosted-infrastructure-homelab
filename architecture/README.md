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
## Infrastructure Components 
| Component | Function |
|---|---|
| Physical Server | Provides compute and storage resources |
| Unraid OS | Manages storage, network shares, and application containers |
| Docker | Provides the containerized application environment |
| Jellyfin | Provides self-hosted media services |
| Immich | Provides self-hosted photo management |
| SMB / NFS | Provides network file-sharing capabilities |
| Centralized Storage | Stores media, photographs, and persistent application data |
| Local Area Network | Provides communication between clients and hosted services |

## Architecture Layers
### 1. Physical Infrastructure
A dedicated physical server provides the processing, memory, storage, and network resources required to operate the environment. 

Detailed hardware specifications are documented seperatly.

### 2. Host Operating System
Unraid serves as the host operating system and provides centralized management of storage resources, network shares, user permissions, and Docker containers.

### 3. Storage Infrastructure
Storage directories and network shares are managed through Unraid.

Application containers access designated storage locations through volume mappings, allowing persistent data to be stored outside the container filesystem.

### 4. Application Infrastructure
The Docker environment hosts the following application services:
    - JellyFin
    - Immich
Application ports and storage mappings are configured to support communication between hosted services, client devices, and centralized storage. 

### 5. Network Infrastructure 
Client devices communicate with the server through the local area network using TCP/IP.

Network file services provide access to designated shared directories, subject to configured access permissions.

## Design Considerations
The architecture is designed around the following principles:
    - Centralized infrastructure management 
    - Separation of application execution and persistent data
    - Reusable storage resources
    - Controlled access to network shares
    - Expandability for additional infrastructure services
    - Simplified application maintenance and troubleshooting 

## Future Architecture Enhancements
The following components are planned but have not yet been implemented: 
    - Windows Server virtual machine
    - Linux server virtual machine
    - Active Directory and DNS services
    - Infrastructure monitoring and alerting
    - Automated backup processes
    - Disaster recovery testing
    - Network segmentation
    - Infrastructure automation 

## Documentation Scope
This document represents the logical architecture of the current environment.

Detailed hardware specifications, network configurations, container dependencies, storage mappings, and recovery procedures will be documented in their respective sections as the project progresses.

Sensitive configuration values and credentials are excluded from public documentation.

[Return to Project Overview](../README.md)
