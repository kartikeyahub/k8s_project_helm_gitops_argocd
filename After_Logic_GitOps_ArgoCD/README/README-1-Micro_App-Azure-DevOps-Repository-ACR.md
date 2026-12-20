# Micro_App – Azure DevOps, Azure Container Registry and Repository Security

## 1. Purpose

This document defines the **shared Azure DevOps and container-registry foundation** for the `Micro_App` project.

The repository contains four application components:

- `auth-service`
- `user-service`
- `item-service`
- `frontend`

The purpose is to configure the common platform once and then apply the same build, security and image-management standards to all four components.

This README covers:

1. Azure subscription and Resource Group preparation.
2. Azure Container Registry (ACR) creation and verification.
3. Azure DevOps service connections and Workload Identity Federation.
4. Azure Repos repository security and the importance of each permission.
5. Branch protection and Pull Request practices.
6. Git hygiene and repository organization.
7. CI pipeline design for all four components.
8. Building and pushing component images to ACR.
9. A dedicated identity for private image pulls from the self-managed Kubernetes cluster.
10. Verification and troubleshooting.

> **Not covered in this README:** Individual service Helm charts, service-specific Helm values, Kubernetes Deployment changes, GitOps repository configuration, Argo CD Applications, and CD rollout procedures. These will be documented separately in the service Helm and GitOps/Argo CD READMEs.

---

## 2. Project architecture

```text
Developers
    |
    | Pull Request / merge
    v
Azure DevOps - Micro_App project
    |
    +---- Azure Repos Git repository
    |        |
    |        +-- auth-service/
    |        +-- user-service/
    |        +-- item-service/
    |        +-- frontend/
    |        +-- pipelines/
    |
    +---- Repository security and branch policies
    |
    +---- Component CI pipelines
              |
              +-- Build and test
              +-- Docker build
              +-- Push image
                        |
                        v
              Azure Container Registry
              microappksacr01.azurecr.io
                        |
                        | Private image pull
                        | using a Kubernetes imagePullSecret
                        v
              Self-managed Kubernetes cluster
              (VirtualBox)

       Helm / GitOps / Argo CD deployment
       is covered in a separate document.
```

### 2.1 CI and CD responsibilities

| Component | Responsibility |
|---|---|
| Azure Repos | Stores source code and pipeline YAML |
| Azure Repos Security | Controls who can read, contribute, administer and manage repository resources |
| Azure DevOps CI | Builds and tests source code, builds container images and pushes them to ACR |
| ACR | Stores versioned private container images |
| Kubernetes image pull Secret | Allows the self-managed cluster to authenticate to ACR |
| Helm / GitOps / Argo CD | Manages Kubernetes desired state and application rollout; documented separately |

**Important:** A successful CI pipeline only creates and publishes an image. It does not deploy the image to Kubernetes. This separation prevents an ordinary source build from unexpectedly changing a running application.

---

## 3. Project configuration values

The following values are taken from the supplied Word document and the existing project setup. Keep them consistent in commands, pipeline YAML and later deployment configuration.

| Setting | Value |
|---|---|
| Azure subscription display name | `KS` |
| Azure region | `centralindia` |
| Resource Group | `rg-microapp-dev-centralindia` |
| ACR name | `microappksacr01` |
| ACR login server | `microappksacr01.azurecr.io` |
| ACR SKU | `Basic` |
| Azure DevOps project | `Micro_App` |
| Azure Repos repository | `Micro_App` |
| Main branch | `main` (verify the actual default branch) |
| Docker Registry service connection | `sc-microapp-acr-docker` |
| Azure Resource Manager service connection | `sc-microapp-acr-push` |
| Kubernetes pull identity | `sp-microapp-acr-pull` |
| Kubernetes master | `ks@192.168.56.10` |
| Kubernetes development namespace | `micro-app-dev` |
| Kubernetes image pull Secret | `acr-pull-secret` |

If a resource name, subscription, branch or host changes, update all references consistently. ACR names must be globally unique; if `microappksacr01` is unavailable in a new subscription, choose a new name and replace it throughout the project.

### Where to run commands

- **Windows Git Bash:** Azure CLI and Git commands; SCP credential transfer.
- **Kubernetes master (`192.168.56.10`):** `kubectl`, Kubernetes Secret creation and image-pull testing.
- **Azure DevOps portal:** Repository security, branch policies, service connections and pipeline creation.

---

## 4. Prerequisites

Before starting, confirm that you have:

- Azure CLI installed.
- Git for Windows and Git Bash installed.
- Access to the correct Azure subscription.
- Permission to create Resource Groups and ACR.
- Permission to create Azure role assignments for the ACR.
- Access to the Azure DevOps `Micro_App` project and repository.
- Permission to manage service connections and pipelines.
- Dockerfiles for the application components.
- Java 17 and Maven for the Java services (or a hosted pipeline agent that can install/use them).
- SSH access to the Kubernetes master.
- `kubectl`, Python 3 and Helm available on the Kubernetes master.

Check tools in Git Bash:

```bash
az version
git --version
```

Sign in to Azure:

```bash
az login
az account list --output table
```

Select the intended subscription using its subscription ID from the output:

```bash
az account set --subscription "<YOUR_SUBSCRIPTION_ID>"

az account show \
  --query "{Name:name, SubscriptionId:id, State:state}" \
  --output table
```

Confirm that the selected subscription is `KS`.

For Windows Git Bash, set the following in the current terminal session:

