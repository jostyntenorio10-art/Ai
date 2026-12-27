# Seguridad en AUREN

La seguridad y la privacidad son importantes para un asistente que puede interactuar con servicios y funciones del dispositivo.

## Reportar una vulnerabilidad

No publiques vulnerabilidades explotables, credenciales, tokens ni datos personales en issues públicos. Utiliza la opción de reporte privado de vulnerabilidades de GitHub si está habilitada. Si no está disponible, contacta al mantenedor mediante un canal privado asociado al perfil del repositorio.

Incluye descripción, versión o commit afectado, pasos para reproducir, impacto potencial y evidencia mínima sin datos sensibles.

## Alcance de seguridad

Presta especial atención a:

- Manejo de claves API y tokens de servicios externos.
- Datos de correo y otra información personal.
- Permisos de micrófono y notificaciones.
- Servicio de accesibilidad y acciones ejecutadas en otras aplicaciones.
- Servicios en segundo plano y eventos del sistema.
- Dependencias y APK publicados.

## Buenas prácticas

- No subir secretos al repositorio.
- Revocar y rotar cualquier credencial expuesta.
- Solicitar el mínimo de permisos.
- Informar al usuario de las acciones sensibles.
- Evitar recopilar o transmitir datos innecesarios.

Los reportes deben identificar la versión de AUREN afectada y, cuando sea posible, el dispositivo y la versión Android. La política de soporte se definirá cuando exista una matriz de mantenimiento publicada.
