# PRD — VoltaDrive Motors 6.0
## Visión y público
Landing académica de un concesionario conceptual de vehículos eléctricos reales. Público: personas interesadas en movilidad eléctrica. Objetivo: explorar modelos y simular solicitudes de cotización y prueba de manejo.
## Arquitectura
HTML5, CSS personalizado, JavaScript Vanilla, Google Fonts (Outfit y Manrope). index.html contiene navegación, hero, catálogo, tecnología, carga, nosotros, contacto y footer. css/styles.css define diseño responsive, azul #14263D, dorado #C4A574, blanco y gris perla. js/vehiculos.js contiene datos y enlaces de fotos; js/main.js gestiona interacciones.
## Requisitos funcionales
- Catálogo Porsche Taycan Turbo S, Tesla Model S Plaid, BMW i4 M50, Audi RS e-tron GT, Kia EV6 GT y Volvo EX30.
- Filtros combinables por tipo, precio COP y autonomía; restablecimiento. Precios desconocidos o USD se excluyen al activar filtro COP.
- Modal de detalles con fuentes y aclaraciones; cotización con selección del vehículo.
- Menú móvil, navegación por anclas, formulario validado y confirmación local.
## Datos
Cada vehículo tiene id, nombre, tipo, precio (COP o null), precioTexto, km, potencia, bateria, carga, velocidad, descripcion, fuente y nota. Solicitudes: nombre, correo, telefono, vehiculo, solicitud y fecha ISO; se guardan en localStorage bajo voltaSolicitudes. No hay backend, pagos ni envío real.
## Calidad y aceptación
Probar navegación, filtros, modal, teclado, formulario válido e inválido y pantallas móviles. WCAG AA es objetivo, no certificación. Fotografías externas y fuentes requieren internet; verificar correspondencia y permisos antes de publicación comercial. Precios y fichas incompletos deben quedar identificados.
