# README 3 -- Micro_App Argo CD and GitOps Continuous Delivery

## 1. Purpose

This guide explains how to introduce Argo CD into the existing Micro_App project and use GitOps to deploy and continuously reconcile the Helm configurations stored in Azure Repos.

The application contains four deployable components:

- Auth Service
- User Service
- Item Service
- Frontend

The deployment uses the existing Helm charts and environment-specific values files. Azure DevOps CI builds and pushes container images to Azure Container Registry (ACR), then updates the corresponding Helm image tag in Git. Argo CD watches the Git repository and applies the desired Helm configuration to the self-managed Kubernetes cluster.

This guide assumes the shared Azure DevOps and ACR foundation is prepared as described in **README 1 -- Azure DevOps CI, ACR and Repository Security**, and that the Helm charts and Kubernetes deployment process are prepared as described in **README 2 -- Micro_App Helm and Kubernetes Deployment**.

**Scope boundary:**

- README 1 covers Azure DevOps, ACR, repository permissions and CI prerequisites.
- README 2 covers Helm charts, Kubernetes resources, image pull authentication and manual Helm deployment.
- README 3 covers Argo CD installation, Azure Repos access, Application resources, GitOps synchronization and CI-to-CD flow.

> **Important:** Argo CD does not build Docker images and does not replace the CI pipeline. Azure DevOps CI builds and publishes images. Argo CD deploys the image version declared in Git.

---

## 2. GitOps architecture and workflow

### 2.1 End-to-end flow

```text
Developer
   |
   | Git push: application source code
   v
Azure Repos (Micro_App / main)
   |
   v
Azure DevOps CI pipeline
   |
   | 1. Build and test application
   | 2. Build Docker image
   | 3. Push image to ACR
   | 4. Update Helm values-dev.yaml image tag
   | 5. Commit and push Helm values change
   v
Azure Repos (updated Helm image tag)
   |
   | Argo CD detects Git change
   v
Argo CD
   |
   | Reads Helm chart + values-dev.yaml
   | Renders Kubernetes manifests
   | Compares Git desired state with cluster state
   | Applies changes according to sync policy
   v
Self-managed Kubernetes
   |
   +--> Auth Service
   +--> User Service
   +--> Item Service
   +--> Frontend
   |
   +--> External PostgreSQL server
```

### 2.2 Responsibility of each component

| Component | Responsibility |
|---|---|
| Azure Repos | Stores application code, Helm charts and desired deployment configuration |
| Azure DevOps CI | Builds/tests source, builds images, pushes images to ACR and updates Helm image tags |
| Azure Container Registry | Stores private container images |
| Kubernetes `acr-pull-secret` | Allows Kubernetes nodes to authenticate to ACR when pulling private images |
| Helm | Packages and renders Kubernetes deployment configuration |
| Argo CD | Monitors Git, compares desired and live state, and synchronizes Kubernetes resources |
| Kubernetes | Runs the application workloads |
| External PostgreSQL | Stores application data outside the Kubernetes Helm releases |

### 2.3 CI versus CD

| Activity | Responsible component |
|---|---|
| Compile Java application | Azure DevOps CI |
| Run Maven tests | Azure DevOps CI |
| Build Docker image | Azure DevOps CI |
| Push image to ACR | Azure DevOps CI |
| Update Helm image tag in Git | Azure DevOps CI |
| Detect updated Helm values | Argo CD |
| Render Helm chart | Argo CD |
| Deploy updated Kubernetes resources | Argo CD |
| Monitor live versus desired state | Argo CD |

---

## 3. Existing repository structure

The initial GitOps implementation should reuse the current Helm chart locations and values files. Do not create a second set of environment values under `gitops/environments/` while the CI pipelines are already updating `helm/<service>/values-dev.yaml`.

Recommended structure:

```text
Micro_App/
├── README.md
├── docs/
│   ├── README-1-Azure-DevOps-CI-ACR.md
│   ├── README-2-Service-by-Service-Helm-CI-Deployment.md
│   └── README-3-ArgoCD-GitOps.md
│
├── auth-service/
├── user-service/
├── item-service/
├── frontend/
│
├── pipelines/
│   ├── auth-service-ci.yml
│   ├── user-service-ci.yml
│   ├── item-service-ci.yml
│   └── frontend-ci.yml
│
├── helm/
│   ├── auth-service/
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   ├── values-dev.yaml
│   │   └── templates/
│   ├── user-service/
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   ├── values-dev.yaml
│   │   └── templates/
│   ├── item-service/
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   ├── values-dev.yaml
│   │   └── templates/
│   ├── frontend/
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   ├── values-dev.yaml
│   │   └── templates/
│   └── external-postgres/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── values-dev.yaml
│       └── templates/
│
└── gitops/
    └── argocd/
        ├── project.yaml
        ├── applications/
        │   └── dev/
        │       ├── external-postgres.yaml
        │       ├── auth-service.yaml
        │       ├── user-service.yaml
        │       ├── item-service.yaml
        │       └── frontend.yaml
        └── root-application.yaml
```

The names above are a recommended layout. Before creating files, inspect the actual repository and retain existing file names if they differ.

For the commands in this guide, first move to your checked-out repository root on the Linux master (adjust the path if your clone is elsewhere):

```bash
cd ~/Micro_App_Doc
pwd
```

Use `mkdir -p` before creating a file when its parent directory may not exist. Use `nano <file-path>` to create or edit the file. In nano, save with `Ctrl+O`, press `Enter`, and exit with `Ctrl+X`. The important design is that Argo CD Application manifests live under `gitops/argocd/`, while the source Helm charts and values remain under `helm/`.

### 3.1 Source of truth for Dev values

For the first implementation, keep these as the Dev deployment values files:

```text
helm/auth-service/values-dev.yaml
helm/user-service/values-dev.yaml
helm/item-service/values-dev.yaml
helm/frontend/values-dev.yaml
helm/external-postgres/values-dev.yaml
```

