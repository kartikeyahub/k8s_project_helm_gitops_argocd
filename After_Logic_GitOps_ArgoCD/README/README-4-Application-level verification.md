# Micro_App – Complete CI/CD and GitOps Deployment Guide

This document describes the end-to-end build, release, deployment, and verification workflow for all four Micro_App components:

- Auth Service
- User Service
- Item Service
- Frontend

The project uses Azure DevOps for CI, Azure Container Registry (ACR) for image storage, Helm for Kubernetes manifests, and Argo CD for GitOps-based deployment to a self-managed Kubernetes cluster.

> **Scope:** This guide documents the known project configuration and the validation workflow. It does not assume that every API has a `/health` endpoint. Use the actual routes implemented in each service when testing application functionality.

---

## 1. Architecture overview

```text
Developer
   |
   | Git push to main
   v
Azure Repos – Micro_App
   |
   | Azure DevOps CI pipeline (component-specific)
   v
Build and test application
   |
   | Build and push Docker image
   v
Azure Container Registry
   |
   | Update image tag in Helm values-dev.yaml
   v
Azure Repos – Helm configuration
   |
   | Argo CD detects Git change
   | Manual sync (current configuration)
   v
Self-managed Kubernetes cluster
   |
   +-- micro-app-dev
       +-- auth-service
       +-- user-service
       +-- item-service
       +-- frontend-service
       +-- external PostgreSQL configuration
```

### Project configuration

| Item | Configuration |
|---|---|
| Azure Resource Group | `rg-microapp-dev-centralindia` |
| Azure region | `centralindia` |
| ACR | `microappksacr01` |
| ACR login server | `microappksacr01.azurecr.io` |
| Azure DevOps project/repository | `Micro_App` |
| Git branch | `main` |
| Docker Registry service connection | `sc-microapp-acr-docker` |
| Kubernetes namespace | `micro-app-dev` |
| Kubernetes master | `192.168.56.10` |
| ACR pull Secret | `acr-pull-secret` |
| Frontend NodePort | `30080` |
| PostgreSQL endpoint | `192.168.56.14:5432` |

The Kubernetes cluster is self-managed in VirtualBox. It is not an AKS cluster.

---

## 2. Repository structure

The repository contains application source, Docker build files, CI pipeline definitions, Helm charts, and Argo CD Application manifests.

```text
Micro_App/
├── auth-service/
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
├── user-service/
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
├── item-service/
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
├── frontend/
│   ├── fdata/
│   ├── Dockerfile
│   └── nginx.conf
├── pipelines/
│   ├── auth-service-ci.yml
│   ├── user-service-ci.yml
│   ├── item-service-ci.yml
│   └── frontend-ci.yml
├── helm/
│   ├── external-postgres/
│   ├── auth-service/
│   ├── user-service/
│   ├── item-service/
│   └── frontend/
└── gitops/
    └── argocd/
        ├── project.yaml
        ├── root-application.yaml
        └── applications/
            └── dev/
                ├── external-postgres.yaml
                ├── auth-service.yaml
                ├── user-service.yaml
                ├── item-service.yaml
                └── frontend.yaml
```

Confirm the actual files in the working checkout before running commands; names or paths may differ if the repository has since changed.

---

## 3. Azure DevOps CI and ACR

Each component has its own CI pipeline. The pipeline should build and test that component, build its Docker image, and push the image to ACR.

### Service connections

- Use `sc-microapp-acr-docker` for Docker@2 registry login/build/push tasks.
- `sc-microapp-acr-push` is an Azure Resource Manager service connection for Azure resource operations where required. It is not a substitute for the Docker Registry service connection in Docker@2 tasks.
- The Kubernetes cluster uses its own image-pull authentication. The Azure DevOps service connection does not automatically authenticate Kubernetes nodes.

### ACR image naming

The expected registry is:

```text
microappksacr01.azurecr.io
```

The repository names and tags must match the values in each component's Helm `values-dev.yaml` and the pipeline configuration. Do not assume a tag; read the actual pipeline run and Helm values.

