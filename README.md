# ☸️ AI-Powered Kubernetes Deployment Assistant
 
> Deploy any GitHub repository to an AWS Kops Kubernetes cluster from a single GUI, using **Streamlit + Ollama (Llama 3.1) + MCP 2.0 + Docker + Kubernetes**.
 
---
 
## 📌 Overview
 
This project is an AI-powered DevOps platform that automates the full path from **source code to a live application**:
 
1. Lists your GitHub repositories and branches dynamically
2. Clones the selected repository
3. Analyzes it (rule-based + AI with Ollama Llama 3.1 8B)
4. Generates a `Dockerfile` if one is missing
5. Builds and pushes the Docker image to Docker Hub
6. Deploys to a **Kops Kubernetes cluster on AWS** (Namespace, Deployment, Service, replicas)
7. Provisions an **AWS LoadBalancer** and shows the application URL in the GUI
All GitHub, Git, Docker and Kubernetes operations are exposed as **MCP tools** (FastMCP servers), so the GUI never runs shell commands directly.
 
---
 
## 🏗️ Architecture
 
![Architecture](/architecture.png)
 
### High-level diagram
 
```mermaid
flowchart TD
    U([👤 User - Browser]) -->|HTTP :8501| FE[Streamlit Frontend]
    FE --> ORCH[Pipeline Orchestrator<br/>Python services]
 
    ORCH -->|analysis / Dockerfile generation| OLLAMA[(Ollama<br/>Llama 3.1 8B)]
 
    ORCH -->|MCP stdio| GH[github_server.py]
    ORCH -->|MCP stdio| GIT[git_server.py]
    ORCH -->|MCP stdio| DK[docker_server.py]
    ORCH -->|MCP stdio| K8S[kubernetes_server.py]
 
    GH -.-> GITHUB[(GitHub API)]
    GIT -.-> WS[/Workspace<br/>/root/ai-k8s-workspaces/]
    DK -.-> HUB[(Docker Hub)]
    K8S -.->|kubectl| KOPS[[Kops Kubernetes Cluster<br/>AWS EC2]]
 
    KOPS --> APP[Deployment → Pods → Service → LoadBalancer]
    APP --> LIVE((🌐 Application Live))
```
 
### Deployment pipeline
 
```mermaid
sequenceDiagram
    actor User
    participant GUI as Streamlit GUI
    participant GH as GitHub MCP
    participant Git as Git MCP
    participant AI as Ollama (Llama 3.1)
    participant Dk as Docker MCP
    participant K8s as Kubernetes MCP
    participant AWS as Kops Cluster / AWS ELB
 
    User->>GUI: Select repository + branch
    GUI->>GH: list_repositories / list_branches
    GH-->>GUI: Repos & branches
    User->>GUI: Analyze Repository
    GUI->>GH: list_files
    GUI->>AI: Analyze project
    AI-->>GUI: Application profile (JSON)
    User->>GUI: Run Deployment Pipeline
    GUI->>Git: clone_repository
    Git-->>GUI: Local workspace path
    GUI->>AI: Generate Dockerfile (if missing)
    GUI->>Dk: build_image
    GUI->>Dk: push_image (Docker Hub)
    User->>GUI: Deploy to Kubernetes
    GUI->>K8s: deploy_application
    GUI->>K8s: create_loadbalancer
    K8s->>AWS: kubectl apply
    AWS-->>K8s: LoadBalancer hostname
    K8s-->>GUI: Application URL 🟢
```
 
### Infrastructure (AWS + Kops)
 
```mermaid
flowchart LR
    subgraph AWS[AWS Cloud]
        subgraph EC2[Kops Admin Machine - t3.xlarge 16GB / 50GB]
            ST[Streamlit]
            OL[Ollama]
            DKR[Docker]
            KC[kubectl]
        end
        subgraph KOPS[Kops Kubernetes Cluster]
            CP[Control Plane]
            W1[Worker Node 1]
            W2[Worker Node 2]
        end
        ELB[AWS Classic/Network LoadBalancer]
    end
    KC --> CP
    CP --> W1
    CP --> W2
    W1 --> ELB
    W2 --> ELB
    ELB --> USER([Internet Users])
```
 
---
 
## 🧰 Tech Stack
 
| Layer | Technology |
|-------|------------|
| Frontend | Streamlit |
| AI | Ollama, Llama 3.1 8B |
| Protocol | MCP 2.0 / FastMCP (stdio) |
| Source Control | GitHub API (PyGithub), Git |
| Containers | Docker, Docker Hub |
| Orchestration | Kubernetes (Kops), kubectl |
| Cloud | AWS EC2, ELB, VPC, IAM, S3, Route 53 |
| OS / Language | Amazon Linux 2023, Python 3.12 |
 
---
 
## 🔌 MCP Servers
 
| Server | File | Tools |
|--------|------|-------|
| GitHub | `mcp_servers/github_server.py` | `list_repositories`, `get_repository`, `list_branches`, `list_files`, `get_file` |
| Git | `mcp_servers/git_server.py` | `clone_repository`, `repository_status`, `current_branch` |
| Docker | `mcp_servers/docker_server.py` | `docker_version`, `list_images`, `list_containers`, `build_image`, `push_image` |
| Kubernetes | `mcp_servers/kubernetes_server.py` | `list_namespaces`, `deploy_application`, `get_deployment_status`, `get_pods`, `create_loadbalancer`, `get_service`, `get_application_url` |
| Test | `mcp_servers/test_server.py` | `hello`, `add_numbers` |
 