The CI pipelines update the relevant application `values-dev.yaml` image tag. Argo CD reads the same file.

Do not maintain another copy of the same image tags under `gitops/environments/dev/`. Two copies create a risk that CI updates one file while Argo CD deploys the other.

---

## 4. Pre-deployment checks

Run the checks before installing or configuring Argo CD.

### 4.1 Check the Kubernetes cluster

Run from the Linux Kubernetes master:

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get namespaces
```

Expected context in this project:

```text
kubernetes-admin@kubernetes
```

Confirm that all nodes intended to host workloads are `Ready`. Resolve any `NotReady` node before proceeding with application rollout.

### 4.2 Check the application namespace and required Secrets

```bash
kubectl get namespace micro-app-dev

kubectl get secrets -n micro-app-dev
kubectl get secret acr-pull-secret -n micro-app-dev
kubectl get secret dev-db-secret -n micro-app-dev
```

Do not print Secret values into terminal logs or commit them to Git.

The `acr-pull-secret` must be present in the target namespace so application Pods can pull private ACR images. The database Secret must be present for services that use the external PostgreSQL configuration.

### 4.3 Check the PostgreSQL ConfigMaps

```bash
kubectl get configmaps -n micro-app-dev
kubectl get configmap external-postgres-auth -n micro-app-dev
kubectl get configmap external-postgres-user -n micro-app-dev
kubectl get configmap external-postgres-item -n micro-app-dev
```

These ConfigMaps are created by the existing `external-postgres` Helm chart. They contain connection configuration, not database passwords.

### 4.4 Check the existing Helm releases

```bash
helm list -n micro-app-dev
```

Record the current releases and revisions before transferring deployment ownership to Argo CD.

**Ownership warning:** Do not immediately create Argo CD Applications for resources that are still being actively managed by manual Helm commands or another deployment controller. First decide which controller will own each release. Avoid having both a person running `helm upgrade` and Argo CD independently changing the same release.

---

## 5. Install Argo CD

Install Argo CD into its own namespace.

### 5.1 Create the namespace

```bash
kubectl create namespace argocd
```

If it already exists, the command may report that it already exists. Verify it:

```bash
kubectl get namespace argocd
```

### 5.2 Install Argo CD using the official manifests

```bash
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

This installs the Argo CD components into the `argocd` namespace.

For a controlled production installation, pin and review a specific Argo CD release rather than relying indefinitely on the moving `stable` URL. Check the Kubernetes compatibility and release notes before upgrading.

### 5.3 Verify the installation

```bash
kubectl get pods -n argocd
kubectl get services -n argocd
```

Wait for the main Argo CD components to become Ready:

```bash
kubectl wait \
  --for=condition=Ready pod \
  --all \
  -n argocd \
  --timeout=300s
```

If the wait fails, inspect the affected Pods:

```bash
kubectl get pods -n argocd -o wide
kubectl describe pod -n argocd <pod-name>
kubectl logs -n argocd <pod-name> --all-containers=true --tail=100
```

Do not continue to repository configuration until the required Argo CD Pods are healthy.

---

## 6. Access the Argo CD web interface

For initial lab access, use port-forwarding. This avoids exposing the Argo CD server through a NodePort or public endpoint.

### 6.1 Start port-forwarding on the Linux Kubernetes master

Connect to the Linux master and run:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Keep this terminal session running. By default, `kubectl port-forward` listens on the Linux master's loopback interface (`127.0.0.1`). This is intentional: the Argo CD web service is not being exposed directly on the VM network interface.

### 6.2 Create an SSH tunnel from Windows

Open a **new Windows PowerShell window**, outside your existing SSH session.

Run:

```powershell
ssh -N -L 8080:127.0.0.1:8080 ks@192.168.56.10
```

Enter your Linux SSH password when prompted. Keep this PowerShell window running while you use the Argo CD dashboard.

The SSH tunnel forwards Windows `localhost:8080` to `127.0.0.1:8080` on the Linux master, where the `kubectl port-forward` process is listening.

### 6.3 Open the Argo CD dashboard

Open your Windows browser:

```text
https://localhost:8080
```

Do not use:

```text
http://192.168.56.10:8080
```

The port-forward listens on the master VM's localhost, and the SSH tunnel exposes that connection through Windows localhost. The browser URL uses **HTTPS**, because the Argo CD server service is being forwarded on port 443.

The initial Argo CD server certificate is self-signed. Your browser may display a certificate warning. This is separate from the development TLS certificate used by your Micro_App microservices website. For a lab, verify that you are connecting to your own cluster before proceeding. For production, configure trusted TLS and an approved ingress or load-balancer exposure.

### 6.2 Get the initial admin password

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
echo
```

Username:

```text
admin
```

Use the password returned by the command. Change the initial password after the first login and follow your organization's identity and access policy.

The initial admin Secret may be deleted after the admin password has been changed and verified. Do not delete it before confirming that you can log in with the new credentials.

---

## 7. Install and use the Argo CD CLI (Linux master)

The Argo CD server is installed inside Kubernetes, but the `argocd` command-line client is a separate program. Installing the server does not automatically install the CLI on the Linux master. Install the CLI on `ks@master` so you can inspect Applications, compare manifests, synchronize releases and manage sync policies.

### 7.1 Check the Linux architecture

```bash
uname -s
uname -m
```

For the commands below, the expected output is `Linux` and `x86_64`. If your machine reports a different architecture, download the matching Argo CD CLI binary instead.

### 7.2 Download and install the CLI

```bash
cd /tmp
curl -sSL -o argocd-linux-amd64 \
  https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64
