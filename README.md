# Desafío 1 - Introducción a Bases de Datos

**Desafío Latam** · Estudiante: Camilo Sánchez

Video: [Ver en YouTube](https://youtu.be/DAFXdpnfuPc)

## Descripción

Primer desafío de la unidad de SQL, desarrollado en PostgreSQL desde SQL Shell (psql). Se crea una base de datos con una tabla de clientes y se realizan consultas ordenando y filtrando por prioridad.

## Requerimientos

1. Crear la base de datos `desafio-Camilo-Sanchez-111`
2. Ingresar a la base de datos con `\c`
3. Crear la tabla `clientes` (email, nombre, telefono, empresa, prioridad)
4. Insertar 10 clientes con prioridades del 1 al 10
5. Seleccionar los 3 clientes con mayor prioridad (`ORDER BY ... DESC LIMIT 3`)
6. Seleccionar los clientes con prioridad mayor a 5 (`WHERE prioridad > 5`)

## Archivos

- `desafio-Camilo-Sanchez-111.sql`: script del desafío, comentado paso a paso.
- `actividad1.sql`: actividad de práctica de la guía de estudio N.º 1.

## Cómo ejecutarlo

Desde SQL Shell (psql), después de ingresar con el usuario `postgres`, pegar las instrucciones del archivo en orden.

Hecho con PostgreSQL 18 en Windows.
