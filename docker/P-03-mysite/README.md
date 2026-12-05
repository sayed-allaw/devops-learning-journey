# P-03: Static Site in Docker + Troubleshooting Lab

A small static page served by nginx inside a Docker container on an Ubuntu VM.
The goal was not the page itself. The goal was to run it the right way (image, port mapping, local DNS name, firewall) and then break it on purpose three times and fix it, reading the symptom each time.

## Stack

- Ubuntu (VirtualBox VM)
- Docker, base image `nginx:alpine`
- `/etc/hosts` for a local name
- `ufw` firewall
- `busybox` container used as an "outside" client

## Files

```
P-03-mysite/
├── Dockerfile
├── index.html
└── README.md
```

## Dockerfile

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/
```

## Build and run

```bash
sudo docker build -t mysite:v2 .
sudo docker run -d --name mysite -p 8080:80 mysite:v2
```

`-p 8080:80` means port 8080 on the host goes to port 80 inside the container, where nginx listens by default for HTTP.

Result of `docker ps`:

```
PORTS
0.0.0.0:8080->80/tcp
```

When I changed `index.html` and rebuilt as `v2`, the base layer came from cache and only the `COPY` step ran again:

```
=> CACHED [1/2] FROM docker.io/library/nginx:alpine
=> [2/2] COPY index.html /usr/share/nginx/html/
```

## Reach it by name

```bash
sudo cp /etc/hosts /etc/hosts.bak
echo "127.0.0.1 mysite.local" | sudo tee -a /etc/hosts
getent hosts mysite.local
curl -s http://mysite.local:8080 | grep "<h1>"
```

```
127.0.0.1       mysite.local
    <h1>مشروع DevOps التجريبي</h1>
```

## Firewall

Default deny incoming, only SSH and the site port open:

```bash
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw allow 8080/tcp
sudo ufw enable
```

```
22/tcp     ALLOW   Anywhere
8080/tcp   ALLOW   Anywhere
```

Test from another container (it reaches the host through the docker0 address `172.17.0.1`):

```bash
sudo docker run --rm busybox wget -qO- -T 3 http://172.17.0.1:8080 | grep "<h1>"
```

## Troubleshooting lab: 3 faults

### Fault 1: wrong container port in `-p`

```bash
sudo docker run -d --name mysite -p 8080:8080 mysite:v1
```

- **Symptom:** container shows `Up`, but curl fails:
  ```
  * Connected to localhost (::1) port 8080
  curl: (56) Recv failure: Connection reset by peer
  ```
- **How I found it:** `docker ps` showed `80/tcp, 0.0.0.0:8080->8080/tcp`. nginx listens on 80, but traffic was sent to 8080 inside the container where nothing listens.
- **Fix:** run again with `-p 8080:80`.

### Fault 2: container stopped

```bash
sudo docker stop mysite
```

- **Symptom:**
  ```
  connect to 127.0.0.1 port 8080 failed: Connection refused
  ```
- **How I found it:** plain `docker ps` showed nothing. `docker ps -a` showed `Exited (0)`.
- **Fix:** start / run the container again.

### Fault 3: firewall rule removed

```bash
sudo ufw delete allow 8080/tcp
```

- **Symptom** (from the busybox container):
  ```
  wget: download timed out
  ```
- **How I found it:** timeout (no answer at all) points to something dropping packets, not to the service. `ufw status` showed only port 22 allowed.
- **Fix:** `sudo ufw allow 8080/tcp`, then the same wget printed the page title.

## What the symptom tells you

| Symptom | Meaning | Look at |
|---|---|---|
| timeout | nobody answered, packets dropped | firewall / network |
| connection refused | host answered, nothing listening on that port | is the service/container running, which port |
| connection reset | connected, then closed by the other side | port mapping, the app behind the port |

## Notes

- Docker publishes ports through its own iptables rules. Traffic coming from another machine can reach a published port even when ufw does not allow it. My test here came from a container on the same host, so it went through ufw. I will test this from a second machine in a later lab.

## Cleanup

```bash
sudo docker rm -f mysite
sudo cp /etc/hosts.bak /etc/hosts
sudo ufw delete allow 8080/tcp
```
