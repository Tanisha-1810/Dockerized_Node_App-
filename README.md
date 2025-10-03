# 🟢 Dockerized Node.js App

This is a simple Node.js application that runs an HTTP server and returns a customizable message.  
It demonstrates how to **containerize a Node.js app using Docker**, pass environment variables, and expose it on a cloud host.

---

## 📌 Features
- Lightweight Node.js HTTP server
- Configurable message via environment variables
- Dockerized for easy portability
- Ready to run on **any Linux host** (tested on Ubuntu EC2)

---

## 🛠️ Tech Stack
- **Node.js** (v18)
- **Docker** (containerization)
- **HTTP module** (built-in)

---

## 📂 Project Structure
├── app.js # Node.js server code
├── package.json # Node.js dependencies
├── Dockerfile # Docker build instructions
└── README.md # Documentation


---

## ⚙️ Running Without Docker
Make sure you have **Node.js** installed locally.

```bash
# Install dependencies
npm install

# Run the app
node app.js


By default, the server runs on port 3000.
Visit: http://localhost:3000

🐳 Running with Docker
1️⃣ Build the image
docker build -t mynodeapp .

2️⃣ Run the container with environment variable
docker run -d -p 3000:3000 -e MESSAGE="Hello from Docker!" mynodeapp

3️⃣ Test the app

On the host:

curl http://localhost:3000


From browser (if on cloud, replace <SERVER-IP>):

http://<SERVER-IP>:3000


You should see:

Hello from Docker!

🔧 Useful Docker Commands
# List running containers
docker ps

# Stop a container
docker stop <container_id>

# Remove a container
docker rm <container_id>

# View logs
docker logs <container_name>
