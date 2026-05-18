# Flask Template UI

Flask app with Jinja template rendering inside Docker.

## Build & Run

```bash
docker build -t flask-ui .
docker run -d -p 5000:5000 --name flask-ui-container flask-ui
```

Open: http://localhost:5000
