### 🗺️ ViajesJJ Backend
* Inicio
* Instalación y Arranque
* Arquitectura del Proyecto|Arquitectura
* Base de Datos
* Referencia de la API
* Autores y Licencia


# 🌍 ViajesJJ Backend

Bienvenido a la Wiki oficial de **viajesJJ-backend**, una API REST desarrollada en Node.js y Express que actúa como guía turística interactiva, permitiendo consultar información detallada de destinos internacionales y sus rutas temáticas recomendadas.

## 🎯 Objetivos del Proyecto
* Proporcionar datos clave sobre ciudades turísticas (población, idioma, moneda, clima y mejor época para viajar).
* Ofrecer rutas temáticas personalizadas por ciudad: **histórica, cultural, natural, gastronómica y comercial**.
* Permitir operaciones CRUD (Crear, Leer, Actualizar y Eliminar) sobre lugares y rutas.

## 🛠️ Herramientas usadas
* Entorno de ejecución
* Knex
* Base de Datos: SQLite3 

## 📚 Índice de Contenidos
1. Instalación y Arranque: Requisitos previos y cómo levantar el servidor en local.
2. Arquitectura del Proyecto: Organización de carpetas y capas del código.
3. Base de Datos Esquema relacional de las tablas lugares y rutas.
4. Referencia de la API: Documentación detallada de todos y ejemplos JSON.

# 🚀 Instalación y Arranque

Sigue estos pasos para ejecutar **viajesJJ-backend** en local.

## ⚙️ Pasos de Instalación

1. **Clonar el repositorio:**
   ```bash
   git clone <URL-DE-TU-REPOSITORIO>
   cd viajesJJ-backend
   ```

2. **Instalar las dependencias:**
   ```bash
   npm install
   ```

3. **Iniciar el servidor:**
   ```bash
   npm start
   ```
   *(Este comando ejecuta `node src/app.js`).*

4. **Verificar funcionamiento:**
   Verás en consola el mensaje:
   ```text
   Iniciando el backend en el puerto 8080
   ```
   La API estará disponible en `http://localhost:8080`.

# 🏗️ Arquitectura del Proyecto

El proyecto sigue una estructura modular por capas dentro del directorio `src/`, separando la configuración de datos, el enrutamiento, los controladores y la lógica de negocio.

## 📂 Estructura de Directorios

```text
viajesJJ-backend/
├── lugares.sql                     # Script de creación de tablas SQLite
├── package.json                    # Metadatos, scripts y dependencias
└── src/
    ├── app.js                      # Punto de entrada, configuración de Express y datos iniciales
    ├── configuration/
    │   └── database.js             # Instancia y conexión de Knex con SQLite3
    ├── route/
    │   └── cities.js               # Definición de rutas HTTP (Express Router)
    ├── controller/
    │   └── cities.js               # Controladores de petición/respuesta (req, res)
    └── serviece/
        └── cities.js               # Capa de servicios / consultas a base de datos
```

## 🔄 Flujo de Datos
1. **`src/app.js`**: Inicializa la aplicación Express, habilita `cors()` y `express.json()`, y levanta el servidor en el puerto `8080`. Actualmente sirve los datos iniciales en memoria (`lugares` y `rutas`).
2. **`src/route/cities.js`**: Define el enrutador (`citiesRouter`) mapeando los verbos HTTP (`GET`, `POST`, `DELETE`) hacia los controladores.
3. **`src/controller/cities.js`**: Recibe los parámetros (`req.params` / `req.body`), invoca la capa de servicio y devuelve los códigos de estado HTTP correspondientes (`200`, `201`, `204`).
4. **`src/configuration/database.js`**: Configura **Knex** apuntando al cliente `sqlite3` con `useNullAsDefault: true`.

