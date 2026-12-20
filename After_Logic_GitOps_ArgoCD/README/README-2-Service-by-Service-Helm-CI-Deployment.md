# README 2 -- Micro_App Helm and Kubernetes Deployment

## 1. Purpose

This guide documents how to deploy the four Micro_App components to the
self-managed Kubernetes cluster using the existing Helm charts:

- Auth Service
- User Service
- Item Service
- Frontend

It covers the external PostgreSQL configuration chart, private ACR image
pulls, environment-specific Helm values, deployment verification,
upgrades, rollback, cleanup and rebuild order.

This guide assumes the shared Azure DevOps and ACR foundation is
prepared as described in **README 1 -- Azure DevOps CI, ACR and
Repository Security**.

**Scope boundary:** Azure DevOps service connections and repository
permissions belong in README 1. Argo CD installation, GitOps Application
manifests and automated reconciliation belong in README 3. This guide
explains Helm and Kubernetes deployment, including the configuration
that Argo CD will later consume.

> **Status discipline:** Commands and configuration examples below
describe the intended implementation. Always verify the current
repository and cluster before applying them. A historical successful
deployment or Helm release status does not prove that the current Pods
are healthy.

## 2. Implementation order

The implementation is organised around the actual repository folders.
For each component, complete Helm preparation first, then create and run
its CI pipeline, verify the ACR image, update the Helm image tag, deploy,
and verify the workload. Complete one component before moving to the
next.

The implementation is organised around the actual repository folders:

``` text
Micro_App/
├── auth-service/
├── user-service/
├── item-service/
├── frontend/
├── pipelines/
├── helm/
│   ├── auth-service/
│   ├── user-service/
│   ├── item-service/
│   ├── frontend/
│   └── external-postgres/
└── docs/
```

For **each service**, follow the same sequence:

1.  Inspect the application and Dockerfile.
2.  Update that service's Helm chart for ACR and Kubernetes image
    pulling.
3.  Render and validate the Helm chart.
4.  Create that service's Azure DevOps pipeline YAML.
5.  Create the pipeline in Azure DevOps.
6.  Run the pipeline and verify the image in ACR.
7.  Update/verify the Helm image tag and deploy the service.
8.  Verify the rollout and application.

This order keeps each component self-contained. Complete and verify one
service before moving to the next.

### Service implementation order

  --------------------------------------------------------------------------------------------------------
              Order Component     Helm chart            Pipeline YAML                     ACR repository
  ----------------- ------------- --------------------- --------------------------------- ----------------
                  1 Auth Service  `helm/auth-service`   `pipelines/auth-service-ci.yml`   `auth-service`

                  2 User Service  `helm/user-service`   `pipelines/user-service-ci.yml`   `user-service`

                  3 Item Service  `helm/item-service`   `pipelines/item-service-ci.yml`   `item-service`

                  4 Frontend      `helm/frontend`       `pipelines/frontend-ci.yml`       `frontend`
  --------------------------------------------------------------------------------------------------------

The `external-postgres` chart is a shared prerequisite for the three
backend services. It does not build or publish an application image and
does not need a component CI pipeline.

------------------------------------------------------------------------

## 2. Shared prerequisites -- complete once

Before working on individual services, verify the shared foundation from
README 1.

### 2.1 Azure and ACR

  Setting                              Value
  ------------------------------------ --------------------------------
  Azure Resource Group                 `rg-microapp-dev-centralindia`
  Region                               `centralindia`
  ACR                                  `microappksacr01`
  ACR login server                     `microappksacr01.azurecr.io`
  Azure DevOps project/repository      `Micro_App`
  Branch                               `main`
  Docker Registry service connection   `sc-microapp-acr-docker`

Check ACR:

``` bash
az acr show \
  --name microappksacr01 \
  --resource-group rg-microapp-dev-centralindia \
  --query "{Name:name,LoginServer:loginServer,AdminEnabled:adminUserEnabled}" \
  --output table
```

The Docker@2 task uses the Docker Registry service connection
`sc-microapp-acr-docker`. Do not use the Azure Resource Manager service
connection as the Docker@2 `containerRegistry` value.

### 2.2 Kubernetes cluster

Run on the self-managed Kubernetes master:

``` bash
kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide
kubectl get namespace micro-app-dev
```

Target Dev namespace:

``` text
micro-app-dev
```

Do not continue if the current context is the wrong cluster or required
nodes are NotReady.

### 2.3 Kubernetes Secrets

Confirm the Dev database and registry pull Secrets exist:

``` bash
kubectl get secret dev-db-secret -n micro-app-dev
kubectl get secret acr-pull-secret -n micro-app-dev
```

The database Secret is expected to contain:

``` text
DB_USERNAME
DB_PASSWORD
```

The ACR Secret should be type:

``` text
kubernetes.io/dockerconfigjson
```

Do not print, decode, commit or paste Secret values.

### 2.4 External PostgreSQL configuration

The backend services use the external PostgreSQL server:

``` text
192.168.56.14:5432
```

The external PostgreSQL chart creates:

``` text
external-postgres-auth
external-postgres-user
external-postgres-item
```

Deploy or verify this shared chart before deploying the backend
services:

