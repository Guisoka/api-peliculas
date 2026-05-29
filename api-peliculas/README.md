# API RESTful de Películas

## Instalación

1. Abre CMD en esta carpeta
2. Ejecuta: npm install
3. Ejecuta: npm run dev

## Endpoints

Todos los requests necesitan el header:
  x-api-key: mi-api-key-secreta-123

GET    http://localhost:3000/peliculas
GET    http://localhost:3000/peliculas/:id
POST   http://localhost:3000/peliculas
PUT    http://localhost:3000/peliculas/:id
DELETE http://localhost:3000/peliculas/:id

## Body JSON para POST / PUT

{
  "titulo": "Inception",
  "director": "Christopher Nolan",
  "anio": 2010,
  "genero": "Sci-Fi",
  "duracion": 148
}
