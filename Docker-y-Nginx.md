# Docker y NGINX

Este proyecto utiliza Docker y NGINX para preparar la aplicación Pokédex Vue para producción.

La aplicación Vue se compila y después se sirve mediante NGINX dentro de un contenedor Docker.

---

## Objetivo

El objetivo de usar Docker es crear una imagen que contenga todo lo necesario para ejecutar la aplicación.

La imagen final contiene:

- La aplicación Vue compilada.
- Un servidor NGINX.
- Una configuración personalizada de NGINX.

---

## Dockerfile

El proyecto incluye un archivo llamado `Dockerfile` en la raíz del proyecto.

Este archivo se encarga de construir la imagen Docker de la aplicación.

```dockerfile
FROM node:20-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

FROM nginx:alpine

COPY default.nginx /etc/nginx/conf.d/default.conf

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]