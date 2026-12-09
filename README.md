# Ollama en local

Despliegue de Ollama con Docker Compose. Requiere Docker y el complemento
Docker Compose. La configuración funciona con CPU y expone la API únicamente
en el equipo local, en `http://localhost:11434`.

## Inicio

Desde este directorio, inicia el servicio:

```sh
docker compose up -d
```

Descarga y ejecuta un modelo, por ejemplo:

```sh
docker compose exec ollama ollama run llama3.2
```

La primera ejecución descarga el modelo y puede tardar varios minutos.
También se puede consultar la API desde el equipo local:

```sh
curl http://localhost:11434/api/tags
```

## Parada

```sh
docker compose down
```

Los modelos permanecen guardados en el volumen Docker `ollama` después de
detener el servicio. Para eliminarlos junto con el volumen, ejecuta
`docker compose down -v`.