```

For a controlled or production installation, use a specific approved Argo CD release instead of the moving `latest` URL, and verify the downloaded binary according to the release's checksum/signature instructions.

### 7.3 Verify the CLI

```bash
argocd version --client
```

The command should print the client version. If the shell still reports `argocd: command not found`, check that `/usr/local/bin` is in `PATH` and start a new shell.

### 7.4 Connect the CLI to the Argo CD server

Keep the Linux master port-forward from Section 6.1 running. In another Linux master terminal, log in through the local forwarded port:

```bash
argocd login localhost:8080 \
  --username admin \
  --insecure
```

Enter the admin password when prompted. `--insecure` skips TLS certificate verification and is intended here for the initial self-signed lab endpoint. Prefer trusted TLS for a long-term environment.

Verify the connection:

```bash
argocd app list
```

An empty Application list is normal before Applications have been created.

### 7.5 Troubleshoot `connection refused` on `localhost:8080`

If the CLI returns an error such as:

```text
Failed to establish connection to localhost:8080: connect: connection refused
```

the local port-forward is not running or is no longer connected. This is a port-forward issue, not proof that an Application is broken.

On the Linux master, check the Argo CD server service and Pods:

```bash
kubectl get svc argocd-server -n argocd
kubectl get pods -n argocd
```

In **Terminal 1**, restart the port-forward and leave this terminal open:

```bash
kubectl port-forward --address 127.0.0.1 \
  svc/argocd-server -n argocd 8080:443
```

In **Terminal 2**, test the endpoint and reconnect:

```bash
curl -k https://localhost:8080/healthz
argocd login localhost:8080 --insecure
argocd app list
```

If using the Windows browser, keep the separate SSH tunnel from Section 6.2 running as well. The Linux CLI on the master needs the Kubernetes port-forward; the Windows browser additionally needs the SSH tunnel.

---

## 8. Connect Argo CD to Azure Repos

Argo CD needs read access to the private Azure Repos Git repository. This is separate from the Azure DevOps service connections used by the CI pipelines.

### 8.1 Important authentication distinction

There are two independent authentication paths:

1. **Azure DevOps CI to ACR:** the pipeline's Docker Registry service connection authenticates the pipeline so it can push images.
2. **Argo CD to Azure Repos:** Argo CD needs Git repository read credentials so it can clone the repository and read Helm charts and values.

The Kubernetes `acr-pull-secret` is a third, separate credential. It is used by Kubernetes to pull images from ACR. Do not use it as the Azure Repos credential.

### 8.2 Create a dedicated Azure Repos read identity

Use an approved dedicated identity for Argo CD repository access. Grant only the permissions needed to read the `Micro_App` repository. Do not use a personal account's broad credentials if a dedicated identity is available.

For Azure DevOps, create an approved credential for Git read access (for example, a narrowly scoped, expiring Personal Access Token if that is the organization's approved method). The credential should have only Code/Repositories read permission. Store it securely and establish a rotation process.

Never commit the token to the repository or put it in a plain-text YAML file.

### 8.3 Register the repository using the Argo CD CLI

Use the actual Azure Repos clone URL. For this project, the repository URL has been referenced as:

```text
https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App
```

Register it:

```bash
argocd repo add \
  https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App \
  --username <approved-git-username> \
  --password <repository-read-token>
```

Replace the placeholders with the approved username and token. Avoid placing the real token in shell history. Prefer an interactive secure input or your organization's secret-management process.

Check repository connectivity:

```bash
argocd repo list
```

The repository should show a successful connection. If it does not, inspect the URL, credentials, repository permissions and network connectivity from the Argo CD repo-server.

**Important: use one exact repository URL consistently.** In this project, the successful `argocd repo list` entry was:

```text
https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App
```

The `repoURL` in each Argo CD Application and the matching `sourceRepos` entry in `project.yaml` must use the same exact URL as the registered repository. The username prefix shown above is part of the registered URL in this setup. Do not copy a different URL form into the Application manifests.

If you use a different registered clone URL in another environment, update all three places consistently: the repository registration, the AppProject `sourceRepos` allowlist, and every Application `spec.source.repoURL`.

### 8.4 Troubleshoot Azure Repos HTTP 302 and repository URL mismatch

A repository may appear as `Successful` in `argocd repo list` while an Application still reports `ComparisonError`. Inspect both the repository registration and the Application source URL:

```bash
argocd repo list
argocd app get external-postgres-dev
```

In this project, the initial Application URL without the username prefix returned an HTTP `302` while the registered repository URL included `kartikeyaapp@`. The correction was to make the Application URL, AppProject allowlist and registered repository URL match exactly.

First ensure that the AppProject permits the exact registered URL. Then update the Application (only after the project allowlist is corrected):

```bash
argocd app set external-postgres-dev \
  --repo https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App
```

Refresh the Application and inspect its status:

```bash
argocd app get external-postgres-dev --hard-refresh
argocd app list
```

A successful comparison should remove `ComparisonError`. The Application may then show `OutOfSync` if the rendered Helm manifests differ from the live Kubernetes resources. `OutOfSync` is a comparison result, not necessarily a failure. Review the diff before syncing:

```bash
argocd app diff external-postgres-dev
```

Do not sync until you have reviewed the proposed ConfigMap or workload changes and checked whether the resources are still managed by a manual Helm release.

If the error remains, check the exact error message, repository credential validity, Azure DevOps repository read permissions, AppProject allowlist and connectivity from the Argo CD repo-server. Do not assume that every HTTP 302 is caused only by a URL mismatch.


#### Exact URL verification commands used in this project

The working URL is the username-prefixed URL below. Keep it identical in the repository registration, AppProject allowlist and all five Application manifests:

```text
https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App
```

Check the registered repository:

```bash
argocd repo list
```

Check the AppProject allowlist:

```bash
kubectl get appproject micro-app -n argocd \
  -o jsonpath='{.spec.sourceRepos[*]}{"\n"}'