### Verify images in ACR

In Azure CLI:

```bash
az acr repository list \
  --name microappksacr01 \
  --output table
```

List tags for an individual repository (replace the repository name with the actual configured name):

```bash
az acr repository show-tags \
  --name microappksacr01 \
  --repository auth-service \
  --output table
```

Repeat for `user-service`, `item-service`, and the actual frontend repository name.

### CI completion checklist

For each component, confirm:

- [ ] The pipeline ran successfully.
- [ ] Application build/test steps completed successfully.
- [ ] Docker image build completed successfully.
- [ ] Image push to ACR completed successfully.
- [ ] The expected image tag is visible in ACR.
- [ ] The matching Helm development values file references that tag.

---

## 4. Kubernetes prerequisites

Connect to the Kubernetes master and check cluster health before deploying:

```bash
kubectl get nodes -o wide
kubectl get pods -n micro-app-dev -o wide
kubectl get services -n micro-app-dev
```

All required nodes should be `Ready`. Resolve any node or storage issue before proceeding with application rollout.

Check the image-pull Secret in the target namespace:

```bash
kubectl get secret acr-pull-secret -n micro-app-dev
```

If the Secret is missing, create or refresh it using the approved ACR pull identity and credentials for this environment. Do not put registry passwords in Git, pipeline YAML, or this README.

The Secret must be referenced by the workload pod template, for example through the chart's `imagePullSecrets` setting. Confirm the actual chart key and rendered Deployment rather than assuming a values structure.

```bash
kubectl get deployment auth-service -n micro-app-dev \
  -o jsonpath='{.spec.template.spec.imagePullSecrets}'; echo
```

Repeat for the other Deployments.

---

## 5. Helm configuration

Each application chart has a development values file:

```text
helm/auth-service/values-dev.yaml
helm/user-service/values-dev.yaml
helm/item-service/values-dev.yaml
helm/frontend/values-dev.yaml
```

For each component, check:

1. Image repository points to the correct ACR repository.
2. Image tag matches the successful CI build.
3. Image pull Secret reference is correct.
4. Service and container ports match the application.
5. Environment variables and ConfigMap/Secret references are correct.

Validate a chart before committing changes:

```bash
helm lint helm/auth-service -f helm/auth-service/values-dev.yaml

helm template auth-service helm/auth-service \
  -n micro-app-dev \
  -f helm/auth-service/values-dev.yaml
```

Repeat for User, Item, and Frontend using their chart paths and release names.

> **GitOps ownership:** Argo CD is managing these application resources. After the handoff to Argo CD, update the Helm values in Git and sync the Argo CD Application. Do not independently run `helm upgrade` for the same releases, as that creates competing deployment workflows.

---

## 6. Argo CD Applications

The development Argo CD Applications are:

| Component | Argo CD Application | Helm release | Chart path |
|---|---|---|---|
| External PostgreSQL configuration | `external-postgres-dev` | `external-postgres` | `helm/external-postgres` |
| Auth Service | `auth-service-dev` | `auth-service` | `helm/auth-service` |
| User Service | `user-service-dev` | `user-service` | `helm/user-service` |
| Item Service | `item-service-dev` | `item-service` | `helm/item-service` |
| Frontend | `frontend-dev` | `frontend-service` | `helm/frontend` |

The source repository URL registered in Argo CD is:

```text
https://kartikeyaapp@dev.azure.com/kartikeyaapp/Micro_App/_git/Micro_App
```

The Applications target the `main` branch, use `values-dev.yaml`, and deploy to namespace `micro-app-dev`.

### Check Argo CD status

```bash
argocd app list
```

Expected application names:

```text
external-postgres-dev
auth-service-dev
user-service-dev
item-service-dev
frontend-dev
```

Check an individual Application:

```bash
argocd app get auth-service-dev
```

### Sync after a Helm values change

The current configuration uses manual synchronization. After the new image tag is committed and pushed to `main`, sync the corresponding Application:

```bash
argocd app sync auth-service-dev
argocd app wait auth-service-dev --health --timeout 300
```

