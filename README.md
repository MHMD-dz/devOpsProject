**University of Oran 1 - Ahmed Ben Bella**  
**FSEA – Computer Science Department | Master 1 Cybersecurity (M1 SI)**  
**Academic Year: 2026–2027**

---

## 1. Team Members
* **Full Name:** Benzineb Mohammed

## 2. GitHub Repository & Container Registry
* **GitHub Repository:** [https://github.com/MHMD-dz/devOpsProject](https://github.com/MHMD-dz/devOpsProject)
* **Docker Image (GHCR):** `ghcr.io/mhmd-dz/devopsproject:latest`

---

## 3. Solution Architecture
The Flask contact directory web application (`app.py` with `contacts.csv` persistence) was containerized and automated using **Docker** and **GitHub Actions**:

1. **Containerization (`Dockerfile` & `.dockerignore`):**
   * Built on the lightweight `python:3.11-slim` base image.
   * Optimized dependency installation (`requirements.txt`) to leverage Docker layer caching.
   * Exposed port `5000` and configured Flask to bind on `0.0.0.0`.
   * Configured persistent storage via a volume bind mount (`-v "$(pwd)/contacts.csv:/app/contacts.csv"`) so contacts remain preserved even after stopping, removing, and recreating the container.

2. **CI/CD Pipeline (`.github/workflows/ci-cd.yml`):**
   Automatically triggered on every `push` to the `main` branch across three sequential stages:
   * **Build:** Builds the Docker image and pushes it to **GitHub Container Registry (GHCR)**.
   * **Test:** Pulls the built image from GHCR and runs the 4 automated unit and integration tests using `pytest`.
   * **Deploy:** Pulls the verified image, launches the container with the `contacts.csv` volume mounted, and runs an automated HTTP health check (`curl -f http://localhost:5000`).

---

## 4. Execution Proofs (Screenshots)

### Local Docker Build, Run & Volume Persistence
![Docker Commands Execution](screenshots/docker-commands.png)

### Running Flask Web Application (`http://localhost:5000`)
![Flask Web Interface](screenshots/app-interface.png)

### CI/CD Pipeline Success (Build, Test, Deploy in Green)
![GitHub Actions CI/CD Pipeline](screenshots/pipeline-success.png)

### Docker Image Published on GitHub Container Registry (GHCR)
![GHCR Published Package](screenshots/ghcr-package.png)

---

## 5. Challenges Encountered & Solutions

| Challenge Encountered | Solution Applied |
| :--- | :--- |
| **Flask Container Network Accessibility:** By default, Flask binds only to `127.0.0.1` inside the container, making it unreachable from the host browser. | Configured the startup command in the `Dockerfile` with `--host=0.0.0.0 --port=5000` to listen on all container network interfaces. |
| **Persisting a Single File (`contacts.csv`) with Docker:** A standard named Docker volume mounts an entire directory, which would overwrite or hide `/app` source files. | Used a targeted bind mount (`-v "$(pwd)/contacts.csv:/app/contacts.csv"`) to persist only the CSV data file on the host machine. |
| **Repository Name Case Sensitivity on GHCR:** Docker and GHCR strictly require lowercase image names, whereas the GitHub repository contains uppercase letters (`devOpsProject`). | Added a lowercase normalization step (`${IMAGE_NAME,,}`) in `.github/workflows/ci-cd.yml` before building and pushing the image. |