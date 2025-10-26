# Lab 5 - Oracle Database Scripts

Laboratorio 5 de Sistemas de Bases de Datos II - Scripts PL/SQL para Oracle Database 11g

## Contenido

- **pag19.md**: Creación de tablas, secuencias, índices e inserción de datos con cursor para procesamiento
- **pag20.md**: Procesamiento de estudiantes de Historia usando cursor con LOOP y EXIT WHEN
- **pag21.md**: Procesamiento de estudiantes de Historia usando cursor con WHILE LOOP y %ROWTYPE
- **pag22.md**: Scripts adicionales del laboratorio

## Descripción

Este laboratorio incluye ejemplos de:
- Creación de tablas con claves primarias y foráneas
- Uso de secuencias (SEQUENCES)
- Creación de índices
- Cursores explícitos en PL/SQL
- Manejo de registros con %ROWTYPE
- Operaciones INSERT con datos del cursor
- Manejo de excepciones

## Requisitos

- Oracle Database 11g o superior
- SQL*Plus o SQL Developer
- Permisos para crear tablas, secuencias e índices

## Uso

Ejecuta los scripts en orden:

```sql
-- 1. Primero ejecutar pag19.md para crear la estructura
@pag19.md

-- 2. Luego puedes ejecutar pag20.md o pag21.md (son alternativas)
@pag20.md
-- o
@pag21.md
```

## Autor

Anibal
Laboratorio de Sistemas de Bases de Datos II - UTP
