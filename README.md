# Express Reliability Platform: Learning Program

## Welcome

When you use a banking app to transfer money at midnight, or a hospital system checks a patient's records before surgery, there is a complete technology system running silently in the background. That system must stay online 24 hours a day, protect sensitive data, recover automatically when something breaks, and alert engineers immediately when something goes wrong.

This program teaches you to build exactly that kind of system: step by step, starting from zero.

**No prior experience required.** You will install tools, write code, break things on purpose, and fix them. By the final version, you will have a complete platform that a bank or healthcare company can review and deploy.

---

## What Is a Reliability Platform?

Think of your platform like a hospital building:

- The **foundation** (V1:V3) is the concrete and steel: local app, container image, then a multi-service stack; it must be solid before anything else is added.
- The **cloud and observability layer** (V4:V6) puts the platform on AWS, adds dashboards, moves to Kubernetes, and organizes infrastructure into reusable, cost-aware modules with Helm.
- The **delivery and governance layer** (V7:V8) separates shared/live infrastructure, automates deployment with GitHub Actions, and adds GitOps governance with Trivy, OPA Gatekeeper, Checkov, and AIOps risk scoring.
- **V8** combines GitOps governance with the complete incident pipeline: Slack, ServiceNow, Jira, chaos drills, and postmortems.
- **V9: Self-Healing Platform** adds automated recovery and a chaos suite that records recovery-time evidence, on the EKS platform with governance and the incident pipeline from V8.
- **V10: Multi-Cloud** builds on V9: it keeps the AWS path, adds Google Cloud beside it (GKE, Artifact Registry, Workload Identity), and adds Cloud Monitoring SLOs with burn-rate alerting. One command deploys to either cloud.

---

## Who Is This For?

| You are... | This program works for you |
|---|---|
| Completely new to technology | Yes: start at Version 1 and follow every step |
| A student or recent graduate | Yes; this builds a real portfolio |
| An IT support or helpdesk professional | Yes; this is the bridge to engineering roles |
| A working engineer | Yes: later versions fill skill gaps fast |
| A hiring manager or team lead | Yes: engineers who finish this are job-ready |

---

## Key Concepts in Plain Language

You will see these words throughout the program. You do not need to memorize them now. Read through once, then refer back any time something is unclear.

| Word | What It Means |
|---|---|
| **Program / Application** | A set of instructions a computer follows: like a recipe the computer executes |
| **Server** | A computer that runs programs other people can access over the internet |
| **Service** | A program that does one specific job: for example: "check user login" or "calculate a risk score" |
| **API** | How two programs talk to each other: like a waiter who takes your order to the kitchen and brings back your food |
| **Terminal / Command Line** | A text window where you type instructions directly to your computer: faster and more powerful than clicking buttons |
| **Cloud** | Computers you rent from Amazon, Microsoft, or Google to run your programs: instead of buying your own servers |
| **Docker / Container** | A box that holds your program and everything it needs to run: so it works the same on every computer |
| **Terraform** | A tool that creates cloud infrastructure by reading code files: instead of clicking through websites manually |
| **Kubernetes** | A system that manages many containers at once and automatically restarts them if they crash |
| **Monitoring** | Watching your system's numbers in real time: like a car dashboard showing speed, fuel, and engine temperature |
| **SLO (Service Level Objective)** | A performance promise: for example: "99.9% of requests will respond in under 500 milliseconds" |
| **Incident** | When part of your system breaks or behaves unexpectedly |
| **Runbook** | A step-by-step guide engineers follow to fix a specific kind of incident: like a fire drill procedure |
| **Chaos Engineering** | Intentionally breaking your system in a controlled way to find weaknesses before users are affected |
| **AIOps** | Automation that detects incidents, scores their risk, and suggests fixes: faster than any human alone |
| **ITSM** | A ticketing system (ServiceNow, Jira) that tracks every incident so nothing gets lost and auditors can review |
| **CI/CD** | Automatic testing and deployment; every code change is tested and deployed without manual steps |
| **IaC (Infrastructure as Code)** | Writing server and cloud setup as code files: so it is repeatable, reviewable, and version-controlled |
| **Slack Webhook** | A URL your system calls to post a message into a Slack channel automatically |
| **SSH Key** | A secure digital key that proves your identity when connecting to servers or GitHub: safer than a password |

