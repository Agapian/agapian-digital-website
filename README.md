
# AGAPIAN DIGITAL — Website Deployment

A production-deployed corporate website hosted on AWS EC2 and served using Nginx.

## Project Overview

AGAPIAN DIGITAL is a corporate digital services website developed using HTML5, CSS3 and JavaScript.

The website runs on Amazon Linux 2023 using AWS EC2. Nginx serves the website, and Amazon Route 53 manages DNS.

## Technology Stack

- HTML5
- CSS3
- JavaScript
- AWS EC2
- Amazon Linux 2023
- Nginx
- Amazon Route 53
- Let's Encrypt
- Certbot
- Git and GitHub

## Architecture

1. Visitors access the website through its domain.
2. Route 53 resolves the domain to the EC2 public IP.
3. EC2 receives the HTTPS request.
4. Nginx serves the website.
5. Certbot manages TLS certificates and renewal.

## DevOps Implementation

- AWS EC2 website deployment.
- Nginx configuration and management.
- DNS configuration using Route 53.
- HTTPS configuration using Let's Encrypt and Certbot.
- HTTP-to-HTTPS redirection.
- Canonical domain redirection.
- Versioned release directories.
- Symbolic-link-based release management.
- Deployment verification using curl and DNS tools.
- Backup and rollback preparation.

## Repository Structure

```text
agapian-digital-website/
├── assets/
├── css/
├── js/
├── index.html
├── .gitignore
└── README.md

## Local Development

Clone the repository:

```bash
git clone https://github.com/kaparavikumar7-tech/agapian-digital-website.git

## Project Status

- Website deployment: Complete
- Version control: GitHub setup in progress
- Deployment workflow: Manual
- CI/CD: Planned

Built and maintained as a practical DevOps portfolio project by AGAPIAN DIGITAL.