```

Check the live Application URLs:

```bash
for app in external-postgres-dev auth-service-dev user-service-dev item-service-dev frontend-dev; do
  echo "===== $app ====="
  kubectl get application "$app" -n argocd \
    -o jsonpath='{.spec.source.repoURL}{"\n"}'
done
```

If one live Application still has the URL without `kartikeyaapp@`, correct its source URL in the YAML file, then apply that file. Example for Auth:

```bash
nano gitops/argocd/applications/dev/auth-service.yaml
kubectl apply -f gitops/argocd/applications/dev/auth-service.yaml
argocd app get auth-service-dev --hard-refresh
```

Do not update only the Application while leaving the AppProject allowlist or registered repository on a different URL. All three must match exactly.

### 8.5 Alternative: register the repository using a Kubernetes Secret

Argo CD supports repository credential Secrets. If using this method, create the Secret in the `argocd` namespace using the documented Argo CD repository Secret labels and fields. Supply the token through a secure secret-management workflow, not by committing a credential-bearing manifest.

Do not configure both CLI and Secret methods unnecessarily. Choose one method and document how its credential is rotated.

---

## 9. Create an AppProject

An AppProject defines which Git repositories, destination clusters/namespaces and resource types an Argo CD Application is allowed to use.

From the repository root on the Linux master, create the directory if it does not exist and open the file:

```bash
mkdir -p gitops/argocd
nano gitops/argocd/project.yaml
```

Paste the following YAML, save with `Ctrl+O`, press `Enter`, then exit with `Ctrl+X`:

Example:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: micro-app
  namespace: argocd
spec:
  description: Micro_App development workloads
  sourceRepos:
    - https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App
  destinations:
    - namespace: micro-app-dev
      server: https://kubernetes.default.svc
  namespaceResourceWhitelist:
    - group: "*"
      kind: "*"
```

Apply it:

```bash
kubectl apply -f gitops/argocd/project.yaml
```

Verify:

```bash
kubectl get appproject -n argocd
kubectl describe appproject micro-app -n argocd
```

For this project, after registering the repository, confirm that `spec.sourceRepos` contains the exact registered URL. If the registered URL is `https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App`, the AppProject must allow that exact value:

```yaml
sourceRepos:
  - https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App
```

If you change `project.yaml`, apply it and verify it before changing an Application:

```bash
kubectl apply -f gitops/argocd/project.yaml
kubectl get appproject micro-app -n argocd -o yaml
```

If an Application reports that a repository is not permitted in the project, compare its `spec.source.repoURL` with `spec.sourceRepos`. Add the exact intended repository URL to the project allowlist before updating the Application.

This is a starting example for the development namespace. Restrict allowed resource kinds and destinations further according to your security requirements. Do not grant broad cluster-scoped permissions unless the project genuinely requires them.

---

## 10. Create the Argo CD Applications

Create one Application per Helm release. This keeps the four services independently visible and makes it easier to troubleshoot and roll back one component without changing the others.

The examples below reuse the current chart paths and `values-dev.yaml` files. Confirm the actual repository URL and file names before applying.

### 10.1 External PostgreSQL configuration Application

The `external-postgres` chart creates the ConfigMaps consumed by the backend services. Deploy and verify it before relying on the backend Applications.

From the repository root, create the Applications directory (this also creates the parent directories) and open the file:

```bash
mkdir -p gitops/argocd/applications/dev
nano gitops/argocd/applications/dev/external-postgres.yaml
```

Paste and save this YAML (`Ctrl+O`, `Enter`, `Ctrl+X`):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: external-postgres-dev
  namespace: argocd
spec:
  project: micro-app
  source:
    repoURL: https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App
    targetRevision: main
    path: helm/external-postgres
    helm:
      releaseName: external-postgres
      valueFiles:
        - values-dev.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: micro-app-dev
  syncPolicy:
    syncOptions:
      - CreateNamespace=false
```

Apply:

```bash
kubectl apply -f gitops/argocd/applications/dev/external-postgres.yaml
```

Verify in Argo CD and Kubernetes:

```bash
argocd app get external-postgres-dev
kubectl get configmaps -n micro-app-dev
```

Confirm that these ConfigMaps exist:

```text
external-postgres-auth
external-postgres-user
external-postgres-item
```

The PostgreSQL server itself is external and is not created by this chart.

### 10.2 Auth Service Application

Open the file from the repository root:

```bash
nano gitops/argocd/applications/dev/auth-service.yaml
```

Paste and save this YAML (`Ctrl+O`, `Enter`, `Ctrl+X`):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: auth-service-dev
  namespace: argocd
spec:
  project: micro-app
  source:
    repoURL: https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App
    targetRevision: main
    path: helm/auth-service
    helm:
      releaseName: auth-service
      valueFiles:
        - values-dev.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: micro-app-dev
  syncPolicy:
    syncOptions:
      - CreateNamespace=false
```

### 10.3 User Service Application

Open the file from the repository root:

```bash
nano gitops/argocd/applications/dev/user-service.yaml
```

Paste and save this YAML (`Ctrl+O`, `Enter`, `Ctrl+X`):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: user-service-dev
  namespace: argocd
spec:
  project: micro-app
  source:
    repoURL: https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App
    targetRevision: main
    path: helm/user-service
    helm:
      releaseName: user-service
      valueFiles:
        - values-dev.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: micro-app-dev
  syncPolicy:
    syncOptions:
      - CreateNamespace=false
```

### 10.4 Item Service Application

Open the file from the repository root:

```bash
nano gitops/argocd/applications/dev/item-service.yaml
```

Paste and save this YAML (`Ctrl+O`, `Enter`, `Ctrl+X`):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: item-service-dev
  namespace: argocd
spec:
  project: micro-app
  source:
    repoURL: https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App
    targetRevision: main
    path: helm/item-service
    helm:
      releaseName: item-service
      valueFiles:
        - values-dev.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: micro-app-dev
  syncPolicy:
    syncOptions:
      - CreateNamespace=false
```

