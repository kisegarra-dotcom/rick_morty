# Aplicación Móvil - Rick & Morty API

Aplicación móvil desarrollada con **Angular** e **Ionic** que consume datos de una API REST pública para listar y visualizar el detalle de personajes.

## API Utilizada
* **Nombre:** The Rick and Morty API
* **URL:** https://rickandmortyapi.com/api
* **Descripción:** Permite consultar información paginada y filtrada sobre personajes, ubicaciones y episodios de la serie.

## Arquitectura del Proyecto
* `src/app/models/` — Interfaces TypeScript para el tipado de las respuestas de la API.
* `src/app/services/` — Servicios HTTP encargados de realizar las peticiones `GET` a la API.
* `src/app/pages/` — Vistas de navegación (listado general de personajes con buscador y vista de detalle).

## Requisitos Previos
* [Node.js](https://nodejs.org/) instalado
* Ionic CLI instalado globalmente (`npm install -g @ionic/cli`)

## Cómo ejecutar el proyecto
1. Clonar el repositorio:
   ```bash
   git clone [https://github.com/kisegarra-dotcom/rick_morty.git](https://github.com/kisegarra-dotcom/rick_morty.git)