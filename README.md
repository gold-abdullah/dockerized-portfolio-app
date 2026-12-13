# ☁️ Cloud & DevOps Capstone Project: Containerized Web Application

A production-ready, containerized portfolio web application demonstrating an end-to-end **Cloud & DevOps Engineering lifecycle** — integrating Git version control, Docker containerization, automated CI/CD pipelines with GitHub Actions, cloud hosting on Netlify, managed cloud backend services, and active uptime observability.

---

## 🏗️ System Architecture Diagram

```mermaid
flowchart LR
    Dev[👨‍💻 Developer<br/>WSL Ubuntu + VS Code] -->|Git Push| GH[🐙 GitHub Repository<br/>dockerized-portfolio-app]
    
    subgraph CICD [⚙️ GitHub Actions CI/CD Pipeline]
        B[1. Structure & HTML Build] --> T[2. Automated Syntax Tests]
        T --> D[3. Docker Image Build<br/>nginx:alpine]
        D --> S[4. Smoke Test & Logs]
    end

    GH -->|Trigger Workflow| CICD
    GH -->|Auto Deploy| Cloud[🌐 Netlify Cloud Hosting<br/>your-portfolioo.netlify.app]
    
    subgraph Runtime [🐳 Docker Compose Stack]
        Web[Nginx Alpine Container<br/>Port 8080:80 + Healthcheck]
        Vol[(Persistent Nginx Logs)]
        Web --- Vol
    end

    Cloud <-->|API / Auth| DB[(🗄️ Managed Cloud DB & Auth<br/>Supabase / Firebase)]
    Monitor[📊 UptimeRobot Active Monitoring] -->|HTTP Health Checks| Cloud
