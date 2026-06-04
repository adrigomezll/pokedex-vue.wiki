# Docker Compose

Este proyecto utiliza Docker Compose para levantar la aplicación Pokédex Vue de forma sencilla.

Docker Compose permite definir la configuración del contenedor en un archivo YAML y ejecutar la aplicación con un solo comando.

---

## Objetivo

El objetivo de Docker Compose en este proyecto es evitar tener que escribir siempre el comando completo de `docker run`.

En vez de ejecutar manualmente:

```bash
docker run -d -p 8080:80 --name pokedex-vue-container pokedex-vue