### 10.5 Frontend Application

Open the file from the repository root:

```bash
nano gitops/argocd/applications/dev/frontend.yaml
```

Paste and save this YAML (`Ctrl+O`, `Enter`, `Ctrl+X`):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: frontend-dev
  namespace: argocd
spec:
  project: micro-app
  source:
    repoURL: https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App
    targetRevision: main
    path: helm/frontend
    helm:
      releaseName: frontend-service
      valueFiles:
        - values-dev.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: micro-app-dev
  syncPolicy:
    syncOptions:
      - CreateNamespace=false
```

### 10.6 Apply the service Applications

After checking that the YAML files and repository paths are correct:

```bash
kubectl apply -f gitops/argocd/applications/dev/auth-service.yaml
kubectl apply -f gitops/argocd/applications/dev/user-service.yaml
kubectl apply -f gitops/argocd/applications/dev/item-service.yaml
kubectl apply -f gitops/argocd/applications/dev/frontend.yaml
```

You can also apply the whole directory:

```bash
kubectl apply -f gitops/argocd/applications/dev/
```

The directory apply command creates the Application resources. It does not guarantee that all applications are healthy or synchronized. Verify each Application separately.


### 10.7 Preserve existing Helm release names and transition Argo CD tracking safely

This project already had four working Helm releases before Argo CD was introduced. The Kubernetes resource names must remain the same as those releases. Set `spec.source.helm.releaseName` explicitly in each Application:

| Argo CD Application | Helm release name | Existing Kubernetes resources |
|---|---|---|
| `auth-service-dev` | `auth-service` | `Deployment/auth-service`, `Service/auth-service` |
| `user-service-dev` | `user-service` | `Deployment/user-service`, `Service/user-service` |
| `item-service-dev` | `item-service` | `Deployment/item-service`, `Service/item-service` |
| `frontend-dev` | `frontend-service` | `Deployment/frontend-service`, `Service/frontend-service` |
| `external-postgres-dev` | `external-postgres` | ConfigMaps from the external-postgres chart |

For example, the Auth Application must contain:

```yaml
source:
  repoURL: https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App
  targetRevision: main
  path: helm/auth-service
  helm:
    releaseName: auth-service
    valueFiles:
      - values-dev.yaml
```

Use the corresponding release name in the other Application files. Without `releaseName`, Argo CD uses the Application name as the Helm release name by default. That can render resources such as `auth-service-dev` instead of the existing `auth-service` resources.

#### Why `SharedResourceWarning` appeared

During this project's migration, the existing Deployment and Service carried tracking annotations from the previous Application identity. For example, the live Auth Deployment had:

```text
argocd.argoproj.io/tracking-id: auth-service:apps/Deployment:micro-app-dev/auth-service
```

The current Application was named `auth-service-dev`, so Argo CD expected:

```text
argocd.argoproj.io/tracking-id: auth-service-dev:apps/Deployment:micro-app-dev/auth-service
```

The old tracking ID was stale metadata from the earlier identity; there were no old Applications named `auth-service`, `user-service`, `item-service` or `frontend-service` in the `argocd` namespace. Argo CD reported `SharedResourceWarning` because the live resource's tracking ID still referred to the old identity.

#### Safe correction procedure

1. Confirm the existing Applications and workloads:

```bash
argocd app list
kubectl get deployments,services -n micro-app-dev
```

2. Confirm each Application uses the exact registered repository URL and the matching Helm `releaseName` shown in the table above.

3. Preview the difference before syncing. Start with one Application:

```bash
argocd app diff auth-service-dev
```

In this project's successful migration, the diff showed only the `argocd.argoproj.io/tracking-id` annotation on the existing Deployment and Service. There were no image, port, environment variable, replica or other workload changes.

4. If the diff contains only the expected tracking-ID changes, sync that Application:

```bash
argocd app sync auth-service-dev
argocd app get auth-service-dev
argocd app diff auth-service-dev
```

5. Confirm it reports `Synced` and `Healthy`, and that the diff is empty. Then repeat one at a time for User, Item and Frontend:

```bash
argocd app sync user-service-dev
argocd app get user-service-dev
argocd app diff user-service-dev

argocd app sync item-service-dev
argocd app get item-service-dev
argocd app diff item-service-dev

argocd app sync frontend-dev
argocd app get frontend-dev
argocd app diff frontend-dev
```

6. Verify all Applications and workloads:

```bash
argocd app list
kubectl get deployments,services -n micro-app-dev
```

In the completed project migration, all five Applications (`external-postgres-dev`, `auth-service-dev`, `user-service-dev`, `item-service-dev`, `frontend-dev`) reported `Synced` and `Healthy`; all four application Deployments remained available at `1/1`.

**Safety rules:**

- Never sync blindly. If the diff includes image, environment, port, selector, replica or other unexpected changes, stop and investigate before syncing.
- Do not manually edit or delete tracking annotations to clear the warning. Let a reviewed Argo CD sync update the tracking metadata.
- Do not uninstall the existing Helm releases to transfer tracking. `helm uninstall` can delete the Kubernetes resources.
- Once Argo CD becomes the deployment source of truth for these resources, do not run independent `helm upgrade` commands against the same releases. Make deployment changes in Git and let Argo CD apply them.
- Keep the existing Helm release names. The Application name and Helm release name do not have to be identical.
- A sync that only changes resource metadata should not change the Pod template or require a new application image rollout. Verify Deployment availability after the sync rather than assuming.

---

## 11. Synchronization strategy

### 11.1 Start with manual synchronization

For the first GitOps rollout, keep synchronization manual. This lets you inspect the rendered differences before Argo CD changes existing workloads.

The example Application manifests above intentionally omit `automated` synchronization.

List Applications:

```bash
argocd app list
```

Inspect one:

```bash
argocd app get auth-service-dev
```

Preview differences:

```bash
argocd app diff auth-service-dev
```

Synchronize only after reviewing the diff:

```bash
argocd app sync auth-service-dev
```

Repeat for the remaining Applications:

```bash
argocd app sync external-postgres-dev
argocd app sync user-service-dev
argocd app sync item-service-dev
argocd app sync frontend-dev
```

Verify:

```bash
argocd app list
argocd app get auth-service-dev
argocd app get user-service-dev
argocd app get item-service-dev
argocd app get frontend-dev
```

### 11.2 Enable automated synchronization after validation

Once manual sync has been tested and the Applications are healthy, automated synchronization can be enabled.

Example:

```yaml
syncPolicy:
  automated:
    selfHeal: true
  syncOptions:
    - CreateNamespace=false
