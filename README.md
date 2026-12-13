# CloudCart Visualizer

> **The visual guide to the CloudCart AWS DevOps project.**

CloudCart Visualizer is the companion website for the CloudCart project.
Its purpose is to explain the application, AWS infrastructure, CI/CD
pipeline, GitOps deployment process, monitoring stack, and testing
workflow through a simple, interactive, easy-to-follow experience.

The visualizer is designed so that even someone new to cloud and DevOps
can understand how the pieces fit together.

## Project at a glance

CloudCart is a demonstration e-commerce application deployed on **Amazon
EKS**. Its delivery workflow uses **GitHub Actions for continuous
integration** and **Argo CD for GitOps-based continuous delivery**.

This repository focuses on explaining the project. The application
source code and deployment implementation live in the companion
repository: **`cloudcart-platform`**.

## What this website will explain

-   The CloudCart customer journey and application data flow.
-   The two-repository project structure and the responsibility of each
    repository.
-   AWS infrastructure: VPC, subnets, bastion host, EKS, worker node,
    RDS, and security resources.
-   Terraform infrastructure provisioning and remote state.
-   Ansible configuration management and Linux administration.
-   Containerization of the frontend and backend.
-   GitHub Actions CI, Amazon ECR, and GitHub OIDC authentication.
-   Kubernetes resources and Argo CD synchronization.
-   Prometheus, Grafana, application metrics, dashboards, and alerts.
-   Testing, failure simulation, rollback, troubleshooting, and RCA.

## High-level architecture

``` mermaid
flowchart TD
    U[Customer / Browser] --> ALB[AWS Application Load Balancer]
    ALB --> FE[Frontend on Amazon EKS]
    FE --> BE[Backend APIs on Amazon EKS]
    BE --> DB[(Amazon RDS - PostgreSQL)]

    DEV[Developer] --> GH[GitHub]
    GH --> CI[GitHub Actions CI]
    CI --> ECR[Amazon ECR]
    CI --> MAN[Git deployment manifests]
    MAN --> ARGO[Argo CD]
    ARGO --> EKS[Amazon EKS]
    ECR --> EKS

    EKS --> PROM[Prometheus]
    PROM --> GRAF[Grafana]
```

The diagram is a conceptual overview. Exact network boundaries,
Kubernetes resources, and deployment details will be documented as the
implementation is completed.

## Companion repository

  -----------------------------------------------------------------------
  Repository                          Responsibility
  ----------------------------------- -----------------------------------
  `cloudcart-visualizer`              Visual explanations, architecture
                                      diagrams, learning guides, and
                                      project walkthrough

  `cloudcart-platform`                Application source, Terraform,
                                      Ansible, Dockerfiles, CI workflows,
                                      Kubernetes manifests, GitOps
                                      configuration, and operational
                                      documentation
  -----------------------------------------------------------------------

## Planned visualizer sections

1.  **Welcome to CloudCart** -- project purpose and overview.
2.  **Customer journey** -- how a customer request travels through the
    application.
3.  **Architecture explorer** -- application and AWS architecture.
4.  **Infrastructure** -- Terraform, networking, EKS, bastion, and RDS.
5.  **Configuration management** -- Ansible and Linux administration.
6.  **CI pipeline** -- source change through build, test, scan, and
    image publishing.
7.  **GitOps CD** -- manifest update, Argo CD detection, and cluster
    reconciliation.
8.  **Monitoring** -- metrics, Prometheus, Grafana, and alerts.
9.  **Troubleshooting lab** -- example failures, investigation, and
    recovery.
10. **Project tracker** -- progress across the seven implementation
    phases.

## Implementation roadmap

CloudCart is being developed in seven phases:

  Phase       Scope                             Tasks
  ----------- ------------------------------ --------
  1           Project foundation                    4
  2           AWS infrastructure                    5
  3           Configuration management              3
  4           Application development               4
  5           CI/CD and GitOps                      5
  6           Monitoring and visualization          4
  7           Testing and final delivery            5
  **Total**                                    **30**

The visualizer will evolve alongside the platform implementation. It
will distinguish planned components from components that have actually
been deployed and tested.

## Project status

**Current tracker baseline: 7% overall; Phase 1: 2 of 4 tasks.**

The tracker is maintained during implementation. A task should be marked
complete only after it has been implemented, tested, and documented.

## Getting started

The visualizer's framework and run commands will be added once the
website technology and project structure are finalized.

For the actual infrastructure and application implementation, visit
`cloudcart-platform`.

## Documentation principles

-   Explain concepts in plain language before introducing technical
    detail.
-   Use diagrams and step-by-step flows wherever they improve
    understanding.
-   Keep diagrams aligned with the actual implementation.
-   Clearly label planned, in-progress, and completed features.
-   Link implementation details back to the relevant files in
    `cloudcart-platform`.

## Disclaimer

CloudCart is a learning and demonstration project. It is not a
production e-commerce service. AWS resources may incur charges. Review
resource sizes, networking, access policies, and cleanup steps before
deploying or leaving resources running.

## Related repository

-   **CloudCart Platform:**
    `https://github.com/<YOUR_GITHUB_USERNAME>/cloudcart-platform`

------------------------------------------------------------------------

*CloudCart --- Learn the journey from code commit to a running
application on AWS.*
