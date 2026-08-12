# Diagnóstico y problemas conocidos

| Campo | Contenido |
|---|---|
| Ámbito | Diagnóstico de incidencias habituales de Mi Consulta. |
| Plataforma | Android y web/PWA. |
| Última revisión | 2026-08-12 |
| Objetivo | Resolver problemas repetibles con pasos seguros antes de abrir una Issue. |

## Antes de hacer cambios

Mi Consulta guarda la información de trabajo en el dispositivo. Por eso, antes de borrar la aplicación, borrar sus datos, limpiar el almacenamiento del navegador o elegir **Reemplazar** durante una restauración:

1. Abre **Ajustes > Copias de seguridad**.
2. Crea una copia, preferiblemente cifrada.
3. Comprueba que el archivo se ha guardado en un lugar que puedas volver a abrir.
4. No publiques la copia ni la passphrase en GitHub.

No uses datos reales de pacientes para intentar reproducir un problema. Para pedir ayuda, utiliza nombres, importes y fechas sintéticos.

## Diagnóstico rápido

| Síntoma | Causa probable | Acción segura |
|---|---|---|
| La descarga de la APK no comienza | El navegador bloquea la descarga o la página no terminó de cargar | Recarga la página oficial, comprueba la conexión y revisa las descargas del navegador. No busques una APK alternativa en una fuente que no reconozcas. |
| Android bloquea la instalación | El sistema necesita confirmar la fuente del archivo o no reconoce su origen | Instala únicamente la APK release del canal oficial. Concede permisos solo a la aplicación desde la que abriste ese archivo y solo si reconoces su procedencia. |
| Android rechaza una actualización | El paquete, la firma o el código de actualización no son compatibles | No desinstales todavía. Conserva una copia y consulta [cambio de dispositivo y actualizaciones](../primeros-pasos/cambio-de-dispositivo-y-actualizaciones.md). |
| La aplicación abre con una pantalla vacía o se queda cargando | Instalación incompleta, actualización pendiente o almacenamiento no disponible | Cierra y vuelve a abrir. Comprueba que tienes espacio libre y que estás usando el canal oficial. Si continúa, anota versión y plataforma para el bug. |
| Aparecen palabras como `lock`, `save` o iconos incorrectos | Recursos de la aplicación no cargados correctamente | Cierra y vuelve a abrir. Si ocurre después de una actualización, no borres los datos: conserva una copia y reporta el problema. |
| La aplicación vuelve al inicio de configuración | Se abrió otra instalación, otro perfil del navegador o se perdió el almacenamiento local | Comprueba el dispositivo, el perfil del navegador y la instalación utilizada. No completes una instalación nueva con datos reales ni borres la instalación anterior. |
| Faltan datos después de navegar o recargar | La pantalla todavía está cargando, se está usando otro dispositivo/perfil o el almacenamiento local no está disponible | Cierra y abre de nuevo. Comprueba que estás en la misma instalación. Si aparece una pantalla de recuperación de datos, pulsa **Reintentar**; la aplicación indica que los datos originales no se han eliminado. |
| El PIN bloquea la entrada | El bloqueo local está activo o el PIN introducido no coincide | Introduce el PIN configurado y revisa [PIN, privacidad y borrado local](../datos-y-privacidad/pin-privacidad-y-borrado-local.md). No publiques el PIN. |
| El dashboard muestra un aviso sobre una clínica | Falta el porcentaje personal de una clínica con actividad | Pulsa **Revisar datos fiscales**, completa el porcentaje de la clínica indicada y vuelve a Inicio. |
| No puedes preparar una factura para una clínica | Falta un requisito común o un dato fiscal de la clínica elegida | Revisa el motivo enlazado desde Facturación fiscal. Otra clínica puede estar lista aunque esta tenga datos pendientes. |

Si el problema puede provocar pérdida de datos, detente después de crear la copia y no continúes probando acciones destructivas.

## Copias y restauración

### La copia no se puede leer

Comprueba lo siguiente:

1. El archivo es la copia original y conserva su extensión `.json`.
2. Si es una copia cifrada, estás utilizando la passphrase exacta con la que se creó.
3. El archivo no se ha abierto y guardado con un editor, renombrado de forma incompleta ni truncado durante una transferencia.
4. Has elegido el archivo desde **Ajustes > Copias de seguridad** y esperas a que aparezca la vista previa.

Una copia que no supera la lectura o la validación no debe modificar los datos actuales. No elijas **Reemplazar** como forma de probar si el archivo es válido.

Consulta [copias y exportaciones](../datos-y-privacidad/copias-y-exportaciones.md) y [copias cifradas](../datos-y-privacidad/copias-cifradas.md) para conocer los pasos completos.

### La passphrase no funciona

La passphrase distingue mayúsculas, minúsculas, espacios y caracteres especiales. Prueba a escribirla de nuevo sin compartirla con nadie. No existe un canal de recuperación de la passphrase: si se ha perdido, la copia cifrada no puede restaurarse desde la aplicación.

Si conservas una copia JSON sin cifrar, puedes usarla como alternativa, teniendo en cuenta que quien obtenga ese archivo podrá leer su contenido.

### Android no muestra el selector de archivos

Para restaurar, pulsa **Elegir copia de seguridad** y espera el selector del sistema. Para guardar un JSON, Excel, CSV o PDF, pulsa la acción de guardado y elige el destino que ofrece Android.