```bash
export MSYS_NO_PATHCONV=1
```

This helps prevent Git Bash from converting Azure CLI arguments that contain paths or resource identifiers.

---

## 5. Create the Azure Resource Group

Run in **Windows Git Bash**:

```bash
az group create \
  --name rg-microapp-dev-centralindia \
  --location centralindia \
  --output table
```

Verify:

```bash
az group show \
  --name rg-microapp-dev-centralindia \
  --query "{Name:name, Location:location, State:properties.provisioningState}" \
  --output table
```

Expected provisioning state:

```text
Succeeded
```

---

## 6. Create Azure Container Registry

ACR is the shared private registry for images from all four components.

### 6.1 Check registry name availability

```bash
az acr check-name --name microappksacr01
```

Continue only if Azure reports that the name is available. If unavailable, choose a globally unique lowercase alphanumeric name and update all references in this guide.

### 6.2 Create ACR

```bash
az acr create \
  --resource-group rg-microapp-dev-centralindia \
  --name microappksacr01 \
  --sku Basic \
  --location centralindia \
  --admin-enabled false
```

The ACR admin account is disabled. Do not enable it as a shortcut for CI or Kubernetes authentication.

### 6.3 Verify ACR

```bash
az acr show \
  --name microappksacr01 \
  --resource-group rg-microapp-dev-centralindia \
  --query "{Name:name, LoginServer:loginServer, Sku:sku.name, Location:location, AdminEnabled:adminUserEnabled, RoleAssignmentMode:roleAssignmentMode}" \
  --output table
```

Expected login server:

```text
microappksacr01.azurecr.io
```

Record the `roleAssignmentMode`. The role used by the Kubernetes pull identity depends on this setting.

### 6.4 Image naming convention

Use a separate repository name for each component:

```text
microappksacr01.azurecr.io/auth-service:<BUILD_ID>
microappksacr01.azurecr.io/user-service:<BUILD_ID>
microappksacr01.azurecr.io/item-service:<BUILD_ID>
microappksacr01.azurecr.io/frontend:<BUILD_ID>
```

For example:

```text
microappksacr01.azurecr.io/auth-service:384
```

Here, `384` is an example Azure DevOps build ID. Use the actual successful pipeline build ID for each image.

**Recommended:** Use unique build tags rather than relying only on `latest`. Unique tags make it easier to identify, test, promote and roll back to a specific image.

---

## 7. Azure DevOps service connections

Open Azure DevOps and select the `Micro_App` project.

Navigate to:

**Project settings → Service connections → New service connection**

The supplied walkthrough contains two different service connection types. Keep their purposes separate.

### 7.1 Docker Registry service connection

Create the connection required by the Docker@2 build-and-push task:

1. Select **Docker Registry**.
2. Select **Next**.
3. Select **Azure Container Registry** as the registry type.
4. Select **Workload Identity federation** as the authentication type, where offered by the ACR connection wizard.
5. Select subscription `KS`.
6. Select registry `microappksacr01`.
7. Enter the connection name:

   ```text
   sc-microapp-acr-docker
   ```

8. Save the connection.

This is the service connection that the Docker@2 task must use through its `containerRegistry` input.

### 7.2 Azure Resource Manager service connection

The existing connection is:

```text
sc-microapp-acr-push
```

Its type is **Azure Resource Manager**, using Workload Identity Federation.

Keep it if Azure resource-management tasks need it. It is not a Docker Registry connection and must not be used as the Docker@2 `containerRegistry` value.

### 7.3 Why use Workload Identity Federation?

Workload Identity Federation allows Azure DevOps to authenticate to Azure without storing a long-lived client secret in the service connection.

Benefits:

- Avoids manually managing a client secret for the service connection.
- Reduces secret exposure and rotation overhead.
- Uses a federated trust between Azure DevOps and Microsoft Entra ID.
- Supports more secure pipeline authentication.

WIF for Azure DevOps does **not** automatically give a self-managed VirtualBox Kubernetes cluster permission to pull ACR images. That cluster uses the separate pull identity and Kubernetes Secret in Section 13.

### 7.4 Service connection security

- Keep **Grant access permission to all pipelines** disabled unless there is a clear project requirement.
- Authorize only the component pipeline that needs the connection.
- Verify that the federated identity has the correct ACR push permission.
- Do not store client secrets in pipeline YAML or source code.
- Do not confuse service connection authorization with Azure RBAC permissions. Both must be correct.

For an ACR using RBAC Registry Permissions, the pipeline identity normally needs `AcrPush`. For an ACR using RBAC + ABAC Repository Permissions, use the appropriate repository writer role and any required repository condition. Verify the actual ACR authorization mode before assigning roles.

### 7.5 Summary

| Service connection | Type | Purpose |
|---|---|---|
| `sc-microapp-acr-docker` | Docker Registry | Docker@2 image build and push |
| `sc-microapp-acr-push` | Azure Resource Manager | Azure resource operations, if required |

---

## 8. Azure Repos repository security

This section is based on the supplied screenshot:

**Project Settings → Repos → Repositories → Micro_App → Security**

The screenshot shows repository permissions for groups and identities, including `Contributors`, `Readers`, `Build Administrators`, `Project Administrators`, and `Micro_App Build Service (kartikeyaapp)`.

The important point is: **do not enable every permission**. For normal development, only a small set of permissions is needed.

### 8.1 Permissions to enable

Select the appropriate group (normally `Contributors`) and configure these permissions:

