<p align="center">
  <a href="https://kubernetes.io/" target="_blank"><img src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=fff"/></a>
  <a href="https://argo-cd.readthedocs.io/en/stable/" target="_blank"><img src="https://img.shields.io/badge/Argocd-EF7B4D?&logo=Argo&logoColor=white"/></a>
  <a href="#" target="_blank"><img src="https://img.shields.io/badge/YAML-CB171E?logo=yaml&logoColor=fff"/></a>
  <a href="https://www.postgresql.org/" target="_blank"><img src="https://img.shields.io/badge/postgres-%23316192.svg?logo=postgresql&logoColor=white"/></a>
  <a href="https://connect-u.site/" target="_blank"><img src="https://img.shields.io/website-up-down-green-red/http/argo.connect-u.site.svg"/></a>
  <a href="https://dev.connect-u.site/" target="_blank"><img src="https://img.shields.io/website-up-down-green-red/http/argo.connect-u.site.svg?label=Dev%20Server"/></a>
  <a href="https://dev.connect-u.site/api/docs" target="_blank"><img src="https://img.shields.io/website-up-down-green-red/http/argo.connect-u.site.svg?label=OpenAPI%20Docs"/></a>
  <a href="https://argo.connect-u.site" target="_blank"><img src="https://img.shields.io/website-up-down-green-red/http/argo.connect-u.site.svg?label=ArgoCD%20Dashboard"/></a>
  <a href="https://github.com/VNxyz1/Connect-U-Frontend/pkgs/container/connect-u-frontend" target="_blank"><img src="https://img.shields.io/badge/Docker%20images%20frontend-2496ED?logo=docker&logoColor=fff"/></a>
  <a href="https://github.com/VNxyz1/Connect-U-Backend/pkgs/container/connect-u-backend" target="_blank"><img src="https://img.shields.io/badge/Docker%20images%20backend-2496ED?logo=docker&logoColor=fff"/></a>
</p>


For more information take a look at the [deployment repository (IaC)](https://github.com/VNxyz1/connect-u-deployment).


<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#-what-we-use">🌐 What We Use</a>
        <ul>
           <li><a href="#domain--vps">Domain & VPS</a></li>
           <li><a href="#kubernetes">Kubernetes</a></li>
           <li><a href="#argocd">ArgoCD</a></li>
        </ul>
    </li>
    <li>
      <a href="#%EF%B8%8F-the-workflow">⚙️ The Workflow</a>
    </li>
    <li>
      <a href="#why-this-approach">Why This Approach?</a>
    </li>
    <li>
      <a href="#sources">Sources</a>
    </li>
  </ol>
</details>



## 🌐 What We Use

### Domain & VPS
We own the domain `connect-u.site`, hosted on a Virtual Private Server (VPS) provided by STRATO. 

**VPS Specifications:**
- **CPU:** 6 Cores
- **Memory:** 23 GB
- **HDD:** 360 GB


### Kubernetes
Our application runs on a Kubernetes instance deployed on the VPS. We use [K3s, a Lightweight Kubernetes distribution](https://k3s.io/). K3s offers a highly available, production-grade Kubernetes environment, ideal for managing modern workloads.


### ArgoCD
To ensure seamless deployment and lifecycle management, we use **ArgoCD**. This tool allows for:
- Automated rollouts and rollbacks
- Continuous monitoring and synchronization
- Direct integration within the Kubernetes cluster for enhanced control



## ⚙️ The Workflow

Below is a visual overview of our workflow:


<p align="center">
  <img alt="Workflow Diagram" width="800" src="https://github.com/user-attachments/assets/8958daf3-c164-4233-95b5-b79f5409afb0" />
  <br>
  <a href="https://youtu.be/MeU5_k9ssrs?si=aH45VbQFdUZpogfx">inspired by this video</a>
</p>


### Step-by-Step Process:

1. **Trigger**: 
   - New **release branches** on the frontend or backend repositories automatically trigger a **GitHub Action Workflow**.
   
2. **Containerization**:
   - The application is containerized using **Docker** and pushed to our container registry.
   - Image tags follow a **branch-name-based naming convention**.

3. **Deployment Repository Update**:
   - The workflow clones the **deployment repository** and updates the **image tag** for the desired application.
   - Changes are committed and pushed back to the repository.

4. **ArgoCD Integration**:
   - **ArgoCD** polls the deployment repository every 3 minutes for changes.
   - Upon detecting updates, ArgoCD automatically applies them to the Kubernetes cluster.

![Container replacement](https://github.com/user-attachments/assets/aefe59bc-ad94-45ae-b9d7-3e67e0a6c64b)


5. **Health Checks**:
   - Before replacing old containers, **health checks** ensure the new containers are operational.

<img alt="Healthcheck" width="500" src="https://github.com/user-attachments/assets/137524e9-48d3-4f82-afb0-8b4a53cb06dd" />


## Why This Approach?
- **Automation First**: Minimize manual intervention with automated CI/CD pipelines.
- **Reliability**: Health checks ensure stability during rollouts.
- **Scalability**: Kubernetes and ArgoCD allow for efficient scaling and management of workloads.



## Sources
<a href="https://www.flaticon.com/free-icons/files-and-folders" title="files and folders icons">Files and folders icons created by Ghozi Muhtarom - Flaticon</a>