# Lifetime DevOps Cheat Sheet & From-Scratch Walkthrough

> **The 4-Word Memory Rule:** Every DevOps project is just **`Code -> Check -> Box -> Run`**.
> * **Code:** Write the Flask API & Security (`service/`)
> * **Check (CI):** Run automated style & unit tests (`tests/`, `.github/workflows/`)
> * **Box:** Package the app into a container (`Dockerfile`)
> * **Run (CD):** Deploy & auto-update in the cloud (`deploy/`, `tekton/`)

---

## 1. The Restaurant Analogy (Never Forget What Each Tool Does)

Whenever you forget why a tool exists, picture running a **Restaurant**:

| **Capstone Step & Tool** | **Restaurant Equivalent** | **What It Actually Does (In 1 Simple Sentence)** |
|---|---|---|
| **1. Agile & GitHub Projects** *(Backlog, Sprints, Story Points)* | **The Menu Planning Board** | Deciding which dishes to cook this week (`Sprint 1`) and rating how hard each dish is (`3, 5, 8, 13` points) before turning on the stove. |
| **2. Flask & PostgreSQL** *(REST API + Database)* | **The Waiter & The Pantry** | **Flask** (`routes.py`) is the waiter taking orders (`POST`, `GET`, `PUT`, `DELETE`), and **PostgreSQL** (`models.py`) is the pantry storing ingredients permanently. |
| **3. TDD: `nosetests` & `flake8`** *(Unit Tests & Linter)* | **The Taste-Tester & Health Inspector** | **`nosetests`** tastes every dish before it leaves the kitchen to prove it works; **`flake8`** checks that the kitchen counters are spotless and organized. |
| **4. Talisman & CORS** *(Security Headers)* | **The Security Guard at the Door** | **Talisman** locks the back doors against intruders (XSS/clickjacking), and **CORS** checks the VIP guest list to decide which outside websites can place orders. |
| **5. GitHub Actions (`ci-build.yaml`)** *(Continuous Integration - CI)* | **Automated Recipe Practice** | Every time a chef proposes a new recipe (`Pull Request`), a robot test-kitchen cooks it and taste-tests it automatically before adding it to the main cookbook (`main`). |
| **6. Docker (`Dockerfile`)** *(Containerization)* | **A Vacuum-Sealed Meal Kit** | Packs the exact chef, recipe, spices, and stove into one sealed box so the dish tastes identical whether cooked in New York or Tokyo. |
| **7. Kubernetes / OpenShift (`deploy/`)** *(Container Orchestration)* | **The Restaurant Floor Manager** | Watches the kitchen (`Pods`); if a chef gets sick (crashes), the manager instantly replaces them, and routes customers (`Service`) to an open table. |
| **8. Tekton (`tekton/pipeline.yaml`)** *(Continuous Delivery - CD)* | **The Fully Automated Conveyor Belt** | One button press grabs the latest recipe from GitHub (`clone`), inspects it (`lint`), taste-tests it (`tests`), seals the meal kit (`build`), and puts it on the restaurant floor (`deploy`). |

---

## 2. Visual End-to-End Architecture Diagram

```mermaid
flowchart TD
    subgraph Dev["1. CODE: Local Development & TDD"]
        A[Write Python/Flask Code & Tests] -->|flake8 & nosetests| B[Git Feature Branch]
    end

    subgraph CI["2. CHECK: Continuous Integration (GitHub)"]
        B -->|Pull Request to main| C[GitHub Actions CI]
        C -->|Runs flake8 + nosetests + Postgres| D{All Checks Pass?}
        D -->|No| A
        D -->|Yes| E[Merge into main Branch]
    end

    subgraph CD["3. BOX & RUN: Continuous Delivery (OpenShift + Tekton)"]
        E -->|tkn pipeline start| F[Tekton CD Pipeline]
        F --> G[1. git-clone: Fetch main]
        G --> H[2. lint: flake8 check]
        H --> I[3. tests: nosetests + Postgres]
        I --> J[4. build: Buildah creates Docker Image]
        J --> K[5. deploy: Update OpenShift Deployment]
    end

    subgraph Prod["4. LIVE CLOUD: Production Cluster (OpenShift)"]
        K --> L[Kubernetes Service / Route]
        L --> M[Flask Gunicorn Pod + Talisman/CORS]
        M <--> N[(PostgreSQL Database)]
    end
```

---

## 3. Step-by-Step Commands (Zero to Running)

### Phase 1: Agile Planning (GitHub Projects)
* Created a Kanban board with columns: `New Issues` -> `Product Backlog` -> `Sprint Backlog` -> `In Progress` -> `Review/QA` -> `Done`.
* Added a custom **Iteration** field (`Sprint`) set to **1 week** (`Sprint 1`, `Sprint 2`, `Sprint 3`).
* Estimated stories using Fibonacci points (`3 = S`, `5 = M`, `8 = L`, `13 = XL`) and attached labels (`enhancement`, `technical debt`).

### Phase 2: Local Setup & Database
```bash
git clone https://github.com
cd devops-capstone-project
python3 -m venv venv
source venv/bin/activate
make install
make db        # Starts PostgreSQL in Docker
```

### Phase 3: Test-Driven Development (TDD) & Linting
```bash
flake8 . --count --max-complexity=10 --max-line-length=127 --statistics
nosetests      # Runs all 25 unit tests (96% coverage)
```

### Phase 4: Security Hardening (`service/__init__.py`)
* **`Talisman(app)`**: Automatically injects HTTP security headers (`X-Frame-Options`, `Content-Security-Policy`, etc.).
* **`CORS(app)`**: Sets `Access-Control-Allow-Origin` policies for safe cross-origin API calls.

### Phase 5: Continuous Integration (`.github/workflows/ci-build.yaml`)
* Automatically triggers on every `push` or `pull_request` to `main`.
* Spins up an Ubuntu runner + `postgres:alpine` container, installs dependencies, runs `flake8`, and runs `nosetests`.

### Phase 6: Containerization (`Dockerfile`)
```bash
docker build -t accounts:latest .
docker run -d --name accounts -p 8080:8080 \
  -e DATABASE_URI="postgresql://postgres:postgres@localhost:5432/postgres" \
  accounts:latest
```

### Phase 7: Kubernetes / OpenShift (`deploy/`)
```bash
kubectl apply -f deploy/
kubectl get pods
```
* `deploy/deployment.yaml` defines the container replicas, port `8080`, and database secret injection.
* `deploy/service.yaml` exposes the pods internally on the cluster network.

### Phase 8: Automated Tekton CD Pipeline (`tekton/`)
```bash
tkn pipeline start cd-pipeline \
    -p repo-url="https://github.com" \
    -p branch="main" \
    -w name=pipeline-workspace,claimName=pipelinerun-pvc \
    -s pipeline \
    --showlog
```
* Runs `git-clone` -> `lint` -> `tests` -> `build` (`buildah`) -> `deploy` (`oc apply`) automatically, with full execution proof saved in `pipelinerun.txt`.
