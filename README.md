# CLO835 Assignment 2 — CI/CD, Docker, Kubernetes Deployment, and Rollback

## Project Overview

This assignment involved building a Python web application, creating a Docker image, and automating the image build and publishing process using GitHub Actions and Docker Hub. The application was deployed to a three-node Kubernetes cluster running on AWS EC2 instances.

The assignment also included updating the application from Version 0.2 to Version 0.3, verifying the rolling update, and performing a rollback to the original version.

## Technologies Used

- Python — Web application
- Docker — Container image creation
- GitHub Actions — CI/CD automation
- Docker Hub — Container image repository
- Kubernetes — Application deployment, scaling, and rollback
- Terraform — AWS infrastructure provisioning
- AWS EC2 — Kubernetes control-plane and worker nodes

## Application Versions

| Version | Application Response |
|---|---|
| 0.2 | Hello world from the CLO835 class! |
| 0.3 | Hello world from the CLO835 class and STUDENT_ID! |

The Version 0.3 application was updated to display the assigned Seneca student ID.

## CI/CD Pipeline

The GitHub Actions workflow is stored in `.github/workflows/docker.yml`.

The workflow builds the Docker image when changes are pushed to the main branch and publishes the image to Docker Hub using the application version and commit SHA as tags.

Docker Hub credentials are stored securely using the `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` GitHub Actions secrets.

## Kubernetes Environment

The Kubernetes cluster was provisioned using Terraform from the Week05 directory of the CLO835 course repository.

The cluster consisted of one control-plane node and two worker nodes running on AWS EC2 instances.

The application was deployed using the Kubernetes manifests in the `k8s` directory.

- `deployment.yaml` — Defines the application Deployment with three replicas.
- `service.yaml` — Defines a NodePort Service using port 30000.

## Deployment and Testing

Version 0.2 was deployed using:

```bash
kubectl apply -f deployment.yaml -f service.yaml
kubectl get deploy,rs,pods,svc
kubectl get pods -o wide
```

The application was tested through port 30000 using the public IP addresses of the control-plane node and both worker nodes.

After the updated Docker image was published, the Kubernetes Deployment was updated to Version 0.3.

The rolling update completed successfully, and the new ReplicaSet contained three running pods.

## Rollback Verification

The Deployment revision history was checked before rolling back to Version 0.2.

```bash
kubectl rollout history deployment/clo835-app
kubectl rollout undo deployment/clo835-app
kubectl rollout status deployment/clo835-app
kubectl get rs
```

The rollback successfully restored Version 0.2. The original ReplicaSet returned to three running pods, and the Version 0.3 ReplicaSet was scaled down to zero.

The application was also checked in the browser to confirm that the original message had been restored.

## Resource Cleanup

After completing the deployment and rollback tests, the Kubernetes Deployment and Service were deleted.

```bash
kubectl delete -f deployment.yaml -f service.yaml
```

Terraform was then used from the local Week05 directory to destroy the AWS infrastructure.

The final Terraform output confirmed that all 16 managed resources were destroyed.

## Documentation

The assignment report contains screenshots, commands, actual outputs, technical explanations, and troubleshooting details covering the complete CI/CD, deployment, testing, rollback, and cleanup process.
