# Kubernetes Platform Deployment (Terraform + Atlantis + Kubespray + GitLab CI/CD)

Проект демонстрирует полный полный DevOps lifecycle развёртывания Kubernetes-платформы и приложения в облаке — от создания инфраструктуры до автоматического деплоя приложения и мониторинга.

В проекте используются:

* **Terraform** — создание инфраструктуры
* **Atlantis** — автоматизация **terraform plan/apply** через Merge Request
* **Kubespray** — развёртывание Kubernetes-кластера
* **Kubernetes** — платформа запуска приложений
* **Helm** — деплой приложений
* **GitLab CI/CD** — автоматизация сборки и деплоя
* **Prometheus** + **Grafana** — мониторинг кластера

# 🏗 Архитектура проекта

Полный pipeline развёртывания платформы:

```mermaid
flowchart TB

Developer --> GitLab

GitLab -->|Merge Request| Atlantis
Atlantis -->|terraform plan/apply| Terraform

Terraform --> Cloud

Cloud --> VPC
VPC --> LoadBalancer
VPC --> KubernetesNodes

KubernetesNodes --> KubernetesCluster

KubernetesCluster --> Ingress
Ingress --> Application

KubernetesCluster --> Prometheus
Prometheus --> Grafana
```

# 📦 Репозитории проекта

Проект состоит из нескольких независимых репозиториев.

## 1️⃣ Terraform Infrastructure

Репозиторий с конфигурационными файлами Terraform, в котором описано создание ресурсов проекта.

🔗 **Terraform repository**

```
https://gitlab.com/nvtskV31/terraform-infra
```
Инфраструктура создаётся с помощью Terraform modules и разделена по окружениям (`dev`, `stage`).

## 2️⃣ Atlantis Merge Request Example

Изменения инфраструктуры проходят через Merge Request, где Atlantis автоматически запускает Terraform Plan.

🔗 **Пример Merge Request с комментариями Atlantis**

```
https://gitlab.com/nvtskV31/terraform-infra/-/merge_requests/2
```
*скрин MR - [img/MR-atlantis](img/MR-atlantis.JPG)*

```mermaid
sequenceDiagram

participant Dev as Developer
participant GitLab
participant Atlantis
participant Terraform
participant Cloud

Dev->>GitLab: Create Merge Request
GitLab->>Atlantis: Trigger Atlantis
Atlantis->>Terraform: terraform plan
Terraform->>Cloud: Read infrastructure
Atlantis->>GitLab: Comment with plan

Dev->>Atlantis: atlantis apply
Atlantis->>Terraform: terraform apply
Terraform->>Cloud: Create resources
```

## 3️⃣ Kubernetes Cluster Deployment

Репозиторий содержит конфигурацию развёртывания Kubernetes-кластера и мониторинга.

🔗 **Kubernetes deployment repository**

```
https://gitlab.com/nvtskV31/k8s-deploy
```

В нём реализованы:

* генерация inventory из Terraform output
* развёртывание Kubernetes через Kubespray
* установка monitoring stack

Мониторинг устанавливается Helm-чартом **kube-prometheus-stack**. 

## 4️⃣ Application Repository

Репозиторий содержит тестовое приложение и Helm chart для его деплоя.

🔗 **Application repository**

```
https://gitlab.com/nvtskV31/app
```

# 🌐 Развёрнутые сервисы

🔗 **Application URL**

```
http://84.201.144.50/app
```
Приложение работает внутри Kubernetes и доступно через Ingress Controller.

🔗 **Grafana Dashboard**

```
http://84.201.144.50/grafana
```
Для наблюдения за состоянием кластера используется Grafana.

# 📈 Возможные улучшения

Платформу можно расширить:

- ArgoCD (GitOps)
- HPA / autoscaling
- Service mesh
- centralized logging (Loki / ELK)
- production ingress (external-dns + cert-manager)