| Permission | Recommended setting | Why it is needed |
|---|---|---|
| Read | **Allow** | Developers and pipelines must read/clone the repository. |
| Contribute | **Allow** | Developers need to push commits to their feature branches. |
| Contribute to pull requests | **Allow** | Developers need to create and update Pull Requests. |
| Create branch | **Allow** | Developers need to create feature and bug-fix branches. |
| Create tag | Not set / Deny | Only needed for controlled release tagging. Enable for release maintainers if required. |

For the `Micro_App Build Service (kartikeyaapp)` identity:

| Permission | Recommended setting | Why |
|---|---|---|
| Read | **Allow** | The CI pipeline needs to check out source code. |
| Contribute | Not set / Deny | A normal CI build does not need to push source changes. |
| Force push | **Deny** | A build should not rewrite repository history. |
| Manage permissions | **Deny** | A build should not administer repository access. |

### 8.2 Permissions to keep restricted

For ordinary developers and the Build Service identity, keep these permissions **Not set or Deny**:

- Bypass policies when completing pull requests.
- Bypass policies when pushing.
- Force push (rewrite history, delete branches and tags).
- Delete or disable repository.
- Edit policies.
- Manage permissions.
- Rename repository.
- Remove others' locks (unless a specific maintainer responsibility requires it).

Only repository/project administrators should manage repository permissions, delete or rename the repository, and edit branch policies.

### 8.3 What should Contributors have?

For your project, the normal `Contributors` group should generally have:

```text
Read                         Allow
Contribute                   Allow
Contribute to pull requests  Allow
Create branch                Allow
Create tag                   Not set (or Deny)
Force push                   Deny
Bypass policies              Deny
Manage permissions           Deny
Delete repository            Deny
Edit policies                Deny
```

This lets developers work normally without giving them permission to bypass the team's protection rules.

**Important:** `Contribute` does not mean developers should push directly to `main`. Protect `main` with branch policies and use Pull Requests. Developers can contribute to feature branches, then merge through the approved PR process.

### 8.4 What should Readers have?

The `Readers` group should normally have only:

```text
Read                         Allow
```

Readers can view and clone the repository but cannot push changes.

### 8.5 Understand inherited permissions

Your screenshot shows several permissions as **Allow (inherited)**.

This means the permission comes from a parent group or security scope. Do not add another direct Allow just because the inherited value is visible.

Before changing an inherited permission:

1. Select the group or user.
2. Check whether the permission is inherited.
3. Identify the parent group that grants it.
4. Change the parent only if you understand the impact on other repositories/projects.

Use Azure DevOps groups rather than assigning permissions individually wherever possible.

### 8.6 Pipeline permissions shown in the screenshot

The screenshot's **Pipeline permissions** area shows:

```text
No permitted pipelines
```

This is separate from Git `Read` and `Contribute` permissions. It controls which YAML pipelines are authorized to use the repository resource under the displayed pipeline-permission setting.

When you create or run a YAML pipeline:

1. If Azure DevOps displays a repository authorization prompt, review the repository's **Pipeline permissions** section.
2. Authorize the required pipeline only.
3. Do not grant every pipeline access unless that is your intended security policy.

The message does not, by itself, mean that developers lack repository Read access.

### 8.7 Branch policies for main

Open:

**Repos → Branches → main → Branch policies**

Recommended settings:

1. Require Pull Requests to merge into `main`.
2. Require at least one reviewer.
3. Require comments to be resolved.
4. Add build validation for the relevant CI pipeline(s).
5. Restrict who can bypass policies.
6. Do not allow routine direct pushes to `main`.

### 8.8 Final permission checklist

- [ ] `Contributors`: Read, Contribute, Contribute to pull requests and Create branch are allowed.
- [ ] `Readers`: Read is allowed; write permissions are not granted.
- [ ] Build Service: Read is allowed; Contribute is not needed for normal CI.
- [ ] Force push is restricted.
- [ ] Both policy-bypass permissions are restricted.
- [ ] Delete repository, Edit policies and Manage permissions are administrator-only.
- [ ] `main` is protected by Pull Request policies.
- [ ] The required YAML pipeline is authorized separately if Azure DevOps prompts.

## 9. Branch and repository workflow

Recommended simple workflow:

```text
feature branch
     |
     v
Commit changes
     |
     v
Push feature branch
     |
     v
Create Pull Request
     |
     +-- Reviewer approval
     +-- Build validation
     +-- Comment resolution
     |
     v
Merge into main
     |
     v
Component CI pipeline
```

Suggested branch names:

```text
feature/auth-login
feature/user-profile
feature/item-management
feature/frontend-ui
bugfix/auth-token
hotfix/frontend-error
```

Do not create separate long-lived source branches for `dev`, `qa` and `prod` only to represent runtime environments. Keep application source controlled through the mainline and manage environment-specific deployment configuration separately in the future Helm/GitOps design.

---

## 10. Git hygiene and `.gitignore`

Build tools create generated files that should not be committed.

For Java/Maven services, ignore `target/`. For frontend builds, ignore generated dependency and build directories. Never commit passwords, private keys, client secrets or local environment files.

A baseline `.gitignore` is:

```gitignore
# Java / Maven
**/target/

# Node / frontend
**/node_modules/
**/dist/
**/build/

# Local environment files
.env
.env.*
!.env.example

# Credentials and private keys
*.pem
*.key
*.p12
*.pfx
*.jks
*.keystore

# IDE and operating system
.idea/
.vscode/
.DS_Store
Thumbs.db
```

