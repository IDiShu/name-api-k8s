# name-api-k8s

A **Kubernetes-ready API microservice** designed for containerized deployment, CI/CD automation, and local development testing.

---

## 📘 Project Overview

The `name-api-k8s` project provides a simple, modular backend API service designed to demonstrate **DevOps best practices** using Docker and Kubernetes. It is ideal for learning or building a production-ready microservice stack.

Key objectives:

* Implement a small, functional REST API service.
* Containerize it using **Docker**.
* Deploy and manage it through **Kubernetes manifests**.
* Integrate with CI/CD (GitHub Actions ready).
* Maintain clean, reusable configurations for development and production.

---

## 🧩 Tech Stack

| Component                 | Description                                      |
| ------------------------- | ------------------------------------------------ |
| **Language**              | Go / Python / Node.js *(depending on repo code)* |
| **Containerization**      | Docker                                           |
| **Orchestration**         | Kubernetes (Deployment, Service, Ingress)        |
| **Configuration**         | ConfigMaps & Secrets                             |
| **Monitoring (optional)** | Prometheus + Grafana setup compatible            |
| **CI/CD**                 | GitHub Actions workflow (build → push → deploy)  |

---

## 🗂️ Repository Structure

```plaintext
name-api-k8s/
├── Dockerfile
├── docker-compose.yaml
├── src/
│   └── main.go / app.js / main.py
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   └── secret.yaml
├── .github/
│   └── workflows/
│       └── deploy.yaml
└── README.md
```

> 📂 The structure may vary slightly depending on updates. Adjust filenames as necessary.

---

## ⚙️ Local Development

1. **Clone the repository**

   ```bash
   git clone https://github.com/IDiShu/name-api-k8s.git
   cd name-api-k8s
   ```

2. **Set environment variables**
   Create a `.env` file or export variables manually:

   ```bash
   API_PORT=8080
   DB_HOST=localhost
   DB_USER=secure_user
   DB_PASS=secret
   ```

3. **Run locally using Docker Compose**

   ```bash
   docker-compose up --build
   ```

4. **Test API endpoints**

   ```bash
   curl http://localhost:8080/health
   curl http://localhost:8080/api/v1/names
   ```

---

## 🐳 Docker Usage

**Build image:**

```bash
docker build -t your-dockerhub-user/name-api:latest .
```

**Run container:**

```bash
docker run -p 8080:8080 your-dockerhub-user/name-api:latest
```

**Push image:**

```bash
docker push your-dockerhub-user/name-api:latest
```

---

## ☸️ Kubernetes Deployment

1. **Deploy to cluster**

   ```bash
   kubectl apply -f k8s/
   ```

2. **Check pods and services**

   ```bash
   kubectl get pods
   kubectl get svc
   ```

3. **Access service**

   * If `Service` type is `NodePort`:

     ```bash
     minikube service name-api
     ```
   * If `Ingress` is configured:
     visit `https://name.local` (depending on Traefik or NGINX setup).

---

## 🔧 Configuration & Secrets

| Variable   | Description              | Example              |
| ---------- | ------------------------ | -------------------- |
| `API_PORT` | Port for the API service | `8080`               |
| `DB_HOST`  | Database hostname        | `postgres`           |
| `DB_USER`  | Database username        | `secure_user`              |
| `DB_PASS`  | Database password        | `o)L6AYf@<59z` |

> Use Kubernetes **Secrets** (`base64` encoded) for sensitive data:
>
> ```bash
> echo -n "secure_user" | base64
> echo -n "o)L6AYf@<59z" | base64
> ```

---

## 🧠 Health Check Stub

The `/health` endpoint is **not taken from the repository** — it’s a **common DevOps convention** for liveness/readiness probes in Kubernetes.
Here’s a minimal example implementation that you can include in your API:

### Example (Go)

```go
http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK)
    w.Write([]byte("OK"))
})

http.HandleFunc("/ready", func(w http.ResponseWriter, r *http.Request) {
    // Example dependency check (like a database)
    if dbConnected {
        w.WriteHeader(http.StatusOK)
        w.Write([]byte("READY"))
    } else {
        w.WriteHeader(http.StatusServiceUnavailable)
    }
})
```

### Example (Node.js / Express)

```js
app.get('/health', (req, res) => res.status(200).send('OK'));
app.get('/ready', (req, res) => {
  const isReady = checkDatabaseConnection();
  res.status(isReady ? 200 : 503).send(isReady ? 'READY' : 'NOT READY');
});
```

These endpoints help **Kubernetes probes** confirm container health:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

---

## 🚀 CI/CD Workflow (GitHub Actions)

Typical workflow:

1. Detects push to `main` or `master` branch.
2. Builds Docker image.
3. Pushes to Docker Hub.
4. Optionally applies Kubernetes manifests for deployment.

Located in `.github/workflows/deploy.yaml`.

---

## 🧩 Best Practices

* Use **liveness** and **readiness probes** in your Deployment to ensure pod health.
* Implement **structured logging** (JSON or key-value format) for better observability.
* Expose metrics for Prometheus scraping (`/metrics` endpoint recommended).

---

> 🐍 This README includes a `/health` endpoint stub as a common example for liveness/readiness probes and does not originate directly from the repository source code.
