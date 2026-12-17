# Hardware Specifications

## Overview 
The self-hosted infrastructure environment operates on a custom-built physical server running Unraid.

The hardware supports centralized network storage, containerized applications, and future expansion into virtualization, infrastructure monitoring, and automated backup services. 

## Hardware Inventory
| Component | Specification |
|---|---|
| Processor | TBD |
| Memory | TBD |
| NVMe Storage | 1 TB |
| Additional Storage | External USB storage |
| Graphics | TBD |
| Power Supply | TBD |
| Host Operating System | Unraid |

## Design Considerations
### Compute Resources 

Processing and memory resources support the host operating system, containerized applications, and network file services.

Available resources will be evaluated before deploying additional virtual machines and infrastructure services. 

### Storage Resources
The server provides centralized storage for network shares and self-hosted applications, including Jellyfin and Immich.

Persistent application data is stored outside the container filesystem using designated storage directories. 

### Network Connectivity 
The server operates within a residential local area network, allowing authorized client devices to access hosted applications and shared storage. 

### Scalability 
Future hardware requirements will be evaluated based on: 

- CPU utilization
- Memory consumption
- Storage capacity
- Application performance
- Virtual machine requirements
- Network throughput
- Backup storage requirements

## Future Expansion
Hardware upgrages will be determined by measured resource utilization and infrastructure requirements. 

[Return to Project Overview](../README.md)
