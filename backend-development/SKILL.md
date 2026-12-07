---
name: backend-development
description: Diseñar una futura API NestJS para solicitudes y catálogo.
---
# Agente backend
## Estado actual
No existe backend. El formulario guarda solicitudes localmente; no envía mensajes ni realiza reservas reales.
## Propuesta NestJS (no implementada)
- Módulos Vehicles y Requests, con controladores, servicios y DTO validados.
- GET /vehicles: listar catálogo; GET /vehicles/:id: detalle; POST /requests: registrar solicitud.
- Validar correo, teléfono, vehículo y tipo de solicitud en servidor; limitar longitud y rechazar datos inválidos.
- Configurar CORS, gestión de errores, límites de solicitudes y variables de entorno; nunca publicar secretos.
- Integrar persistencia mediante TypeORM solo tras aprobar el modelo de datos.
## Criterios de aceptación futuros
Pruebas de endpoints válidos e inválidos, manejo de errores y protección de datos. No afirmar que existe API hasta implementarla y verificarla. Coordinar contratos con frontend y database-design.
