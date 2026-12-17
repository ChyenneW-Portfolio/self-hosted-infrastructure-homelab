# Server Installation and Configuration

## Overview

The self-hosted infrastructure environment was deployed using Unraid as the primary operating system, providing centralized network-attached storage (NAS) and a platform for containerized applications.

A single physical server hosts both storage and application services, allowing centralized administration and resource utilization.

## 1. Operating System Deployment

Unraid was selected as the primary server operating system to support centralized storage, containerized workloads, and future infrastructure expansion.

| Component | Configuration |
|---|---|
| Operating System | Unraid OS |
| Architecture | x86-64 |
| Deployment Type | Bare Metal |
| Boot Device | USB Flash Drive |
| Management Interface | Web GUI |
| Container Platform | Docker |
| OS Version | TBD |

## 2. Initial Server Configuration

The initial configuration established the foundation for storage and application services.

The server environment consists of:

- Unraid operating system
- Web-based administrative interface
- Network connectivity
- Centralized file storage
- Docker container environment

### Network Configuration

| Component | Configuration |
|---|---|
| Network Interface | Ethernet |
| IP Assignment | TBD |
| Server Hostname | TBD |
| Management Access | Web GUI |
| Remote Access Method | TBD |

## 3. Storage Configuration

The server provides centralized storage for personal files, multimedia content, and application services.

Available storage hardware includes:

- 1 TB NVMe SSD
- External USB storage

Unraid shares provide centralized file organization and allow applications to access stored data.

Detailed disk assignments, storage pools, share configuration, and access management are documented separately.

## 4. Container Environment

Docker provides the application deployment environment for self-hosted services.

| Service | Purpose | Status |
|---|---|---|
| Jellyfin | Media streaming and management | Deployed |
| Immich | Photo and video management | Deployed |

Both services operate on the same Unraid host and utilize centralized storage through configured container volume mappings.

Application-specific deployment and configuration details are documented in their respective sections.

## 5. Administrative Management

The server is managed through the Unraid web interface and command-line tools as needed.

Administrative capabilities include:

- Docker container management
- Storage and share management
- Application configuration
- System troubleshooting
- Review of system resources and logs

## 6. Deployment Validation

| Validation Check | Status |
|---|---|
| Server operating system operational | Passed |
| Administrative interface accessible | Passed |
| Centralized storage functional | Passed |
| Docker environment operational | Passed |
| Jellyfin deployed | Passed |
| Immich deployed | Passed |

## 7. Design Considerations

The infrastructure consolidates storage and application workloads onto a single physical host.

This design reduces hardware requirements and simplifies administration while providing a foundation for additional self-hosted services.

Future enhancements may include:

- Automated system monitoring
- Configuration backups
- Additional storage capacity
- Infrastructure automation
- Enhanced network segmentation

---

[Return to Project Overview](../README.md)
