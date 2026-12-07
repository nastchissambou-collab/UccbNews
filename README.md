# UccbNews

A web-based news management platform built with Flask and PostgreSQL, containerized with Docker Compose.

## Overview

UccbNews is a web application designed to manage and publish news articles through a centralized platform.

The project demonstrates practical skills in backend development, database management, containerization, Linux server administration, and web deployment.

## Features

- Web-based news platform.
- News article management.
- User management and authentication.
- PostgreSQL database integration.
- Persistent database storage.
- Containerized application deployment.
- Environment-based configuration.

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python / Flask |
| Database | PostgreSQL 16 |
| ORM | Flask-SQLAlchemy |
| Application server | Gunicorn |
| Containerization | Docker |
| Container orchestration | Docker Compose |
| Web server / Reverse proxy | Apache |
| HTTPS | Let's Encrypt / Certbot |
| Operating system (deployment) | Ubuntu Server |

## Architecture

The application uses a containerized architecture.

```text
                  Web Browser
                       |
                       v
                 Apache Server
                  (HTTP/HTTPS)
                       |
                       v
                Reverse Proxy
                       |
                       v
              Flask Application
                 (Gunicorn)
                       |
                       v
                  PostgreSQL
                       |
                       v
                Persistent Volume
```

Apache handles incoming HTTP/HTTPS requests and forwards them to the application container.

The Flask application communicates with PostgreSQL to store and retrieve application data.

Docker Compose manages the application and database services.

## Project Structure

```text
UccbNews/
│
├── static/
├── templates/
├── app.py
├── Dockerfile
├── docker-compose.yml
├── entrypoint.sh
├── requirements.txt
├── .dockerignore
├── .gitignore
├── .env.example
└── README.md
```

## Local Installation

### Prerequisites

Make sure you have installed:

- Git
- Docker
- Docker Compose

### 1. Clone the repository

```bash
git clone <REPOSITORY_URL>
cd UccbNews
```

### 2. Configure environment variables

Create your local environment file:

```bash
cp .env.example .env
```

Edit `.env` and configure your own values:

```env
SECRET_KEY=your-secret-key
POSTGRES_DB=itnews
POSTGRES_USER=itnews
POSTGRES_PASSWORD=your-secure-password
```

Never commit your `.env` file or expose production credentials.

### 3. Build and start the containers

```bash
docker compose up -d --build
```

### 4. Check container status

```bash
docker compose ps
```

### 5. Access the application

Open your browser:

```text
http://localhost:8000
```

## Deployment

The application was also deployed on an Ubuntu Server environment using:

- Docker Compose for application and database containers.
- Apache as a reverse proxy.
- DuckDNS for domain name resolution.
- Let's Encrypt and Certbot for HTTPS configuration.

The production application was accessed through an HTTPS endpoint.

## Security Considerations

The project incorporates several basic security practices:

- Environment variables for sensitive configuration.
- `.gitignore` rules to exclude local secrets.
- A non-root user inside the application container.
- Persistent database storage.
- HTTPS through Let's Encrypt.
- Reverse proxy configuration.

These practices provide a foundation for further security improvements.

## Learning Outcomes

This project provided practical experience with:

- Python web application deployment.
- PostgreSQL database administration.
- Docker image creation and container management.
- Docker Compose service orchestration.
- Linux server administration.
- Apache reverse proxy configuration.
- DNS configuration.
- HTTPS certificate installation and renewal.
- Environment variable and secret management.

## Future Improvements

- Implement automated testing.
- Add CI/CD automation.
- Improve application logging and monitoring.
- Strengthen authentication and access control.
- Add automated database backup procedures.
- Introduce security testing and vulnerability assessment.

## Author

**Nas Tchissambou**

Computer Science Student | Systems & Networks | Cybersecurity

Interested in Linux administration, network engineering, and OT/ICS cybersecurity.