Review these patterns against the real project. Do not ignore required source assets or checked-in example configuration.

### 10.1 Check the repository before staging

From the repository root:

```bash
pwd
git status --short
git diff --check
```

Stage only the intended files:

```bash
git add <PATHS_TO_FILES>
git diff --cached --check
git diff --cached --name-status
```

Review the staged list before committing:

```bash
git diff --cached
```

Then commit and push:

```bash
git commit -m "chore: update repository configuration"
git push
```

Avoid blindly running `git add .` when the working tree may contain secrets, generated files or unrelated application changes.

### 10.2 Remove already tracked Maven build output

If generated Maven `target/` directories were previously committed, adding `.gitignore` does not remove them from Git history or the current index.

From the repository root:

```bash
grep -qFx '**/target/' .gitignore 2>/dev/null || echo '**/target/' >> .gitignore

git rm -r --cached --ignore-unmatch \
  auth-service/target \
  user-service/target \
  item-service/target

git diff --cached --name-status
```

Confirm that only `.gitignore` and generated `target/` files are staged. Then:

```bash
git diff --cached --check
git commit -m "chore: remove tracked Maven build artifacts"
git status --short
```

The `git rm --cached` command removes files from Git tracking but keeps the local working copies.

---

## 11. CI pipeline strategy for all four components

Use a separate YAML pipeline for each component. This allows independent build/test results and path-based triggers.

| Pipeline YAML | Component source path | ACR repository | Build |
|---|---|---|---|
| `pipelines/auth-service-ci.yml` | `auth-service/**` | `auth-service` | Java 17 + Maven + Docker |
| `pipelines/user-service-ci.yml` | `user-service/**` | `user-service` | Java 17 + Maven + Docker |
| `pipelines/item-service-ci.yml` | `item-service/**` | `item-service` | Java 17 + Maven + Docker |
| `pipelines/frontend-ci.yml` | `frontend/**` | `frontend` | Project package manager + Docker |

All four pipelines use the same Docker Registry service connection:

```yaml
dockerRegistryServiceConnection: 'sc-microapp-acr-docker'
```

Each pipeline uses its own repository name and the Azure DevOps build ID as the image tag.

### 11.1 Why separate component pipelines?

- A change to one component does not need to build every component.
- Each service has its own build and test result.
- Each component publishes to its own ACR repository.
- Build failures are easier to locate.
- Each image can be identified by its build ID.
- CI can be completed independently of Helm and Argo CD.

### 11.2 Java service build pattern

The Auth, User and Item services can follow the same Maven task pattern, provided each has a Maven `pom.xml` and uses Java 17.

Example:

```yaml
- task: Maven@4
  displayName: Build and Test Java Service
  inputs:
    mavenPomFile: 'auth-service/pom.xml'
    goals: 'clean verify'
    publishJUnitResults: true
    testResultsFiles: '**/surefire-reports/TEST-*.xml'
    javaHomeOption: 'JDKVersion'
    jdkVersionOption: '1.17'
    mavenVersionOption: 'Default'
```

For `user-service`, change the POM path to:

```yaml
mavenPomFile: 'user-service/pom.xml'
```

For `item-service`, use:

```yaml
mavenPomFile: 'item-service/pom.xml'
```

Do not copy the Auth Service path unchanged into the other pipelines.

### 11.3 Docker build-and-push pattern

Example:

```yaml
- task: Docker@2
  displayName: Build and Push Component Image
  inputs:
    command: 'buildAndPush'
    repository: 'auth-service'
    Dockerfile: '$(Build.SourcesDirectory)/auth-service/Dockerfile'
    containerRegistry: 'sc-microapp-acr-docker'
    tags: |
      $(Build.BuildId)
```

For each other component, change the image repository and Dockerfile path to the actual component.

### 11.4 Frontend build

The frontend build command depends on the framework and package manager actually used by the project.

Inspect the repository before writing its pipeline:

```bash
cat frontend/package.json
find frontend -maxdepth 2 \( -iname 'Dockerfile' -o -iname 'package.json' \) -print
```

Use the scripts declared in `package.json` and the project's existing npm, yarn or pnpm lock file. Do not assume that the frontend uses Maven.

After the frontend build and tests pass, use Docker@2 with:

```yaml
repository: 'frontend'
```

and the actual frontend Dockerfile path.

---

## 12. First CI pipeline example – Auth Service

This is the first component pipeline from the supplied walkthrough. It demonstrates the common pattern; User Service, Item Service and frontend should have their own YAML files based on Section 11.

From the repository root in **Windows Git Bash**, create the pipeline directory and file:

```bash
mkdir -p pipelines

cat > pipelines/auth-service-ci.yml <<'EOF'
trigger:
  branches:
    include:
      - main
  paths:
    include:
      - auth-service/**

pool:
  vmImage: ubuntu-latest

variables:
  dockerRegistryServiceConnection: 'sc-microapp-acr-docker'
  imageRepository: 'auth-service'
  dockerfilePath: '$(Build.SourcesDirectory)/auth-service/Dockerfile'
  imageTag: '$(Build.BuildId)'

stages:
  - stage: BuildAndPush
    displayName: Build and Push Auth Service
    jobs:
      - job: Build
        displayName: Maven Build and Docker Push
        steps:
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
            displayName: Build and Push Auth Service Image
            inputs:
              command: 'buildAndPush'
              repository: '$(imageRepository)'
              Dockerfile: '$(dockerfilePath)'
              containerRegistry: '$(dockerRegistryServiceConnection)'
              tags: |
                $(imageTag)
EOF
```

