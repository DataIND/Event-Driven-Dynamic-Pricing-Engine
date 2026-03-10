# Event-Driven Dynamic Pricing Engine

## Overview

This project implements a distributed dynamic pricing system for FMCG products using:

* Django
* Django REST Framework
* PostgreSQL
* Redis
* RabbitMQ
* Celery

The system automatically recalculates product prices based on:

* demand velocity
* inventory levels
* competitor prices
* margin protection rules

## Architecture

Client → Django API → PostgreSQL
↓
Redis Cache
↓
RabbitMQ Event Broker
↓
Celery Workers

## Features

* Event-driven architecture
* Dynamic pricing engine
* Demand velocity calculation
* Competitor price monitoring
* Margin protection
* Redis caching
* Celery async processing
* RabbitMQ event messaging
* JWT/Token authentication
* Middleware for tenant isolation
* REST API using DRF

## Run the Project

### 1 Install dependencies

pip install -r requirements.txt

### 2 Run Docker services

docker-compose up

### 3 Run migrations

python manage.py migrate

### 4 Create superuser

python manage.py createsuperuser

### 5 Start Django

python manage.py runserver

### 6 Start Celery Worker

celery -A config worker -l info

### 7 Start Celery Beat

celery -A config beat -l info

## Example API

GET /api/products/

POST /api/products/

POST /api/login/

## Monitoring

RabbitMQ UI

http://localhost:15672

## Future Improvements

* Machine learning demand forecasting
* real-time dashboard
* rule configuration UI
* Kubernetes deployment