---
 
## 📁 Project Structure
 
```text
ai-k8s-assistant/
├── frontend/
│   └── app.py                      # Streamlit GUI
├── mcp_servers/
│   ├── github_server.py
│   ├── git_server.py
│   ├── docker_server.py
│   ├── kubernetes_server.py
│   └── test_server.py
├── services/
│   ├── mcp_client.py               # Generic MCP client
│   ├── github_service.py
│   ├── repository_analyzer.py      # Rule-based detection
│   ├── ai_analyzer.py              # Ollama analysis prompt
│   ├── repository_analysis_service.py
│   ├── dockerfile_generator.py
│   ├── deployment_orchestrator.py  # Clone → Dockerfile → Build → Push
│   ├── kubernetes_service.py
│   ├── deployment_service.py       # Deploy → Service → URL
│   └── ollama_service.py
├── config/
│   └── settings.py
├── tests/
├── docs/
│   └── architecture.png
├── workspace/
├── logs/
├── requirements.txt
├── .env                            # NOT committed
└── README.md
```
 
---
 
## ✅ Prerequisites
 
- AWS account with a running **Kops Kubernetes cluster**
- Kops admin machine: **Amazon Linux 2023, t3.xlarge (16 GB RAM), 50 GB disk**
- Master and worker nodes: flexible instance types
- GitHub Personal Access Token (`repo` scope)
- Docker Hub account
- Security group allowing inbound **TCP 8501** (Streamlit)
---
 
## 🚀 Installation
 
### 1. Verify the Kops cluster
 
```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl cluster-info
kubectl config current-context
```
 
### 2. Install OS packages
 
```bash
dnf update -y
dnf install -y git wget unzip jq tar gzip tree \
    python3.12 python3.12-devel python3-pip gcc gcc-c++ make docker
 
systemctl enable --now docker
docker login
```
 
### 3. Clone and set up Python
 
```bash
cd /root
git clone https://github.com/<your-username>/ai-k8s-assistant.git
cd ai-k8s-assistant
 
python3.12 -m venv .venv
source .venv/bin/activate
 
python -m pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
pip install fastmcp streamlit PyGithub python-dotenv requests
```
 
### 4. Install Ollama and the model
 
```bash
curl -fsSL https://ollama.com/install.sh | sh
systemctl enable --now ollama
ollama pull llama3.1:8b
curl http://localhost:11434/api/tags
```
 
### 5. Configure environment
 
Create a `.env` file (never commit it):
 
```env
GITHUB_TOKEN=<your-github-token>
DOCKER_REGISTRY=docker.io
DOCKER_USERNAME=<your-dockerhub-username>
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.1:8b
KUBECONFIG=/root/.kube/config
```
 
> ⚠️ Docker password is not stored here — it uses your existing `docker login` session.
 
### 6. Create directories
 
```bash
mkdir -p /root/ai-k8s-workspaces workspace logs
touch workspace/.gitkeep logs/.gitkeep
```
 
---
 
## ▶️ Run the Application
 
```bash
source .venv/bin/activate
streamlit run frontend/app.py --server.address 0.0.0.0 --server.port 8501
```
 
Open: `http://<EC2-PUBLIC-IP>:8501`
 
---
 
## 🖥️ How to Use
 
1. **Select Repository** – choose from your GitHub repositories
2. **Select Branch**
3. **Analyze Repository** – rule-based + Llama 3.1 analysis
4. **Run Deployment Pipeline** – clone → generate Dockerfile (if missing) → build → push
5. **Deploy to Kubernetes** – set app name, namespace, replicas, container port
6. Wait 1–2 minutes for the AWS LoadBalancer, then click **Open Application**
---
 
## 🧪 Tests
 
```bash
python tests/test_environment.py
python tests/test_github.py
python tests/test_mcp_client.py
python tests/test_github_mcp.py
python tests/test_git_mcp.py
python tests/test_docker_mcp.py
python tests/test_kubernetes_mcp.py
python tests/test_kubernetes_service.py
python tests/test_deployment_service.py
```
 
Verify the deployment:
 
```bash
kubectl get pods -A
kubectl get service -n ai-deployments
```
 
---
 
## 🔐 Security Notes
 
- Keep `.env` in `.gitignore`; never commit tokens or passwords.
- Use a GitHub token with minimum required scope and rotate it regularly.
- Restrict the EC2 security group for port 8501 to trusted IPs.
- Use a Docker Hub access token instead of your account password.
---
 
## 🛣️ Roadmap
 
- [ ] Ingress + custom domain (Route 53)
- [ ] Multi-environment namespaces (dev / staging / prod)
- [ ] Rollback and rollout status in GUI
- [ ] Live pod logs viewer
- [ ] Auto-detect application port from AI analysis
- [ ] Image tagging by commit SHA
---
 
## 📄 Resume Summary
 
Designed and developed an AI-powered deployment platform that automates application deployment from GitHub repositories to an AWS-hosted Kops Kubernetes cluster using Streamlit, Ollama Llama 3.1, MCP 2.0, Docker and Kubernetes. Automated repository analysis, Dockerfile generation, image build/push, and Kubernetes Namespace, Deployment, Service and AWS LoadBalancer provisioning through a unified GUI.
 
---
 
## 👤 Author
 
**Reyaz Shaik**
GitHub: [@ReyazShaik](https://github.com/ReyazShaik)
 
---
 
## 📜 License
 
This project is licensed under the MIT License.
 
