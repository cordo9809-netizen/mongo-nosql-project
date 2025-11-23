# Proyecto MongoDB NoSQL (Catálogo de Productos)
Descripción del Proyecto

Este proyecto implementa una base de datos NoSQL utilizando MongoDB para gestionar el catálogo de productos de un sistema e-commerce.
El objetivo es demostrar cómo diseñar colecciones, insertar datos en formato JSON y ejecutar consultas clave (básicas, filtros y agregaciones).

El modelo se basa en una estructura flexible y orientada a documentos, ideal para manejar productos con atributos variables, inventarios distribuidos y datos semiestructurados.

Estructura del Repositorio
/mongo-nosql-project
│
├── products.json                     # Datos JSON para cargar en MongoDB
├── mongo_dataset_queries.md          # Archivo con consultas CRUD y agregaciones
├── README.md                         # Este archivo

Colecciones Principales
1. products

Contiene el catálogo de productos.

Campos principales:

_id – Identificador del producto

name – Nombre del producto

brand – Marca

price – Precio

category_id – Relación con categorías

specifications – Atributos variables

stock – Inventario por bodegas

created_at – Fecha de creación

updated_at – Fecha de actualización

2. categories

Incluye categorías como:

Electrónica

Hogar

Deportes

3. users

Usuarios que pueden interactuar con productos y generar reseñas.

Archivo JSON del Proyecto

El archivo products.json contiene un ejemplo de documento de producto, listo para insertarse en MongoDB con:

mongoimport --db ecommerce --collection products --file products.json --jsonArray

Consultas Incluidas en el Proyecto

El archivo mongo_dataset_queries.md incluye todas las consultas solicitadas:

✔️ CRUD Básico

Insertar documentos

Consultar con find()

Actualizar con $set

Eliminar con deleteOne()

✔️ Filtros Avanzados

Filtrar por categoría

Precios mayores / entre rangos ($gt, $gte, $lte)

Operadores lógicos ($or)

Búsqueda en arreglos (inventarios por bodega)

✔️ Consultas de Agregación

Contar productos por categoría

Promedio de precios

Precio mínimo y máximo por marca

Suma total de inventario usando $unwind + $group

¿Qué se demuestra con este proyecto?

✔ Flexibilidad de MongoDB para manejar productos con atributos variables
✔ Manejo eficiente de datos semiestructurados
✔ Capacidades de consulta y análisis mediante pipelines de agregación
✔ Diseño limpio basado en documentos y referencias ligeras

Cómo Ejecutar Este Proyecto

Instalar MongoDB

Crear la base de datos:

use ecommerce


Importar los datos:

mongoimport --db ecommerce --collection products --file products.json --jsonArray


Ejecutar las consultas incluidas en el archivo mongo_dataset_queries.md

Licencia

Este proyecto es de uso educativo y libre para modificación o ampliación.