Si el selector no aparece:

1. Cancela cualquier diálogo pendiente y vuelve a abrir la acción.
2. Comprueba que la aplicación está instalada desde el canal oficial.
3. Revisa que el dispositivo tenga espacio disponible y que el sistema no esté bloqueando el diálogo.
4. No concedas permisos de almacenamiento amplios ni instales aplicaciones auxiliares desconocidas.

Cancelar el selector no debe marcar la copia o la exportación como completada.

### La vista previa muestra menos información de la esperada

La vista previa resume actividades, clínicas y tratamientos detectados en el archivo. No restaures hasta confirmar que el archivo es el correcto. **Añadir nuevos** conserva los datos locales y omite duplicados; **Reemplazar** elimina los datos actuales antes de restaurar y requiere una confirmación.

Si una restauración termina con duplicados omitidos, es el resultado esperado del modo **Añadir nuevos**. Revisa la copia y el modo elegido antes de repetir la operación.

## Exportaciones y archivos

### El PDF, Excel o CSV no se guarda

La aplicación prepara el archivo en el dispositivo y tú eliges dónde guardarlo. Comprueba:

- que has elegido un destino en el selector del sistema;
- que el dispositivo tiene espacio libre;
- que no has cancelado el selector;
- que el archivo aparece en la carpeta elegida o en las descargas del navegador.

Si cancelas, vuelve a pulsar la acción y elige otro destino. Los PDF, Excel y CSV se guardan fuera de la aplicación; borrar los datos locales de Mi Consulta no elimina esos archivos externos.

En web, prueba con otro destino del navegador. En Android, el selector del sistema es el comportamiento esperado y no hace falta conceder permisos generales de almacenamiento.

### El Excel de una clínica no tiene filas

En **Registro**, **Preparar Excel** solo ofrece actividades pendientes de facturar del período y la clínica seleccionados. Revisa el rango de fechas, la clínica activa y si los registros ya fueron facturados o se marcaron como **No facturable**.

No compartas el archivo real para pedir ayuda. Si necesitas informar del problema, describe el número de filas con datos sintéticos.

## Facturación bloqueada

La facturación de Mi Consulta es local. La aplicación no remite facturas a AEAT ni sustituye la revisión de una asesoría.

Si **Emitir factura** aparece bloqueado o la pantalla indica que falta configuración:

1. Ve a **Ajustes > Facturación fiscal**.
2. Completa el nombre fiscal, NIF y domicilio del emisor.
3. Para cada clínica activa, completa razón social, NIF, domicilio y porcentaje correspondiente.
4. Configura una serie anual con su próximo número.
5. Define el tratamiento de IVA y la retención de IRPF que correspondan.
6. Confirma la regla fiscal antes de guardar.

Si tienes dudas sobre IVA, exención, IRPF o los datos de una clínica, consulta a tu asesoría. No inventes valores fiscales para desbloquear la pantalla.

Si no aparecen trabajos para facturar, revisa la clínica, el período seleccionado y que las actividades no estén ya facturadas o marcadas como no facturables. Si una factura ya fue emitida, no se edita ni se elimina; la corrección se realiza mediante una factura rectificativa cuando el flujo lo permita.

Si una clínica no está disponible para emitir, revisa el estado y el motivo concreto mostrado para esa clínica. Los requisitos comunes —por ejemplo, la regla fiscal o la numeración del año— afectan a todas las clínicas; los datos fiscales y el porcentaje pueden afectar solo a la clínica seleccionada.

Si la factura se ha emitido pero no puedes guardar el PDF, conserva el registro local y vuelve a intentar la exportación desde su detalle. El PDF se genera bajo demanda y no se guarda automáticamente dentro de la aplicación.

## Problemas conocidos y cambios por versión

Esta guía es general y no fija una versión de la aplicación. Los problemas que dependan de una versión concreta deben aparecer en [Versiones](../versiones/README.md), donde cada nota indicará la versión afectada, el estado —abierto, corregido o en seguimiento— y la acción recomendada.

Una corrección publicada no implica que debas borrar los datos locales. Antes de actualizar, crea una copia y sigue [cambio de dispositivo y actualizaciones](../primeros-pasos/cambio-de-dispositivo-y-actualizaciones.md).

## Cuándo abrir una Issue

Abre un bug solo después de consultar esta guía y comprobar que no existe una conversación similar. El formulario pedirá obligatoriamente:

- versión de la aplicación;
- dispositivo o plataforma;
- frecuencia del problema;
- pasos mínimos para reproducirlo;
- resultado esperado y resultado observado.

Describe el problema con datos sintéticos. No adjuntes copias JSON, archivos Excel/CSV/PDF reales, capturas identificables, nombres de pacientes, NIF, credenciales, tokens ni el PIN.

- [Reportar un bug](../../issues/new?template=bug_report.yml).
- [Proponer una mejora](../../issues/new?template=feature_request.yml).
- Para una posible vulnerabilidad, utiliza [`SECURITY.md`](../../SECURITY.md), nunca una Issue pública.

## Si la guía no resuelve el problema

Conserva la copia y registra el contexto sin información sensible: plataforma, versión, acción realizada, frecuencia, mensaje visible y si el problema también ocurre después de cerrar y abrir la aplicación. Esa información permite hacer un triaje útil sin pedir acceso a tus datos.
