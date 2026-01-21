# org-nettica

## Nettica Repositories Integration

This repository contains integrated code from multiple Nettica repositories, prepared as native code for development and integration purposes.

### Integrated Repositories

- **nettica-admin** - Nettica Admin for WireGuard nets (Go)
- **nettica-client** - WireGuard control plane (Go)
- **nettica-agent** - Electron/NodeJS UI Platform (Vue)
- **wireguard-go** - WG Mirror (Go)
- **go-crypt** - Golang wrappers for glibc crypt(3) (Go)
- **scripts** - Scripts for Nettica VPN API (Python)
- **pkgmgr** - Android Flutter PM (C++)
- **ip-nettica-com** - Serverless app IP address (JavaScript)

### Structure

Each repository has been cloned into its own directory with the following preparations:
- `.git` directories have been removed to prepare for native code integration
- `.github` directories have been removed where present

### Source

All repositories were originally cloned from https://github.com/nettica-com/