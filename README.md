# Local Ollama with Docker Compose

This project runs Ollama and Ollama WebUI with Docker Compose. Docker and the Docker Compose plugin are required.

By default, the services run on CPU and expose:

- Ollama API: `http://localhost:11434`
- Ollama WebUI: `http://localhost:3000`

## Start the services

From this directory, run:

```sh
docker compose up -d
```

This starts two containers:

- `ollama`: the Ollama server, published on port `11434`.
- `ollama-webui`: the web interface, published on port `3000` and connected to `http://ollama:11434/api`.

Data is persisted in Docker volumes:

- `ollama_data`: Ollama models and data (`/root/.ollama`).
- `ollama-webui`: Ollama WebUI database and settings (`/app/backend/data`).

You can access the API from the host machine:

```sh
curl http://localhost:11434/api/tags
```

## Download models

Download a model into the Ollama container:

```sh
docker compose exec ollama ollama pull llama3.2:3b
```

Replace `llama3.2:3b` with any model available in the [Ollama Library](https://ollama.com/library), such as `llama3.1:8b`, `phi3`, or `gemma2:2b`. The library lists the exact model names and tags to use with `ollama pull`.

List the models downloaded locally:

```sh
docker compose exec ollama ollama list
```

## Use local models in VS Code

There are two ways to use models served by this Ollama container in VS Code: the Ollama VS Code extension or the Continue extension.

### Ollama VS Code extension

The [Ollama extension for VS Code](https://marketplace.visualstudio.com/items?itemName=Ollama.ollama) lets you use local Ollama models directly in VS Code Chat. It discovers models from `http://127.0.0.1:11434` by default, which reaches this Compose setup when VS Code and Docker are running on the same machine.

Requirements include VS Code 1.127 or newer, a running Ollama server, and at least one model available in Ollama.

1. Install the Ollama extension from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=Ollama.ollama).
2. Start the services with `docker compose up -d` and download a model if needed.
3. Open Chat in VS Code, open the model picker, and select a model from the **Ollama** section.

If a model does not appear, confirm it is listed by `docker compose exec ollama ollama list`. Then run **Ollama: Refresh Models** from the VS Code Command Palette. For further troubleshooting, run **Ollama: Diagnose Models** and inspect the **Ollama** output channel.

### Continue extension

Continue can connect to the Ollama API published by the container. If VS Code and Continue run on the same machine as Docker, use `http://localhost:11434`.

First, make sure Ollama is running and that you have downloaded a model:

```sh
docker compose up -d
docker compose exec ollama ollama list
```

If necessary, download one, for example:

```sh
docker compose exec ollama ollama pull llama3.2:3b
```

You can confirm that the API lists the model:

```sh
curl http://localhost:11434/api/tags
```

Add a model to Continue's configuration file (`~/.continue/config.yaml`). Replace `llama3.2:3b` with the exact name shown by `ollama list`:

```yaml
name: Ollama local
version: 1.0.0
schema: v1
models:
  - name: Llama 3.2
    provider: ollama
    model: llama3.2:3b
    apiBase: http://localhost:11434
    roles:
      - chat
      - edit
      - apply
```

Save the file, reload Continue or VS Code, and select the model in Continue. `apiBase` is the Ollama base URL; do not append `/api`.

### VS Code in a remote environment or container

`localhost` refers to the environment where the VS Code extension runs. If VS Code is connected over SSH, running in WSL, or inside a container, `http://localhost:11434` may not reach Ollama on the host.

- If the extension runs in another container attached to the same Docker network as the `ollama` service, use `http://ollama:11434`.
- If VS Code runs on a remote machine, configure the extension with an Ollama address reachable from that machine.
- Check connectivity from the environment where the extension runs. Do not expose Ollama's API port to untrusted networks.

## Sign in to Ollama WebUI

On the first visit to `http://localhost:3000`, you will be redirected to a sign-up page. The **first user you create** automatically becomes the administrator. Sign in with that account afterward.

### Disable authentication (optional)

To access the WebUI without a password (only recommended for local environments that are not exposed to the internet), add these variables to the `ollama-webui` service in `docker-compose.yml`:

```yaml
environment:
  - 'OLLAMA_API_BASE_URL=http://ollama:11434/api'
  - 'WEBUI_AUTH=False'
  - 'WEBUI_SECRET_KEY=replace-with-a-secret-key'
```

Then recreate or update the services:

```sh
docker compose up -d
```

## GPU support

The `docker-compose.yml` file includes a commented-out `deploy` section for running Ollama with a GPU (NVIDIA by default). To enable it, uncomment that section and adjust `OLLAMA_GPU_DRIVER` and `OLLAMA_GPU_COUNT` if needed.

## Stop the services

Stop the containers while keeping their data:

```sh
docker compose down
```

To also delete the Docker volumes and all stored models and WebUI data, run:

```sh
docker compose down -v
```

## Further information

- [Ollama](https://ollama.com/)
- [Ollama Library](https://ollama.com/library)
- [Ollama extension for VS Code](https://marketplace.visualstudio.com/items?itemName=Ollama.ollama)
- [Continue](https://www.continue.dev/)
- [Ollama Docker Compose guide](https://medium.com/@prasanta.mohanty/deploying-ollama-with-docker-compose-a-simple-guide-to-local-llms-610db2991581)
- [ollama-docker](https://github.com/mythrantic/ollama-docker)
- [OLLAMA_DOCKER_SETUP](https://datahub.io/sridharsanta/haya-routing-2/docs/OLLAMA_DOCKER_SETUP)
