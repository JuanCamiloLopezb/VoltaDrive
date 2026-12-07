# Decisiones arquitectónicas
Registro retrospectivo del estado del código; no implica actas históricas.
| ID | Decisión vigente | Motivo y consecuencia |
|---|---|---|
| ADR-01 | HTML, CSS y JS sin framework | Ejecución estática sencilla; React y Tailwind no son dependencias actuales. |
| ADR-02 | Separar estructura, estilos, catálogo y lógica | Facilita mantenimiento sin regenerar toda la página. |
| ADR-03 | LocalStorage para solicitudes | Demostración sin servidor; datos limitados al navegador, no envío real. |
| ADR-04 | Fotografías externas con SVG de respaldo | Aprovecha recursos seleccionados; requiere verificar permisos y correspondencia. |
| ADR-05 | Azul medianoche, dorado, Outfit y Manrope | Identidad premium uniforme. |
| ADR-06 | Precios desconocidos como consulta | Evita inventar datos; filtro COP excluye precios USD o desconocidos. |
| ADR-07 | Hosting estático previsto | GitHub Pages es una opción; publicación no confirmada. |
## Propuestas no implementadas
React, NestJS y MySQL/TypeORM requieren aprobación y migración explícita. No son requisitos de ejecución actuales.