Verify the Dockerfile path:

```bash
test -f auth-service/Dockerfile \
  && echo "Auth Service Dockerfile found" \
  || echo "Auth Service Dockerfile missing"
```

Review the YAML:

```bash
cat pipelines/auth-service-ci.yml
```

Stage and commit only this pipeline file:

```bash
git add pipelines/auth-service-ci.yml
git diff --cached --check
git diff --cached --name-status
git commit -m "ci: add Auth Service build and push pipeline"
git push origin main
```

If the actual branch is not `main`, update the YAML trigger and push the correct branch.

### 12.1 Create the pipeline in Azure DevOps

1. Open **Pipelines → New pipeline**.
2. Select **Azure Repos Git**.
3. Select repository `Micro_App`.
4. Select **Existing Azure Pipelines YAML file**.
5. Select branch `main`.
6. Select `/pipelines/auth-service-ci.yml`.
7. Save and run.
8. Authorize `sc-microapp-acr-docker` if prompted.
9. Verify the Maven and Docker tasks succeed.

The pipeline has a path filter for `auth-service/**`, so a commit that changes only the pipeline YAML may not trigger it automatically. Queue the first run manually.

---

## 13. Verify component images in ACR

List all repositories:

```bash
az acr repository list \
  --name microappksacr01 \
  --output table
```

Check Auth Service:

```bash
az acr repository show-tags \
  --name microappksacr01 \
  --repository auth-service \
  --orderby time_desc \
  --output table
```

Check User Service:

```bash
az acr repository show-tags \
  --name microappksacr01 \
  --repository user-service \
  --orderby time_desc \
  --output table
```

Check Item Service:

```bash
az acr repository show-tags \
  --name microappksacr01 \
  --repository item-service \
  --orderby time_desc \
  --output table
```

Check frontend:

```bash
az acr repository show-tags \
  --name microappksacr01 \
  --repository frontend \
  --orderby time_desc \
  --output table
```

A repository may not appear until its first successful image push. That is expected.

---

## 14. Configure private image pulling for the self-managed Kubernetes cluster

The Kubernetes cluster in this project is self-managed in VirtualBox, not AKS. It therefore needs its own credentials to pull private images from ACR.

Create/use a dedicated pull identity:

```text
sp-microapp-acr-pull
```

This identity is separate from the Azure DevOps service connection. It is used by Kubernetes only to pull images.

### 14.1 Check the ACR authorization mode

Run in **Windows Git Bash**:

```bash
az acr show \
  --name microappksacr01 \
  --resource-group rg-microapp-dev-centralindia \
  --query "{LoginServer:loginServer, RoleAssignmentMode:roleAssignmentMode, ResourceId:id}" \
  --output table
```

Choose the pull role based on the result:

| ACR authorization mode | Pull role |
|---|---|
| RBAC Registry Permissions | `AcrPull` |
| RBAC + ABAC Repository Permissions | `Container Registry Repository Reader` with an appropriate repository condition |

The commands below assume **RBAC Registry Permissions**.

### 14.2 Important: prevent Git Bash from changing Azure resource IDs

Azure resource IDs begin with `/subscriptions/...`. Git Bash can mistakenly convert a path-like command argument into a Windows path such as:

```text
C:/Program Files/Git/subscriptions/...
```

That causes Azure errors such as `MissingSubscription`.

Before running any command in this section, run:

```bash
export MSYS_NO_PATHCONV=1
```

Keep using the same Git Bash window. This setting must be active before assigning the ACR resource ID to a variable and before passing that variable to Azure CLI commands.

Select the correct subscription explicitly:

```bash
az account set --subscription "0ec2697c-d055-48f8-8a17-e876676455c1"

az account show \
  --query "{Name:name, SubscriptionId:id, State:state}" \
  --output table
```

Expected subscription:

```text
KS
0ec2697c-d055-48f8-8a17-e876676455c1
Enabled
```

Now get the ACR resource ID:

```bash
ACR_ID=$(az acr show \
  --name microappksacr01 \
  --resource-group rg-microapp-dev-centralindia \
  --query id \
  --output tsv)

echo "$ACR_ID"
```

The value must start with:

```text
/subscriptions/0ec2697c-d055-48f8-8a17-e876676455c1/resourceGroups/
```

It must **not** start with `C:/Program Files/Git/`.

If the value is wrong, run `export MSYS_NO_PATHCONV=1` again, then repeat the `ACR_ID=...` command.

### 14.3 Check whether the pull identity already exists

```bash
az ad sp list \
  --display-name sp-microapp-acr-pull \
  --query "[].{DisplayName:displayName, ClientId:appId, ObjectId:id}" \
  --output table
```

If the identity is listed, reuse it. Do not create another application/service principal.

If no identity is listed, create it in Section 14.4.

### 14.4 Create the pull identity if it does not exist

Only run this command if Section 14.3 returned no identity.

