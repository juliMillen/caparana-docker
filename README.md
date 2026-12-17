# Caparana - Docker

Stack: Angular + Spring Boot + PostgreSQL, orquestado con Docker Compose.

# Estructura

- 'caparana-back': backend (submodulo)

- 'front-caparana': frontend (submodulo)

- 'docker-compose.yml': levanta db, back y front.

## Levantar el proyecto
```bash
git clone --recurse-submodules https://github.com/juliMillen/caparana-docker.git

cd caparana-docker

cp .env.example .env     # completar con valores reales

# Construir las imágenes y levantar los servicios en segundo plano (El parámetro -d permite ejecutar los contenedores en segundo plano. Su uso es opcional)
docker compose up --build -d

## Ver los logs de los servicios en tiempo real

docker compose logs -f 

# Detener los contenedores

docker compose down
```
# URLS
- Front: http://localhost:4200

- Back: http://localhost:8080

# NOTA

La base de datos arranca vacía. Los datos se cargan desde la app o importando un dump SQL.

El proyecto utiliza un volúmen persistente para PostgreSQL, por lo que los datos se conservan al detener los contenedores mediante docker compose down.
