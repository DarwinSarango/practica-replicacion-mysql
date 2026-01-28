# Practica de Replicacion MySQL con Docker

Este proyecto establece un entorno de replicacion Maestro-Esclavo utilizando MySQL 8.0 y Docker Compose. La arquitectura consta de un nodo maestro y dos nodos esclavos.

## Estructura del Proyecto

- master/: Configuracion y persistencia para el nodo Maestro.
- slave1/: Configuracion y persistencia para el primer nodo Esclavo.
- slave2/: Configuracion y persistencia para el segundo nodo Esclavo.
- docker-compose.yml: Definicion de los servicios y red.

## Requisitos

- Docker
- Docker Compose

## Configuracion de los Nodos

### Maestro (Master)
- Puerto host: 3306
- ID de servidor: 1
- Base de datos principal: distribuida_db
- Registro binario habilitado para la base de datos especificada.

### Esclavo 1 (Slave 1)
- Puerto host: 3307
- ID de servidor: 2
- Modo de solo lectura habilitado.

### Esclavo 2 (Slave 2)
- Puerto host: 3308
- ID de servidor: 3
- Modo de solo lectura habilitado.

## Instrucciones de Uso

1. Levantar los contenedores:
   ```bash
   docker-compose up -d
   ```

2. Verificar el estado de los contenedores:
   ```bash
   docker-compose ps
   ```

3. Configuracion de la replicacion:
   Para que la replicacion funcione, se debe crear un usuario en el Maestro con permisos de replicacion y configurar cada Esclavo para que apunte al Maestro utilizando las coordenadas del log binario (File y Position).

## Notas
Las carpetas data/ estan incluidas en el .gitignore para evitar subir archivos de estado local al repositorio.
