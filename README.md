# WorkNest Profesional (DT-WNP)

Proyecto desarrollado con arquitectura desacoplada:
- **Backend**: Spring Boot (Java 21, Maven, Spring Data JPA, Spring Security, Flyway, MySQL 8.0 / H2) en `backend/`
- **Frontend**: React + Vite (JavaScript) en `frontend/`
- **Especificaciones**: OpenSpec en `openspec/`

## Requisitos previos

- **Java 21** (o superior)
- **Node.js** (v20+ recomendado) y **npm**
- **MySQL 8.0** (para entorno de producción/desarrollo con MySQL; los tests y el arranque por defecto pueden usar H2 en memoria si no hay MySQL configurado)

## Cómo arrancar el proyecto desde un clon nuevo

### 1. Backend (Spring Boot)

```bash
cd backend
./mvnw spring-boot:run
```
*(En Windows PowerShell: `.\mvnw.cmd spring-boot:run`)*

### 2. Frontend (React + Vite)

```bash
cd frontend
npm install
npm run dev
```

## Cómo ejecutar las pruebas

### Backend

```bash
cd backend
./mvnw test
```
*(En Windows PowerShell: `.\mvnw.cmd test`)*

### Frontend

```bash
cd frontend
npm run build
```
