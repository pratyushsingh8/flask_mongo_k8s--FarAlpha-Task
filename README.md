# Flask + MongoDB on Kubernetes (Minikube)

## 1. Project Overview

This project demonstrates deploying a Python Flask application connected to a MongoDB database on a Kubernetes cluster using Minikube.

The Flask application exposes REST APIs to insert and retrieve data from MongoDB and is deployed in a scalable and production-oriented Kubernetes setup.

--- 

## 2. Application Features

### Flask REST API

- `/`
  - Returns a welcome message with the current timestamp

- `/data`
  - **POST**: Insert JSON data into MongoDB
  - **GET**: Retrieve stored data from MongoDB

- MongoDB backend with authentication enabled
- Dockerized Flask application

### Kubernetes Deployment Includes

- MongoDB StatefulSet
- Persistent storage
- Services for internal and external access
- Horizontal Pod Autoscaler (HPA)

---

## 3. Architecture Overview

### Flask Application

- Deployed as a Kubernetes Deployment
- Runs with a minimum of 2 replicas
- Scalable using Horizontal Pod Autoscaler

### MongoDB

- Deployed as a StatefulSet
- Authentication enabled
- Persistent storage used to retain data across pod restarts

### Services

- MongoDB exposed internally using ClusterIP
- Flask exposed externally using NodePort

---

## 4. Docker Setup

### 4.1 Dockerfile

The Flask application is containerized using the following Dockerfile:

```dockerfile
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

### 4.2 Build and Push Docker Image

Steps to build and push the Docker image to Docker Hub:

```bash
docker build -t flask-mongo-app .
docker tag flask-mongo-app prat1708/flask-mongo-app:latest
docker push prat1708/flask-mongo-app:latest
```

---

## 5. Kubernetes Deployment

All Kubernetes manifests are located in the k8s/ directory.

### 5.1 MongoDB Deployment

- MongoDB is deployed using a StatefulSet
- Authentication enabled using environment variables
- Persistent storage is mounted at /data/db
- Resource requests and limits are configured

### 5.2 Flask Deployment

- Flask is deployed using a Deployment
- Runs with 2 replicas
- Environment variables are used to configure MongoDB connection
- Resource requests and limits are defined

### 5.3 Services

- MongoDB Service
- Type: ClusterIP
- Internal-only access
- Flask Service
- Type: NodePort
- Accessible via Minikube

---

## 6. DNS Resolution in Kubernetes

Kubernetes provides built-in DNS-based service discovery using CoreDNS.

- MongoDB is exposed via a service named mongo
- Flask connects to MongoDB using the service name instead of IP
- Enables reliable inter-pod communication even if pod IPs change

Example MongoDB connection string:
```bash
mongodb://admin:password@mongo:27017/flask_db
```

---

## 7. Resource Requests and Limits

Resource requests and limits are defined for both Flask and MongoDB pods.

- Requests

    - Ensure minimum guaranteed resources

- Limits

    - Prevent excessive resource usage

Example configuration:
```yaml
requests:
  cpu: "0.2"
  memory: "250Mi"
limits:
  cpu: "0.5"
  memory: "500Mi"
```
---

## 8. Autoscaling (Horizontal Pod Autoscaler)
### 8.1 HPA Configuration

- HPA configured for Flask Deployment
- Scaling based on CPU utilization
- Minimum replicas: 2
- Maximum replicas: 5

### 8.2 Testing Scenarios (Cookie Point)

- Load generated using a BusyBox-based load generator pod
- Continuous HTTP requests sent to Flask service
- Metrics server and HPA configuration verified

### Testing Database Interactions

Database functionality was tested by interacting with the Flask application through its exposed REST APIs.

- Multiple **POST** requests were sent to the `/data` endpoint to insert JSON records into MongoDB.
- **GET** requests were issued to verify that the inserted data was successfully stored and retrieved.
- These tests confirmed that:
  - The Flask application could authenticate with MongoDB
  - Data persistence was working correctly
  - Data remained available across pod restarts due to persistent storage

---

### Simulating High Traffic

High traffic was simulated by continuously sending HTTP requests to the Flask service using a load generator pod.

A BusyBox-based pod was used to generate traffic as follows:

```bash
while true; do wget -q -O- http://flask-service; done
```

- The load generator sent repeated requests to the Kubernetes Service, not directly to individual pods.
- This ensured that traffic was distributed across all available Flask replicas.
- The continuous request pattern mimicked multiple users accessing the application concurrently.

### 8.3 Results and Observations

In the local Minikube (Windows + WSL2) environment, the Flask application remained CPU-light even under sustained traffic.

Due to the lightweight nature of the application, CPU utilization did not exceed the configured threshold. This behavior is expected in constrained local clusters.

In a production-grade Kubernetes environment (EKS/GKE/AKS), the same HPA configuration would trigger scaling under CPU-intensive workloads.

A Horizontal Pod Autoscaler (HPA) was configured for the Flask Deployment based on CPU utilization.

- Minimum replicas: 2
- Maximum replicas: 5
- Scaling metric: CPU utilization

During load testing:

- Sustained traffic was observed hitting the Flask application.
- The application remained CPU-light, and CPU utilization did not exceed the configured threshold.
- As a result, additional replicas were not created in the local Minikube environment.

This behavior is expected for lightweight, I/O-bound applications running in constrained local Kubernetes clusters such as Minikube on Windows.

The autoscaling configuration, metrics server, and load generation setup were verified to be correct. In a production-grade Kubernetes environment (EKS/GKE/AKS), the same configuration would trigger scaling when CPU-intensive workloads are present.

Screenshot are included here: 
![hpa](screenshots/hpa.png) 
![pods](screenshots/pods.png)


---

## 9. Design Choices
### MongoDB as StatefulSet

- Provides stable network identity
- Ensures data persistence
- Suitable for stateful workloads

### Flask as Deployment

- Enables horizontal scaling
- Supports rolling updates
- Stateless design fits Deployment model

### Environment Variables

- Used for database configuration
- Avoid hardcoding sensitive values

### Minikube

- Chosen for local Kubernetes testing
- Lightweight and reproducible setup

### Alternatives Considered

- MongoDB as a Deployment was not chosen due to lack of stable identity
- External managed databases were avoided to keep the setup self-contained

---

## 10. How to Run the Application
```bash
minikube start
kubectl apply -f k8s/
minikube service flask-service
```

---

## 11. Project Structure
```
flask-mongo-k8s/
│
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── k8s/
│   ├── mongo-service.yaml
│   ├── mongo-statefulset.yaml
│   ├── flask-deployment.yaml
│   ├── flask-service.yaml
│   └── flask-hpa.yaml
│
├── screenshots/
│   ├── hpa.png
│   └── pods.png
│
└── README.md
```

---

## 12. Conclusion

This project demonstrates deploying a Flask application with MongoDB on Kubernetes using Minikube, covering persistence, service discovery, resource management, and autoscaling concepts following Kubernetes best practices.