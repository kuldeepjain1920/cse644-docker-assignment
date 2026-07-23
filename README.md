# CSE644 Docker Assignment

Cloud Computing CSE644 — practical Docker assignment covering installation, custom images, HAProxy reverse proxy, persistent volumes, and Docker networking modes.

**Author:** Kuldeep Jain
**Docker Hub:** [kuldeepjain1920](https://hub.docker.com/u/kuldeepjain1920)
**Environment:** Ubuntu Server (ARM64) VM, run under UTM on a MacBook Air (M1)

## Contents

- `nginx-custom/` — custom Nginx image serving a static HTML page
- `python-webserver/` — simple Python HTTP server on port 8888
- `haproxy-nginx/` — HAProxy reverse proxy in front of the custom Nginx image

## How to Run

### Custom Nginx image
```bash
cd nginx-custom
docker build -t cse644-nginx-custom .
docker run -d --name nginx-custom -p 8080:80 cse644-nginx-custom
curl http://localhost:8080
```

### Python web server (port 8888)
```bash
cd python-webserver
docker build -t cse644-python-webserver .
docker run -d --name python-webserver -p 8888:8888 cse644-python-webserver
curl http://localhost:8888
```

### HAProxy + Nginx
```bash
cd haproxy-nginx
docker compose up -d
curl http://localhost:8000
```
Traffic hits HAProxy on port 8000, which forwards internally to the `nginx-backend` container over the `proxy-net` bridge network.

### Persistent volume demo
```bash
docker volume create cse644-data
docker run --rm -v cse644-data:/data busybox sh -c "echo 'Persistent Hello CSE644' > /data/test.txt"
docker run --rm -v cse644-data:/data busybox cat /data/test.txt
```
Confirms the data survives even though the container that wrote it was removed.

### Docker networking modes
```bash
# Bridge
docker network create cse644-bridge
docker run -d --name web1 --network cse644-bridge nginx
docker run -it --rm --network cse644-bridge busybox ping -c 3 web1

# Host
docker run -d --name web-host --network host nginx
curl http://localhost:80

# Isolated (proves separation)
docker network create cse644-isolated
docker run -d --name web2 --network cse644-isolated nginx
docker run -it --rm --network cse644-bridge busybox ping -c 3 web2   # expected to fail
```

## Docker Hub Images

- Nginx: https://hub.docker.com/r/kuldeepjain1920/cse644-nginx-custom
- Python web server: https://hub.docker.com/r/kuldeepjain1920/cse644-python-webserver
