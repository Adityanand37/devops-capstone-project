# Complete From-Scratch DevOps Capstone Walkthrough

This guide explains how this entire **Account Management Microservice** was built, tested, secured, containerized, and deployed from scratch—written so anyone with zero prior DevOps experience can follow along and reproduce every step.

---

## Phase 1: Agile Planning & Backlog Setup (GitHub Projects)
Before writing a single line of code, we broke the project down into small, manageable tasks called **User Stories**:
1. **Create a Kanban Board:** In GitHub **Projects**, we created columns for `New Issues`, `Product Backlog`, `Sprint Backlog`, `In Progress`, `Review/QA`, and `Done`.
2. **Set Up Sprints (Iterations):** Created a custom **Iteration** field named `Sprint` with a **1-week** duration (`Sprint 1`, `Sprint 2`, `Sprint 3`).
3. **Prioritize & Estimate:** Moved the top 5 user stories (`Read`, `Update`, `Delete`, `List`, `CI Build`) into `Sprint 1`, tagged each with a **Label** (`enhancement`, `technical debt`), and assigned **Story Points** (`3 = S`, `5 = M`, `8 = L`, `13 = XL`).

---

## Phase 2: Local Environment & Database Setup
1. **Clone the Repository:**
   ```bash
   git clone https://github.com
   cd devops-capstone-project
   ```
2. **Create a Virtual Environment & Install Dependencies:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   make install
   ```
3. **Start PostgreSQL in Docker:**
   ```bash
   make db
   docker ps   # Verify the postgres container is running
   ```

---

## Phase 3: Building the REST API with Test-Driven Development (TDD)
Instead of writing code first and hoping it works, we followed **TDD (Red -> Green -> Refactor)**:
1. **Write a Failing Test (`tests/test_routes.py`):** Define what the API *should* return (e.g., `HTTP 200 OK` with JSON data when calling `GET /accounts/<id>`, or `HTTP 404 Not Found` if the ID doesn't exist).
2. **Implement the Route (`service/routes.py`):** Write the Flask endpoint logic using SQLAlchemy (`Account.find()`, `Account.all()`, `account.update()`, `account.delete()`) to make the test pass.
3. **Verify Style & Coverage:**
   ```bash
   flake8 . --count --max-complexity=10 --max-line-length=127 --statistics
   nosetests
   ```
   * **Goal:** `0` lint errors and **95%+** test coverage across `service/`.

---

## Phase 4: Continuous Integration (GitHub Actions)
To ensure broken code is never merged into `main`, we configured `.github/workflows/ci-build.yaml`:
* **Trigger:** Runs automatically on every `push` or `pull_request` targeting `main`.
* **Environment:** Spins up an Ubuntu container (`python:3.9-slim`) paired with a temporary `postgres:alpine` service container.
* **Automated Checks:** Installs `requirements.txt`, runs `flake8` to enforce PEP 8 formatting, and runs `nosetests` against the live test database.

---

## Phase 5: Security Hardening (Talisman & CORS)
To protect the microservice from common web vulnerabilities (XSS, clickjacking, insecure HTTP):
1. Added `Flask-Talisman` and `Flask-CORS` to `requirements.txt`.
2. Initialized `talisman = Talisman(app)` and `CORS(app)` in `service/__init__.py`.
3. Added unit tests in `tests/test_routes.py` verifying security headers (`X-Frame-Options`, `Content-Security-Policy`) and `Access-Control-Allow-Origin: *`.

---

## Phase 6: Containerization with Docker
To guarantee the app runs identically on any laptop or cloud server, we packaged it into a Docker image using `Dockerfile`:
1. **Build the Image:**
   ```bash
   docker build -t accounts:latest .
   ```
2. **Run the Container Locally:**
   ```bash
   docker run -d --name accounts -p 8080:8080 \
     -e DATABASE_URI="postgresql://postgres:postgres@localhost:5432/postgres" \
     accounts:latest
   ```

---

## Phase 7: Kubernetes / OpenShift Deployment
In `deploy/`, we defined declarative YAML manifests to run our application in a cluster:
* `deploy/deployment.yaml`: Instructs Kubernetes how many replicas of the `accounts` container to run, which port (`8080`) to expose, and how to inject the `DATABASE_URI` secret.
* `deploy/service.yaml`: Creates a stable internal network endpoint (`ClusterIP`) so other services and routes can reach the `accounts` pods.
* **Manual Test Deployment:**
  ```bash
  kubectl apply -f deploy/
  kubectl get pods
  ```

---

## Phase 8: Automated Continuous Delivery (Tekton Pipeline)
Finally, we automated the entire build-and-deploy process inside OpenShift using **Tekton** (`tekton/pipeline.yaml` and `tekton/tasks.yaml`):
1. **`git-clone`:** Pulls the latest `main` branch from GitHub into a shared workspace (`pipelinerun-pvc`).
2. **`flake8`:** Lints the entire repository (`service/` and `tests/`).
3. **`nosetests`:** Runs all 25 unit tests against a PostgreSQL database.
4. **`buildah`:** Builds the Docker image from `Dockerfile` and pushes it to OpenShift's internal container registry.
5. **`openshift-client` (`deploy`):** Replaces `IMAGE_NAME_HERE` in `deploy/deployment.yaml` with the newly built image tag and applies it to the cluster.

**Triggering the Pipeline:**
```bash
tkn pipeline start cd-pipeline \
    -p repo-url="https://github.com" \
    -p branch="main" \
    -w name=pipeline-workspace,claimName=pipelinerun-pvc \
    -s pipeline \
    --showlog
```
*(The full output of a successful pipeline execution is saved in `pipelinerun.txt`.)*
