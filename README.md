# Monitoring & Observability Platform

## Overview

A complete observability platform built using FastAPI, Prometheus, Grafana, Docker, and Kubernetes.

## Features

- FastAPI application monitoring
- Prometheus metrics collection
- Grafana dashboards
- CPU monitoring
- Memory monitoring
- Request monitoring
- Kubernetes deployment
- Docker containerization

## Architecture

FastAPI → Prometheus → Grafana

## Tech Stack

- Python
- FastAPI
- Prometheus
- Grafana
- Docker
- Kubernetes (Minikube)

## Run Locally

### Docker

```bash
docker-compose up -d
```

### Kubernetes

```bash
kubectl apply -f k8s/
```

## Screenshots

### Grafana Dashboard

![Dashboard](screenshots/grafana-dashboard.png)

### Prometheus Targets

![Targets](screenshots/prometheus-targets.png)

### Kubernetes Pods

![Pods](screenshots/kubernetes-pods.png)