```

- `automated`: Argo CD automatically applies changes detected in Git.
- `selfHeal: true`: Argo CD corrects supported live-resource drift back to the Git-defined desired state.
- `CreateNamespace=false`: Argo CD will not create the destination namespace. The namespace must already exist.

**Do not enable `prune: true` at the beginning.** Pruning can delete live resources that are no longer rendered from Git. Enable it only after you understand the resource ownership and have reviewed the deletion implications.

If you later choose to enable pruning, add it deliberately:

```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
  syncOptions:
    - CreateNamespace=false
```

Review the Application diff and deletion behavior before enabling this in any important environment.

---

### 11.3 Enable automated synchronization for all Dev Applications

After manual synchronization has been tested and all Applications are healthy, enable automated synchronization.

Run these commands from a machine where the Argo CD CLI is logged in:

```bash
argocd app set external-postgres-dev --sync-policy automated --self-heal
argocd app set auth-service-dev --sync-policy automated --self-heal
argocd app set user-service-dev --sync-policy automated --self-heal
argocd app set item-service-dev --sync-policy automated --self-heal
argocd app set frontend-dev --sync-policy automated --self-heal
```

These commands enable automated sync and self-healing for all five Dev Applications, including the external PostgreSQL ConfigMap chart.

Verify the policy:

```bash
argocd app get external-postgres-dev
argocd app get auth-service-dev
argocd app get user-service-dev
argocd app get item-service-dev
argocd app get frontend-dev
```

You can also list all Applications and inspect their sync and health status:

```bash
argocd app list
```

After this is enabled, when Azure DevOps commits a new image tag to the tracked Helm values file, Argo CD detects the Git change and automatically synchronizes the affected Application. With `--self-heal`, Argo CD also corrects supported live-resource drift to match Git.

**Important:** These commands do not enable pruning. Resources removed from the rendered manifests are not automatically deleted by this setting. Keep pruning disabled until resource ownership and deletion behavior have been reviewed.

To disable automated synchronization later:

```bash
argocd app set external-postgres-dev --sync-policy none
argocd app set auth-service-dev --sync-policy none
argocd app set user-service-dev --sync-policy none
argocd app set item-service-dev --sync-policy none
argocd app set frontend-dev --sync-policy none
```


## 12. Handle deployment dependencies

The backend services rely on ConfigMaps created by the `external-postgres` chart. The required Kubernetes Secrets are also prerequisites.

Before syncing backend Applications, confirm:

```bash
kubectl get configmap external-postgres-auth -n micro-app-dev
kubectl get configmap external-postgres-user -n micro-app-dev
kubectl get configmap external-postgres-item -n micro-app-dev

kubectl get secret dev-db-secret -n micro-app-dev
kubectl get secret acr-pull-secret -n micro-app-dev
```

A practical first rollout order is:

1. External PostgreSQL ConfigMaps.
2. Auth Service.
3. User Service.
4. Item Service.
5. Frontend.

Argo CD Applications are independent resources. Creating all of them at once does not automatically guarantee this order. For the first rollout, sync them in the order above and verify each stage.

If you later automate dependency ordering, use Argo CD sync waves or another explicitly designed dependency mechanism. Do not assume that separate Applications will automatically wait for one another.

---

## 13. Root Application (App of Apps pattern)

After the individual Applications have been tested, you can add a root Application to manage the child Application manifests.

This is optional for the first rollout. It is useful when you want Argo CD to manage the set of development Applications from one Git path.

From the repository root on the Linux master, create the directory if needed and open the file:

```bash
mkdir -p gitops/argocd
nano gitops/argocd/root-application.yaml
```

Paste and save the YAML below (`Ctrl+O`, `Enter`, `Ctrl+X`).

This is a GitOps manifest file in your repository. It is not a file that you create inside the Kubernetes `argocd` namespace. When applied, it creates an Argo CD `Application` resource in the `argocd` namespace.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: micro-app-dev-root
  namespace: argocd
spec:
  project: micro-app
  source:
    repoURL: https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App
    targetRevision: main
    path: gitops/argocd/applications/dev
    directory:
      recurse: true
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    syncOptions:
      - CreateNamespace=false
```

Before applying the root Application, confirm that the directory contains only valid Argo CD Application manifests intended for this root. Do not put unrelated YAML files in that directory.

Commit and push the file to the tracked Azure Repos branch, then apply it from a machine with the correct Kubernetes context and repository checkout:

```bash
git add gitops/argocd/root-application.yaml
git commit -m "Add Argo CD root application"
git push origin main

kubectl apply -f gitops/argocd/root-application.yaml
```

Verify:

```bash
argocd app get micro-app-dev-root
argocd app list
```

The root Application creates/manages the child Application objects. The child Applications deploy the Helm charts into `micro-app-dev`.

Do not add a root Application until the child Application manifests have been tested individually. This makes initial troubleshooting much easier.

---

## 14. CI-to-CD end-to-end test

After Argo CD is configured, test the complete workflow with one service first. Auth Service is a suitable first test.

