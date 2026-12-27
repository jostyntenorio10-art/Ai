# Arquitectura Android

## Visión general

AUREN se plantea como una aplicación Android que coordina entrada por voz, procesamiento de solicitudes, integraciones externas y acciones del dispositivo. Esta descripción se limita a componentes identificados en la configuración disponible; no sustituye un diagrama derivado del código fuente completo.

## Componentes identificados

### Aplicación y presentación
La configuración de compilación disponible utiliza Android, Kotlin y Jetpack Compose. La actividad principal actúa como punto de entrada.

### Entrada y salida de voz
El permiso de micrófono y la consulta de servicios Android de reconocimiento y síntesis de voz indican integración con capacidades de voz del sistema. La disponibilidad depende del motor instalado y los permisos.

### Integración de IA
Se ha identificado una integración con Gemini. Las llamadas remotas requieren conectividad y gestión segura de credenciales. Las claves no deben almacenarse en el repositorio ni exponerse en logs.

### Accesibilidad
Un servicio Android de accesibilidad permite implementar interacciones con la interfaz cuando el usuario lo habilita. Android restringe su uso y exige transparencia.

### Servicios y eventos del sistema
La configuración contempla servicios relacionados con ejecución en primer plano, notificaciones y recepción de eventos de arranque. Están sujetos a políticas de segundo plano y permisos Android.

### Capacidades auxiliares
Clima, correo, alarmas, temporizadores y controles del sistema son integraciones identificadas. El detalle de clases, protocolos, proveedores y flujos internos debe documentarse a partir del código fuente de la versión.

## Flujo lógico de alto nivel

1. El usuario inicia una interacción por voz o mediante la interfaz.
2. AUREN obtiene la entrada y procesa la solicitud.
3. Cuando procede, consulta el servicio de IA o una integración específica.
4. Si la solicitud implica una acción del dispositivo, utiliza la API Android apropiada y respeta sus permisos.
5. La aplicación informa del resultado o de la necesidad de intervención.

Este flujo es conceptual y no afirma que todas las capacidades estén conectadas en todos los builds.

## Seguridad y privacidad

- Solicitar el mínimo de permisos necesario.
- No almacenar secretos en el código fuente ni en workflows.
- Proteger tokens y datos de correo.
- Explicar cuándo se envía información a servicios externos.
- Evitar registrar audio, mensajes, tokens o datos personales sin necesidad.
- Mantener las acciones de accesibilidad visibles y bajo control del usuario.

## Pendiente de completar con el código fuente

- Diagrama real de módulos y dependencias.
- Paquetes y clases responsables de cada función.
- Flujo de datos de voz y tratamiento de audio.
- Proveedores y endpoints de integraciones.
- Estrategia de almacenamiento y gestión de secretos.
- Matriz de compatibilidad Android.
- Pruebas automatizadas y resultados por versión.
