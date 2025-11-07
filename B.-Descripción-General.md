# 2.1 Perspectiva del Producto
El Sistema de Gestión de Talleres y Seminarios se desarrollará como una aplicación web y móvil basada en arquitectura cliente-servidor. Permitirá la interacción simultánea de múltiples usuarios, gestionando toda la información en una base de datos centralizada. El sistema estará diseñado para ser escalable y adaptable a futuras necesidades académicas, como la integración con otros servicios institucionales (por ejemplo, sistemas de matrícula, correo institucional y biblioteca digital).

<img width="584" height="481" alt="image" src="https://github.com/user-attachments/assets/f8a3684e-d37f-434d-ad23-02c3ff1c073f" />

# 2.2 Funciones del Producto
- Registro, modificación y eliminación de talleres y seminarios.
- Inscripción automatizada de participantes con validación de cupos.
- Control de asistencia presencial mediante QR y virtual mediante conexión.
- Generación automática de certificados digitales.
- Administración de reportes estadísticos y financieros.
- Envío de notificaciones automáticas y recordatorios.
- Subida y descarga de materiales relacionados con los eventos.
- Gestión de usuarios con roles definidos (administrador, organizador, participante).
# 2.3 Clases y Características de los Usuarios
El sistema contempla tres clases principales de usuarios:
- **Administrador:** tiene acceso completo al sistema, puede crear y modificar eventos, gestionar usuarios, generar reportes y emitir certificados.
- **Organizador/Docente:** administra los talleres asignados, valida la asistencia y puede subir material académico.
- **Participante/Estudiante:** se inscribe a los talleres, consulta información, accede a materiales y descarga certificados.
<img width="603" height="484" alt="image" src="https://github.com/user-attachments/assets/135b95f8-4628-4822-a276-75acd2a66e7c" />

# 2.4 Entorno Operativo
El sistema funcionará en navegadores web modernos (Chrome, Edge, Firefox) y dispositivos móviles. La base de datos será MySQL y el desarrollo se realizará con tecnologías como PHP, Python o frameworks modernos. Toda la comunicación entre cliente y servidor se efectuará mediante HTTPS para garantizar la seguridad de la información.
# 2.5 Restricciones de Diseño e Implementación
El diseño debe cumplir con las políticas institucionales y la ley de protección de datos. El sistema deberá ofrecer disponibilidad 24/7, soporte multiplataforma y una interfaz accesible. El rendimiento debe ser óptimo incluso con múltiples usuarios conectados simultáneamente.
# 2.6 Documentación del Usuario
El sistema incluirá un manual de usuario digital, tutoriales y una guía técnica para el equipo de soporte. El objetivo es que cualquier persona pueda comprender fácilmente cómo utilizar cada módulo del sistema.
# 2.7 Supuestos y Dependencias
Se asume que todos los usuarios dispondrán de conexión a Internet y dispositivos actualizados. El correcto funcionamiento dependerá de los servidores institucionales y los servicios externos de correo electrónico y notificaciones.
