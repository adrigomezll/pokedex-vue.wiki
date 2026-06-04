# Aplicación Vue

La aplicación principal del proyecto es una Pokédex interactiva creada con Vue 3.

La aplicación consume datos de la PokeAPI y muestra los 151 Pokémon originales. Además, permite marcar favoritos, crear un equipo Pokémon y filtrar los resultados.

---

## Componentes utilizados

La aplicación está dividida en varios componentes:

```txt
src/
├── App.vue
├── main.js
├── assets/
│   └── main.css
└── components/
    ├── Pokedex.vue
    ├── PokemonCarta.vue
    ├── PokemonEquipo.vue
    └── PokemonFiltros.vue