``` bash
helm upgrade --install external-postgres ./helm/external-postgres \
  --namespace micro-app-dev \
  --create-namespace \
  -f ./helm/external-postgres/values-dev.yaml
```

Verify:

``` bash
kubectl get configmaps -n micro-app-dev
kubectl get configmap external-postgres-auth -n micro-app-dev
kubectl get configmap external-postgres-user -n micro-app-dev
kubectl get configmap external-postgres-item -n micro-app-dev
```

This chart creates ConfigMaps only. PostgreSQL databases, roles,
passwords and Kubernetes database Secrets are managed separately.

------------------------------------------------------------------------

## 3. Common Helm changes required for every application

Each application's Helm chart must support:

1.  A configurable ACR image repository.
2.  A configurable image tag.
3.  The correct container port.
4.  The namespace-local `acr-pull-secret`.
5.  Existing application configuration and Secrets.
6.  Existing resource requests/limits and probes.

### 3.1 Inspect the chart first

For each service, inspect these files before editing:

``` text
helm/<service>/Chart.yaml
helm/<service>/values.yaml
helm/<service>/values-dev.yaml
helm/<service>/templates/deployment.yaml
helm/<service>/templates/service.yaml
```

Do not assume the current chart uses a particular values-key structure.
The Deployment template and values files must agree.

### 3.2 Default values.yaml -- keep the pull-secret list empty

In the chart's default `values.yaml`, the pull-secret list can be empty.
This keeps the chart configurable and avoids hard-coding an environment
Secret into the defaults:

```yaml
imagePullSecrets: []
```

### 3.3 Environment values -- set the ACR image and Secret

For example, `helm/auth-service/values-dev.yaml` should contain the
following values, merged with the chart's other existing application
settings:

```yaml
environment: dev

image:
  repository: microappksacr01.azurecr.io/auth-service
  tag: "401"
  pullPolicy: Always

imagePullSecrets:
  - name: acr-pull-secret

database:
  configMapName: external-postgres-auth
  existingSecret: dev-db-secret
```

The tag `401` is an example of a successful Auth pipeline Build ID; use
the actual tag published by the pipeline. The Secret must already exist
in the target namespace. The ConfigMap and database Secret names must
match the resources created for that environment.

### 3.4 Deployment template -- render imagePullSecrets

In `helm/auth-service/templates/deployment.yaml`, add this block under
the Pod template's `spec`, immediately before `containers`:

```yaml
spec:
  {{- with .Values.imagePullSecrets }}
  imagePullSecrets:
    {{- toYaml . | nindent 8 }}
  {{- end }}
  containers:
```

This is a Helm template fragment, not a complete Deployment. Preserve
the surrounding `template:` and `spec:` structure already in the chart.
The `nindent` value must match the indentation level of the rendered
Pod spec. Repeat the same pattern in the User, Item and Frontend charts,
using each chart's own values. If a chart already renders
`imagePullSecrets`, do not add a duplicate block.

**How the three pieces work together:** `values-dev.yaml` supplies the
Secret name; the Deployment template renders it into the Pod spec; and
Kubernetes uses the namespace-local `acr-pull-secret` to authenticate
when pulling the private image from ACR. Setting the value alone is not
enough if the template does not render it.

### 3.3 Validate every Helm change before deployment

``` bash
helm lint ./helm/<service> \
  -f ./helm/<service>/values-dev.yaml

helm template <release-name> ./helm/<service> \
  --namespace micro-app-dev \
  -f ./helm/<service>/values-dev.yaml
```

Review the output for:

-   ACR image repository and intended tag.
-   `imagePullSecrets` with `acr-pull-secret`.
-   Correct namespace.
-   Correct container and Service ports.
-   Correct ConfigMap and database Secret references.
-   Existing probes and resource settings.

Do not upgrade the live release until the rendered output is correct.

------------------------------------------------------------------------

# Part A -- Auth Service

## 4. Auth Service: inspect the application

Source directory:

``` text
auth-service/
```

Inspect:

``` bash
find auth-service -maxdepth 3 -type f -print | sort
cat auth-service/pom.xml
cat auth-service/Dockerfile
```

Confirm:

-   Maven project and POM path.
-   Java version expected by the project.
-   Dockerfile path.
-   Docker build context.
-   Packaged artifact name and runtime command.
-   Application/container port `8080`.

The existing Auth Dockerfile builds from the `auth-service` directory.
Its Docker build context should therefore be that directory, not the
repository root.

## 5. Auth Service: Helm changes

Chart directory:

``` text
helm/auth-service/
```

Files to inspect/update:

``` text
helm/auth-service/values.yaml
helm/auth-service/values-dev.yaml
helm/auth-service/templates/deployment.yaml
helm/auth-service/templates/service.yaml
```

Required Dev configuration:

  Setting              Expected
  -------------------- -------------------------------------------
  ACR repository       `microappksacr01.azurecr.io/auth-service`
  Image tag            Successful Auth pipeline Build ID
  Container port       `8080`
  Service type         ClusterIP
  Service port         `8080`
  Pull Secret          `acr-pull-secret`
  Database ConfigMap   `external-postgres-auth`
  Database Secret      `dev-db-secret`

