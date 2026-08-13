# Java CI/CD Pipeline using Jenkins, Docker & Docker Hub

## Project Overview

This project demonstrates an end-to-end CI/CD pipeline for a Java application using Jenkins, Maven, Docker, and Docker Hub.

The application source code is stored in GitHub. Jenkins automatically checks out the source code, builds and tests the Java application using Maven, generates the JAR artifact, builds a Docker image, pushes the image to Docker Hub, pulls the image, and runs the Docker container.

---

## Project Architecture

![Project Architecture](images/architecture.png)

---

## Jenkins CI/CD Pipeline

![Jenkins Pipeline](images/jenkins-pipeline.png)

---

## Docker Hub

![Docker Hub](images/docker-hub.png)

---

## Successful Pipeline

![Successful Pipeline](images/project-success.png)