
# Dockerized Python Web Application

## Project Overview
Developed a Python Flask web application and containerized it
using Docker. The project demonstrates application development,
automated testing, version control and container management.

## Technologies Used
- Python 3.14
- Flask
- Pytest
- Git and GitHub
- Docker
- Linux container environment

## Project Features
- Flask-based web application
- REST-style JSON endpoints
- Application health check
- Automated testing using Pytest
- Docker image creation
- Container deployment and management
- Application logs and troubleshooting

## Application Endpoints

| Endpoint | Description |
|----------|-------------|
| /        | Displays application information |
| /health  | Checks application health |

## Project Structure

    CI/
    ├── app.py
    ├── requirements.txt
    ├── test_app.py
    ├── Dockerfile
    ├── .dockerignore
    ├── .gitignore
    └── README.md

## Run Locally

Create a virtual environment:

    py -m venv .venv

Activate it in Git Bash:

    source .venv/Scripts/activate

Install dependencies:

    python -m pip install -r requirements.txt

Run the application:

    python app.py

Access:

    http://localhost:5000

## Run Automated Tests

    python -m pytest -v

## Run Using Docker

Build the image:

    docker build -t devops-project-1:1.0 .

Start the container:

    docker run -d --name devops-demo -p 5000:5000 devops-project-1:1.0

Check running containers:

    docker ps

View logs:

    docker logs devops-demo

Stop the container:

    docker stop devops-demo

## Docker Concepts Practised

- Dockerfile instructions
- Docker image creation
- Container lifecycle management
- Port mapping
- Docker logs
- Container troubleshooting

## Project Outcome

Successfully developed and tested a Flask application,
created a Docker image and executed the application
inside a Docker container.
