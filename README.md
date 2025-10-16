# 2-Tier Docker Project: Nginx Proxy + Node.js App

## 📘 Project Overview
This project demonstrates a **2-tier web architecture** using **Docker**, consisting of:

- **Nginx** → Acts as a reverse proxy server, forwarding HTTP traffic to the Node.js backend.  
- **Node.js App** → The backend application running in a separate container.

The setup is designed so that all incoming requests on **port 80 (HTTP)** are routed to the **Node.js application** running on **port 3000**.

---

## 🏗️ Architecture

**Flow:**  
`Client → Nginx (port 80) → Node.js App (port 3000)`

**Containers:**
1. **Nginx Container:** Listens on port 80, proxies requests to the Node.js container.
2. **Node.js App Container:** Hosts a simple Node.js backend API or web app.

---

## ⚙️ Prerequisites

Before you begin, ensure you have the following installed:

- Docker (latest version)
- Docker Compose *(optional, for orchestration)*
- Git (for cloning the repository)

---

## 📁 Project Structure

```
project-root/
├── Dockerfile
├── nginx.conf
├── app.js
├── package.json
└── README.md
```
![alt text](images/folder.png)
---

## 🐳 Dockerfile (Node.js App)

```dockerfile
FROM node
WORKDIR /nodeapp
COPY . .
RUN npm install package.json
EXPOSE 3000
CMD ["node", "app.js"]
```

**Explanation:**
- Uses official Node.js image.
- Sets `/nodeapp` as working directory.
- Copies all source files.
- Installs dependencies.
- Exposes port 3000.
- Runs the Node.js app using `node app.js`.

![alt text](images/docker-run.png)
---

## 🌐 Nginx Configuration (nginx.conf)

```nginx
server {
    listen       80;
    listen       [::]:80;
    server_name  localhost;

    location / {
        root   /usr/share/nginx/html;
        index  index.html index.htm;
        proxy_pass http://nodeapp:3000;
    }

    error_page   404  /404.html;

    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }
}
```
![alt text](images/conf.png)

- All incoming requests on `/` are forwarded to the **Node.js app** running at `nodeapp:3000`.

---

## 🚀 Steps to Run

### 1️⃣ Clone the Repository
```bash
git clone <your-repo-url>
cd project-root/
```

### 2️⃣ Build the Node.js Docker Image
```bash
docker build -t nodeimg .
```

### 3️⃣ Run the Node.js Container
```bash
docker run -d -p 3000:3000 --name nodeapp nodeimg
```

### 4️⃣ Run the Nginx Proxy Container
```bash
docker run -d -p 80:80 --name proxy --link nodeapp:nodeimg nginx
```
![alt text](images/ps.png)

### 5️⃣ Verify Containers
```bash
docker ps
```
![alt text](images/ps1.png)

### 6️⃣ Access the Application
Open your browser and navigate to:  
👉 **http://<server-ip>**

![alt text](images/final.png)
---

## 🧰 Troubleshooting

If the default Nginx welcome page appears, verify that:

- Nginx config correctly points to `proxy_pass http://nodeapp:3000`.
- Node.js container is running and listening on port 3000.
- The `--link` flag properly links the containers.

---

## 📦 Notes

- For production, use **Docker Compose** for networking and environment configuration.
- Mount your **custom nginx.conf** into the container for configuration management.
- To scale horizontally, integrate Docker networks or Kubernetes.

---

## 💡 Example Commands Recap

```bash
# Build and run Node.js app
docker build -t nodeimg .
docker run -d -p 3000:3000 --name nodeapp nodeimg

# Build and run Nginx proxy
docker run -d -p 80:80 --name proxy --link nodeapp:nodeimg nginx
```

---

## ✅ Summary

This project showcases a **2-tier Dockerized application** using **Nginx** as a reverse proxy and **Node.js** as the backend.  
It demonstrates container linking, port mapping, and reverse proxy configuration — essential concepts in containerized microservice architectures.
