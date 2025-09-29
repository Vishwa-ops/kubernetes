Multi-Container Pod in Kubernetes
This project demonstrates how to run Multiple containers inside a single Kubernetes Pod.  
It highlights sidecar pattern usage, inter-container communication, and deployment on Kubernetes.

PROJECT OVERVIEW
Objective: Deploy multiple containers (e.g., WebUi Nginx + mongoDb) inside the same Pod.
Why: Sometimes, a main container requires supporting containers for logging, monitoring, or data sharing adn distribute the loadbalance.

Kubernetes Feature Used
Multi-container Pods
  - Shared Volumes  
  - Container Networking (localhost communication)

Deployment Steps
 - kubectl apply -f deployment-node.yml
 - kubectl get pods
 - kubectl apply -f service-node.yml
 -  minikube service service-my-nodedb-app
