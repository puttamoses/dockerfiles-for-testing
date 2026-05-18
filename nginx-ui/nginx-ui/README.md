# Nginx Static UI

Static HTML/CSS app served via Nginx inside Docker.

## Build & Run

```bash
docker build -t nginx-ui .
docker run -d -p 8080:80 --name nginx-ui-container nginx-ui
```

Open: http://localhost:8080
