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
