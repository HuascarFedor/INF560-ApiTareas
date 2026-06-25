# API Tareas

API REST construida con Laravel 13 para la gestión de tareas. Desarrollada como proyecto de clase para el curso INF560.

## Requisitos

- PHP >= 8.2
- Composer
- PostgreSQL
- Node.js y npm (para assets frontend)

## Instalación

### 1. Clonar el repositorio

```bash
git clone <url-del-repositorio>
cd api-tareas
```

### 2. Instalar dependencias

```bash
composer install
npm install
```

### 3. Configurar variables de entorno

```bash
cp .env.example .env
php artisan key:generate
```

Editar el archivo `.env` con los datos de conexión a la base de datos:

```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=api_tareas
DB_USERNAME=tu_usuario
DB_PASSWORD=tu_contraseña
```

### 4. Crear la base de datos

Crear la base de datos en PostgreSQL:

```sql
CREATE DATABASE api_tareas;
```

### 5. Ejecutar migraciones

```bash
php artisan migrate
```

Opcionalmente, poblar con datos de prueba:

```bash
php artisan db:seed
```

### 6. Iniciar el servidor

```bash
php artisan serve
```

La API estará disponible en `http://localhost:8000`.

## Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET` | `/api/tareas` | Listar todas las tareas |
| `POST` | `/api/tareas` | Crear una tarea |
| `GET` | `/api/tareas/{id}` | Obtener una tarea |
| `PUT/PATCH` | `/api/tareas/{id}` | Actualizar una tarea |
| `DELETE` | `/api/tareas/{id}` | Eliminar una tarea |

## Pruebas

Ejecutar el conjunto de pruebas con Pest:

```bash
php artisan test --compact
```

## Herramientas de desarrollo

Este proyecto incluye las siguientes herramientas para desarrollo:

- **Laravel Pint** — formateador de código PHP: `vendor/bin/pint`
- **Laravel Pail** — visor de logs en tiempo real: `php artisan pail`
- **Laravel Boost** — herramientas MCP para agentes IA
