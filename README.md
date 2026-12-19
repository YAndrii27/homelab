# VPS Infrastracture  

Documentation about my self-hosted services and VPS setup and environment.  
The goal of this repository is to document how my infrastructure is organised, what services it hosts, and how those services are deployed, maintained, and secured.  

# Table of Contents  
- [Overview](#overview)
- [Hosted Services](#hosted-services)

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
