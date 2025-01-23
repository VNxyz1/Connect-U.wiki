<a id="readme-top"></a>


<p align="center">
  <img src="https://github.com/user-attachments/assets/d06b3dc0-2c1f-441a-9f26-71b368d41c5d" alt="Tech Stack" width=700 />
</p>

<br>

This project is a full-stack web application that combines multiple technologies for frontend, backend, and deployment. Below is an overview of all the tools and the most important libraries used, along with a brief explanation and the reasons for choosing them.


<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#frontend">Frontend</a>
      <ul>
        <li><a href="#angular">Angular</a></li>
        <li><a href="#eslint">ESLint</a></li>
        <li><a href="#capacitor">Capacitor</a></li>
      </ul>
    </li>
    <li>
      <a href="#frontend-design">Frontend Design</a>
      <ul>
        <li><a href="#primeng">PrimeNG</a></li>
        <li><a href="#remix-icons">Remix Icons</a></li>
      </ul>
    </li>
    <li>
      <a href="#backend">Backend</a>
      <ul>
        <li><a href="#nestjs">NestJS</a></li>
        <li><a href="#typeorm">TypeORM</a></li>
        <li><a href="#apidoc">ApiDoc</a></li>
        <li><a href="#eslint--prettier">ESLint &amp; Prettier</a></li>
        <li><a href="#jest-e2e-and-unit-tests">Jest (E2E and Unit Tests)</a></li>
      </ul>
    </li>
    <li>
      <a href="#authentication">Authentication</a>
      <ul>
        <li><a href="#jwt-json-web-tokens">JWT (JSON Web Tokens)</a></li>
      </ul>
    </li>
    <li>
      <a href="#database">Database</a>
      <ul>
        <li><a href="#postgresql-production">PostgreSQL (Production)</a></li>
        <li><a href="#sqlite-local-development">SQLite (Local Development)</a></li>
      </ul>
    </li>
    <li>
      <a href="#deployment">Deployment</a>
      <ul>
        <li><a href="#github-actions">GitHub Actions</a></li>
        <li><a href="#github-container-registry">GitHub Container Registry</a></li>
        <li><a href="#docker">Docker</a></li>
        <li><a href="#argocd">ArgoCD</a></li>
        <li><a href="#kubernetes">Kubernetes</a></li>
        <li><a href="#vps-hosted-at-strato">VPS (Hosted at Strato)</a></li>
      </ul>
    </li>
    <li>
      <a href="#in-summary">Summary</a>
    </li>
  </ol>
</details>



## Frontend

### Angular 
<a href="https://angular.dev/" target="_blank"><img src="https://img.shields.io/badge/Angular-%23DD0031.svg?logo=angular&logoColor=white"/></a>

- **What it is:** A TypeScript-based web application framework developed by Google.  
- **Why we use it:** Angular offers a structured approach to building large-scale, maintainable applications with robust tooling and community support.

### ESLint
  <a href="https://eslint.org/" target="_blank"><img src="https://img.shields.io/badge/eslint-3A33D1?logo=eslint&logoColor=white"/></a>
- **What it is:** A pluggable linting utility for JavaScript/TypeScript.  
- **Why we use it:** Ensures consistent code style and helps catch common errors during development.

### Capacitor
  <a href="https://capacitorjs.com/" target="_blank"><img src="https://img.shields.io/badge/Capacitor-119EFF?logo=Capacitor&logoColor=white"/></a>

- **What it is:** A cross-platform app runtime that turns web applications into native mobile apps.  
- **Why we use it:** Allows us to package our Angular app for iOS and Android, enabling a seamless way to share code between web and mobile platforms.


<p align="right"><a href="#readme-top">🔝 back to top</a></p>

## Frontend Design

