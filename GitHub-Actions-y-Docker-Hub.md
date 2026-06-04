# GitHub Actions y Docker Hub

Este proyecto utiliza GitHub Actions para automatizar la creación de la imagen Docker y su subida a Docker Hub.

---

## Objetivo

El objetivo de esta parte es no tener que construir y subir la imagen Docker manualmente cada vez que se hacen cambios.

Cuando se realiza un `push` a la rama `main`, GitHub Actions ejecuta un workflow que:

1. Descarga el código del repositorio.
2. Construye la imagen Docker.
3. Inicia sesión en Docker Hub.
4. Sube la imagen a Docker Hub con la etiqueta `latest`.

---

## Docker Hub

Docker Hub se utiliza como registro de imágenes Docker.

La imagen del proyecto está publicada como:

```txt
adrigomezll/pokedex-vue:latest