# 🐫 Docker Scenario-Based Questions and Answers

This document contains 30 scenario-based Docker questions with detailed answers, suitable for DevOps interviews and real-world troubleshooting.

---

## 🔹 Basic Scenarios

### 1. **How to avoid rebuilding all dependencies when code changes in a Maven-based Java app?**

Use multi-stage builds and copy only relevant files early:

```dockerfile
COPY pom.xml .  
RUN mvn dependency:go-offline  
COPY src/ ./src  
RUN mvn package
```

---

### 2. **Why does my container exit immediately after starting?**

Most likely because the container's main process (PID 1) has finished. Common fixes:

* Use `CMD tail -f /dev/null` to keep it alive temporarily.
* Check entrypoint or script execution in `Dockerfile`.

---

### 3. **Web app not accessible via browser from host machine?**

Steps:

* Check if `EXPOSE` and `-p host:container` ports are set correctly.
* Validate firewall or security group settings.
* Ensure app is listening on `0.0.0.0` not `localhost`.

---

### 4. **How to reduce Docker image size?**

* Use Alpine-based images.
* Clean `apt-get` cache.
* Use multi-stage builds.
* Avoid copying unnecessary files with `.dockerignore`.

---

### 5. **How to ensure only runtime dependencies are present?**

Use multi-stage builds: build in one image, run in a clean base (e.g., `python:slim`) with only `requirements.txt` installed.

---

## 🔹 Intermediate Scenarios

### 6. **Run multiple services like app, DB, frontend together?**

Use Docker Compose:

```yaml
version: '3'
services:
  app:
    build: .
  db:
    image: postgres
```

---

### 7. **Port already in use error on `docker run`?**

* Run `lsof -i :<port>` or `docker ps` to check conflicts.
* Change port mapping or stop the conflicting container.

---

### 8. **Customize a public image and pass env variables?**

Use:

```dockerfile
FROM nginx  
ENV ENV_NAME=value  
```

Or at runtime:

```bash
docker run -e ENV_NAME=value nginx
```

---

### 9. **Persist logs even after container removal?**

Use volume mounts:

```bash
-v /app/logs:/var/logs
```

---

### 10. **Container crashes due to memory?**

* Set memory limit: `docker run -m 512m`
* Monitor with `docker stats`
* Check application memory leaks.

---

### 11. **How to share data between two containers?**

Use named volumes or shared mount:

```yaml
volumes:
  shared-data:
services:
  app:
    volumes:
      - shared-data:/data
  worker:
    volumes:
      - shared-data:/data
```

---

### 12. **Update code without long downtime?**

* Use `docker-compose up -d --build`
* Use load balancer to route traffic while deploying

---

### 13. **Scale one service in Docker Compose?**

```bash
docker-compose up --scale web=3
```

---

### 14. **Inspect file system of a stopped container?**

```bash
docker cp <container_id>:/path/in/container /host/path
```

Or start it and exec into it.

---

### 15. **Clean up Docker disk space?**

```bash
docker system prune -a
```

---

## 🔹 Advanced Scenarios

### 16. **Build timeout or slow builds?**

* Use layer caching properly
* Use `.dockerignore`
* Build locally before CI

---

### 17. **How to handle secrets securely?**

* Use Docker secrets (Swarm)
* Use environment variables with external vaults (e.g., AWS SSM, HashiCorp Vault)

---

### 18. **Different environments using Compose?**

Use override files:

```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up
```

---

### 19. **Build fails on Jenkins but not locally?**

Check:

* Missing build context
* Jenkins agent has different Docker version
* Insufficient permissions

---

### 20. **Enforce resource limits?**

```bash
docker run -m 512m --cpus=1 myapp
```

---

### 21. **Roll back to previous image version?**

Use tagged versions and deploy older tag:

```bash
docker run myapp:1.2.3
```

---

### 22. **Zero-downtime deployment?**

* Run new container
* Register with load balancer
* Deregister old container

---

### 23. **Live debugging a failing container?**

```bash
docker exec -it <container_id> /bin/sh
```

Or commit container state for analysis:

```bash
docker commit <container_id> debug-image
```

---

### 24. **Scan Docker image for vulnerabilities?**

Use tools like:

* `docker scan`
* Trivy
* Clair
* Snyk

---

### 25. **Docker Swarm or Kubernetes for multi-node apps?**

* Docker Swarm: easier setup, suitable for small-scale
* Kubernetes: production-ready, scalable, with rich ecosystem

---

## 🔹 Bonus Scenarios

### 26. **Volume already exists error on Compose up?**

```bash
docker volume rm <volume_name>
```

Or use `--force-recreate`

---

### 27. **Auto-start container on system reboot?**

Use `--restart=always` flag:

```bash
docker run --restart=always myapp
```

---

### 28. **Move container setup to another machine?**

```bash
docker save -o image.tar myimage
scp image.tar user@host:
# Then:
docker load -i image.tar
```

---

### 29. **How layering affects build performance?**

Each Dockerfile instruction creates a layer.

* Reused layers improve speed (caching)
* Unoptimized Dockerfiles result in full rebuilds

---

### 30. **Automate image build and push to registry?**

Use CI/CD (e.g., GitHub Actions, Jenkins):

```yaml
steps:
  - run: docker build -t myapp:latest .
  - run: docker push myapp:latest
```
