# CLO835 Assignment 2 — Report

| Field | Information |
|---|---|
| Name | Daneilia Lewis |
| Student ID | 164351223 |
| Language chosen | Python |
| Docker Hub image | `dilewis/clo835-app` |
| Your repository | `https://github.com/daneilia-l/CLO835-Assignment-2` |

## 1. The Pipeline

I used GitHub Actions to automate the process of building and publishing my Docker images. Whenever changes were pushed to the `main` branch, the workflow retrieved the application version from `app.py`, built the image for `linux/amd64`, and pushed it to Docker Hub.

Each image was tagged with its application version and Git commit SHA. I created two GitHub Actions secrets, `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`, to authenticate with Docker Hub without exposing my credentials.

Both Versions 0.2 and 0.3 were successfully built and published.

<img width="940" height="573" alt="image" src="https://github.com/user-attachments/assets/6625a668-b8a8-4e18-a9e0-9974d19791c2" />

**Figure 1: GitHub Actions Repository Secrets**

The two Docker Hub authentication secrets were configured in GitHub Actions.

<img width="940" height="561" alt="image" src="https://github.com/user-attachments/assets/1e92db90-255c-46dd-9a25-32868a1586a5" />

**Figure 2: Successful GitHub Actions Workflow**

The workflow completed successfully, building and publishing the Docker image.

<img width="940" height="538" alt="image" src="https://github.com/user-attachments/assets/7d383a52-d35f-4b5a-b0d2-903faaa44104" />

**Figure 3: Docker Hub Image Tags for Version 0.2**

Docker Hub shows the Version 0.2 image and its corresponding commit SHA tag.

<img width="940" height="502" alt="image" src="https://github.com/user-attachments/assets/d7851aa8-a1c8-47bd-89b5-94ecfd528f84" />

**Figure 4: Successful GitHub Actions Workflow for Version 0.3**

The second workflow completed successfully after the application was updated to Version 0.3.

<img width="877" height="585" alt="image" src="https://github.com/user-attachments/assets/f76cc3e5-5618-4cb2-8de1-affd5b00c703" />

**Figure 5: Docker Hub Image Tags for Version 0.3**

The Version 0.3 image and its commit SHA tag were successfully published to Docker Hub.

## 2. The Problems That I Met

**1. GitHub repository structure**

Initially, the assignment files were stored inside an additional folder, which prevented the GitHub Actions workflow from running correctly. I corrected the repository structure by moving the assignment files to the root so that `.github/workflows/docker.yml` was in the correct location.

**2. GitHub email privacy restriction**

I encountered an error when pushing changes because of GitHub's email privacy settings. I corrected my Git configuration and was then able to push the changes successfully.

**3. Incorrect Docker image name**

During the update to Version 0.3, I initially used an incorrect Docker Hub username in the image name. This created an unsuccessful Deployment revision. I corrected the image name, completed the update, and later recreated the Deployment to get a clean revision history before performing the rollback.

## 3. The Rollout

After Version 0.3 was successfully published to Docker Hub, I updated the Kubernetes Deployment to use the new image. The rolling update completed successfully, and the new ReplicaSet had three ready pods.

<img width="940" height="250" alt="image" src="https://github.com/user-attachments/assets/dafa6a23-5563-4a9e-8235-3959ddc2e45a" />

**Figure 6: Kubernetes Rolling Update to Version 0.3**

The Deployment image was updated to Version 0.3, and the rollout completed successfully.

### Deployment Revision History

Command:

```bash
kubectl rollout history deployment/clo835-app
```

Output:

```text
deployment.apps/clo835-app
REVISION   CHANGE-CAUSE
1          <none>
2          <none>
```

<img width="940" height="254" alt="image" src="https://github.com/user-attachments/assets/8008f216-37e3-469e-918e-cb0b7c0fb39f" />

**Figure 7: Kubernetes Deployment Revision History**

The Deployment history shows the original and updated application revisions.

### ReplicaSets After the Update

Command:

```bash
kubectl get rs
```

Output:

```text
NAME                     DESIRED   CURRENT   READY
clo835-app-5b59ff6584    0         0         0
clo835-app-fbd5f447      3         3         3
```

<img width="940" height="332" alt="image" src="https://github.com/user-attachments/assets/e6e19246-5b12-47e5-a219-a7a1d8b6e7a3" />

**Figure 8: Kubernetes ReplicaSets After Rolling Update**

The new ReplicaSet has three ready pods, while the previous ReplicaSet has been scaled down to zero.

### Pod Verification

Required command:

```bash
kubectl get pods -o wide
```

The separate output of this command was not captured after releasing Version 0.3. However, the `kubectl get rs` output confirmed that the new ReplicaSet had three ready pods, and the updated application was successfully accessed through the browser.

## 4. The Rollback

I used `kubectl rollout undo deployment/clo835-app` to restore Version 0.2. The rollback completed successfully.

Before the rollback, the Version 0.3 ReplicaSet (`clo835-app-fbd5f447`) had three running pods, while the Version 0.2 ReplicaSet (`clo835-app-5b59ff6584`) had none.

After the rollback, Kubernetes scaled the Version 0.2 ReplicaSet back up to three pods and scaled the Version 0.3 ReplicaSet down to zero.

The application returned to its original message. A new Docker image was not needed because Version 0.2 was already available on Docker Hub.

<img width="940" height="319" alt="image" src="https://github.com/user-attachments/assets/7302ff9a-b9c5-48c2-b449-f29329c0d413" />

**Figure 9: Kubernetes Rollback and ReplicaSet Verification**

The rollback completed successfully, restoring the original ReplicaSet to three ready pods.


<img width="910" height="210" alt="image" src="https://github.com/user-attachments/assets/a1146dc3-3761-4a55-9a20-802ca300919e" />

**Figure 10: Application Version 0.2 After Rollback**

The browser displayed the original Version 0.2 message after the rollback.

## 5. Proof

Both application versions were successfully accessed using the control-plane node's public IP address and NodePort 30000.

| Version | Address | Screenshot |
|---|---|---|
| 0.2 | `http://18.206.14.180:30000` | Figure 20 |
| 0.3 | `http://18.206.14.180:30000` | Figure 27 |


<img width="910" height="247" alt="image" src="https://github.com/user-attachments/assets/d76773c7-8ca0-4055-b2dd-53df0d091f57" />

**Figure 11: Application Version 0.2 Verification**

The original application message was successfully accessed through port 30000.


<img width="904" height="254" alt="image" src="https://github.com/user-attachments/assets/b35ac812-91cb-47d4-abce-a02fe7fb38f3" />

**Figure 12: Application Version 0.3 Verification**

The browser displayed the updated Version 0.3 message containing the student ID.