### PrimeNG
[link](https://primeng.org/)
- **What it is:** A UI component library for Angular, featuring a wide range of pre-built, customizable components.  
- **Why we use it:** Streamlines the design process and provides a consistent user interface.

### Remix Icons
[link](https://remixicon.com/)
- **What it is:** A set of open-source icons.  
- **Why we use it:** Offers a large variety of icons that integrate seamlessly with Angular components.

<p align="right"><a href="#readme-top">🔝 back to top</a></p>

## Backend

### NestJS
  <a href="https://nestjs.com/" target="_blank"><img src="https://img.shields.io/badge/Nest.js-%23E0234E.svg?logo=nestjs&logoColor=white"/></a>
- **What it is:** A progressive Node.js framework built with TypeScript, inspired by Angular's architecture.  
- **Why we use it:** Provides a scalable, structured approach to server-side applications, promotes modular design, and has great TypeScript support.

### TypeORM
  <a href="https://typeorm.io/" target="_blank"><img src="https://img.shields.io/badge/TypeORM-FE0803?logo=typeorm&logoColor=fff"/></a>
- **What it is:** An Object-Relational Mapping library for TypeScript and JavaScript.  
- **Why we use it:** Simplifies database interactions by allowing us to work with entities and repositories instead of raw SQL.

### ApiDoc
  <a href="https://swagger.io/" target="_blank"><img src="https://img.shields.io/badge/-Swagger-%23Clojure?logo=swagger&logoColor=white"/></a>

- **What it is:** A tool for documenting RESTful APIs.  
- **Why we use it:** Generates clear, interactive API documentation, making it easier for other developers to understand and use our endpoints.

### ESLint & Prettier
  <a href="https://eslint.org/" target="_blank"><img src="https://img.shields.io/badge/eslint-3A33D1?logo=eslint&logoColor=white"/></a>
  <a href="https://prettier.io/" target="_blank"><img src="https://img.shields.io/badge/prettier-1A2C34?logo=prettier&logoColor=F7BA3E"/></a>

- **What they are:** Linting and code-formatting tools.  
- **Why we use them:** They enforce consistent code style and formatting across the backend codebase, reducing friction in team collaborations.

### Jest (E2E and Unit Tests)
  <a href="https://jestjs.io/" target="_blank"><img src="https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=fff"/></a>

- **What it is:** A testing framework for JavaScript/TypeScript.  
- **Why we use it:** Allows us to write both unit and end-to-end tests, ensuring reliability and correctness in our backend logic.

<p align="right"><a href="#readme-top">🔝 back to top</a></p>

## Authentication

### JWT (JSON Web Tokens)
  <a href="https://jwt.io/" target="_blank"><img src="https://img.shields.io/badge/JWT-000000?logo=JSON%20web%20tokens&logoColor=white"/></a>

- **What it is:** A compact, URL-safe way of representing claims to be transferred between two parties.  
- **Why we use it:** Secures the communication between the frontend and backend by verifying user identity with stateless tokens.

<p align="right"><a href="#readme-top">🔝 back to top</a></p>

## Database

### PostgreSQL (Production)
  <a href="https://www.postgresql.org/" target="_blank"><img src="https://img.shields.io/badge/postgres-%23316192.svg?logo=postgresql&logoColor=white"/></a>

- **What it is:** A powerful, open-source relational database.
- **Why we use it:** Provides robust performance, scalability, and a proven track record for handling production workloads.

### SQLite (Local Development)
  <a href="https://www.sqlite.org/" target="_blank"><img src="https://img.shields.io/badge/sqlite-%2307405e.svg?logo=sqlite&logoColor=white"/></a>

- **What it is:** A lightweight, file-based relational database.  
- **Why we use it:** Ideal for local development due to its simplicity and minimal configuration requirements.

<p align="right"><a href="#readme-top">🔝 back to top</a></p>

## Deployment

### GitHub Actions
  <a href="https://docs.github.com/de/actions" target="_blank"><img src="https://img.shields.io/badge/github%20actions-%232671E5.svg?logo=githubactions&logoColor=white"/></a>

- **What it is:** A CI/CD service integrated with GitHub.  
- **Why we use it:** Automates our build, test, and deployment pipeline, ensuring quick feedback and consistent releases.

### GitHub Container Registry
[link](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- **What it is:** A registry service for storing and managing Docker images within GitHub.  
- **Why we use it:** Facilitates storing, versioning, and distributing container images in a central location tied to our repository.

### Docker
  <a href="https://www.docker.com/" target="_blank"><img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=fff"/></a>

- **What it is:** A containerization platform that packages applications and dependencies in containers.  
- **Why we use it:** Simplifies distribution, ensures consistent environments across development and production, and helps with scalability.

### ArgoCD
  <a href="https://argo-cd.readthedocs.io/en/stable/" target="_blank"><img src="https://img.shields.io/badge/Argocd-EF7B4D?&logo=Argo&logoColor=white"/></a>

- **What it is:** A declarative continuous delivery tool for Kubernetes.  
- **Why we use it:** Automates the deployment and life-cycle management of our Kubernetes apps, ensuring smooth rollouts and rollbacks.

### Kubernetes
  <a href="https://kubernetes.io/" target="_blank"><img src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=fff"/></a>

- **What it is:** An open-source container orchestration platform.  
- **Why we use it:** Manages containerized applications at scale, providing features like load balancing, service discovery, and self-healing.

### VPS (Hosted at Strato)
[link](https://www.strato.de/)
- **What it is:** A Virtual Private Server where our Kubernetes cluster runs.  
- **Why we use it:** Provides full control and flexibility over server configurations and network settings, ensuring a stable production environment.

<p align="right"><a href="#readme-top">🔝 back to top</a></p>

---
<a id="in-summary"></a>

**In summary,** each technology serves a distinct purpose in our full-stack architecture, from robust front-end development with Angular and Capacitor, to a scalable backend powered by NestJS and TypeORM, all the way to secure and automated deployments on Kubernetes via ArgoCD and GitHub Actions.
