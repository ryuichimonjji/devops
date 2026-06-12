Proyecto Semestral DevOps
Integrantes
Carlos Jara
Catalina Bizama
Descripción

El proyecto consiste en la contenedorización y despliegue automatizado de una solución basada en React y Spring Boot utilizando Docker, Docker Compose, GitHub Actions y AWS EC2.

Componentes
Frontend
React
Vite
Backend Ventas
Spring Boot
JPA
MySQL
Backend Despachos
Spring Boot
JPA
MySQL
Arquitectura

Frontend → API Ventas → MySQL

Frontend → API Despachos → MySQL

Docker
Construcción
docker compose build
Ejecución
docker compose up -d
Persistencia

Se implementó mediante Named Volumes Docker.

CI/CD

Se implementó utilizando GitHub Actions.