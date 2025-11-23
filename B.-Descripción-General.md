2. Descripción General
# 2.1 Perspectiva del Producto

El Sistema de Gestión de Talleres y Seminarios se desarrollará como una aplicación web y móvil, basada en arquitectura cliente-servidor. Permitirá la interacción simultánea de múltiples usuarios mediante una base de datos centralizada, garantizando consistencia y seguridad de la información. El sistema estará diseñado para ser escalable y adaptable a futuras necesidades académicas, como la integración con otros servicios institucionales (matrícula, correo institucional, biblioteca digital).

Diagrama de Contexto

<img width="832" height="606" alt="image" src="https://github.com/user-attachments/assets/4f313593-7f1f-40af-aab6-643607ba8199" />



# 2.2 Funciones del Producto

Gestión de talleres y seminarios (crear, modificar, eliminar).

Inscripción automatizada de participantes con validación de cupos.

Control de asistencia presencial mediante QR y virtual mediante conexión remota.

Generación automática de certificados digitales.

Administración de reportes estadísticos y financieros.

Envío de notificaciones y recordatorios automáticos.

Subida y descarga de materiales académicos relacionados con los eventos.

Gestión de usuarios con roles definidos (Administrador, Organizador/Docente, Participante/Estudiante).

# 2.3 Clases y Características de los Usuarios

Administrador: acceso completo, puede crear y modificar eventos, gestionar usuarios, generar reportes y emitir certificados.

Organizador/Docente: administra talleres asignados, valida asistencia y sube material académico.

Participante/Estudiante: se inscribe en talleres, consulta información, accede a materiales y descarga certificados.

# 2.4 Diagrama de Clases

<img width="613" height="609" alt="image" src="https://github.com/user-attachments/assets/dd13ba2f-0bad-4dca-b7e3-57a743190cdb" />


# 2.5 Entorno Operativo

Web: navegadores modernos (Chrome, Edge, Firefox).

Móvil: Android 10+ y iOS 13+ mediante aplicación nativa o híbrida.

Servidor: Linux con Apache/Nginx, MySQL como base de datos.

Lenguajes y frameworks: PHP 8.x con Laravel o Python 3.12 con Django.

Seguridad: comunicación mediante HTTPS y autenticación con roles.

# 2.6 Restricciones de Diseño e Implementación

Cumplimiento de políticas institucionales y leyes de protección de datos.

Disponibilidad 24/7 y soporte multiplataforma.

Interfaz accesible, rendimiento óptimo con múltiples usuarios simultáneos.

# 2.7 Documentación del Usuario

Manual de usuario digital.

Tutoriales paso a paso.

Guía técnica para el equipo de soporte.