### 14.1 Record the current deployed image

```bash
kubectl get deployment auth-service -n micro-app-dev \
  -o jsonpath='{.spec.template.spec.containers[*].image}'
echo
```

If the Deployment name differs, find the actual name:

```bash
kubectl get deployments -n micro-app-dev
```

Record the current image tag and Application sync status.

### 14.2 Make a small application source change

Make a safe, identifiable change to the Auth Service source code and push it to the configured branch.

### 14.3 Run the Auth CI pipeline

The pipeline should:

1. Build and test the Auth Service.
2. Build the Docker image.
3. Push the new image tag to ACR.
4. Update `helm/auth-service/values-dev.yaml`.
5. Commit and push the Helm values update to `main`.

The resulting Git commit is the deployment change Argo CD observes.

### 14.4 Verify the new image tag in Git

From the repository:

```bash
git pull origin main
grep -A4 '^image:' helm/auth-service/values-dev.yaml
```

Confirm that the tag matches the image published by the pipeline.

### 14.5 Verify the image in ACR

Use the Azure CLI or Azure Portal to confirm that the new Auth image tag exists in `microappksacr01`.

Example:

```bash
az acr repository show-tags \
  --name microappksacr01 \
  --repository auth-service \
  --output table
```

### 14.6 Verify Argo CD detects the Git change

```bash
argocd app get auth-service-dev
argocd app diff auth-service-dev
```

With manual sync enabled, review the diff and then run:

```bash
argocd app sync auth-service-dev
```

With automated sync enabled, Argo CD should apply the new desired state after detecting the Git commit. Check the Application status rather than assuming deployment has completed.

### 14.7 Verify Kubernetes rollout

```bash
kubectl rollout status deployment/auth-service \
  -n micro-app-dev \
  --timeout=300s
```

Check the running image:

```bash
kubectl get deployment auth-service -n micro-app-dev \
  -o jsonpath='{.spec.template.spec.containers[*].image}'
echo
```

Check Pods:

```bash
kubectl get pods -n micro-app-dev -o wide
```

Check events if the rollout fails:

```bash
kubectl get events -n micro-app-dev \
  --sort-by=.lastTimestamp
```

Once Auth works, repeat the same test for User, Item and Frontend.

---

## 15. Operational verification commands

### 15.1 Argo CD Applications

```bash
argocd app list
argocd app get external-postgres-dev
argocd app get auth-service-dev
argocd app get user-service-dev
argocd app get item-service-dev
argocd app get frontend-dev
```

### 15.2 Kubernetes workloads and Services

```bash
kubectl get deployments -n micro-app-dev
kubectl get pods -n micro-app-dev -o wide
kubectl get services -n micro-app-dev
kubectl get configmaps -n micro-app-dev
```

### 15.3 Frontend access

The Dev frontend Service is expected to use NodePort `30080`, based on the existing project configuration.

Verify:

```bash
kubectl get service -n micro-app-dev
```

Then access the frontend using a reachable Kubernetes node IP and port:

```text
http://<reachable-kubernetes-node-ip>:30080
```

Confirm that the actual Service is configured with NodePort `30080` before using the URL. Firewall and VirtualBox networking must also permit access.

### 15.4 Inspect a failed Pod

```bash
kubectl describe pod <pod-name> -n micro-app-dev
kubectl logs <pod-name> -n micro-app-dev --all-containers=true --tail=100
```

For a previous container instance:

```bash
kubectl logs <pod-name> -n micro-app-dev \
  --all-containers=true \
  --previous \
  --tail=100
```

---

## 16. Rollback and recovery

### 16.1 Preferred GitOps rollback method

With GitOps, Git is the desired-state source. If a new image causes a problem:

1. Identify the last known-good image tag.
2. Revert the commit that changed the Helm image tag, or create a new commit restoring the known-good tag.
3. Push the correction to the tracked branch.
4. Let Argo CD detect the corrected desired state.
5. If sync is manual, review the diff and sync the Application.
6. Verify the Kubernetes rollout and application behavior.

Example:

```yaml
image:
  repository: microappksacr01.azurecr.io/auth-service
  tag: "<known-good-tag>"
  pullPolicy: Always
```

Use the actual known-good tag. Do not guess or copy a tag from a different service.

### 16.2 Argo CD history

```bash
argocd app history auth-service-dev
```

Inspect the history before selecting a recovery action. A Git revert is generally easier to audit because it records the desired-state correction in the repository.

### 16.3 Avoid competing rollback methods

Do not use `helm rollback` as the normal recovery method while Argo CD is actively managing the same release. Argo CD may reconcile the resource back to the version declared in Git.

For an Argo CD-managed application, correct Git first and let Argo CD reconcile it.

---

## 17. Secrets and security considerations

Never commit these values to Git:

- ACR pull credentials.
- PostgreSQL passwords.
- Azure DevOps tokens.
- Argo CD repository tokens.
- Private keys or certificates.

Keep the existing Kubernetes Secrets outside the Helm values files and outside the Git repository:

```text
micro-app-dev:
  acr-pull-secret
  dev-db-secret
```

The Helm values files should contain Secret names, not Secret data. For example:

```yaml
imagePullSecrets:
  - name: acr-pull-secret

database:
  configMapName: external-postgres-auth
  existingSecret: dev-db-secret
```

Recommended controls:

- Use a dedicated, read-only Azure Repos identity for Argo CD.
- Rotate repository credentials according to policy.
- Restrict who can modify `main` and the `gitops/` and `helm/` directories.
- Protect pipeline credentials and avoid printing them in logs.
- Restrict Argo CD project destinations and source repositories.
- Change the initial Argo CD admin password.
- Use trusted TLS for long-term UI access.
- Keep Kubernetes Secrets out of Git unless using an approved encrypted-secret solution.
- Back up Argo CD configuration and important GitOps manifests.

