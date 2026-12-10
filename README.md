# Práctica MongoDB · Rastro

Diseño del modelo de datos y consultas en MongoDB para una aplicación de segunda mano (Rastro).

## Qué se practica

- Decidir qué datos van incrustados y cuáles referenciados (Parte A, en `respuestas.md`).
- Inserción, consultas y operaciones sobre colecciones con `mongosh` (Parte B).
- Predecir el resultado de una consulta antes de ejecutarla y contrastarlo.

## Estructura

| Archivo | Contenido |
|---|---|
| `rastro.js` | Ejercicios B2 a B7, listos para ejecutarse en `mongosh` |
| `carga_inicial.js` | Datos iniciales (B1) |
| `respuestas.md` | Razonamiento de la Parte A, predicciones y resultados de B4, y cuestiones teóricas |
| `docker-compose.yml` | Servicio de MongoDB para la práctica |
| `captura_b6_4.png` | Resultado del ejercicio B6.4 |

## Cómo ejecutarlo

Necesitas Docker.

```bash
docker compose up -d
docker exec -i mongodb-practica mongosh -u admin -p admin_dev_123 --authenticationDatabase admin < carga_inicial.js
docker exec -i mongodb-practica mongosh -u admin -p admin_dev_123 --authenticationDatabase admin < rastro.js
```

Las credenciales son solo de desarrollo local, para el contenedor de la práctica.

## Stack

MongoDB · mongosh · Docker Compose

## Relacionado

[`api-rastro`](https://github.com/pablofdevv/api-rastro) y [`rastro-web`](https://github.com/pablofdevv/rastro-web) desarrollan el mismo dominio como aplicación completa.