```bash
export MSYS_NO_PATHCONV=1
umask 077
SECRET_FILE="$HOME/sp-microapp-acr-pull.json"

CREDENTIAL_JSON=$(az ad sp create-for-rbac \
  --name sp-microapp-acr-pull \
  --role AcrPull \
  --scopes "$ACR_ID" \
  --years 1 \
  --output json)
AZ_EXIT_CODE=$?

if [ "$AZ_EXIT_CODE" -ne 0 ]; then
  echo "ERROR: Azure CLI could not create the pull identity."
else
  printf '%s\n' "$CREDENTIAL_JSON" | python -c '
import json, sys
d = json.load(sys.stdin)
assert d.get("appId") and d.get("password") and d.get("tenant")
print("Credential JSON validation successful.")
'
  if [ "$?" -eq 0 ]; then
    printf '%s\n' "$CREDENTIAL_JSON" > "$SECRET_FILE"
    chmod 600 "$SECRET_FILE"
    echo "Pull identity created; credential file saved securely."
    ls -l "$SECRET_FILE"
  else
    echo "ERROR: Azure CLI did not return the expected credential fields."
  fi
fi
```

This captures Azure CLI's JSON output first, validates it, and only then writes the file. This avoids the earlier Git Bash redirection issue. Do not print or paste `CREDENTIAL_JSON`; it contains the client secret.

If the command reports a role assignment failure, do not assume that the role was assigned. Continue with Section 14.5 to check and assign the role separately. If the credential file is missing or invalid, use Section 14.6 to create a credential for the existing identity.

**Important:**

- Do not run `create-for-rbac` repeatedly if the identity already exists.
- Do not display the JSON file using `cat`.
- Do not commit the file to Git or upload it to Azure Repos.
- Keep the file outside the repository and protect it as a password.

### 14.5 Verify or assign the ACR pull role

Get the existing identity's Client ID and Object ID:

```bash
PULL_CLIENT_ID=$(az ad sp list \
  --display-name sp-microapp-acr-pull \
  --query "[0].appId" \
  --output tsv)

PULL_OBJECT_ID=$(az ad sp list \
  --display-name sp-microapp-acr-pull \
  --query "[0].id" \
  --output tsv)

echo "Client ID: $PULL_CLIENT_ID"
echo "Object ID: $PULL_OBJECT_ID"
```

Check the role assignment:

```bash
az role assignment list \
  --assignee "$PULL_CLIENT_ID" \
  --scope "$ACR_ID" \
  --query "[].{Role:roleDefinitionName, Scope:scope}" \
  --output table
```

For RBAC Registry Permissions, the expected role is:

```text
AcrPull
```

If it is missing, assign it:

```bash
az role assignment create \
  --assignee-object-id "$PULL_OBJECT_ID" \
  --assignee-principal-type ServicePrincipal \
  --role AcrPull \
  --scope "$ACR_ID"
```

Verify again:

```bash
az role assignment list \
  --assignee "$PULL_CLIENT_ID" \
  --scope "$ACR_ID" \
  --query "[].{Role:roleDefinitionName, Scope:scope}" \
  --output table
```

**If you see `MissingSubscription`:** check that `MSYS_NO_PATHCONV=1` is exported, check that `$ACR_ID` starts with `/subscriptions/`, and confirm the `KS` subscription is selected. Do not continue until the role assignment command succeeds.

Allow a few minutes for Azure role assignment changes to propagate.

### 14.6 Create a credential if the identity exists but the credential file is missing

Your service principal may already exist even if the earlier role assignment failed. In that case, do not create another service principal.

First make sure the identity and role are correct using Sections 14.3 and 14.5. Then create a new client secret for the existing application:

```bash
export MSYS_NO_PATHCONV=1
umask 077
SECRET_FILE="$HOME/sp-microapp-acr-pull.json"

CREDENTIAL_JSON=$(az ad app credential reset \
  --id "$PULL_CLIENT_ID" \
  --append \
  --years 1 \
  --output json)
AZ_EXIT_CODE=$?

if [ "$AZ_EXIT_CODE" -ne 0 ]; then
  echo "ERROR: Azure CLI could not create a new application credential."
else
  printf '%s\n' "$CREDENTIAL_JSON" | python -c '
import json, sys
d = json.load(sys.stdin)
assert d.get("appId") and d.get("password") and d.get("tenant")
print("Credential JSON validation successful.")
'
  if [ "$?" -eq 0 ]; then
    printf '%s\n' "$CREDENTIAL_JSON" > "$SECRET_FILE"
    chmod 600 "$SECRET_FILE"
    echo "Credential file created successfully."
    ls -l "$SECRET_FILE"
  else
    echo "ERROR: Azure CLI did not return the expected credential fields."
  fi
fi
```

The `--append` option adds a new credential without removing existing credentials. The command above is the verified Git Bash approach: it captures the JSON output, validates the required fields, and writes the file only after validation. Do not display `CREDENTIAL_JSON`, run `cat` on the file, or paste its contents into chat. Do not revoke an old credential until the new Kubernetes Secret has been created and tested successfully.


### 14.7 If ACR uses RBAC + ABAC Repository Permissions

Do not use `AcrPull` for an ABAC-enabled registry. Assign `Container Registry Repository Reader` and configure an ABAC condition that restricts access to the intended repository names. For this project, the identity may need to read the `auth-service`, `user-service`, `item-service` and `frontend` repositories.

Use the official ACR ABAC documentation in Section 20 for the current condition configuration.

## 15. Transfer the pull credential to the Kubernetes master

The credential file must remain outside the Git repository.

### 15.1 From Windows Git Bash

Check only that the file exists:

```bash
ls -l "$HOME/sp-microapp-acr-pull.json"
```

