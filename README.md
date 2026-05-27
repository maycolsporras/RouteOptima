# RouteOptima 🚚

Sistema de Gestión y Optimización Logística para Última Milla.

---

## Descripción

RouteOptima es un MicroSaaS B2B diseñado para optimizar operaciones de distribución de última milla en pequeños y medianos comercios locales como:

* E-commerce locales
* Pastelerías
* Distribuidores de barrio
* Negocios con entregas propias

La plataforma centraliza la gestión logística mediante:

* Dashboard administrativo web
* App móvil para repartidores
* Optimización híbrida de rutas
* Control de estados en tiempo real
* Mapas interactivos
* Firma digital de entregas

---

# Características Principales

## Ingesta Masiva de Pedidos (.CSV)

Carga y procesamiento asíncrono de órdenes mediante Solid Queue.

## Enrutamiento Híbrido

* Geocodificación automática con OpenStreetMap
* Secuenciación inicial por proximidad
* Reordenamiento manual Drag & Drop

## Dashboard Logístico

Visualización de rutas y entregas sobre mapas interactivos usando Leaflet.js.

## App Mobile para Repartidores

* Interfaz optimizada para exteriores
* Deep Linking con Waze y Google Maps
* Actualización de estados en tiempo real

## Control de Estados

* Entregado
* Fallido
* Motivos parametrizados de rechazo

## Firma Digital

Captura opcional de firma mediante HTML5 Canvas.

## Modelo SaaS

Simulación de suscripciones mensuales usando Stripe Test Mode.

---

# Tecnologías

## Backend

* Ruby on Rails 8
* PostgreSQL
* Solid Queue
* Devise
* Pundit

## Frontend

* React 18
* Inertia.js
* Tailwind CSS
* Vite

## Integraciones

* Leaflet.js
* OpenStreetMap
* Stripe API

---

# Git Flow

| Branch      | Uso                    |
| ----------- | ---------------------- |
| `main`      | Producción             |
| `develop`   | Integración            |
| `feature/*` | Nuevas funcionalidades |
| `fix/*`     | Corrección de errores  |
| `docs/*`    | Documentación          |

---

# Convención de Commits

```txt
[new] → Creación inicial de archivos, módulos o estructuras.
[feat] → Nueva funcionalidad
[fix] → Corrección de errores
[docs] → Cambios en documentación
[style] → Cambios de formato (sin alterar lógica)
[refactor] → Mejora interna del código
[test] → Pruebas
[chore] → Tareas de mantenimiento
```

---

# UX/UI

Prototipo diseñado en Visily:

https://app.visily.ai/projects/6af4c569-a146-44a5-acb8-dd0d9bc64c8d/boards/2620947

---