Repeat for the other components:

```bash
argocd app sync user-service-dev
argocd app wait user-service-dev --health --timeout 300

argocd app sync item-service-dev
argocd app wait item-service-dev --health --timeout 300

argocd app sync frontend-dev
argocd app wait frontend-dev --health --timeout 300
```

External PostgreSQL configuration normally does not need to be synced for an application-only image update. Sync it when its own chart or configuration changes.

---

## 7. Component-by-component deployment and verification

Use the following sequence for each service:

1. Make or confirm the intended application source change.
2. Commit and push the source change to `main`.
3. Run the component's Azure DevOps CI pipeline.
4. Confirm the new image tag exists in ACR.
5. Update that component's `values-dev.yaml` to the new image tag.
6. Commit and push the Helm values change.
7. Sync the matching Argo CD Application.
8. Verify the Deployment image, rollout, pods, and application behaviour.

### 7.1 Auth Service

Known application-level verification change:

```java
@GetMapping("/health")
public String health() {
    return "Auth Service is UP - Argo";
}
```

The endpoint path is:

```text
/auth/health
```

Check the deployed image:

```bash
kubectl get deployment auth-service -n micro-app-dev \
  -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
```

Check rollout and pods:

```bash
kubectl rollout status deployment/auth-service -n micro-app-dev
kubectl get pods -n micro-app-dev -o wide
```

Test the endpoint from the Kubernetes master. In Terminal 1:

```bash
kubectl port-forward -n micro-app-dev \
  svc/auth-service 8080:8080 --address 0.0.0.0
```

In Terminal 2:

```bash
curl http://localhost:8080/auth/health
```

Expected response for the shown code:

```text
Auth Service is UP - Argo
```

To test from a Windows machine that can reach the Kubernetes master:

```text
http://192.168.56.10:8080/auth/health
```

Keep the port-forward terminal running while testing.

### 7.2 User Service

Check the deployed image:

```bash
kubectl get deployment user-service -n micro-app-dev \
  -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
```

Check rollout and pods:

```bash
kubectl rollout status deployment/user-service -n micro-app-dev
kubectl get pods -n micro-app-dev -o wide
```

Forward the service port:

```bash
kubectl port-forward -n micro-app-dev \
  svc/user-service 8081:8081 --address 0.0.0.0
```

Use the actual User Service API route implemented in the current source code to test it:

```bash
curl -i http://localhost:8081/<actual-user-api-route>
```

Replace `<actual-user-api-route>` with a real route from the User Service controller. Do not assume `/health` exists.

### 7.3 Item Service

Check the deployed image:

```bash
kubectl get deployment item-service -n micro-app-dev \
  -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
```

Check rollout and pods:

```bash
kubectl rollout status deployment/item-service -n micro-app-dev
kubectl get pods -n micro-app-dev -o wide
```

Forward the service port:

```bash
kubectl port-forward -n micro-app-dev \
  svc/item-service 8082:8082 --address 0.0.0.0
```

Use the actual Item Service API route implemented in the current source code:

```bash
curl -i http://localhost:8082/<actual-item-api-route>
```

Replace `<actual-item-api-route>` with a real route from the Item Service controller. Do not assume `/health` exists.

### 7.4 Frontend

The frontend has a redesigned UI in the `frontend/fdata` application files. Validate that the deployed frontend image contains the latest committed design.

Check the deployed image:

```bash
kubectl get deployment frontend-service -n micro-app-dev \
  -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
```

Check rollout and service:

```bash
kubectl rollout status deployment/frontend-service -n micro-app-dev
kubectl get service frontend-service -n micro-app-dev
kubectl get pods -n micro-app-dev -o wide
```

Open the frontend from a machine that can reach the Kubernetes master:

```text
http://192.168.56.10:30080
```

Verify the redesigned page, navigation, layout, styling, and application interactions. Also use browser developer tools to check for failed network requests or missing static assets.

---

## 8. Complete deployment verification

### Kubernetes resources

```bash
kubectl get deployments -n micro-app-dev
kubectl get pods -n micro-app-dev -o wide
kubectl get services -n micro-app-dev
```

