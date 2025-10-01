# CONFIGURATION MANAGEMENT WITH HELM

## Project Title
**CONFIGURATION MANAGEMENT WITH HELM**

## Project Scenario (Overview)
In this Capstone Project you will learn the basics of Helm charts and their integration with Jenkins. As a DevOps Engineer you will design and implement a simplified CI/CD pipeline using Jenkins, focusing on Helm for Kubernetes deployments. The goal is to automate deployment of a simple web application and provide hands-on experience for beginners.

---

## Project Objectives
- Teach Helm chart fundamentals and templating.
- Deploy a sample web application using Helm.
- Configure a Jenkins server that automates builds and Helm-based deployments.
- Implement simple, beginner-friendly security best practices.
- Demonstrate the CI/CD pipeline from code commit to deployment.

---

## Deliverables
1. Documentation for each Helm chart component setup.
2. Explanation of simplified security measures applied at each step.
3. A step-by-step demonstration of the CI/CD pipeline with Helm integration.
4. Working sample Helm chart and a sample Jenkins pipeline (Jenkinsfile).

---

## Prerequisites (Tools & Accounts)
- A Kubernetes cluster (minikube, kind, or a managed cluster like EKS/GKE/AKS).
- `kubectl` configured to talk to the cluster.
- Helm v3 installed locally and/or on the Jenkins agents.
- A Jenkins server (can be installed on a VM or run in Docker).
- Git (GitHub/GitLab/Bitbucket) repository for the sample app and Helm chart.
- Docker (or another container builder) and a container registry (Docker Hub, GitHub Container Registry, ECR, etc.).
- Basic Linux command-line familiarity.

---

## Project Structure (recommended)
```
project-root/
├─ app/                 # sample web application source (e.g., simple Node/Flask app)
├─ Dockerfile           # builds app image
├─ helm-charts/
│  └─ my-webapp/
│     ├─ Chart.yaml
│     ├─ values.yaml
│     └─ templates/
│        ├─ deployment.yaml
│        ├─ service.yaml
│        └─ _helpers.tpl
├─ jenkins/
│  ├─ Jenkinsfile       # sample pipeline
│  └─ k8s-rbac.yaml     # optional: service account + rolebindings for Jenkins
└─ README.md            # this file
```

---

# Quick Start (one-line summary)
1. Prepare cluster and registry. 2. Create Helm chart with `helm create`. 3. Install Jenkins and required plugins. 4. Push code to Git. 5. Configure Jenkins pipeline (build image → push → `helm upgrade --install`).

---

# Detailed Instructions

## 1) Jenkins Server Setup

### Goals
- Install Jenkins and enable it to run CI pipelines that can call `helm` and `kubectl`.

### Installation Options (beginner-friendly)
**Option A — Install Jenkins on Ubuntu (apt)**
1. `sudo apt update && sudo apt install -y openjdk-11-jre` (Jenkins requires Java).
2. Add Jenkins repository and install:
   ```bash
   curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc >/dev/null
   echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list
   sudo apt update
   sudo apt install -y jenkins
   sudo systemctl enable --now jenkins
   ```
3. Access Jenkins on `http://<your-jenkins-host>:8080` and follow setup wizard.

**Option B — Run Jenkins in Docker (quick local test)**
```bash
docker run --name jenkins -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
```
*(When using Docker, make sure build/push tools (docker/helm/kubectl) are available to the agent that will run pipeline steps — either by running Jenkins agents with those tools installed or using docker-in-docker.)*

### Plugins to install (simplified list)
- Git (for source checkout)
- Pipeline (Jenkins Pipeline support)
- Credentials Binding
- Docker Pipeline (if building images inside Jenkins)
- Kubernetes CLI Plugin (optional — for kubectl and helm on agents)
- Blue Ocean (optional, for nicer UI)
- Role-based Authorization Strategy (optional for security)

> Tip: Plugins can be installed via **Manage Jenkins → Manage Plugins → Available** or preinstalled using configuration-as-code.

