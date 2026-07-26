# Cambio de dispositivo y actualizaciones

| Campo | Contenido |
|---|---|
| Ámbito | Actualizar Mi Consulta, cambiar de teléfono y pasar entre instalaciones. |
| Plataforma | Android; incluye una nota para web/PWA. |
| Última revisión | 2026-07-26 |
| Objetivo | Evitar pérdidas de datos y distinguir una actualización compatible de una instalación no compatible. |

## Idea principal

Una actualización normal de Android conserva los datos locales cuando la nueva
APK pertenece a la misma aplicación y está firmada con el mismo certificado que
la instalación existente. Aun así, crea una copia antes de actualizar: la copia
es la vía de recuperación si la instalación falla o el dispositivo se pierde.

Una APK de pruebas o de una fuente no oficial puede estar firmada con otro
certificado. Android puede rechazarla como actualización; desinstalar para
forzar el cambio puede eliminar los datos locales. Para uso normal, instala
únicamente la APK release publicada en el canal oficial.

## Antes de actualizar

1. Abre **Ajustes > Importar y exportar**.
2. Pulsa **Crear copia cifrada** y guárdala en un destino que controles.
3. Conserva la passphrase por separado y no la adjuntes a una Issue.
4. Descarga la actualización únicamente desde el canal oficial.
5. Comprueba que el archivo corresponde a la edición release y que Android
   reconoce la aplicación instalada como la misma.
6. No desinstales la instalación actual para resolver un aviso de actualización
   sin haber comprobado que la copia se puede conservar y restaurar.

Consulta [Copias cifradas](../datos-y-privacidad/copias-cifradas.md) para crear
y comprobar la copia. La copia protege los datos que exportas, pero no sustituye
al bloqueo del teléfono ni protege una passphrase que compartas.

## Actualizar una APK release compatible

1. Cierra cualquier instalación o descarga duplicada de Mi Consulta.
2. Abre el APK release del canal oficial.
3. Si Android muestra **Actualizar**, revisa el nombre de la aplicación y
   confirma la instalación.
4. Espera a que termine sin borrar el almacenamiento de la aplicación.
5. Abre Mi Consulta y comprueba que aparecen el perfil, las actividades, las
   clínicas, los tratamientos y la configuración que esperabas.
6. Si utilizas PIN, verifica que el bloqueo sigue funcionando.
7. Comprueba también una copia o una exportación de prueba cuando la actualización
   afecte a esos recorridos.

La actualización no debe pedirte que empieces una instalación nueva. Si vuelve a
aparecer el onboarding o faltan datos, no borres la aplicación ni crees datos
reales nuevos: conserva la copia y consulta [Solucionar problemas](../solucionar-problemas/README.md).

## Cambiar a un dispositivo Android nuevo

### Preparar el dispositivo antiguo

1. Abre **Ajustes > Importar y exportar**.
2. Crea una **copia cifrada**. Usa una copia JSON sin cifrar solo cuando la
   compatibilidad con otra herramienta lo haga imprescindible.
3. Guarda el archivo fuera del dispositivo antiguo, en una ubicación protegida.
4. Comprueba que puedes localizar el archivo y que conservas la passphrase
   exacta.
5. Conserva también fuera de Mi Consulta los PDF, justificantes y otros
   documentos que no formen parte de la copia.

No envíes la copia por una Issue, no la publiques en un repositorio y no
compartas la passphrase en el mismo canal que el archivo.

### Preparar el dispositivo nuevo

1. Descarga e instala la edición release desde el canal oficial.
2. Completa la configuración inicial con información mínima o de prueba hasta
   poder entrar en la aplicación. No introduzcas datos reales antes de
   restaurar si no los necesitas.
3. Abre **Ajustes > Importar y exportar**.
4. En **Restaurar una copia**, pulsa **Elegir copia de seguridad**.
5. Selecciona el archivo de copia y escribe la passphrase si es una copia
   cifrada.
6. Revisa la vista previa antes de escribir datos en el dispositivo nuevo.
7. Si el dispositivo nuevo no contiene datos que quieras conservar, puedes usar
   **Reemplazar** después de revisar la advertencia. Si ya has creado datos que
   quieras mantener, crea una copia de esa instalación y decide entre
   **Añadir nuevos** o **Reemplazar** conociendo sus efectos.
8. Pulsa **Restaurar copia** y espera al resultado.
9. Comprueba actividades, clínicas, tratamientos, facturas locales y
   configuración. Vuelve a configurar el PIN si la copia restaurada no incluye
   el bloqueo que quieres usar.

La aplicación valida la copia y muestra una vista previa antes de modificar la
base local. Un PDF, Excel o CSV no sustituye a una copia de seguridad completa.
Consulta [Copias y exportaciones](../datos-y-privacidad/copias-y-exportaciones.md)
para conocer los modos de restauración y sus límites.

## Por qué Android puede rechazar una actualización

| Mensaje o situación | Causa probable | Acción segura |
|---|---|---|
| La aplicación no se puede actualizar | Certificado de firma distinto o paquete distinto. | No desinstales. Verifica que descargas la release oficial y conserva una copia antes de continuar. |
| La instalación sería una versión anterior | El archivo tiene un código de actualización inferior al ya instalado. | Busca la release oficial más reciente; no fuerces una degradación sobre datos de trabajo. |
| El archivo no se puede instalar | Descarga incompleta, archivo dañado o fuente no reconocida. | Elimina esa descarga, vuelve a obtenerla del canal oficial y comprueba los datos publicados. |
| Android ofrece instalar otra aplicación | El paquete no coincide con la instalación existente. | Cancela. Una instalación paralela no comparte los datos locales de Mi Consulta. |
| Tras actualizar aparece el inicio de configuración | La aplicación no está leyendo el almacenamiento esperado o se instaló como otra edición. | No introduzcas datos reales ni borres nada; conserva la copia y solicita ayuda con el modelo, canal y pasos realizados. |

No compartas claves de firma, archivos internos, PIN, passphrases ni copias para
diagnosticar una instalación. Para un fallo funcional utiliza el formulario de
bug con datos sintéticos; para una vulnerabilidad utiliza [`SECURITY.md`](../../SECURITY.md).

## Si Android pide desinstalar

Trata la desinstalación como una operación potencialmente destructiva. Puede
eliminar el almacenamiento local de la aplicación, incluidos registros,
configuración, facturas y PIN.

Antes de aceptarla:

- crea una copia cifrada desde la instalación que contiene los datos;
- verifica el destino y conserva la passphrase;
- guarda por separado los documentos que no estén incluidos en la copia;
- confirma que la APK nueva procede del canal oficial.

Si no existe una copia y Android no permite actualizar, detente antes de
desinstalar y solicita orientación. No hay sincronización remota automática ni
recuperación desde un servidor propio.

## Nota para web/PWA

Una actualización del navegador o de la PWA no debe confundirse con una copia.
No borres los datos del sitio, no uses navegación privada para trabajar con
datos que necesites conservar y crea una copia antes de limpiar el navegador,
cambiar de perfil o cambiar de dispositivo. Después, abre Mi Consulta en el
nuevo entorno y restaura la copia desde **Importar y exportar**.

## Enlaces relacionados

- [Instalación y primera configuración](instalacion-y-primera-configuracion.md)
- [Copias y exportaciones](../datos-y-privacidad/copias-y-exportaciones.md)
- [Copias cifradas](../datos-y-privacidad/copias-cifradas.md)
- [Solucionar problemas](../solucionar-problemas/README.md)
- [Notas públicas de versión](../versiones/README.md)