Copy it to the Kubernetes master:

```bash
scp "$HOME/sp-microapp-acr-pull.json" \
  ks@192.168.56.10:/home/ks/
```

Enter the SSH password when prompted.

### 15.2 On the Kubernetes master

Connect:

```bash
ssh ks@192.168.56.10
```

Restrict file permissions:

```bash
ls -l /home/ks/sp-microapp-acr-pull.json
chmod 600 /home/ks/sp-microapp-acr-pull.json
```

Do not run `cat` on the credential file.

---

## 16. Create the Kubernetes image pull Secret

First verify the intended context and namespace on the Kubernetes master:

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get namespace micro-app-dev
ls -l /home/ks/sp-microapp-acr-pull.json
```

If the namespace does not exist, stop and confirm that `micro-app-dev` is the intended namespace before creating it. Do not create the Secret in the default namespace by mistake.

Create the Secret from the credential file. The script below does not print the password.

```bash
set -o pipefail

python3 - <<'PY' | kubectl apply -f -
import base64
import json
from pathlib import Path

credential_file = Path("/home/ks/sp-microapp-acr-pull.json")
registry = "microappksacr01.azurecr.io"
namespace = "micro-app-dev"
secret_name = "acr-pull-secret"

credentials = json.loads(credential_file.read_text())
username = credentials["appId"]
password = credentials["password"]

auth = base64.b64encode(
    f"{username}:{password}".encode("utf-8")
).decode("utf-8")

docker_config = {
    "auths": {
        registry: {
            "username": username,
            "password": password,
            "auth": auth
        }
    }
}

secret = {
    "apiVersion": "v1",
    "kind": "Secret",
    "metadata": {
        "name": secret_name,
        "namespace": namespace
    },
    "type": "kubernetes.io/dockerconfigjson",
    "data": {
        ".dockerconfigjson": base64.b64encode(
            json.dumps(docker_config).encode("utf-8")
        ).decode("utf-8")
    }
}

print(json.dumps(secret))
PY
```

Expected output:

```text
secret/acr-pull-secret created
```

If it already exists, `kubectl apply` updates it.

### 16.1 Verify the Secret

```bash
kubectl describe secret acr-pull-secret -n micro-app-dev
```

Expected type:

```text
kubernetes.io/dockerconfigjson
```

Do not decode or print `.dockerconfigjson` in a shared terminal, pipeline log or screenshot.

### 16.2 Remove the temporary master copy

After the Secret has been created and verified:

```bash
rm -f /home/ks/sp-microapp-acr-pull.json
```

Keep the original credential in an approved secure location for controlled rotation. Do not retain unnecessary copies on Kubernetes nodes.

**Security note:** Kubernetes Secret data is Base64-encoded; Base64 is not encryption. Restrict RBAC access to Secrets and configure encryption at rest for Kubernetes API data/etcd using a supported cluster configuration.

---

## 17. Test private ACR image pulling

This test creates a temporary Pod. It does not modify any running application Deployment.

Use a tag that actually exists in ACR. The original walkthrough used `384` as its example Auth Service tag. Replace it if that tag is no longer present.

On the Kubernetes master:

```bash
IMAGE_TAG="384"
```

Create a temporary Pod:

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: acr-pull-test
  namespace: micro-app-dev
spec:
  imagePullSecrets:
    - name: acr-pull-secret
  restartPolicy: Never
  containers:
    - name: pull-test
      image: microappksacr01.azurecr.io/auth-service:${IMAGE_TAG}
      imagePullPolicy: Always
      command: ["java", "-version"]
EOF
```

Monitor:

```bash
kubectl get pod acr-pull-test -n micro-app-dev -w
```

Wait for `Completed`, then press `Ctrl+C`.

Inspect:

```bash
kubectl describe pod acr-pull-test -n micro-app-dev
kubectl logs acr-pull-test -n micro-app-dev
```

Successful result:

- The Pod reaches `Completed`.
- Pod events show the image was pulled.
- `java -version` runs and exits successfully.

If it fails:

```bash
kubectl describe pod acr-pull-test -n micro-app-dev
kubectl get events -n micro-app-dev --sort-by=.lastTimestamp
```

Common causes:

- Incorrect ACR login server.
- Image tag does not exist.
- Secret name or namespace is wrong.
- Docker config Secret has invalid credentials.
- Pull identity is missing the correct role.
- Azure role assignment has not propagated.

Delete the temporary Pod after testing:

```bash
kubectl delete pod acr-pull-test -n micro-app-dev
```

The Secret can be reused by Pods in the same namespace, subject to the workload's Pod specification. A Secret is namespace-scoped; create an equivalent Secret in each additional namespace that needs to pull from the private registry, or adopt a centrally managed credential approach later.

---

## 18. End-to-end verification checklist

### Azure foundation

- [ ] Correct Azure subscription selected.
- [ ] Resource Group `rg-microapp-dev-centralindia` exists.
- [ ] ACR `microappksacr01` exists.
- [ ] ACR admin account is disabled.
- [ ] ACR login server is correct.
- [ ] ACR authorization mode has been checked.

### Azure DevOps service connections

- [ ] `sc-microapp-acr-docker` exists as a Docker Registry connection.
- [ ] It uses the intended authentication method.
- [ ] It is authorized for the intended pipeline(s).
- [ ] The identity has the correct ACR push permissions.
- [ ] `sc-microapp-acr-push` is kept separate as an Azure Resource Manager connection, if required.
- [ ] No long-lived client secret is stored in pipeline YAML.

