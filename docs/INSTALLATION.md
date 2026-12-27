# Instalación y configuración

## Requisitos

- Dispositivo Android compatible con el nivel mínimo declarado por la compilación.
- Conexión a Internet para funciones que dependen de servicios remotos.
- Permisos concedidos por el usuario según las funciones que utilice.

La compatibilidad exacta debe confirmarse en las propiedades de la APK de cada release.

## Descargar

1. Abre [Releases](https://github.com/jostyntenorio10-art/Ai/releases).
2. Selecciona la versión que deseas instalar.
3. Descarga el APK adjunto.
4. Comprueba que pertenece a este repositorio y a la release esperada.
5. Instálalo siguiendo las indicaciones de Android.

La release **v0.3** es la versión publicada identificada en el repositorio. Consulta sus notas y artefactos antes de instalar.

## Primer inicio

1. Abre AUREN.
2. Revisa las explicaciones de permisos.
3. Concede únicamente los permisos necesarios.
4. Configura los servicios externos que la aplicación requiera.
5. Prueba las funciones básicas y comprueba los resultados.

## Permisos especiales

### Micrófono
Concede el permiso de grabación de audio para utilizar reconocimiento de voz.

### Accesibilidad
Si deseas utilizar acciones que dependan del servicio de accesibilidad, habilítalo manualmente en Ajustes de Android > Accesibilidad > Servicios instalados. La ruta puede variar según el fabricante. Revisa las capacidades solicitadas antes de activarlo.

### Notificaciones y segundo plano
Android puede solicitar permiso para mostrar notificaciones y aplicar restricciones de batería. El comportamiento varía por versión y fabricante.

### Internet y servicios externos
Gemini, clima y correo pueden necesitar conexión, credenciales o configuración adicional. No compartas claves API ni contraseñas en incidencias públicas.

## Solución de problemas

- **No reconoce la voz:** revisa el permiso de micrófono, el servicio de reconocimiento y la conexión.
- **Gemini no responde:** verifica conectividad y configuración de credenciales.
- **Accesibilidad no funciona:** confirma que el servicio esté habilitado y que Android permita la acción.
- **Clima o correo no cargan:** revisa conexión y configuración del proveedor.
- **Alarmas o temporizadores fallan:** comprueba restricciones de batería, notificaciones y la aplicación de reloj.

Al reportar un problema incluye versión de AUREN, modelo del dispositivo, versión Android, pasos para reproducirlo y registros sin datos personales.
