# Funciones y capacidades

Este documento recoge las capacidades identificadas en la configuración del proyecto. La presencia de permisos, dependencias o componentes es evidencia de integración prevista, pero no demuestra por sí sola que cada flujo funcione en todos los dispositivos.

## Capacidades identificadas

| Capacidad | Alcance documentado | Condiciones / límites |
|---|---|---|
| Reconocimiento de voz | Entrada de comandos mediante voz | Requiere permiso de micrófono y servicio de reconocimiento compatible |
| Gemini | Integración con el servicio de IA de Google | Requiere conectividad y credenciales/configuración válidas |
| Accesibilidad | Interacción asistida con elementos de la interfaz | El usuario debe habilitar el servicio; Android restringe determinadas acciones |
| Control del dispositivo | Acciones del sistema desde el asistente | Depende de la acción, permisos y restricciones de Android |
| Clima | Consulta meteorológica | Requiere conexión y proveedor/configuración disponible |
| Correo | Funciones relacionadas con correo electrónico | Requiere configurar la cuenta y proteger credenciales |
| Alarmas | Creación o acceso a alarmas | Depende de APIs y aplicaciones compatibles |
| Temporizadores | Gestión de temporizadores | Depende de la integración con el sistema o aplicaciones compatibles |
| Controles del sistema | Acceso a ajustes o acciones del dispositivo | Android puede exigir confirmación o intervención del usuario |

## Permisos y servicios relacionados

La configuración Android identificada contempla permisos y componentes relacionados con micrófono, Internet, estado de red, notificaciones, alarmas, accesibilidad, superposición de ventanas, calendario (si se utiliza), inicio tras reinicio y ejecución en primer plano.

La aplicación debe solicitar cada permiso cuando sea necesario y explicar su finalidad. No debe intentar conceder permisos especiales por sí misma.

## Estado de verificación

- **Identificada:** aparece en la configuración o descripción técnica disponible.
- **Verificada:** probada de extremo a extremo en una compilación y dispositivo documentados.
- **No confirmada:** no existe evidencia suficiente para afirmar que funciona.

Este documento no marca ninguna capacidad como verificada de extremo a extremo. Las pruebas deben registrar versión, dispositivo, versión Android y resultado.