### Repository security

- [ ] Repository access is group-based where practical.
- [ ] Developers have only the access needed for their work.
- [ ] Build Service has repository Read access.
- [ ] Build Service does not have unnecessary Contribute or Force push permissions.
- [ ] Repository administration is limited to administrators.
- [ ] `main` has Pull Request policies.
- [ ] Policy bypass and Force push are restricted.
- [ ] Pipeline permissions are reviewed and the intended pipeline is authorized.

### Git and CI

- [ ] Generated Maven and frontend build output is ignored.
- [ ] No credentials or local environment secrets are committed.
- [ ] Each component has a dedicated CI YAML file.
- [ ] Each pipeline has the correct component path filter.
- [ ] Java services use the correct Maven POM and Java version.
- [ ] Frontend uses its actual package manager and build scripts.
- [ ] Docker tasks use `sc-microapp-acr-docker`.
- [ ] Images use separate ACR repository names and unique build tags.
- [ ] Successful images are visible in ACR.

### Kubernetes private image pull

- [ ] Dedicated pull identity exists.
- [ ] Correct read-only ACR role is assigned.
- [ ] Credential was transferred securely.
- [ ] `acr-pull-secret` exists in `micro-app-dev`.
- [ ] Temporary Pod pulled the private image successfully.
- [ ] Temporary Pod was deleted.
- [ ] Temporary credential file was removed from the master.

---

## 19. Troubleshooting

| Problem | What to check |
|---|---|
| ACR name is unavailable | Choose a globally unique lowercase alphanumeric name and update all references |
| Docker@2 cannot find service connection | Confirm the exact name `sc-microapp-acr-docker`, connection type and pipeline authorization |
| Docker push is denied | Check the federated identity and ACR push role for the registry authorization mode |
| Pipeline cannot checkout repository | Review repository Read permissions and pipeline repository authorization |
| Pipeline is blocked by branch policy | Check PR reviewer, build validation and comment-resolution requirements |
| Maven build fails | Check Java version, POM path, dependencies, test output and Maven logs |
| Frontend build fails | Check package manager, lock file, scripts and Node version expected by the project |
| ACR repository does not exist | Confirm that the component's first image push completed successfully |
| `ImagePullBackOff` | Inspect Pod events, image tag, registry address, Secret and ACR role |
| Secret not found | Confirm the Secret exists in the same namespace as the Pod |
| `unauthorized` during image pull | Check credential validity, role assignment and ACR authorization mode |
| `MissingSubscription` and scope begins `C:/Program Files/Git/subscriptions/...` | Run `export MSYS_NO_PATHCONV=1`, reselect the `KS` subscription, rebuild `ACR_ID`, and retry the role command |

Useful commands:

```bash
# Azure registry
az acr show --name microappksacr01 --resource-group rg-microapp-dev-centralindia -o table
az acr repository list --name microappksacr01 -o table

# Kubernetes
kubectl get all -n micro-app-dev
kubectl get secret acr-pull-secret -n micro-app-dev
kubectl get events -n micro-app-dev --sort-by=.lastTimestamp

# Git
git status --short
git branch --show-current
git log -5 --oneline

# Helm release inspection is part of the separate Helm/GitOps guide.
```

---

## 20. Official documentation

- [Azure DevOps service connections](https://learn.microsoft.com/azure/devops/pipelines/library/service-endpoints?view=azure-devops)
- [Azure DevOps Workload Identity Federation](https://learn.microsoft.com/azure/devops/pipelines/release/configure-workload-identity?view=azure-devops)
- [Publish container images to ACR from Azure Pipelines](https://learn.microsoft.com/azure/devops/pipelines/ecosystems/containers/publish-to-acr?view=azure-devops)
- [Docker@2 task reference](https://learn.microsoft.com/azure/devops/pipelines/tasks/reference/docker-v2?view=azure-pipelines)
- [Azure Repos Git permissions](https://learn.microsoft.com/azure/devops/organizations/security/permissions?view=azure-devops)
- [Set Git repository permissions](https://learn.microsoft.com/azure/devops/repos/git/set-git-repository-permissions?view=azure-devops)
- [Branch policies and settings](https://learn.microsoft.com/azure/devops/repos/git/branch-policies?view=azure-devops)
- [ACR built-in roles and authorization](https://learn.microsoft.com/azure/container-registry/container-registry-rbac-built-in-roles-overview)
- [ACR ABAC repository permissions](https://learn.microsoft.com/azure/container-registry/container-registry-rbac-abac-repository-permissions)
- [Kubernetes private registry image pulls](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/)

---

## 21. Completion and next documentation

When the steps in this README are complete:

1. The shared Azure Resource Group and private ACR are ready.
2. Azure DevOps has separate service connections for Docker Registry and Azure Resource Manager operations.
3. Repository access and branch protection have been reviewed.
4. The repository is ready to manage all four components.
5. Component CI pipelines can build, test and publish versioned images.
6. The self-managed Kubernetes cluster can authenticate to ACR using a dedicated read-only pull identity.

The next implementation documents should cover:

- **Service Helm charts:** individual Helm chart structure and values for Auth Service, User Service, Item Service and frontend.
- **GitOps and Argo CD:** environment configuration, Argo CD Applications, repository integration, synchronization, rollout verification and rollback.

Those deployment topics are intentionally separate from this shared Azure DevOps and repository-foundation guide.