Preserve the existing database environment variables, JPA configuration,
probes and resource settings.

For clarity, the Auth Dev values should resolve to this configuration
(the image tag shown is an example):

```yaml
environment: dev

image:
  repository: microappksacr01.azurecr.io/auth-service
  tag: "401"
  pullPolicy: Always

imagePullSecrets:
  - name: acr-pull-secret

database:
  configMapName: external-postgres-auth
  existingSecret: dev-db-secret
```

Keep `imagePullSecrets: []` in the default `values.yaml`, and make sure
the Deployment template contains the conditional `with` block described
in Section 3.4. This ensures the values are actually rendered into the
Pod specification.

Validate:

``` bash
helm lint ./helm/auth-service \
  -f ./helm/auth-service/values-dev.yaml

helm template auth-service ./helm/auth-service \
  --namespace micro-app-dev \
  -f ./helm/auth-service/values-dev.yaml
```

Confirm the rendered image and pull Secret before proceeding.

## 6. Auth Service: create the CI pipeline

Create:

``` text
pipelines/auth-service-ci.yml
```

The pipeline should:

1.  Trigger for changes under `auth-service/**` and its own pipeline
    YAML.
2.  Use an Ubuntu hosted agent.
3.  Build and test using Maven 17 and `clean verify`.
4.  Build the Docker image from the `auth-service` build context.
5.  Push to the ACR repository `auth-service`.
6.  Tag the image with `$(Build.BuildId)`.

Reference pipeline pattern:

``` yaml
trigger:
  branches:
    include:
      - main
  paths:
    include:
      - auth-service/**
      - pipelines/auth-service-ci.yml

pool:
  vmImage: ubuntu-latest

variables:
  dockerRegistryServiceConnection: 'sc-microapp-acr-docker'
  imageRepository: 'auth-service'
  dockerfilePath: '$(Build.SourcesDirectory)/auth-service/Dockerfile'
  buildContext: '$(Build.SourcesDirectory)/auth-service'
  imageTag: '$(Build.BuildId)'

steps:
  - checkout: self
    persistCredentials: true

  - task: Maven@4
    displayName: Build and Test Auth Service
    inputs:
      mavenPomFile: 'auth-service/pom.xml'
      goals: 'clean verify'
      publishJUnitResults: true
      testResultsFiles: '**/surefire-reports/TEST-*.xml'
      javaHomeOption: 'JDKVersion'
      jdkVersionOption: '1.17'
      mavenVersionOption: 'Default'

  - task: Docker@2
    displayName: Build and Push Auth Service
    inputs:
      command: 'buildAndPush'
      repository: '$(imageRepository)'
      Dockerfile: '$(dockerfilePath)'
      buildContext: '$(buildContext)'
      containerRegistry: '$(dockerRegistryServiceConnection)'
      tags: |
        $(imageTag)

  # Step 4: update the Dev Helm values with the image tag just pushed to ACR.
  - bash: |
      set -euo pipefail
      VALUES_FILE="helm/auth-service/values-dev.yaml"
      echo "Updating ${VALUES_FILE} to image tag ${IMAGE_TAG}"
      sed -i '/^image:/,/^[^ ]/ s/^  tag:.*/  tag: "'"${IMAGE_TAG}"'"/' "${VALUES_FILE}"
      grep -A3 '^image:' "${VALUES_FILE}"
      git config user.email "azure-pipelines@local"
      git config user.name "Azure Pipelines"
      git add "${VALUES_FILE}"
      if git diff --cached --quiet; then
        echo "No Helm values change to commit."
      else
        git commit -m "ci(auth): update dev image tag to ${IMAGE_TAG}"
        git push origin HEAD:main
      fi
    displayName: Update Auth Helm image tag in Git
    env:
      IMAGE_TAG: $(imageTag)
```

The pipeline identity needs repository permission to contribute/push to
`main`, and the checkout must persist its OAuth credentials. The path
filter above intentionally does not include `helm/**`, so the values
commit does not trigger an endless pipeline loop. Confirm the `image.tag`
indentation and key in the real values file before using this script.

Check that the Docker@2 task version available in your Azure DevOps
organisation supports the inputs shown. Keep the task input spelling as
documented by the task.

### 6.1 Commit and create the Azure DevOps pipeline

From the repository root:

``` bash
git status --short
git diff --check

git add helm/auth-service pipelines/auth-service-ci.yml
git diff --cached --name-status
git diff --cached

git commit -m "ci: configure Auth Service Helm and pipeline"
git push origin main
```

In Azure DevOps:

1.  Open **Pipelines → New pipeline**.
2.  Select **Azure Repos Git**.
3.  Select `Micro_App`.
4.  Select **Existing Azure Pipelines YAML file**.
5.  Choose branch `main`.
6.  Select `/pipelines/auth-service-ci.yml`.
7.  Save and run.
8.  Authorize `sc-microapp-acr-docker` if prompted.

If the first run does not trigger because of path filters, queue it
manually.

### 6.2 Verify Auth image

Record the actual successful Build ID from the pipeline run.

``` bash
az acr repository show-tags \
  --name microappksacr01 \
  --repository auth-service \
  --orderby time_desc \
  --output table
```

Confirm the exact image exists:

