# jacobstephenson.com

Personal site. A single static page built with [Astro](https://astro.build).

## Develop

```bash
npm install
npm run dev
```

Edit the links in `src/pages/index.astro`.

## Deploy

Pushing to `master` runs `.github/workflows/docker.yml`, which builds the Docker image (Astro build served by nginx on port 8080) and pushes `jacobstephenson/jacobstephensoncom:latest` to Docker Hub.
The server running Watchtower pulls the new image and restarts the container.
