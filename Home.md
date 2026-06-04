Welcome to the pokedex-vue wiki!

# Pokédex Vue - Documentación del proyecto

Este proyecto consiste en una Pokédex interactiva desarrollada con Vue 3.

La aplicación consume datos de la PokeAPI y permite visualizar los 151 Pokémon originales. De cada Pokémon se muestra su número, nombre, imagen y tipos.

Además, la aplicación permite marcar Pokémon como favoritos, crear un equipo de hasta 6 Pokémon y aplicar filtros por tipo, favoritos y rango de número.

El proyecto también se ha preparado para despliegue utilizando Docker, NGINX, Docker Compose, Docker Hub, GitHub Actions y Dokploy.

---

## Objetivos del proyecto

Los objetivos principales del proyecto son:

- Crear una aplicación Vue dividida en componentes.
- Utilizar props para enviar información de padre a hijo.
- Utilizar emit para enviar información de hijo a padre.
- Consumir datos desde una API externa.
- Crear una imagen Docker de la aplicación.
- Servir la aplicación con NGINX.
- Utilizar Docker Compose para levantar el contenedor.
- Subir la imagen a Docker Hub.
- Automatizar la creación de la imagen con GitHub Actions.
- Desplegar la aplicación en Dokploy.
- Configurar un dominio público mediante proxy inverso.

---

## Tecnologías utilizadas

- Vue 3
- JavaScript
- HTML
- CSS
- PokeAPI
- Docker
- NGINX
- Docker Compose
- Docker Hub
- GitHub Actions
- Dokploy

---

## Enlaces importantes

- Repositorio GitHub: `adrigomezll/pokedex-vue`
- Imagen Docker Hub: `adrigomezll/pokedex-vue:latest`
- Aplicación desplegada: `http://pokedexvue-pokedexvue-ul0az3-473e50-51-83-192-177.sslip.io`

---

## Estructura de la documentación

Esta Wiki está dividida en las siguientes páginas:

- **Aplicación Vue**: explica la estructura y funcionamiento de la Pokédex.
- **Docker y NGINX**: explica el Dockerfile y la configuración `default.nginx`.
- **Docker Compose**: explica cómo levantar la aplicación en local.
- **GitHub Actions y Docker Hub**: explica la automatización y subida de la imagen.
- **Dokploy y Proxy Inverso**: explica el despliegue automático y el dominio público.
- **Evidencias**: lista las capturas y pruebas realizadas.