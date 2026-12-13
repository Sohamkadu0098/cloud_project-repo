# Secure Hybrid Cloud Infrastructure with Self-Hosted CI/CD

A hybrid cloud deployment linking a public AWS EC2 reverse proxy to a private local Kali Linux VM over an encrypted Tailscale mesh tunnel, automated with self-hosted Jenkins and Docker.

## Architecture


Developer (git push) ──▶ GitHub ──▶ Self-Hosted Jenkins (Kali VM) ──▶ Docker Container (:5000)
                                                                              ▲
Public User ──▶ AWS EC2 Nginx Reverse Proxy (Port 80) ──▶ Tailscale Tunnel ───┘



Tech Stack
Public Cloud Edge: AWS EC2 (Ubuntu) + Nginx Reverse Proxy

Private Network Tunnel: Tailscale (WireGuard-based encrypted mesh VPN)

Private Compute Node: Local Kali Linux VM behind UFW firewall

Containerization: Docker (nginx:alpine)

CI/CD Automation: Self-hosted Jenkins (systemd service) with Poll SCM (* * * * *)

Automated Deployment Flow
Code changes in index.html or Dockerfile are pushed to the main branch.

Jenkins polls GitHub every minute, detects the new commit, and triggers the Jenkinsfile pipeline.

Jenkins builds a fresh hybrid-web:latest Docker image, runs an automated content verification test, and swaps the running private-web container on port 5000.

Public traffic hitting the AWS EC2 IP immediately serves the updated container without manual intervention on either server.

