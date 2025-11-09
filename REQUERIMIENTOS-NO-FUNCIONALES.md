
---

## 1. Plataforma y Arquitectura

### RNF1
|Identificador|RNF-001|  
|------|------|  
|Nombre|Desarrollo en Spring Boot|  
|Descripción|El sistema debe desarrollarse en **Java** utilizando **Spring Boot** para la capa backend.|  
|Medición|Cumplimiento total si el proyecto compila y ejecuta bajo Spring Boot 3.x.|  

---

### RNF2
|Identificador|RNF-002|  
|------|------|  
|Nombre|Uso de base de datos MongoDB|  
|Descripción|El sistema debe emplear **MongoDB** como base de datos para almacenar la información. Las consultas y operaciones de escritura deben completarse en ≤ 1.5 segundos bajo carga normal.|  
|Medición|Tiempo de respuesta en consultas ≤ 1.5 segundos para datos básicos.|  

---

### RNF3
|Identificador|RNF-003|  
|------|------|  
|Nombre|Arquitectura MVC|  
|Descripción|El sistema debe seguir la **arquitectura MVC (Modelo-Vista-Controlador)** para mantener una separación clara entre la lógica de negocio, la presentación y los datos.|  
|Medición|Revisión estructural del código y organización de carpetas.|  

---

### RNF4
|Identificador|RNF-004|  
|------|------|  
|Nombre|Servicios RESTful|  
|Descripción|El backend debe exponer sus funcionalidades mediante **servicios RESTful**, permitiendo operaciones CRUD para la comunicación con el frontend.|  
|Medición|Disponibilidad del endpoint y respuesta HTTP 200 OK.|  

---

## 2. Seguridad

### RNF5
|Identificador|RNF-005|  
|------|------|  
|Nombre|Validación de credenciales y cifrado de contraseñas|  
|Descripción|El sistema debe contar con un inicio de sesión que valide las credenciales del usuario antes de acceder a opciones restringidas. Las contraseñas deben almacenarse mediante un algoritmo de hash seguro (bcrypt o SHA-256) y transmitirse a través de **HTTPS**.|  
|Medición|Validación correcta del usuario en ≤ 2 segundos.|  

---

### RNF6
|Identificador|RNF-006|  
|------|------|  
|Nombre|Validación de formularios|  
|Descripción|Los formularios deben validar que no existan campos vacíos o datos inválidos (como formato de correo o longitud mínima de contraseña) antes de enviarse.|  
|Medición|Porcentaje de errores de validación ≤ 5%.|  

---

## 3. Rendimiento

### RNF7
|Identificador|RNF-007|  
|------|------|  
|Nombre|Tiempo de respuesta del sistema|  
|Descripción|El sistema debe responder en menos de 2 segundos por solicitud bajo condiciones normales (hasta 50 usuarios concurrentes).|  
|Medición|Pruebas de carga utilizando herramientas como Postman o JMeter.|  

---

## 4. Usabilidad y Documentación

### RNF8
|Identificador|RNF-008|  
|------|------|  
|Nombre|Interfaz web intuitiva|  
|Descripción|El sistema debe presentar una interfaz web sencilla e intuitiva, permitiendo que un usuario sin experiencia técnica pueda utilizarla en menos de 5 minutos sin requerir capacitación previa.|  
|Medición|Prueba de usabilidad con un grupo de 2–3 usuarios nuevos.|  

---

### RNF9
|Identificador|RNF-009|  
|------|------|  
|Nombre|Mensajes de error claros|  
|Descripción|El sistema debe mostrar mensajes de error claros y comprensibles en caso de fallos o errores de validación.|  
|Medición|Revisión visual durante las pruebas funcionales.|  

---

### RNF10
|Identificador|RNF-010|  
|------|------|  
|Nombre|Documentación de endpoints|  
|Descripción|El sistema debe contar con documentación básica de sus endpoints utilizando **Swagger** o **Postman Collection**, detallando rutas, métodos y ejemplos de uso.|  
|Medición|Swagger disponible en `/swagger-ui` o documentación exportada en Postman Collection.|  

---
