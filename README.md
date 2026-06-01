#  Mini Finance — Azure DevOps CI/CD Pipeline

A CI/CD pipeline project that deploys the Mini Finance static web application to an Ubuntu VM using Azure DevOps Pipelines, a self-hosted agent, and SSH-based file transfer, triggered automatically on every commit to `main`.

> 🔗 App Source: [pravinmishraaws/mini_finance](https://github.com/pravinmishraaws/mini_finance)

---

##  Table of Contents

- [Mini Finance — Azure DevOps CI/CD Pipeline](#mini-finance--azure-devops-cicd-pipeline)
  - [Table of Contents](#table-of-contents)
  - [What This Project Does](#what-this-project-does)
  - [Prerequisites](#prerequisites)
  - [Project Structure](#project-structure)
  - [Part 1 — Self-Hosted Agent Setup](#part-1--self-hosted-agent-setup)
    - [Step 1: Create a Personal Access Token](#step-1-create-a-personal-access-token)
    - [Step 2: Create an Agent Pool](#step-2-create-an-agent-pool)
    - [Step 3: Provision the Agent VM](#step-3-provision-the-agent-vm)
    - [Step 4: Install and Configure the Agent](#step-4-install-and-configure-the-agent)
    - [Step 5: Verify the Agent is Online](#step-5-verify-the-agent-is-online)
  - [Part 2 — Target VM Setup](#part-2--target-vm-setup)
  - [Part 3 — SSH Service Connection](#part-3--ssh-service-connection)
  - [Part 4 — Pipeline Overview](#part-4--pipeline-overview)
  - [Part 5 — Verify Deployment](#part-5--verify-deployment)
  - [Troubleshooting](#troubleshooting)
  - [Key Learnings](#key-learnings)

---

## What This Project Does

| Step | Where | What Happens |
|------|-------|-------------|
| 1 | Azure Repos | Mini Finance codebase imported and version-controlled |
| 2 | Azure DevOps | Self-hosted agent registered to `SelfHostedPool` |
| 3 | Azure DevOps | SSH service connection created to the target VM |
| 4 | Pipeline | Triggered on commit to `main` |
| 5 | Pipeline | Fixes permissions on `/var/www/html` |
| 6 | Pipeline | Copies static files to the VM over SSH |
| 7 | Pipeline | Verifies deployment by listing `/var/www/html` |
| 8 | Browser | Site accessible at `http://<public_ip>` |

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| Azure DevOps account | Free tier works ~ [dev.azure.com](https://dev.azure.com) |
| Azure DevOps organisation | With a project created |
| Ubuntu VM (target) | Port 80 and 22 open, Nginx installed, password-based SSH enabled |
| Ubuntu VM (agent) | Port 22 and 443 open, used to run the pipeline |
| Terraform | For provisioning VMs |
| Ansible | For configuring Nginx on the target VM |

---

## Project Structure

```
azure-devops-mini-finance/
├── css/                        
├── fonts/                      
├── images/                     
├── js/                         
├── index.html                  # Main entry point — home page
├── help-center.html            
├── profile.html                
├── setting.html                
├── transation-detail.html      
├── wallet.html                 
├── ABOUT THIS TEMPLATE.txt     
├── git_tracking_summary.txt    
├── azure-pipelines.yml         # CI/CD pipeline: checkout, copy files to VM, verify deployment
├── .gitignore                  
└── README.md                   # This file
```

> ℹ️ The pipeline file lives at the repo root so Azure DevOps detects it automatically when you create a new pipeline.

---

## Part 1 — Self-Hosted Agent Setup

A self-hosted agent is an Ubuntu VM that runs your pipeline jobs. Using your own VM avoids Microsoft-hosted parallelism limits and gives you full control over the build environment.

### Step 1: Create a Personal Access Token

A PAT authenticates the agent with your Azure DevOps organisation.

1. Go to **Azure DevOps → User Settings (top right) → Personal Access Tokens**
2. Click **New Token**
3. Set the following scopes:
   - **Agent Pools** → Read & Manage
   - **Build** → Read & Execute
4. Set an expiry and click **Create**
5. Copy the token immediately — it won't be shown again

> ⚠️ Store this token securely. Treat it like a password.

### Step 2: Create an Agent Pool

1. Go to **Azure DevOps → Organisation Settings → Agent Pools**
2. Click **Add Pool**
3. Set type to **Self-hosted**
4. Name it `SelfHostedPool`
5. Click **Create**

### Step 3: Provision the Agent VM

Create a separate Ubuntu 22.04 VM (AWS or Azure) for the agent. It does not need to be the same VM as your deployment target.

Requirements:
- Port **22** open (SSH access)
- Port **443** open (agent communicates with Azure DevOps over HTTPS)

Verify SSH access:

```bash
ssh <admin_user>@<agent_vm_ip> "hostname"
```

### Step 4: Install and Configure the Agent

SSH into the agent VM and run the following:

```bash
# Install dependencies
sudo apt update && sudo apt install -y curl libssl-dev libffi-dev

# Create a directory for the agent
mkdir ~/azagent && cd ~/azagent

# Download the latest Azure Pipelines agent
curl -O https://vstsagentpackage.azureedge.net/agent/3.220.0/vsts-agent-linux-x64-3.220.0.tar.gz
tar zxvf vsts-agent-linux-x64-3.220.0.tar.gz

# Configure the agent
./config.sh
```

When prompted:

| Prompt | Value |
|--------|-------|
| Server URL | `https://dev.azure.com/<your-org-name>` |
| Authentication type | `PAT` |
| Personal access token | *(paste the PAT from Step 1)* |
| Agent pool | `SelfHostedPool` |
| Agent name | *(press Enter to accept default)* |
| Work folder | *(press Enter to accept default)* |

Install and start the agent as a system service:

```bash
sudo ./svc.sh install
sudo ./svc.sh start
```

### Step 5: Verify the Agent is Online

1. Go to **Azure DevOps → Organisation Settings → Agent Pools → SelfHostedPool → Agents**
2. Your agent should appear with status **Online**

If it shows **Offline**, check the service is running on the VM:

```bash
sudo ./svc.sh status
```

---

## Part 2 — Target VM Setup

The target VM is where the static site is deployed. It must have:

- **Nginx** installed and serving from `/var/www/html`
- **Port 80** open for HTTP traffic
- **Port 22** open for SSH
- **Password-based SSH** enabled (required by the Azure DevOps SSH task)

To enable password authentication on Ubuntu:

```bash
sudo sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config
sudo systemctl restart ssh
```

Verify Nginx is running:

```bash
curl http://localhost
```

---

## Part 3 — SSH Service Connection

The pipeline connects to the target VM using an SSH service connection stored securely in Azure DevOps.

1. Go to **Azure DevOps → Project Settings → Service Connections**
2. Click **New Service Connection → SSH**
3. Fill in:

| Field | Value |
|-------|-------|
| Host | Public IP of your target VM |
| Port | `22` |
| Username | `azureadmin` (or your VM's admin user) |
| Password | VM password |
| Service connection name | `ubuntu-nginx-ssh` |

4. Click **Verify and Save** — the connection must validate before saving

> ℹ️ The name `ubuntu-nginx-ssh` must match exactly what's referenced in `azure-pipelines.yml` under `sshEndpoint`.

---

## Part 4 — Pipeline Overview

The pipeline is defined in `azure-pipelines.yml` at the repo root and runs automatically on every commit to `main`.


**What each step does:**

| Step | Task | Purpose |
|------|------|---------|
| 1 | `checkout: self` | Pulls the repo code onto the agent |
| 2 | `SSH@0` | Fixes ownership and permissions on `/var/www/html` so the copy succeeds |
| 3 | `CopyFilesOverSSH@0` | Transfers all files from the agent to `/var/www/html` on the target VM |
| 4 | `SSH@0` | Lists `/var/www/html` to confirm files arrived |

---

## Part 5 — Verify Deployment

After the pipeline completes successfully, open a browser and navigate to:

```
http://<target_vm_public_ip>
```

You should see the Mini Finance site. You can also verify from the command line:

```bash
curl http://<target_vm_public_ip>
```

Or SSH into the target VM and check directly:

```bash
ls /var/www/html
```

---

## Troubleshooting

**Pipeline queued but not running**
- Ensure your self-hosted agent is online

**Wrong agent pool**
- Confirm the `pool` field in `azure-pipelines.yml` matches the pool name exactly: `SelfHostedPool`

**SSH task fails — permission denied**
- Ensure password authentication is enabled on the target VM (see Part 2)
- Re-verify the service connection in Project Settings

**CopyFilesOverSSH fails — permission denied on `/var/www/html`**
- The permission-fix step runs before the copy for exactly this reason
- If it still fails, SSH into the target VM and run manually:
  ```bash
  sudo chown -R azureadmin:www-data /var/www/html
  sudo chmod -R 755 /var/www/html
  ```

**Agent shows Offline**
- SSH into the agent VM and check: `sudo ./svc.sh status`
- Restart if needed: `sudo ./svc.sh restart`

---

## Key Learnings

- **Azure DevOps Pipelines** are defined as YAML, version-controlled alongside the code they deploy
- **Self-hosted agents** give you control over the build environment
- **SSH service connections** store credentials securely in Azure DevOps — the pipeline never handles raw passwords
- **`CopyFilesOverSSH`** transfers files directly from the agent to a remote server without needing S3, blob storage, or any intermediary
- **Permission management** (`chown`, `chmod`) must happen before file transfer — running it as a pipeline step makes it repeatable and documented
- **Idempotent pipelines**: every run produces the same result; `cleanTargetFolder: true` ensures stale files don't persist between deployments

---