``` text
microappksacr01.azurecr.io/auth-service:<actual-build-id>
```

Update or verify the Auth Dev Helm image tag using the chart's actual
values keys. Render again and confirm the new image.

### 6.3 Deploy and verify Auth

``` bash
helm upgrade --install auth-service ./helm/auth-service \
  --namespace micro-app-dev \
  -f ./helm/auth-service/values-dev.yaml \
  --wait \
  --timeout 5m
```

Verify:

``` bash
kubectl rollout status deployment/auth-service -n micro-app-dev
kubectl get pods -n micro-app-dev -o wide
kubectl get service auth-service -n micro-app-dev
```

If it fails:

``` bash
kubectl get pods -n micro-app-dev
kubectl describe pod <auth-pod-name> -n micro-app-dev
kubectl logs <auth-pod-name> -n micro-app-dev --all-containers=true
kubectl get events -n micro-app-dev --sort-by=.lastTimestamp
```

**Auth completion checkpoint:** Maven build succeeds, image exists in
ACR, rendered Helm configuration is correct, Deployment is Ready and
application/database behavior is verified.

------------------------------------------------------------------------

# Part B -- User Service

## 7. User Service: inspect the application

Source directory:

``` text
user-service/
```

Inspect:

``` bash
find user-service -maxdepth 3 -type f -print | sort
cat user-service/pom.xml
cat user-service/Dockerfile
```

Confirm Java version, Maven artifact, Dockerfile, build context and
application port `8081`.

## 8. User Service: Helm changes

Chart directory:

``` text
helm/user-service/
```

Inspect/update:

``` text
helm/user-service/values.yaml
helm/user-service/values-dev.yaml
helm/user-service/templates/deployment.yaml
helm/user-service/templates/service.yaml
```

Required Dev configuration:

  Setting              Expected
  -------------------- -------------------------------------------
  ACR repository       `microappksacr01.azurecr.io/user-service`
  Image tag            Successful User pipeline Build ID
  Container port       `8081`
  Service type         ClusterIP
  Service port         `8081`
  Pull Secret          `acr-pull-secret`
  Database ConfigMap   `external-postgres-user`
  Database Secret      `dev-db-secret`

Preserve the existing User Service database and application settings.

Validate:

``` bash
helm lint ./helm/user-service \
  -f ./helm/user-service/values-dev.yaml

helm template user-service ./helm/user-service \
  --namespace micro-app-dev \
  -f ./helm/user-service/values-dev.yaml
```

Confirm the ACR image, pull Secret, ConfigMap and database Secret in the
rendered output.

## 9. User Service: create the CI pipeline

Create:

``` text
pipelines/user-service-ci.yml
```

Use the Auth pipeline as a pattern, but change and verify all
service-specific values:

``` yaml
trigger:
  branches:
    include:
      - main
  paths:
    include:
      - user-service/**
      - pipelines/user-service-ci.yml

pool:
  vmImage: ubuntu-latest

variables:
  dockerRegistryServiceConnection: 'sc-microapp-acr-docker'
  imageRepository: 'user-service'
  dockerfilePath: '$(Build.SourcesDirectory)/user-service/Dockerfile'
  buildContext: '$(Build.SourcesDirectory)/user-service'
  imageTag: '$(Build.BuildId)'

steps:
  - checkout: self
    persistCredentials: true

  - task: Maven@4
    displayName: Build and Test User Service
    inputs:
      mavenPomFile: 'user-service/pom.xml'
      goals: 'clean verify'
      publishJUnitResults: true
      testResultsFiles: '**/surefire-reports/TEST-*.xml'
      javaHomeOption: 'JDKVersion'
      jdkVersionOption: '1.17'
      mavenVersionOption: 'Default'

  - task: Docker@2
    displayName: Build and Push User Service
    inputs:
      command: 'buildAndPush'
      repository: '$(imageRepository)'
      Dockerfile: '$(dockerfilePath)'
      buildContext: '$(buildContext)'
      containerRegistry: '$(dockerRegistryServiceConnection)'
      tags: |
        $(imageTag)

  # Step 4: update this service's Dev Helm values with the image tag just pushed to ACR.
  - bash: |
      set -euo pipefail
      VALUES_FILE="helm/user-service/values-dev.yaml"
      echo "Updating ${VALUES_FILE} to image tag ${IMAGE_TAG}"
      sed -i '/^image:/,/^[^ ]/ s/^  tag:.*/  tag: "'"${IMAGE_TAG}"'"/' "${VALUES_FILE}"
      grep -A3 '^image:' "${VALUES_FILE}"
      git config user.email "azure-pipelines@local"
      git config user.name "Azure Pipelines"
      git add "${VALUES_FILE}"
      if git diff --cached --quiet; then
        echo "No Helm values change to commit."
      else
        git commit -m "ci(user): update dev image tag to ${IMAGE_TAG}"
        git push origin HEAD:main
      fi
    displayName: Update User Helm image tag in Git
    env:
      IMAGE_TAG: $(imageTag)
```

The pipeline identity needs permission to push to `main`. Confirm the
`image.tag` key and indentation in the real values file before using
this script. The path filter excludes `helm/**`, preventing the values
commit from retriggering this service pipeline.