### Basic Jenkins Security Measures (beginner-friendly)
- Change the default admin password and create an admin user.
- Enable **Matrix-based security** or **Role-based Authorization** and avoid anonymous access.
- Use Jenkins **Credentials Store** for Docker registry credentials and kubeconfig (store as a secret file or username/password token).
- Enable CSRF protection (on by default in recent Jenkins versions).
- Limit plugin installs to what you need; every plugin increases attack surface.

---

## 2) Helm Chart Basics (beginner-friendly)

### What is Helm?
Helm is a package manager for Kubernetes. A **Helm chart** packages a set of Kubernetes resources (Deployments, Services, ConfigMaps, etc.) and templates them so you can deploy the app with configurable values.

### Chart structure (important files)
- `Chart.yaml` — metadata (name, version, description).
- `values.yaml` — default configuration values for the chart.
- `templates/` — Kubernetes manifest templates using Go templating.
- `_helpers.tpl` — helper template snippets used across templates.

### Create a basic chart
```bash
helm create my-webapp
```
This scaffolds a chart; edit `values.yaml` and `templates/` to match your app.

### Example template snippet (deployment)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-webapp.fullname" . }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ include "my-webapp.name" . }}
  template:
    metadata:
      labels:
        app: {{ include "my-webapp.name" . }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: {{ .Values.service.port }}
```

### Useful Helm commands
- Install: `helm install my-webapp ./my-webapp -n dev --create-namespace`
- Upgrade (or install): `helm upgrade --install my-webapp ./my-webapp -n dev`
- History: `helm history my-webapp -n dev`
- Rollback: `helm rollback my-webapp <revision> -n dev`
- Template rendering (debug): `helm template ./my-webapp` or `helm template my-webapp ./my-webapp --values values.yaml`

---

## 3) Working With Helm Charts

### Values and templates
- Keep environment-specific overrides in separate values files (e.g., `values-dev.yaml`, `values-prod.yaml`).
- Use `helm upgrade --install my-webapp ./my-webapp -f values-dev.yaml` to apply environment-specific settings.

### Upgrading and rolling back
- Helm stores history; use `helm upgrade --install` to update the release.
- If upgrade breaks, `helm rollback <release> <revision>` to revert.

### Packaging and repositories (optional)
- Package: `helm package ./my-webapp` → produces `.tgz` chart package.
- Serve as a repo: use ChartMuseum or GitHub Pages for small demos.

---

## 4) Integrating Helm With Jenkins (CI/CD)

### Goals
- Automate build, push, and deployment using a Jenkins pipeline that uses Helm to deploy to Kubernetes.

### Credentials and access
- **Docker registry credentials**: store as `usernamePassword` in Jenkins Credentials.
- **Kubeconfig**: store kubeconfig as a secret file credential in Jenkins, or use an in-cluster service account token if Jenkins runs inside the cluster.
- **Kubernetes RBAC**: create a limited service account for deployments (example manifest in `jenkins/k8s-rbac.yaml`).

### Sample Declarative Jenkins Pipeline (high-level)
A simplified pipeline flow:
1. Checkout code
2. Build Docker image and push to registry
3. Run `helm upgrade --install` with the built image

Sample `Jenkinsfile` (place under `jenkins/Jenkinsfile`):
```groovy
pipeline {
  agent any
  environment {
    REGISTRY = 'ghcr.io/your-org'
    IMAGE = "${REGISTRY}/my-webapp:${env.BUILD_NUMBER}"
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build & Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'docker-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
          sh 'docker build -t $IMAGE .'
          sh 'echo $DOCKER_PASS | docker login ghcr.io -u $DOCKER_USER --password-stdin'
          sh 'docker push $IMAGE'
        }
      }
    }
    stage('Deploy via Helm') {
      steps {
        withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG_FILE')]) {
          sh 'export KUBECONFIG=$KUBECONFIG_FILE'
          sh 'helm upgrade --install my-webapp ./helm-charts/my-webapp -n dev --set image.repository=${REGISTRY}/my-webapp,image.tag=${env.BUILD_NUMBER}'
        }
      }
    }
  }
}
```

### Notes & simplifications
- For teaching purposes, using a file-stored kubeconfig and credentials is simple. In production, prefer short-lived tokens, Vault integration, or in-cluster service accounts with minimal permissions.
- Install `helm` binary on the Jenkins node (or use an agent image that contains `helm` and `kubectl`).

---

## 5) Demonstration: Step-by-step (what to record for the demo)
1. Prepare environment: Ensure kube cluster reachable and `kubectl` works.
2. `helm create my-webapp` and edit `values.yaml` to point to a sample image.
3. Build and push an image manually (`docker build -t <registry>/my-webapp:1.0 . && docker push ...`).
4. Demonstrate `helm install my-webapp ./my-webapp -n dev --create-namespace` and `kubectl get pods -n dev`.
5. Commit a change to the app and push to Git to trigger Jenkins pipeline.
6. Show Jenkins job running: build logs, Docker push, Helm deploy stage.
7. Demonstrate rolling upgrade by changing app version or replicas in values and pushing the change.
8. Show `helm history` and `helm rollback` to revert.

---

## 6) Simplified Security Measures (applied at each step)
- Jenkins: use credentials store (no secrets in pipeline code), change default admin password, use Role-based Authorization.
- Image registry: use authenticated pushes and consider private repos.
- Kubernetes: use least-privilege RBAC for the Jenkins deployer service account (only allow create/update on Deployments/Services in specific namespace).
- Helm: do not store plaintext secrets in `values.yaml`. Use sealed-secrets or external secret stores as next-step enhancements.

---

## 7) Troubleshooting (common issues & quick fixes)
- **ImagePullBackOff**: confirm image name/tag and registry auth.
- **Helm error: unauthorized / forbidden**: check kubeconfig, cluster context, and RBAC.
- **Values not applied**: verify you used `-f values.yaml` or `--set` flags; also `helm template` to inspect rendered manifests.
- **Jenkins pipeline failing at docker build**: ensure Docker daemon is accessible to Jenkins agent or use container build agents.

---

## 8) Next Steps & Extensions (optional advanced topics)
- Use GitOps (Argo CD) to observe Helm chart artifacts and automate syncs.
- Use HashiCorp Vault or Jenkins Secrets Manager for secret injection.
- Use Helm charts with dependencies (umbrella charts) and ChartMuseum or OCI-based Helm registries.
- Add automated tests in pipeline (unit tests, container scanning, policy checks with Open Policy Agent).

---

## Appendix — Useful command snippets
**Render templates locally**
```bash
helm template my-webapp ./helm-charts/my-webapp -f helm-charts/my-webapp/values.yaml
```

**Manual install**
```bash
helm upgrade --install my-webapp ./helm-charts/my-webapp -n dev --create-namespace
kubectl get pods -n dev
kubectl port-forward svc/my-webapp 8080:80 -n dev
```

**View helm history**
```bash
helm history my-webapp -n dev
```

**Rollback**
```bash
helm rollback my-webapp 1 -n dev
```

---

## Appendix — Example files included or to create
- `jenkins/Jenkinsfile` — the pipeline described above.
- `helm-charts/my-webapp/Chart.yaml`, `values.yaml`, `templates/*` — scaffold using `helm create` and edit.
- `jenkins/k8s-rbac.yaml` — service account and rolebinding for limited Jenkins deployer permissions.

---

## Final Notes
This README is designed to be beginner-friendly and to guide you through a minimal, practical CI/CD pipeline focused on Helm. If you want, I can now:
- generate the actual `Jenkinsfile`, `helm` chart templates, and `k8s-rbac.yaml` files for you,
- create a demo repository layout with those files,
- or produce step-by-step shell scripts to bootstrap the whole environment.

Tell me which of the above you'd like next, and I will create the files for you.

---

*End of README*

