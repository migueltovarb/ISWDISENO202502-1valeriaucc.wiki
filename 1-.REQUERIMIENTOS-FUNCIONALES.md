

---

## 1. Gestión de Usuarios

### RF1
|Identificador|RF-001|  
|------|------|  
|Nombre|Registro de postulante|  
|Descripción|El sistema debe permitir a los postulantes registrarse proporcionando al menos: nombre completo, correo electrónico, contraseña, número de teléfono y currículum en formato digital (PDF o DOCX).|  

---

### RF2
|Identificador|RF-002|  
|------|------|  
|Nombre|Registro de empresa|  
|Descripción|El sistema debe permitir a las empresas registrarse proporcionando: nombre de la empresa, sector de actividad, correo electrónico, contraseña, ubicación y datos de contacto.|  

---

### RF3
|Identificador|RF-003|  
|------|------|  
|Nombre|Validación de correos electrónicos|  
|Descripción|El sistema debe validar que los correos electrónicos no estén duplicados y tengan un formato válido antes de permitir el registro.|  

---

### RF4
|Identificador|RF-004|  
|------|------|  
|Nombre|Inicio de sesión de usuarios|  
|Descripción|El sistema debe permitir que los usuarios inicien sesión mediante correo y contraseña, validando las credenciales contra la base de datos.|  

---

### RF5
|Identificador|RF-005|  
|------|------|  
|Nombre|Actualización de datos personales|  
|Descripción|El sistema debe permitir a los usuarios actualizar sus datos personales en cualquier momento, manteniendo la integridad de la información en la base de datos.|  

---

### RF6
|Identificador|RF-006|  
|------|------|  
|Nombre|Eliminación de cuenta|  
|Descripción|El sistema debe permitir a los usuarios eliminar su cuenta, previo mensaje de confirmación, garantizando la eliminación segura de sus datos personales.|  

---

### RF7
|Identificador|RF-007|  
|------|------|  
|Nombre|Gestión de roles de usuario|  
|Descripción|El sistema debe distinguir entre roles con permisos específicos: <br>• **Postulante:** puede buscar, visualizar y postularse a ofertas. <br>• **Empresa:** puede publicar, editar y gestionar sus ofertas, además de visualizar postulaciones recibidas. <br>• **Administrador:** supervisa usuarios, empresas y contenido del sistema.|  

---

## 2. Gestión de Ofertas de Trabajo

### RF8
|Identificador|RF-008|  
|------|------|  
|Nombre|Creación de ofertas de empleo|  
|Descripción|El sistema debe permitir a las empresas crear ofertas de empleo con los siguientes campos: título, descripción, requisitos, ubicación, modalidad (remoto/presencial), rango salarial y fecha de publicación. Antes de publicarlas, el sistema debe validar que los campos obligatorios estén completos y deberá ofrecer la opción de guardar la oferta como borrador.|  

---

### RF9
|Identificador|RF-009|  
|------|------|  
|Nombre|Modificación o eliminación de ofertas|  
|Descripción|El sistema debe permitir a las empresas modificar o eliminar ofertas previamente publicadas, garantizando que los cambios se reflejen de inmediato en la plataforma.|  

---

### RF10
|Identificador|RF-010|  
|------|------|  
|Nombre|Visualización y búsqueda de ofertas|  
|Descripción|El sistema debe permitir a los postulantes visualizar y buscar ofertas de empleo mediante filtros como título, empresa, ubicación o modalidad.|  

---

### RF11
|Identificador|RF-011|  
|------|------|  
|Nombre|Detalle de oferta|  
|Descripción|El sistema debe mostrar a los postulantes el detalle completo de la oferta seleccionada, incluyendo descripción, requisitos, ubicación, modalidad, rango salarial y datos de la empresa.|  

---

## 3. Gestión de Postulaciones

### RF12
|Identificador|RF-012|  
|------|------|  
|Nombre|Postulación a ofertas|  
|Descripción|El sistema debe permitir a los postulantes postularse a una oferta de trabajo con un solo clic, registrando automáticamente su perfil, currículum y la fecha/hora de postulación en la base de datos.|  

---

### RF13
|Identificador|RF-013|  
|------|------|  
|Nombre|Control de postulaciones duplicadas|  
|Descripción|El sistema debe garantizar que un postulante solo pueda postularse una vez a cada oferta.|  

---

### RF14
|Identificador|RF-014|  
|------|------|  
|Nombre|Visualización de postulaciones por empresa|  
|Descripción|El sistema debe permitir a las empresas visualizar las postulaciones recibidas en cada oferta, acceder al perfil del postulante y descargar su currículum.|  

---

### RF15
|Identificador|RF-015|  
|------|------|  
|Nombre|Historial de postulaciones|  
|Descripción|El sistema debe permitir a los postulantes visualizar el historial completo de todas sus postulaciones realizadas.|  

---

## 4. Administración del Sistema

### RF16
|Identificador|RF-016|  
|------|------|  
|Nombre|Gestión de cuentas de usuarios|  
|Descripción|El sistema debe permitir al administrador visualizar, activar, desactivar o eliminar cuentas de usuarios y empresas.|  

---

### RF17
|Identificador|RF-017|  
|------|------|  
|Nombre|Supervisión de ofertas|  
|Descripción|El sistema debe permitir al administrador supervisar las ofertas publicadas y eliminarlas en caso de incumplimiento de políticas o condiciones de uso.|  

---

### RF18
|Identificador|RF-018|  
|------|------|  
|Nombre|Generación de reportes administrativos|  
|Descripción|El sistema debe generar reportes básicos para el administrador, incluyendo: <br>• Número total de usuarios registrados. <br>• Número total de ofertas activas. <br>• Número total de postulaciones realizadas. <br>Los reportes podrán visualizarse en la interfaz o exportarse en formato PDF.|  