Before using this YAML, compare it with the actual User Dockerfile and
POM. Do not assume the Auth build details are identical without
inspection.

### 9.1 Commit and create the pipeline

``` bash
git status --short
git diff --check

git add helm/user-service pipelines/user-service-ci.yml
git diff --cached --name-status
git diff --cached

git commit -m "ci: configure User Service Helm and pipeline"
git push origin main
```

Create an Azure DevOps pipeline from:

``` text
/pipelines/user-service-ci.yml
```

Authorize the Docker Registry service connection if requested and run
the pipeline.

### 9.2 Verify image, update Helm tag and deploy

``` bash
az acr repository show-tags \
  --name microappksacr01 \
  --repository user-service \
  --orderby time_desc \
  --output table
```

Use the actual successful Build ID in the User Dev Helm values. Render
the chart and confirm the ACR image.

Deploy:

``` bash
helm upgrade --install user-service ./helm/user-service \
  --namespace micro-app-dev \
  -f ./helm/user-service/values-dev.yaml \
  --wait \
  --timeout 5m
```

Verify:

``` bash
kubectl rollout status deployment/user-service -n micro-app-dev
kubectl get pods -n micro-app-dev -o wide
kubectl get service user-service -n micro-app-dev
```

**User completion checkpoint:** Successful Maven build, ACR image,
correct rendered Helm configuration, Ready Deployment and verified
application/database behavior.

------------------------------------------------------------------------

# Part C -- Item Service

## 10. Item Service: inspect the application

Source directory:

``` text
item-service/
```

Inspect:

``` bash
find item-service -maxdepth 3 -type f -print | sort
cat item-service/pom.xml
cat item-service/Dockerfile
```

Confirm Java version, Maven artifact, Dockerfile, build context and
application port `8082`.

## 11. Item Service: Helm changes

Chart directory:

``` text
helm/item-service/
```

Inspect/update:

``` text
helm/item-service/values.yaml
helm/item-service/values-dev.yaml
helm/item-service/templates/deployment.yaml
helm/item-service/templates/service.yaml
```

Required Dev configuration:

  Setting              Expected
  -------------------- -------------------------------------------
  ACR repository       `microappksacr01.azurecr.io/item-service`
  Image tag            Successful Item pipeline Build ID
  Container port       `8082`
  Service type         ClusterIP
  Service port         `8082`
  Pull Secret          `acr-pull-secret`
  Database ConfigMap   `external-postgres-item`
  Database Secret      `dev-db-secret`

Preserve the existing Item Service database and application settings.

Validate:

``` bash
helm lint ./helm/item-service \
  -f ./helm/item-service/values-dev.yaml

helm template item-service ./helm/item-service \
  --namespace micro-app-dev \
  -f ./helm/item-service/values-dev.yaml
```

## 12. Item Service: create the CI pipeline

Create:

``` text
pipelines/item-service-ci.yml
```

Pipeline example:

``` yaml
trigger:
  branches:
    include:
      - main
  paths:
    include:
      - item-service/**
      - pipelines/item-service-ci.yml

pool:
  vmImage: ubuntu-latest

variables:
  dockerRegistryServiceConnection: 'sc-microapp-acr-docker'
  imageRepository: 'item-service'
  dockerfilePath: '$(Build.SourcesDirectory)/item-service/Dockerfile'
  buildContext: '$(Build.SourcesDirectory)/item-service'
  imageTag: '$(Build.BuildId)'

steps:
  - checkout: self
    persistCredentials: true

  - task: Maven@4
    displayName: Build and Test Item Service
    inputs:
      mavenPomFile: 'item-service/pom.xml'
      goals: 'clean verify'
      publishJUnitResults: true
      testResultsFiles: '**/surefire-reports/TEST-*.xml'
      javaHomeOption: 'JDKVersion'
      jdkVersionOption: '1.17'
      mavenVersionOption: 'Default'

  - task: Docker@2
    displayName: Build and Push Item Service
    inputs:
      command: 'buildAndPush'
      repository: '$(imageRepository)'
      Dockerfile: '$(dockerfilePath)'
      buildContext: '$(buildContext)'
      containerRegistry: '$(dockerRegistryServiceConnection)'
      tags: |
        $(imageTag)

  # Step 4: update this service's Dev Helm values with the image tag just pushed to ACR.
  - bash: |
      set -euo pipefail
      VALUES_FILE="helm/item-service/values-dev.yaml"
      echo "Updating ${VALUES_FILE} to image tag ${IMAGE_TAG}"
      sed -i '/^image:/,/^[^ ]/ s/^  tag:.*/  tag: "'"${IMAGE_TAG}"'"/' "${VALUES_FILE}"
      grep -A3 '^image:' "${VALUES_FILE}"
      git config user.email "azure-pipelines@local"
      git config user.name "Azure Pipelines"
      git add "${VALUES_FILE}"
      if git diff --cached --quiet; then
        echo "No Helm values change to commit."
      else
        git commit -m "ci(item): update dev image tag to ${IMAGE_TAG}"
        git push origin HEAD:main
      fi
    displayName: Update Item Helm image tag in Git
    env:
      IMAGE_TAG: $(imageTag)
```

