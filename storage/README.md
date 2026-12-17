# Storage and Access Management

## Overview

Centralized storage is provided through Unraid, allowing personal files, application data, and multimedia content to be managed within a single self-hosted infrastructure environment.

The environment separates logical file organization from application presentation, allowing services such as Jellyfin and Immich to access files stored on the same physical server.

## 1. Physical Storage Configuration

| Storage Device | Capacity | Interface | File System |
|---|---|---|---|
| NVMe SSD | 1 TB | NVMe | TBD |
| External Storage | TBD | USB | TBD |

### Storage Allocation

| Component | Configuration |
|---|---|
| Array Configuration | TBD |
| Parity Configuration | TBD |
| Storage Pools | TBD |
| Total Usable Capacity | TBD |

## 2. Network Share Management

Unraid shares provide centralized file organization and access to storage resources.

The following logical data categories are utilized within the environment:

| Data Category | Purpose |
|---|---|
| Personal Files | Centralized personal file storage |
| Media | Multimedia content accessed through Jellyfin |
| Images | Photo and video content accessed through Immich |
| Application Data | Persistent application configuration and service data |

Actual share names, storage assignments, and folder paths will be documented following configuration verification.

## 3. Network File Access

Network file sharing allows client devices to access centralized storage without requiring application-specific interfaces.

| Protocol | Purpose | Configuration |
|---|---|---|
| SMB | Network file sharing | Pending verification |
| NFS | Unix/Linux file sharing | Pending verification |

This approach allows files to be accessed independently of the applications that utilize them.

## 4. User Access and Permissions

Access management is intended to control how users and application services interact with shared storage.

Access management considerations include:

- User authentication
- Share-level permissions
- Read-only and read/write access
- Restricted administrative access
- Principle of least privilege
- Separation of personal and application data

### Permission Matrix

| Resource | Administrator | Authorized User | Guest |
|---|---|---|---|
| Personal Files | TBD | TBD | TBD |
| Media Library | TBD | TBD | TBD |
| Photo Library | TBD | TBD | TBD |
| Application Data | TBD | TBD | TBD |

Actual permission assignments will be recorded following configuration review.

## 5. Docker Volume Mapping

Container volume mappings allow self-hosted applications to interact with persistent storage on the Unraid host.

| Application | Storage Purpose | Host Path | Container Path |
|---|---|---|---|
| Jellyfin | Configuration | TBD | TBD |
| Jellyfin | Media Library | TBD | TBD |
| Immich | Photo Library | TBD | TBD |
| Immich | Application Data | TBD | TBD |

Persistent storage allows application data and configuration to remain separate from the container lifecycle.

## 6. Data Organization and Persistence

The storage environment is designed to maintain centralized files independently of their application interfaces.

Jellyfin provides an interface for accessing multimedia content stored on the server.

Immich provides photo and video management while allowing existing photographs to remain organized within Unraid storage through external library functionality.

This design provides flexibility when maintaining, replacing, or expanding application services.

## 7. Data Protection and Recovery

The following storage protection measures are being evaluated for future implementation or configuration verification:

- Automated file backups
- Application configuration backups
- Database backups
- Storage health monitoring
- Off-site backup copies
- Documented recovery procedures
- Periodic restoration testing

## 8. Future Enhancements

- Expand available storage capacity
- Automate backup processes
- Review and enforce least-privilege permissions
- Implement storage capacity monitoring
- Validate disaster recovery procedures

---

[Return to Project Overview](../README.md)
