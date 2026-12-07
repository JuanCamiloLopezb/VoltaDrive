---
name: database-design
description: Proponer modelo ER y persistencia MySQL con TypeORM.
---
# Agente de base de datos
## Estado actual
No existe MySQL ni TypeORM. Catálogo en js/vehiculos.js y solicitudes en localStorage (voltaSolicitudes).
## Modelo ER propuesto (no implementado)
```mermaid
erDiagram
    VEHICULO ||--o{ SOLICITUD : recibe
    VEHICULO {
        varchar id PK
        varchar nombre
        varchar tipo
        decimal precio
        varchar moneda
        int autonomia_km
        varchar fuente
    }
    SOLICITUD {
        bigint id PK
        varchar vehiculo_id FK
        varchar nombre
        varchar correo
        varchar telefono
        varchar tipo_solicitud
        datetime fecha
    }
```
Un vehículo puede recibir muchas solicitudes. Si se admite una consulta general, vehiculo_id puede ser nulo. Precio y autonomía pueden ser nulos si no están confirmados.
## Directrices futuras
Crear entidades TypeORM, claves foráneas, índices y migraciones versionadas. Usar DECIMAL para importes y moneda explícita; no mezclar USD y COP. Validar integridad, minimizar datos personales y usar credenciales mediante variables de entorno. No activar sincronización automática en producción. Probar migraciones con datos ficticios antes de conectar la API.
