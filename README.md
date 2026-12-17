# Self-Hosted Infrastructure Home Lab

## Project Overview

This project documents the design, deployment, configuration, and ongoing maintenance of a self-hosted infrastructure environment built on Unraid.

Initially established as a Network Attached Storage (NAS) solution in February 2025, the environment has expanded to support containerized applications, centralized storage, network file services, and persistent application data. 

This project provides hands-on experience with systems administration, infrastructure management, containerization, networking, and technical troubleshooting. 

## Project Objectives
- Develop practical systems and infrastructure administration skills.
- Deploy and maintain a self-hosted server environment.
- Configure centralized network storage and file-sharing services.
- Deploy and manage containerized applications
- Integrate application services with persistent storage.
- Configure user permissions and storage access controls.
- Troubleshoot infrastructre and application issues
- Document technical configurations and resolutions.

## Technologies

| Technology | Purpose |
|---|---|
| Unraid | Server operating system and infrastructure management |
| Docker | Application containerization |
| SMB | Network file sharing |
| NFS | Network file sharing |
| Jellyfin | Self-hosted media services |
| Immich | Self-hosted photo management |
| TCP/IP | Network communication | 

## Current Infrastructure

The environment consists of a physical server running Unraid, which provides centralized storage and hosts containerized applications.

Jellyfin and Immich are integrated with storage directories managed by Unraid, allowing application data and media to be stored independently of the application containers.

## Project Status

### Implemented

- [x] Unraid server deployment
- [x] Network attached storage
- [x] Network file sharing
- [x] User Permissions
- [x] Docker application deployment 
- [x] Jellyfin configuration
- [x] Immich configuration
- [x] Persistent Storage mappings
- [x] Application port configuration

### Planned Enhancements
- [ ] Windows Server Virtualization
- [ ] Linux Server virtualization
- [ ] Active Directory and DNS services
- [ ] Infrastructure monitoring
- [ ] Automated backups
- [ ] Disaster recovery testing
- [ ] Network segmentation
- [ ] Infrastructure automation

## Skills Demonstrated

- Systems administration
- Server configuration
- Storage administration
- Container deployment
- Application configuration
- Network file services
- Access managment
- Infrastructure troubleshooting
- Technical documentation 

## Project Documentation

- [System Architecture](architecture/README.md)
- [Hardware Specifications](hardware/README.md)
- [Server Installation and Configuration](setup/README.md)
- [Storage and Access Management](storage/README.md)
- [Jellyfin Deployment](services/jellyfin/README.md)
  
## Project Timeline

February 2025 - Present

This project is continously evolving as part of my professional development in systems administration, cloud infrastructure, and infrastructure security. 

## Author 
Chyenne WIlliams
IT Systems & Infrastructure Support Technician

## License 
MIT License
