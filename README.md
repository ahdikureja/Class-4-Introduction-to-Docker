# Docker Fundamentals: Containerized Python Flask Application

This repository contains the hands-on lab work for **Class 4: Docker Fundamentals for Application Containerization** (IT & Japanese Language Course supported by **AOTS**, **OEC**, **Plus W**, and **Pak-Japan Centre**).

In this project, a lightweight Python Flask web application is packaged into a Docker image using a `Dockerfile` and deployed inside a running container on an **AWS EC2 Ubuntu** server.

---

## Project Structure

```text
flask-app/
├── app.py              # Simple Python Flask web application
├── requirements.txt    # Python dependencies (Flask)
├── Dockerfile          # Instructions to build the Docker image
└── README.md           # Project documentation
```

---

## AWS EC2 & Network Setup

1. **Launched an Ubuntu EC2 Instance** on AWS and connected via SSH using a `.pem` key pair:
   ```bash
   chmod 400 docker.pem
   ssh -i "docker.pem" ubuntu@<EC2-PUBLIC-IP>
   ```
2. **Configured Security Group Inbound Rules** to allow external traffic:
   - **SSH (Port 22):** For terminal access
   - **Custom TCP (Port 5000):** `0.0.0.0/0` to view the Flask web server in a browser

---

## Step-by-Step Implementation

### 1. Install and Verify Docker on Ubuntu EC2
```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```
After logging out and back in to apply group permissions, verified the installation:
```bash
docker --version
docker run hello-world
```

### 2. Build the Docker Image
Created `app.py`, `requirements.txt`, and `Dockerfile` inside the `flask-app/` directory, then built the image tagged `flask-app:1.0`:
```bash
docker build -t flask-app:1.0 .
docker images
```

### 3. Run the Flask Container
Started the container in detached mode (`-d`) and mapped host port `5000` to container port `5000`:
```bash
docker run -d -p 5000:5000 --name flask-web flask-app:1.0
docker ps
```

### 4. Verify the Deployment
Tested locally on the server and confirmed live access in a browser:
```bash
curl http://localhost:5000
# Output: Hello from Flask in Docker!
```
Opened `http://<EC2-PUBLIC-IP>:5000` in a web browser and confirmed the application rendered `Hello from Flask in Docker!`.

---

## Key Concepts Covered

- **Containers vs. Virtual Machines:** Containers share the host OS kernel, making them lightweight, fast to start, and portable across environments.
- **Docker Architecture:** Interaction between the Docker CLI (Client), Docker Daemon, Images, Containers, and Docker Hub.
- **Dockerfile Instructions:** Using `FROM`, `WORKDIR`, `COPY`, `RUN`, `EXPOSE`, and `CMD` to automate image builds.
- **Port Mapping (`-p 5000:5000`):** Exposing containerized web services to external traffic on AWS EC2.
