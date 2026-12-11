# Hybrid Cloud Setup (Cloud Computing Project)

This repo is for my Cloud Computing project where I'm building a hybrid cloud setup from scratch—meaning no direct deployment platforms like Vercel or Firebase, no Kubernetes on the public side, and no GitHub Actions for CI/CD.

## What I'm Building
The idea is to split the system into a public-facing server and a private local server that talk to each other securely:

- **Public Cloud (AWS EC2):** A raw Ubuntu Server instance where I'll manually configure Nginx as a reverse proxy and manage inbound/outbound traffic using editable AWS Security Groups.
- **Private Cloud (Local VM):** Running Kali Linux on VMware Workstation (hypervisor) to host isolated Docker containers and keep internal services off the public internet.
- **CI/CD Pipeline:** Setting up a self-hosted Jenkins pipeline on the private side so code pushes automatically run tests and deploy updates without manual uploads.
- **Firewalls & Security:** Using both AWS Security Groups (public) and UFW (private) so firewall rules can be edited and tested live.

## Progress Log
- [x] Launched AWS EC2 Ubuntu instance and configured initial SSH/HTTP firewall rules
- [x] Verified remote SSH access using `.pem` key pair
- [ ] Install and configure Nginx reverse proxy on EC2
- [ ] Connect public EC2 server and private Kali VM over a private tunnel
- [ ] Set up Docker, UFW firewall rules, and self-hosted Jenkins pipeline
- [ ] Add demo web app and automated server health tests
