# Shopnow - E-commerce Microservices Platform

A microservices e-commerce platform deployed on an on-premises Kubernetes cluster (VMware), with automated CI/CD, API gateway, high-availability database, centralized logging, and monitoring.

<!-- 📌 ẢNH 1: Sơ đồ kiến trúc tổng thể (user -> Cloudflare -> Nginx -> Ingress -> Kong -> services -> PostgreSQL) -->
![Architecture](ADD_IMAGE_LINK)

## Tech Stack

| Area | Tools |
|---|---|
| Container & Orchestration | Docker, Kubernetes, Rancher, Helm, Harbor |
| CI/CD & Code Quality | Jenkins (Groovy Pipeline), GitLab (webhook), SonarQube |
| Networking | Kong API Gateway, Nginx (Load Balancer, Reverse Proxy), Cloudflare Tunnel, Cloudflare Access (Zero Trust) |
| Database | PostgreSQL HA (Patroni, etcd, HAProxy) |
| Security | HashiCorp Vault, Kubernetes RBAC |
| Observability | ELK (Filebeat, Logstash, Elasticsearch, Kibana), Prometheus, Grafana |

## Features

- **CI/CD with Jenkins:** GitLab webhook triggers the pipeline, which runs SonarQube, builds the image (tag: `build number + commit SHA`), pushes it to Harbor, and updates the Kubernetes Deployment.
- **Manual operations:** build by commit hash, source backup, and rollback with approval, selectable through Jenkins parameters.
- **Zero Trust deploy:** Jenkins agents reach the Kubernetes API through Cloudflare Access (`cloudflared access tcp`) using service tokens, with permissions limited by Kubernetes RBAC.
- **Code quality reports:** SonarQube scans on every pipeline, report screenshots sent to Telegram.
- **ChatOps:** Telegram bot to trigger pipelines and fetch service logs (least-privilege RBAC).
- **API Gateway:** Kong routes frontend requests to backend microservices.
- **High availability database:** PostgreSQL with Patroni, etcd, and HAProxy for automatic failover.
- **Secrets management:** credentials stored in HashiCorp Vault.
- **Observability:** centralized logs with ELK, metrics and dashboards with Prometheus and Grafana.
- **Packaging:** the whole system is packaged as Helm charts stored in Harbor.

## CI/CD Flow

```
GitLab push -> Jenkins -> SonarQube -> Docker build -> Harbor -> kubectl set image -> Kubernetes
```

<!-- 📌 ẢNH 2: Màn hình Jenkins "Build with Parameters" (server, hash, rollbackFile, action) -->
![Jenkins Parameters](<img width="1902" height="909" alt="Screenshot 2026-12-14 225454" src="https://github.com/user-attachments/assets/9050049e-9e77-462b-bc72-aa50903cbb67" />)

<!-- 📌 ẢNH 3: Jenkins Stage View của một lần build thành công -->
![Pipeline Stages](ADD_IMAGE_LINK)

## Zero Trust Access to Kubernetes

```
Jenkins agent -> cloudflared access tcp (service token) -> Cloudflare Access -> Kubernetes API (RBAC)
```

## Screenshots

<!-- 📌 ẢNH 4: Giao diện web ứng dụng (frontend) chạy trên domain -->
![Application](ADD_IMAGE_LINK)

<!-- 📌 ẢNH 5: Báo cáo SonarQube hoặc tin nhắn Telegram nhận report -->
![SonarQube Report](ADD_IMAGE_LINK)

<!-- 📌 ẢNH 6: Dashboard Grafana (service health) -->
![Grafana](ADD_IMAGE_LINK)

<!-- 📌 ẢNH 7: Kibana log của service -->
![Kibana](ADD_IMAGE_LINK)

<!-- 📌 ẢNH 8: Rancher hoặc `kubectl get pods -n shopnow` thể hiện các service đang chạy -->
![Kubernetes](ADD_IMAGE_LINK)

<!-- 📌 ẢNH 9 (tùy chọn): Patroni cluster (`patronictl list`) hiển thị leader và replica -->
![PostgreSQL HA](ADD_IMAGE_LINK)

## Author

**Tran Trung Hieu** - DevOps Engineer
[GitHub](https://github.com/TranH1eu) | tranhieu071103@gmail.com
