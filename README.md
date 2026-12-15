# Shopnow - E-commerce Microservices Platform

A microservices e-commerce platform deployed on an on-premises Kubernetes cluster (VMware), with automated CI/CD, API gateway, high-availability database, centralized logging, and monitoring.

<!-- 📌 ẢNH 1: Sơ đồ kiến trúc tổng thể (user -> Cloudflare -> Nginx -> Ingress -> Kong -> services -> PostgreSQL) -->


<figure>
  <img width="1266" height="977" alt="image" src="https://github.com/user-attachments/assets/bb5d3ca0-ac1d-4c55-b5fd-bba556c4dc3a" />

  <br />
  <p align="center">
    <em>Image 1: Shopnow architecture</em>
  </p>
  <br />
</figure>
<hr>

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


<figure>
  <img width="1904" height="907" alt="image" src="https://github.com/user-attachments/assets/32eea358-1ef9-4459-ae94-3bca12d1697f" />

  <br />
  <p align="center">
    <em>Image 2: Jenkins parameter</em>
  </p>
  <br />
</figure>
<hr>

<!-- 📌 ẢNH 3: Jenkins Stage View của một lần build thành công -->

<figure>
  <img width="1902" height="873" alt="Screenshot 2026-12-14 225555" src="https://github.com/user-attachments/assets/b6a58c32-8c8c-4f98-90d6-352bf8b7f65d" />
  <br />
  <p align="center">
    <em>Image 3: Jenkins stage view</em>
  </p>
  <br />
</figure>
<hr>

## Zero Trust Access to Kubernetes

```
Jenkins agent -> cloudflared access tcp (service token) -> Cloudflare Access -> Kubernetes API (RBAC)
```

## Screenshots

<!-- 📌 ẢNH 4: Giao diện web ứng dụng (frontend) chạy trên domain -->

<figure>
  <img width="2516" height="1239" alt="Screenshot 2026-10-15 152040" src="https://github.com/user-attachments/assets/78588e47-b39b-4fa3-a33c-c79fe354d4d4" />
  <br />
  <p align="center">
    <em>Image 4: web UI</em>
  </p>
  <br />
</figure>
<hr>


<!-- 📌 ẢNH 5: Báo cáo SonarQube hoặc tin nhắn Telegram nhận report -->

<figure>
  <img width="1364" height="1063" alt="image" src="https://github.com/user-attachments/assets/2202ea19-2d86-482b-b37d-12235f12d59e" />


  <br />
  <p align="center">
    <em>Image 5: Send sonar report to chatbot</em>
  </p>
  <br />
</figure>
<hr>

<!-- 📌 ẢNH 6: Dashboard Grafana (service health) -->

<figure>
  <img width="1917" height="824" alt="Screenshot 2026-10-14 162020" src="https://github.com/user-attachments/assets/0481a99f-377d-4f9d-809e-9418f77d427f" />
  <br />
  <p align="center">
    <em>Image 6: Grafana Dashboard</em>
  </p>
  <br />
</figure>
<hr>


<!-- 📌 ẢNH 7: Kibana log của service -->

<figure>
  <img width="1901" height="900" alt="Screenshot 2026-10-15 162251" src="https://github.com/user-attachments/assets/bb037a4e-b595-43fd-8739-0abe4bdfecb6" />
  <br />
  <p align="center">
    <em>Image 7: Kibana service log</em>
  </p>
  <br />
</figure>
<hr>

<!-- 📌 ẢNH 8: Rancher hoặc `kubectl get pods -n shopnow` thể hiện các service đang chạy -->

<figure>
  <img width="1901" height="901" alt="Screenshot 2026-12-14 232609" src="https://github.com/user-attachments/assets/83d221c6-e46f-4bec-a4c7-80f2c170b996" />
  <br />
  <p align="center">
    <em>Image 8: kubernetes rancher ui</em>
  </p>
  <br />
</figure>
<hr>

<!-- 📌 ẢNH 9 (tùy chọn): Patroni cluster (`patronictl list`) hiển thị leader và replica -->
<figure>
  <img width="871" height="176" alt="Screenshot 2026-12-15 001402" src="https://github.com/user-attachments/assets/60ed6516-f8fd-41c2-baff-d4bc96508c04" />


  <br />
  <p align="center">
    <em>Image 9: Patroni cluster</em>
  </p>
  <br />
</figure>
<hr>

## Author

**Tran Trung Hieu** - DevOps Engineer
[GitHub](https://github.com/TranH1eu) | tranhieu071103@gmail.com
