# VPS Infrastracture  

Documentation about my self-hosted services and VPS setup and environment.  
The goal of this repository is to document how my infrastructure is organised, what services it hosts, and how those services are deployed, maintained, and secured.  

# Table of Contents  
- [Overview](#overview)
- [Hosted Services](#hosted-services)
- [Technology Stack](#technology-stack)
- [Networking & Security](#networking--security)
  - [Reverse Proxy / Nginx](#reverse-proxy--nginx)
  - [Firewall](#firewall)
  - [SSH & Authentication](#ssh--authentication)

# Overview  

This VPS hosts my personal website and several self-hosted services, including a password manager server and a WireGuard VPN tunnel.  

It is located in Germany and has the following specifications:
- Provider: Hetzner Cloud
- Operating System: Fedora Linux
- CPU: 4 vCPU
- RAM: 8 GB
- Reverse Proxy: Nginx
- SSL: Let's Encrypt

# Hosted Services  

The services hosted on the VPS are:
- [my website](https://yandrii27.com)
- [Vaultwarden](https://github.com/dani-garcia/vaultwarden)
- [WireGuard VPN](https://www.wireguard.com/)
- [Pi-hole DNS](https://pi-hole.net/).

|Service|Description|Technology|Status|
|-------|-----------|----------|------|
|My website|Website that hosts some info about me as well as parses all my GitHub repositories into list|Node.js & Next.js|Active (under refactoring)|
|Vaultwarden|Unofficial Bitwarden-compatible password manager server in Rust|Docker, Rust|Active|
|WireGuard VPN|VPN Tunnel that connects all my personal devices into one network and protects some of my internal services and routing DNS queries through Pi-hole.|WireGuard|Active|
|Pi-hole DNS|DNS server providing DNS resolution and ad/tracker blocking for connected devices|Pi-hole, Docker|Active|

# Technology Stack  

Technologies and tools used to manage, operate, and maintain the infrastructure.

| Technology | Purpose |
|------------|---------|
| Fedora Linux | VPS operating system |
| Docker & Docker Compose | Containerisation and service orchestration |
| Nginx | Reverse proxy and HTTP traffic routing |
| Git | Version control and configuration management |
| WireGuard | Private network connectivity |
| Let's Encrypt | SSL/TLS certificate issuance |
| SSH | Remote server administration |

# Networking & Security

## Reverse Proxy / Nginx

Nginx acts as a reverse proxy for both publicly accessible and private services.

Public-facing services are served over HTTPS, with HTTP traffic redirected to HTTPS. TLS certificates are issued and managed using Let's Encrypt.

Private services are restricted to connections originating from the WireGuard VPN network, preventing direct access from the public internet.

## Firewall

Hetzner Cloud Firewall is configured with a default-deny inbound policy, allowing only the ports required for publicly accessible services and VPN connectivity.

All other inbound connections are blocked by default.

## SSH & Authentication

Direct root SSH login is disabled. Server administration is performed through a dedicated non-root user account with the necessary administrative privileges.

Services that run directly on the host (outside Docker containers) use dedicated, unprivileged accounts with only the permissions they require.