The pipeline identity needs permission to push to `main`. Confirm the
`image.tag` key and indentation in the real values file before using
this script. The path filter excludes `helm/**`, preventing the values
commit from retriggering this service pipeline.

Inspect the actual Item POM and Dockerfile before committing. Confirm
that the Dockerfile expects the `item-service` directory as its build
context.

### 12.1 Commit and create the pipeline

``` bash
git status --short
git diff --check

git add helm/item-service pipelines/item-service-ci.yml
git diff --cached --name-status
git diff --cached

git commit -m "ci: configure Item Service Helm and pipeline"
git push origin main
```

Create the Azure DevOps pipeline from:

``` text
/pipelines/item-service-ci.yml
```

Run it and verify Maven and Docker tasks.

### 12.2 Verify image, update Helm tag and deploy

``` bash
az acr repository show-tags \
  --name microappksacr01 \
  --repository item-service \
  --orderby time_desc \
  --output table
```

Update the Item Dev Helm image tag to the actual successful Build ID.
Render and inspect the image.

Deploy:

``` bash
helm upgrade --install item-service ./helm/item-service \
  --namespace micro-app-dev \
  -f ./helm/item-service/values-dev.yaml \
  --wait \
  --timeout 5m
```

Verify:

``` bash
kubectl rollout status deployment/item-service -n micro-app-dev
kubectl get pods -n micro-app-dev -o wide
kubectl get service item-service -n micro-app-dev
```

**Item completion checkpoint:** Successful Maven build, ACR image,
correct rendered Helm configuration, Ready Deployment and verified
application/database behavior.

------------------------------------------------------------------------

# Part D -- Frontend

## 13. Frontend: inspect the application

Source directory:

``` text
frontend/
```

Inspect:

``` bash
find frontend -maxdepth 3 -type f -print | sort
cat frontend/Dockerfile
```

If a `package.json` exists:

``` bash
cat frontend/package.json
```

Identify the actual package manager and lock file:

``` text
package-lock.json
yarn.lock
pnpm-lock.yaml
```

Do not assume the frontend uses Maven or a particular Node.js version.
Use the framework's actual scripts and the Dockerfile's build/runtime
configuration.

Confirm the frontend container listens on port `80`.

## 14. Frontend: Helm changes

Chart directory:

``` text
helm/frontend/
```

Inspect/update:

``` text
helm/frontend/values.yaml
helm/frontend/values-dev.yaml
helm/frontend/templates/deployment.yaml
helm/frontend/templates/service.yaml
```

Required Dev configuration:

  Setting          Expected
  ---------------- ---------------------------------------
  ACR repository   `microappksacr01.azurecr.io/frontend`
  Image tag        Successful Frontend pipeline Build ID
  Container port   `80`
  Service type     NodePort
  Service port     `80`
  NodePort         `30080`
  Pull Secret      `acr-pull-secret`

The frontend does not consume the PostgreSQL ConfigMaps or database
Secret directly.

Preserve its existing NGINX configuration, ports, probes and resource
settings.

Validate:

``` bash
helm lint ./helm/frontend \
  -f ./helm/frontend/values-dev.yaml

helm template frontend-service ./helm/frontend \
  --namespace micro-app-dev \
  -f ./helm/frontend/values-dev.yaml
```

Confirm the rendered image, pull Secret and NodePort.

## 15. Frontend: create the CI pipeline

Create:

``` text
pipelines/frontend-ci.yml
```

The pipeline must:

1.  Trigger on `frontend/**` and its own YAML changes.
2.  Use the actual frontend build process.
3.  Run the project's build and tests where configured.
4.  Build the Docker image using the actual frontend Dockerfile and
    context.
5.  Push to the ACR repository `frontend`.
6.  Use `$(Build.BuildId)` as the image tag.

Example Docker task after the frontend build step:

``` yaml
- task: Docker@2
  displayName: Build and Push Frontend
  inputs:
    command: 'buildAndPush'
    repository: 'frontend'
    Dockerfile: '$(Build.SourcesDirectory)/frontend/Dockerfile'
    buildContext: '$(Build.SourcesDirectory)/frontend'
    containerRegistry: 'sc-microapp-acr-docker'
    tags: |
      $(Build.BuildId)

# In the full pipeline, add `checkout: self` with `persistCredentials: true`
# as the first step, before the build tasks. This Step 4 runs after Docker@2.
- bash: |
    set -euo pipefail
    VALUES_FILE="helm/frontend/values-dev.yaml"
    IMAGE_TAG="$(Build.BuildId)"
    echo "Updating ${VALUES_FILE} to image tag ${IMAGE_TAG}"
    sed -i '/^image:/,/^[^ ]/ s/^  tag:.*/  tag: "'"${IMAGE_TAG}"'"/' "${VALUES_FILE}"
    grep -A3 '^image:' "${VALUES_FILE}"
    git config user.email "azure-pipelines@local"
    git config user.name "Azure Pipelines"
    git add "${VALUES_FILE}"
    if git diff --cached --quiet; then
      echo "No Helm values change to commit."
    else
      git commit -m "ci(frontend): update dev image tag to ${IMAGE_TAG}"
      git push origin HEAD:main
    fi
  displayName: Update Frontend Helm image tag in Git
```

