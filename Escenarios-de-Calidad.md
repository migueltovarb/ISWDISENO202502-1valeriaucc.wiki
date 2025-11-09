Escenarios de Calidad del Sistema de Control de Acceso y Visitas
## Escenarios de Calidad del Sistema

| Nº | Atributo de calidad | Estímulo | Fuente | Ambiente | Respuesta esperada | Medida de éxito | Prioridad |
|----|----------------------|----------|---------|-----------|--------------------|-----------------|------------|
| 1 | Plataforma | Compilar y ejecutar el sistema | Desarrollador | Entorno de desarrollo | Proyecto ejecutado sin errores en Spring Boot 3.x | Cumplimiento total | Alta |
| 2 | Rendimiento | Realizar consulta a la base de datos | Usuario autenticado | Carga normal (≤10k registros) | Consulta completada sin error | ≤ 1.5 s | Alta |
| 3 | Arquitectura | Cargar componentes del sistema | Backend | Producción | Separación correcta entre vista, modelo y controlador | Estructura validada | Alta |
| 4 | Interoperabilidad | Consumir endpoint REST desde frontend | Aplicación cliente | Conexión estable | Respuesta HTTP 200 OK con datos esperados | 100% endpoints operativos | Alta |
| 5 | Seguridad | Usuario ingresa credenciales válidas | Usuario autenticado | Producción | Inicio de sesión exitoso con datos cifrados | Validación ≤ 2 s | Alta |
| 6 | Seguridad | Enviar formulario con campos vacíos o datos inválidos | Usuario | Producción | Sistema rechaza envío y muestra error claro | ≤ 5% errores no detectados | Media |
| 7 | Rendimiento | Usuario realiza múltiples solicitudes concurrentes (≤50) | Usuario autenticado | Carga media | Sistema responde a cada solicitud sin demora notable | Tiempo de respuesta ≤ 2 s | Alta |
| 8 | Usabilidad | Usuario sin experiencia accede a la aplicación | Usuario nuevo | Producción | Usuario navega y comprende funciones básicas sin ayuda | Uso efectivo en ≤ 5 min | Media |
| 9 | Usabilidad | Error durante proceso de registro o consulta | Sistema | Producción | Mensaje de error visible y comprensible | Claridad del mensaje validada | Media |
| 10 | Documentación | Consultar documentación de API | Desarrollador | Entorno de desarrollo | Swagger o Postman accesible con rutas y ejemplos | Documentación completa disponible | Alta |
