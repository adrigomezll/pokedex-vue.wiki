# Dokploy y Proxy Inverso

Este proyecto utiliza Dokploy para desplegar la aplicación Pokédex Vue en producción.

Dokploy permite conectar un repositorio de GitHub, construir la aplicación con Docker y desplegarla automáticamente cuando hay cambios en la rama principal.

---

## Objetivo

El objetivo es que la aplicación se despliegue automáticamente cada vez que se realice un cambio en la rama `main`.

También se configura un dominio público para acceder a la aplicación desde el navegador.

---

## Configuración en Dokploy

En Dokploy se creó una aplicación conectada al repositorio de GitHub.

Configuración utilizada:

```txt
Repositorio: adrigomezll/pokedex-vue
Rama: main
Build Type: Dockerfile
Docker File: Dockerfile
Docker Context Path: .