### Confirm the images running in all Deployments

```bash
for deployment in auth-service user-service item-service frontend-service; do
  echo "===== ${deployment} ====="
  kubectl get deployment "${deployment}" -n micro-app-dev \
    -o jsonpath='{.spec.template.spec.containers[*].image}'; echo
done
```

Compare the returned image tags with the intended tags in the four Helm development values files and the corresponding successful ACR pipeline runs.

### Argo CD final status

```bash
argocd app list
```

The four application Applications should show:

- Sync Status: `Synced`
- Health Status: `Healthy`

The `external-postgres-dev` Application should also remain healthy.

### Application-level checks

- [ ] Auth Service `/auth/health` returns `Auth Service is UP - Argo`.
- [ ] User Service actual API route responds as expected.
- [ ] Item Service actual API route responds as expected.
- [ ] Frontend opens on `http://192.168.56.10:30080`.
- [ ] Redesigned frontend assets load without browser errors.
- [ ] Frontend-to-backend interactions work as expected.
- [ ] Database-backed operations work where applicable.

---

## 9. Troubleshooting

### Pod is in ImagePullBackOff

```bash
kubectl describe pod <pod-name> -n micro-app-dev
kubectl get secret acr-pull-secret -n micro-app-dev
```

Check the ACR image repository and tag, the Secret in the same namespace, and the Deployment's `imagePullSecrets` reference.

### Deployment does not become ready

```bash
kubectl describe deployment <deployment-name> -n micro-app-dev
kubectl get pods -n micro-app-dev -o wide
kubectl logs deployment/<deployment-name> -n micro-app-dev
```

For a previous container instance:

```bash
kubectl logs <pod-name> -n micro-app-dev --previous
```

### Argo CD shows OutOfSync

```bash
argocd app get <application-name>
argocd app diff <application-name>
```

Check that the intended Helm values change was committed and pushed to the correct branch and path. Then refresh or sync the Application as appropriate.

### Port-forward connection fails

Confirm the Service and its endpoints:

```bash
kubectl get svc auth-service -n micro-app-dev
kubectl get endpoints auth-service -n micro-app-dev
```

Ensure the port-forward command is still running. A port-forward is temporary and stops when its terminal process exits.

### Frontend loads but API calls fail

Check browser developer tools, frontend API base URL/configuration, Kubernetes Service names and ports, and backend logs. Do not assume that a successful frontend page load proves backend connectivity.

---

## 10. Rollback

Because Argo CD manages the resources, prefer reverting the Git change that introduced the unwanted image tag or configuration. Push the revert to `main`, then sync the affected Application:

```bash
argocd app sync auth-service-dev
argocd app wait auth-service-dev --health --timeout 300
```

Use the corresponding Application name for User, Item, or Frontend.

Avoid running a separate `helm upgrade` while Argo CD is managing the same release.

---

## 11. Final release checklist

| Stage | Auth | User | Item | Frontend |
|---|---:|---:|---:|---:|
| Source change committed | [ ] | [ ] | [ ] | [ ] |
| CI pipeline successful | [ ] | [ ] | [ ] | [ ] |
| New image available in ACR | [ ] | [ ] | [ ] | [ ] |
| Helm development tag updated | [ ] | [ ] | [ ] | [ ] |
| Git change pushed to `main` | [ ] | [ ] | [ ] | [ ] |
| Argo CD Application synced | [ ] | [ ] | [ ] | [ ] |
| Deployment rollout successful | [ ] | [ ] | [ ] | [ ] |
| Application behaviour verified | [ ] | [ ] | [ ] | [ ] |

### Final result

A release is considered validated only after the CI pipeline succeeds, the expected image is available in ACR, the Helm tag in Git matches that image, Argo CD reports the Application as Synced and Healthy, and the running application behaviour is verified.

For the Auth Service, the `/auth/health` response shown above is the known application-level check. For User and Item, use their actual implemented controller routes. For Frontend, verify the redesigned UI and its backend interactions in the browser.