---

## Prerequisites: set up your computer

No IT experience needed. Before you start, watch the setup video for your computer.
It installs Git, Python and VS Code, one click at a time.

| Your computer | Video | Length |
|---|---|---|
| Mac | [How to Install Git, Python and Visual Studio Code on Mac](https://www.youtube.com/watch?v=8ZIiXg4XOY0) | about 16 min |
| Windows | [How to Install Git, Python and Visual Studio Code on Windows](https://www.youtube.com/watch?v=f091sbQSv7I) | about 28 min |

More setup videos: [youtube.com/@BuildWithEmmanuelN](https://www.youtube.com/@BuildWithEmmanuelN).

## What to Install (Before You Start Version 1)

Install these free tools. Each row includes the download link. You do not need everything on day one; each version tells you exactly what is needed.

| Tool | What It Does | Where to Get It |
|---|---|---|
| **Node.js LTS** | Runs JavaScript programs | https://nodejs.org |
| **Git** | Saves and shares your code | https://git-scm.com |
| **VS Code** | Free code editor | https://code.visualstudio.com |
| **Docker Desktop** | Runs containers on your laptop | https://www.docker.com/products/docker-desktop |
| **Terraform** | Builds cloud infrastructure from code | https://developer.hashicorp.com/terraform/install |
| **AWS CLI** | Controls Amazon Web Services from your terminal | https://aws.amazon.com/cli |
| **kubectl** | Controls Kubernetes clusters from your terminal | https://kubernetes.io/docs/tasks/tools |
| **Python 3** | Runs Python scripts | https://www.python.org/downloads |

---

## Course Map

Each version builds directly on the previous one. **Never skip a version.**

| Version | What You Learn | Real-World Value |
|---|---|---|
| **V1** | Run your first program on your laptop | Every engineer does this before touching a shared server |
| **V2** | Containerize the app, then split it into three services (Flask, Node, Web UI) | Portable images; structure the platform before V3 orchestrates and deploys it |
| **V3** | Orchestrate the three services with Docker Compose, then deploy to AWS manually | Practice ECR, ECS/Fargate, ALB, VPC, and CLI deployment |
| **V4** | Add Prometheus, Grafana, alerts, and Terraform for ECS | See live dashboards and rebuild the cloud stack from code |
| **V5** | Move to Kubernetes on EKS with probes and autoscaling | Validate self-healing by deleting pods and watching replacements |
| **V6** | Rebuild EKS with reusable modules, dev/prod tfvars, tags, and budgets | Create disciplined, repeatable, cost-aware infrastructure |
| **V7** | Add AIOps incident management: risk-score, classify, summarize, and route incidents to Slack | Convert raw signals into scored, audited incidents on shared/live Terraform layers deployed via OIDC |
| **V8** | Add GitOps governance, Trivy, OPA Gatekeeper, Checkov, risk scoring, Slack, ITSM tickets, chaos drills, and postmortems | Block unsafe deploys and exercise the full incident pipeline |
| **V9: Self-Healing Platform** | Add automated recovery scripts and a chaos suite to the platform | A self-healing system with recovery-time evidence you can show in an interview |
| **V10: Multi-Cloud** | Keep V9 on AWS and add GCP GKE with Workload Identity, Managed Prometheus, and SLOs as code with burn-rate alerts | Deploy the same platform to either cloud from one repository; answers "Do you know GCP?" with working code |

---

## Platform Architecture

This is the platform you have at the end of V10. Each label shows the version that introduces that
part. Traffic flows from the load balancer through the three services. Terraform builds the cloud
underneath them, GitHub Actions and Helm deliver them, and the monitoring and response layers keep them
healthy. The services, charts, governance, and response layers are the same on both clouds.

```mermaid
flowchart TB
    U[Users] --> LB[Cloud load balancer]
    LB --> UI

    subgraph RUNTIME["Kubernetes: probes and autoscaling (V5), Helm (V6)"]
      direction LR
      UI[Web UI] --> NODE[Node API] --> FLASK[Flask risk scorer]
    end

    subgraph CLOUD["Cloud foundation: Terraform (V4), modules (V6), bootstrap / shared / live (V9)"]
      direction LR
      AWS["AWS (V3+)<br/>EKS, ECR, VPC<br/>S3 + DynamoDB state"]
      GCP["Google Cloud (V10)<br/>GKE, Artifact Registry, VPC + Cloud NAT<br/>GCS state, Workload Identity"]
    end
    CLOUD --> RUNTIME

    subgraph DELIVERY["Delivery"]
      direction LR
      GIT[Git] --> CI["GitHub Actions + OIDC (V7)"]
      CI --> SCAN["Trivy + Checkov (V8)"]
      SCAN --> RISK["AIOps risk score (V7)"]
      RISK --> IMG[(Images tagged by git SHA)]
      IMG --> HELM[Helm deploy]
    end
    HELM --> GK["OPA Gatekeeper admission (V8)"]
    GK --> RUNTIME

    subgraph OBSERVE["Observability"]
      direction LR
      PROM["Prometheus + Grafana (V4)"]
      GMP["Managed Prometheus + Cloud Monitoring SLOs (V10, GCP)"]
    end
    RUNTIME -->|/metrics| OBSERVE

    subgraph RESPOND["Response"]
      direction LR
      ALERT["Alertmanager to Slack (V7)"] --> ITSM["ServiceNow + Jira + postmortems (V8)"]
      HEAL["Recovery policy loop (V9)"]
      CHAOS["Chaos drills (V8), suite (V9), error-budget burn (V10)"]
    end
    OBSERVE --> ALERT
    HEAL -->|restart / scale / fix| RUNTIME
    CHAOS -->|inject failure| RUNTIME
```

| Layer | Introduced in | Extended in |
|---|---|---|
| Three services | V2 | V10 (accurate 5xx metrics, error-rate chaos knob) |
| Containers, then cloud runtime | V2, V3 (ECS) | V5 (EKS), V10 (GKE) |
| Terraform | V4 | V6 (modules, per-environment), V9 (layers), V10 (second cloud) |
| Monitoring and alerting | V4 | V7 (in-cluster stack, Slack), V10 (SLOs and burn-rate alerts) |
| CI/CD | V7 | V8 (security gates), V10 (keyless on both clouds) |
| Governance | V8 | Carried into V9 and V10 |
| Incident pipeline | V7 (intro) | V8 (Slack, ServiceNow, Jira, postmortems) |
| Self-healing and chaos | V5 (pod replacement), V8 (drills) | V9 (recovery loop, chaos suite), V10 (Drill 5) |

> **Argo CD:** V8 teaches GitOps with Argo CD. V9 and V10 deploy with Helm, so Argo CD is not part of
> the diagram above. See [V8's README](express-reliability-platform-v08/README.md).

> Each version's README has its own high-level architecture. Full written breakdown of the finished
> platform: [V10 docs](express-reliability-platform-v10/docs/README.md).

---

## The 6 Phases

```
Phase 1: Local Foundations (V1:V3)
  Run the app, containerize it, orchestrate the three services on Docker Compose.

Phase 2: Cloud + Observability (V4:V6)
  Deploy to AWS, instrument with Prometheus/Grafana, organize infrastructure with Helm.

Phase 3: Operational Intelligence (V7:V8)
  Score incidents with AIOps and route them to Slack (V7), then gate deploys with GitOps
  governance: Trivy, OPA Gatekeeper, Checkov, and risk scoring (V8).

Phase 4: Governance + Incident Response (V8)
  Add GitOps governance, then connect Slack alerts, ServiceNow and Jira tickets, chaos drills,
  and automated postmortems.

Phase 5: V9 Self-Healing Platform
  Add self-healing recovery scripts, a recovery policy loop, and a chaos suite that records
  MTTR evidence in one documented, presentable system.

Phase 6: V10 Multi-Cloud
  Keep the V9 platform on AWS and add Google Cloud beside it: GKE, Artifact Registry, Workload
  Identity, keyless CI/CD, Managed Prometheus, and Cloud Monitoring SLOs with an error-budget chaos drill.
```

---

## The Training Loop (Used in Every Version)

Every version follows the same 8-step loop. This is exactly how senior engineers work:

| Step | What You Do |
|---|---|
| **1: Understand** | Read the purpose and key concepts before touching anything |
| **2: Build** | Follow exact commands in exact order |
| **3: Test** | Confirm expected output at every step |
| **4: Break** | Intentionally cause a failure in a safe, controlled environment |
| **5: Fix** | Use real tools: logs, metrics, alerts: to restore service |
| **6: Explain** | Write down what failed, why, and what fixed it |
| **7: Automate** | Turn the fix into a script so it never needs to be done manually again |
| **8: Improve** | Make the system harder to break and faster to recover |

---

## How to Progress Between Versions

Never rebuild from scratch. Copy the previous version and extend it:

```sh
# Replace X with the current version number and Y with the next
git clone https://github.com/YOUR_USERNAME/express-reliability-platform-v0X.git
mv express-reliability-platform-v0X express-reliability-platform-v0Y
cd express-reliability-platform-v0Y
```

---

## Rule: Always Test Locally Before the Cloud

Before every cloud deployment, run the local test and confirm it passes:

```sh
cd ../express-reliability-platform-v03
docker compose up --build -d
curl http://localhost:8080/api/health
docker compose down
```

**If this fails, fix it locally before touching cloud infrastructure.** This is a non-negotiable rule used by every serious engineering team.

---

## Daily Practice

| Activity | Suggested Time |
|---|---|
| Read the version README | 15 minutes |
| Build and run the steps | 60:90 minutes |
| Break something on purpose | 15 minutes |
| Fix it and write down what happened | 30 minutes |
| Push your work to GitHub | 10 minutes |

---

## What You Will Be Able to Do After This Program

- Build and deploy distributed systems from scratch
- Deploy secure cloud infrastructure using code
- Monitor, alert, and respond to production incidents
- Automate recovery workflows
- Present a complete working platform backed by evidence from every drill

---

## Career Roles This Prepares You For

- DevOps Engineer
- Site Reliability Engineer (SRE)
- Cloud Engineer
- Platform Engineer
- DevSecOps Engineer

---

## Enterprise Tool Stack

| Category | Tools |
|---|---|
| DevOps | GitHub, GitLab, GitHub Actions, Docker |
| Cloud | AWS (primary), Azure, Google Cloud |
| Infrastructure as Code | Terraform with modular environments |
| Orchestration | Docker Compose (local), Kubernetes, AWS EKS |
| GitOps | ArgoCD |
| Security | IAM, secrets management, OPA/Sentinel, Trivy, Checkov |
| Observability | Prometheus, Grafana, Loki, Jaeger, OpenTelemetry |
| Alerting | Slack Incoming Webhooks |
| ITSM | ServiceNow (REST API), Jira (REST API v3) |
| AIOps | Anomaly detection, risk scoring, AI-assisted summaries |
| Chaos Engineering | Controlled injection, blast radius testing, pipeline drills |

---

## Source of Truth

Use this curriculum repository for all scripts and canonical structure:

- https://github.com/Here2ServeU/express-reliability-platform-course

If a file is missing in your personal copy, get it from the matching version folder here.

---

## License and attribution

This course is open source under the [MIT License](LICENSE). You are free to use, copy, and adapt this code in your own projects and at work, as long as you keep the copyright and license notice.

**Express Reliability Platform Course** by **Transformed 2 Succeed (T2S)**, taught by **Emmanuel Naweji**, Ph.D. Researcher in applied Agentic AI and Robotics for highly regulated environments.

If this course helped you, a credit like this in your project's README is appreciated:

> Based on the Express Reliability Platform Course by Transformed 2 Succeed (T2S), taught by Emmanuel Naweji.

---

## About the Author

**Rev. Dr. Emmanuel Naweji** is a Senior Cloud and Site Reliability Engineer with 10+ years of experience architecting, securing, and scaling cloud infrastructure, including roles at IBM and Comcast. He designs self-healing, multi-cloud platforms on AWS, Azure, and GCP for regulated environments such as finance and healthcare.

He is a Ph.D. Candidate at [National University](https://www.nu.edu), with a dissertation on *Quantum-Augmented Agentic Orchestration for Cyber-Physical Resilience in Cloud-Native Health Systems*, and the CEO and Founder of **Transformed 2 Succeed (T2S)**, which equips aspiring engineers with practical Cloud and DevOps skills. He is also a pastor and mentor, and the founder of Kids Teck Inc, which gives the next generation early access to technology education.

[Website](https://www.emmanuelnaweji.com/) · [LinkedIn](https://linkedin.com/in/ready2assist) · [Medium](https://here2serveyou.medium.com/) · [GitHub](https://github.com/Here2ServeU)
