# Práctica Docker - Dani Sanz

## Descripción

Dockerización de una aplicación web con MySQL, Backend (PHP) y Frontend (Vue.js) utilizando Docker Compose.

## Servicios Implementados

### 1. MySQL (mysql_contenidor)
- Imagen oficial: `mysql:8.0`
- Base de datos: `elementos`
- Volumen persistente: `mysql_data`
- Script de inicialización: `./mysql-init/init.sql`

### 2. Backend (backend_contenidor)
- Dockerfile con **multi-stage build** + **Alpine**
- PHP 8.2 con extensiones PDO y PDO_MySQL
- Utiliza **wait-for-it.sh** para esperar a MySQL
- Comando: `php -S 0.0.0.0:8000`

### 3. Frontend (frontend_contenidor)
- Dockerfile con **multi-stage build** + **Alpine**
- Node.js 18
- Comando: `npm run serve`
- Depende de backend

### 4. phpMyAdmin (adminMySQL_contenidor)
- Imagen oficial: `phpmyadmin/phpmyadmin`
- Para administrar la base de datos
- Depende de MySQL

## Cómo ejecutar

```bash
docker compose up --build
```

## Puertos

- Frontend: http://localhost:8080
- Backend: http://localhost:8000
- phpMyAdmin: http://localhost:8081
- MySQL: localhost:3306

## Capturas de Pantalla

### Docker PS - Contenedores ejecutándose
![Docker PS](image/img1.png)

### Backend funcionando
![Backend](image/img2.png)

### Frontend funcionando
![Frontend](image/img3.png)

### phpMyAdmin funcionando
![phpMyAdmin](image/img4.png)