The pipeline identity needs permission to push to `main`. Confirm the
`image.tag` key and indentation in the real values file before using
this script. The path filter should exclude `helm/**` to avoid a
self-triggering pipeline loop.

Add the actual frontend build/test task based on `package.json`, the
lock file and Dockerfile. Do not copy a Maven task from the backend
pipelines.

### 15.1 Commit and create the pipeline

``` bash
git status --short
git diff --check

git add helm/frontend pipelines/frontend-ci.yml
git diff --cached --name-status
git diff --cached

git commit -m "ci: configure Frontend Helm and pipeline"
git push origin main
```

Create the Azure DevOps pipeline from:

``` text
/pipelines/frontend-ci.yml
```

Run it and verify the frontend build and Docker push.

### 15.2 Verify image, update Helm tag and deploy

``` bash
az acr repository show-tags \
  --name microappksacr01 \
  --repository frontend \
  --orderby time_desc \
  --output table
```

Use the actual successful Build ID in the Frontend Dev Helm values.
Render the chart and confirm the image and pull Secret.

Deploy using the actual Helm release name `frontend-service`:

``` bash
helm upgrade --install frontend-service ./helm/frontend \
  --namespace micro-app-dev \
  -f ./helm/frontend/values-dev.yaml \
  --wait \
  --timeout 5m
```

Verify:

``` bash
kubectl rollout status deployment/frontend-service -n micro-app-dev
kubectl get pods -n micro-app-dev -o wide
kubectl get service frontend-service -n micro-app-dev
```

The frontend NodePort is `30080`. The browser URL depends on the
reachable Kubernetes node address and network/firewall configuration.

**Frontend completion checkpoint:** Frontend build succeeds, image
exists in ACR, rendered Helm configuration is correct, Deployment is
Ready and the frontend is reachable.

------------------------------------------------------------------------

## 16. Final verification -- all four services

After completing all four service phases:

### 16.1 Verify ACR repositories

``` bash
az acr repository list \
  --name microappksacr01 \
  --output table
```

Check tags:

``` bash
az acr repository show-tags --name microappksacr01 --repository auth-service --orderby time_desc -o table
az acr repository show-tags --name microappksacr01 --repository user-service --orderby time_desc -o table
az acr repository show-tags --name microappksacr01 --repository item-service --orderby time_desc -o table
az acr repository show-tags --name microappksacr01 --repository frontend --orderby time_desc -o table
```

### 16.2 Verify Helm releases

``` bash
helm list -n micro-app-dev
```

Expected release names:

``` text
external-postgres
auth-service
user-service
item-service
frontend-service
```

### 16.3 Verify Kubernetes workloads

``` bash
kubectl get deployments -n micro-app-dev
kubectl get pods -n micro-app-dev -o wide
kubectl get services -n micro-app-dev
kubectl get endpoints -n micro-app-dev
kubectl get configmaps -n micro-app-dev
kubectl get secrets -n micro-app-dev
```

Check each rollout:

``` bash
kubectl rollout status deployment/auth-service -n micro-app-dev
kubectl rollout status deployment/user-service -n micro-app-dev
kubectl rollout status deployment/item-service -n micro-app-dev
kubectl rollout status deployment/frontend-service -n micro-app-dev
```

### 16.4 Verify image references

``` bash
kubectl get deployments -n micro-app-dev \
  -o custom-columns='NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image'
```

Confirm all four workloads use the expected ACR image and the exact tags
published by their successful pipelines.

------------------------------------------------------------------------

## 17. Important CI-to-Helm workflow decision

There are two possible ways to update Helm image tags after CI publishes
an image:

**Recommended project workflow -- CI updates Helm values in Git**

1.  Pipeline builds and pushes the image.
2.  Pipeline updates the corresponding Dev Helm values file with its
    Build ID (Step 4 in each component pipeline).
3.  Pipeline commits and pushes the values change.
4.  Until Argo CD is introduced, apply the updated Helm values manually
    using `helm upgrade`.
5.  Later, Argo CD detects the values change and reconciles Kubernetes.

**Option B -- CI only publishes the image**

1.  Pipeline builds and pushes the image.
2.  A separate controlled process updates the desired Helm tag.
3.  The deployment process applies that desired state.

Use the workflow actually implemented in the project. Do not create a
second tag-update mechanism that conflicts with the existing pipeline.

When Argo CD takes ownership, Git should be the source of truth for the
desired image tag. Avoid direct manual Helm upgrades that compete with
Argo CD.

------------------------------------------------------------------------

## 18. Troubleshooting reference

  -----------------------------------------------------------------------
  Problem                             First checks
  ----------------------------------- -----------------------------------
  Maven build failure                 Correct POM path, Java version,
                                      dependencies and test output

  Docker build failure                Dockerfile path, build context and
                                      artifact expected by Dockerfile

  Docker push denied                  Docker Registry service connection,
                                      federated identity and ACR push
                                      role

  ACR image missing                   Confirm pipeline push task
                                      succeeded and repository/tag are
                                      correct

  `ImagePullBackOff`                  Image path/tag, namespace-local
                                      pull Secret, credential and ACR
                                      read role

  ConfigMap not found                 External PostgreSQL chart release
                                      and target namespace

  Database connection error           PostgreSQL VM, network, database
                                      role, Secret and application logs

  Pod not Ready                       Pod events, readiness probe,
                                      container logs and node resources

  Frontend inaccessible               NodePort `30080`, Service
                                      endpoints, node IP and
                                      network/firewall
  -----------------------------------------------------------------------