---

## 18. Troubleshooting

| Symptom | Checks and likely cause |
|---|---|
| Repository connection failed | Verify Azure Repos URL, token, read permission, expiry and repo-server network access |
| HTTP 302 or repository not permitted | Make the registered repo URL, AppProject `sourceRepos` and every Application `repoURL` exactly identical; this project uses the username-prefixed URL documented in Section 8.4 |
| `SharedResourceWarning` after adopting existing Helm resources | Check `argocd app diff`; if only tracking-ID annotations differ and `releaseName` matches the existing Helm release, sync one Application at a time as documented in Section 10.7 |
| Argo CD renders resource names with `-dev` suffix | Set `spec.source.helm.releaseName` to the existing Helm release name; do not rename or uninstall the existing release |
| Application is `Unknown` or comparison fails | Inspect repository connectivity, chart path, values file path and YAML syntax |
| Application is `OutOfSync` | Run `argocd app diff <app-name>` and inspect the desired/live differences |
| Application is `Synced` but Pods are unhealthy | Inspect Deployment rollout, Pod events, container logs, image and application configuration |
| `ImagePullBackOff` | Verify ACR image/tag, `acr-pull-secret` in the target namespace and `imagePullSecrets` rendered in the Deployment |
| ConfigMap not found | Verify the external-postgres Application was synced and the expected ConfigMap exists |
| Database connection failed | Verify DB Secret, ConfigMap values, PostgreSQL availability, firewall and network route |
| Argo CD keeps reverting a manual change | This is expected when Git is the desired state; update Git rather than editing the live resource |
| Argo CD does not deploy a new image | Verify CI pushed the Helm values commit to the tracked branch and the Application points to the correct chart/value file |
| Sync fails due to ownership/conflict | Check whether the resource is still managed by a manual Helm release or another controller; resolve ownership before retrying |

Useful commands:

```bash
argocd app get auth-service-dev
argocd app diff auth-service-dev
kubectl get events -n micro-app-dev --sort-by=.lastTimestamp
kubectl get pods -n micro-app-dev -o wide
kubectl describe deployment auth-service -n micro-app-dev
```

---

## 19. Rebuild order from a clean environment

Use this sequence when rebuilding the GitOps portion of the project:

1. Prepare the Kubernetes cluster and verify all required nodes are Ready.
2. Create or verify the `micro-app-dev` namespace.
3. Create or restore `acr-pull-secret` in `micro-app-dev`.
4. Create or restore `dev-db-secret` in `micro-app-dev`.
5. Confirm that the external PostgreSQL server and required databases are available.
6. Confirm that Azure DevOps CI pipelines can build and push images to ACR.
7. Confirm that the Helm charts and Dev values files are committed to Azure Repos.
8. Install Argo CD.
9. Verify Argo CD Pods and UI access.
10. Configure Argo CD read access to Azure Repos.
11. Create and apply the `micro-app` AppProject.
12. Create and sync `external-postgres-dev`.
13. Verify all three external PostgreSQL ConfigMaps.
14. Set each Application's Helm `releaseName` to the existing release name and review diffs before sync.
15. Sync Auth, User, Item and Frontend one at a time; verify tracking annotations and health.
16. Verify all workloads, Services, image tags and application connectivity.
17. Test one CI-to-CD image update.
18. Enable automated sync only after the manual process is verified.
19. Add the root Application only after the child Applications work correctly.

---

## 20. Final implementation checklist

### Argo CD foundation

- [ ] `argocd` namespace exists.
- [ ] Argo CD Pods are Ready.
- [ ] Argo CD UI is accessible from an approved administration machine.
- [ ] Initial admin password has been changed.
- [ ] Azure Repos connection is successful.
- [ ] Repository credentials are stored securely and have a rotation plan.
- [ ] `micro-app` AppProject is created and verified.

### Kubernetes prerequisites

- [ ] Kubernetes nodes are Ready.
- [ ] `micro-app-dev` namespace exists.
- [ ] `acr-pull-secret` exists in `micro-app-dev`.
- [ ] `dev-db-secret` exists in `micro-app-dev`.
- [ ] External PostgreSQL is reachable.
- [ ] External PostgreSQL ConfigMaps exist.

### Applications

- [ ] `external-postgres-dev` is healthy.
- [ ] `auth-service-dev` is healthy.
- [ ] `user-service-dev` is healthy.
- [ ] `item-service-dev` is healthy.
- [ ] `frontend-dev` is healthy.
- [ ] All Applications use the intended Azure Repos branch and Helm chart path.
- [ ] Each Application uses the correct environment-specific values file.
- [ ] No credentials are committed to Git.

### CI-to-CD

- [ ] Azure DevOps CI builds and tests each service.
- [ ] Each pipeline pushes its image to ACR.
- [ ] Each pipeline updates the correct Helm image tag.
- [ ] Each pipeline commits and pushes the values change to Git.
- [ ] Argo CD detects the Git change.
- [ ] Argo CD synchronizes the new image version.
- [ ] Kubernetes rollout succeeds.
- [ ] Application functionality is verified.

---

## 21. Final architecture summary

The final responsibility split is:

```text
Azure DevOps CI
  |
  | Build, test, Docker build and ACR push
  | Update Helm image tag and push Git commit
  v
Azure Repos (main)
  |
  | Desired state: Helm chart + values-dev.yaml
  v
Argo CD
  |
  | Detect, compare and synchronize
  v
Self-managed Kubernetes
  |
  +-- Auth Service
  +-- User Service
  +-- Item Service
  +-- Frontend
  |
  +-- External PostgreSQL configuration
  |
  +-- External PostgreSQL server (outside cluster)
```

**Key principle:** Azure DevOps CI creates and publishes the image; Git records which image version should run; Argo CD deploys and continuously reconciles that Git-defined configuration to Kubernetes.
