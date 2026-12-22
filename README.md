# PostgreSQL 18 — Secure Deployment & Administration

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Docker](https://img.shields.io/badge/Docker-Environment-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Documentation](https://img.shields.io/badge/Documentation-In%20Progress-orange)]()

## Overview

This repository documents the deployment, administration, security
hardening and recovery of a PostgreSQL 18 database server running
on Ubuntu 24.04.

The project focuses on understanding database infrastructure,
implementing access control mechanisms, securing remote connections,
monitoring database activity and documenting service recovery procedures.

It is developed as a hands-on system administration and cybersecurity
project.

## Objectives

- Deploy PostgreSQL 18 from the official PGDG repository.
- Understand PostgreSQL architecture and Linux system integration.
- Identify database processes, configuration files and data directories.
- Manage database roles, privileges and authentication.
- Restrict remote database access using explicit security rules.
- Implement database connection and disconnection logging.
- Access PostgreSQL securely through an SSH tunnel.
- Develop and validate a server reconstruction procedure.

## Technical Environment

| Component | Technology |
|---|---|
| Operating system | Ubuntu 24.04 LTS |
| Database management system | PostgreSQL 18 |
| Container environment | Docker |
| Remote administration | OpenSSH |
| Database client | DBeaver |
| Documentation | Markdown |
| Version control | Git / GitHub |

## Project Scope

The project is organized into seven technical stages:

1. Linux environment discovery
2. PostgreSQL 18 installation
3. Database administration
4. Database access security
5. Logging and monitoring
6. Secure remote access using DBeaver and SSH
7. Server reconstruction and service recovery

## Repository Structure

```text
.
├── docs/
├── config/
├── scripts/
├── diagrams/
├── evidence/
├── tests/
├── README.md
├── LICENSE
└── .gitignore
```

See the individual directories for detailed documentation and resources.
## Security Approach
The project follows these security principles:
- Least privilege
- Explicit access control
- Secure authentication
- Network exposure minimization
- Auditability and traceability
- Reproducible configuration
No credentials, private keys or sensitive infrastructure information
should be committed to this repository.
## Validation
Each implemented security measure will be accompanied by documented
verification procedures and observed results.

Tests will distinguish between expected and actual outcomes.
## Project Status
Status: Work in progress

Technical implementation, validation and documentation will be
completed progressively.
## Disclaimer
This project is intended for educational and technical documentation
purposes.

It is not a production deployment guide. Configuration examples must
be reviewed and adapted before being used in production environments.

## Author
Supr3m Pascal

Systems Administration |Networking | Cybersecurity