Useful diagnostics:

``` bash
kubectl get pods -n micro-app-dev -o wide
kubectl get events -n micro-app-dev --sort-by=.lastTimestamp
kubectl describe pod <pod-name> -n micro-app-dev
kubectl logs <pod-name> -n micro-app-dev --all-containers=true
```

Do not assume the failure cause without checking the actual Pod events
and logs.

------------------------------------------------------------------------

## 19. Upgrade, rollback and uninstall

### 19.1 Upgrade

Use the matching service chart, release and values file. Example:

``` bash
helm upgrade auth-service ./helm/auth-service \
  --namespace micro-app-dev \
  -f ./helm/auth-service/values-dev.yaml \
  --wait \
  --timeout 5m
```

### 19.2 Rollback

Inspect history:

``` bash
helm history auth-service -n micro-app-dev
```

Rollback to a known-good revision:

``` bash
helm rollback auth-service <revision-number> \
  -n micro-app-dev \
  --wait \
  --timeout 5m
```

### 19.3 Uninstall

Confirm the actual release names first:

``` bash
helm list -n micro-app-dev
```

To remove all application and external PostgreSQL ConfigMap releases:

``` bash
helm uninstall frontend-service -n micro-app-dev
helm uninstall item-service -n micro-app-dev
helm uninstall user-service -n micro-app-dev
helm uninstall auth-service -n micro-app-dev
helm uninstall external-postgres -n micro-app-dev
```

This does not uninstall the external PostgreSQL server or delete its
databases. It also does not automatically remove separately created
Kubernetes Secrets.

Do not delete the namespace unless all resources in it are intended to
be removed.

------------------------------------------------------------------------

## 20. Completion checklist

### Shared prerequisites

-   [ ] Correct self-managed Kubernetes context selected.
-   [ ] Required nodes are Ready.
-   [ ] Dev namespace exists.
-   [ ] PostgreSQL is reachable.
-   [ ] `dev-db-secret` exists in Dev.
-   [ ] `acr-pull-secret` exists in Dev.
-   [ ] External PostgreSQL ConfigMaps are present.

### Auth Service

-   [ ] Auth Helm chart renders the correct ACR image.
-   [ ] Auth Deployment renders `acr-pull-secret`.
-   [ ] Auth pipeline YAML is committed.
-   [ ] Auth Azure DevOps pipeline succeeds.
-   [ ] Auth image tag exists in ACR.
-   [ ] Auth Deployment is Ready.
-   [ ] Auth application/database behavior is verified.

### User Service

-   [ ] User Helm chart renders the correct ACR image.
-   [ ] User Deployment renders `acr-pull-secret`.
-   [ ] User pipeline YAML is committed.
-   [ ] User Azure DevOps pipeline succeeds.
-   [ ] User image tag exists in ACR.
-   [ ] User Deployment is Ready.
-   [ ] User application/database behavior is verified.

### Item Service

-   [ ] Item Helm chart renders the correct ACR image.
-   [ ] Item Deployment renders `acr-pull-secret`.
-   [ ] Item pipeline YAML is committed.
-   [ ] Item Azure DevOps pipeline succeeds.
-   [ ] Item image tag exists in ACR.
-   [ ] Item Deployment is Ready.
-   [ ] Item application/database behavior is verified.

### Frontend

-   [ ] Frontend Helm chart renders the correct ACR image.
-   [ ] Frontend Deployment renders `acr-pull-secret`.
-   [ ] Frontend pipeline YAML is committed.
-   [ ] Frontend Azure DevOps pipeline succeeds.
-   [ ] Frontend image tag exists in ACR.
-   [ ] Frontend Deployment is Ready.
-   [ ] Frontend is reachable through NodePort `30080`.

### Final Dev environment

-   [ ] All five Helm releases are present and healthy as intended.
-   [ ] All four application Deployments are Available.
-   [ ] All four Pods are Ready.
-   [ ] All workloads use the intended ACR images and tags.
-   [ ] Backend database connectivity is verified.
-   [ ] Frontend access is verified.

------------------------------------------------------------------------

## 21. Next step -- Argo CD and GitOps

After all four service phases are complete and verified, proceed to
README 3.

README 3 will cover:

1.  Creating the separate `gitops/` directory.
2.  Installing and verifying Argo CD.
3.  Configuring secure Azure Repos access.
4.  Creating the Argo CD AppProject.
5.  Creating the External PostgreSQL Application.
6.  Creating Auth, User, Item and Frontend Applications.
7.  Defining deployment order and sync waves.
8.  Testing CI image updates through Git and Argo CD reconciliation.
9.  Verifying automatic deployment, drift correction and rollback.

The existing application source folders and Helm chart folders remain in
place. GitOps adds Argo CD configuration; it does not replace the
application source code or the Helm templates.
