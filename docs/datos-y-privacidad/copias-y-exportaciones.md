# Copias y exportaciones

| Campo | Contenido |
|---|---|
| Ámbito | Crear y restaurar copias locales, y exportar datos para consulta. |
| Plataforma | Android y web/PWA. |
| Última revisión | 2026-08-12 |
| Objetivo | Conservar los datos locales y elegir conscientemente qué archivo se genera y dónde se guarda. |

## Idea principal

Mi Consulta guarda sus datos en el dispositivo. No necesitas una cuenta para
crear una copia y la aplicación no envía automáticamente esa copia a un
servidor. Si el navegador elimina el almacenamiento local, se pierde el
dispositivo o se desinstala la aplicación, los datos que no estén guardados
fuera de ella pueden dejar de estar disponibles.

Una copia manual no sustituye a una política de conservación. Guarda las copias
que necesites en un destino protegido y comprueba de vez en cuando que puedes
abrir una copia de prueba.

Las copias incluyen las facturas locales y, cuando existe, la relación entre la
base calculada y la base ajustada. También pueden contener la identidad
profesional y los datos para cobrar guardados para facturas nuevas, incluido el
IBAN. Los PDF, Excel y CSV que guardes siguen siendo archivos externos y deben
custodiarse por separado.

## Qué acción necesitas

| Acción | Dónde está | Qué contiene | Para qué sirve |
|---|---|---|---|
| **Crear copia** | **Ajustes > Importar y exportar** | Datos necesarios para conservar y recuperar la instalación local, incluidos registros, clínicas, tratamientos y configuración local. | Recuperar datos o trasladarlos a otra instalación. |
| **Restaurar copia** | **Ajustes > Importar y exportar** | Lee un archivo JSON de copia y permite incorporarlo o reemplazar los datos locales. | Recuperar una instalación o combinar datos compatibles. |
| **Registros detallados** | **Ajustes > Importar y exportar > Exportar para consultar** | Registros y columnas calculadas para abrir en Excel o CSV. | Consultar, revisar o entregar un informe fuera de la aplicación. No sirve para restaurar. |
| **Resúmenes calculados** | **Ajustes > Importar y exportar > Exportar para consultar** | Totales diarios y mensuales. | Analizar resúmenes fuera de la aplicación. No es una copia. |
| **Preparar Excel** | **Registro > Preparar Excel** | Actividades pendientes de una clínica y periodo concretos. | Preparar el trabajo de una clínica. Consulta [Registro de actividad](../uso/registro-de-actividad.md). |
| **Guardar PDF** | Pantalla de la factura emitida | La representación PDF de esa factura. | Conservar o compartir un documento concreto. Consulta [Facturas y rectificaciones](../uso/facturas-y-rectificaciones.md). |

Un Excel, un CSV o un PDF es una exportación para consultar o compartir. No
contiene todo lo necesario para reconstruir la instalación y no debe usarse
como copia de seguridad.

## Crear una copia

Antes de restablecer datos, cambiar de dispositivo, desinstalar la aplicación o
realizar una actualización importante:

1. Abre **Ajustes > Importar y exportar**.
2. En **Copia de seguridad**, revisa el aviso sobre datos locales.
3. Pulsa **Crear copia cifrada** si quieres proteger el archivo con una
   passphrase, o **Crear JSON sin cifrar** si necesitas una copia legible por
   compatibilidad.
4. Lee la confirmación de privacidad y continúa solo si el destino es
   adecuado.
5. Guarda el archivo en un lugar que controles y conserva su nombre para poder
   identificarlo después.

La copia se prepara a partir de los datos que están en el dispositivo. No se
crea una cuenta, no se sube el archivo y no se genera una copia automática en
la nube.

La copia sin cifrar es un JSON legible: cualquiera que obtenga el archivo puede
leer su contenido. La copia cifrada es la opción recomendada para conservarla
fuera del dispositivo; protege el contenido con la passphrase que elijas.
Guárdala sin perder esa passphrase, porque la aplicación no puede recuperarla
por ti.

### Dónde termina el archivo

- En **Android**, la aplicación abre el selector del sistema, normalmente con
  una pantalla como **Guardar en…**. Elige una carpeta protegida y confirma el
  nombre.
- En **web/PWA**, el navegador inicia la descarga. El destino final depende de
  la configuración de descargas del navegador.

La aplicación no solicita permisos amplios de almacenamiento ni elige por ti
un servicio de nube. Si seleccionas una carpeta sincronizada, un correo, una
aplicación de mensajería o cualquier otro destino, ese servicio pasa a tratar
el archivo según sus propias reglas.

## Restaurar una copia

Restaurar siempre empieza con una revisión. La aplicación valida el archivo y
muestra una vista previa con su nombre y el número de registros, clínicas y
tratamientos antes de escribir datos locales.

1. Abre **Ajustes > Importar y exportar**.
2. En **Restaurar una copia**, pulsa **Elegir copia de seguridad**.
3. Selecciona el archivo JSON en el selector del sistema o del navegador.
4. Si la copia es cifrada, introduce su passphrase cuando la aplicación la
   solicite.
5. Revisa la vista previa y elige una de estas opciones:

   | Modo | Efecto |
   |---|---|
   | **Añadir nuevos** | No borra los registros locales. Incorpora los elementos de la copia cuyos identificadores aún no existen y omite los duplicados. La configuración general se toma de la copia. |
   | **Reemplazar** | Borra los datos locales incluidos en el alcance de la copia y restaura los datos del archivo. Requiere una confirmación explícita. |

6. Pulsa **Restaurar copia** y espera el resultado.

La validación se realiza antes de modificar la base local. Si el archivo no es
compatible, está incompleto, se ha dañado o cancelas la confirmación de
**Reemplazar**, la aplicación no debe ejecutar la restauración.

El modo **Reemplazar** es destructivo para los datos locales incluidos en la
copia. Antes de utilizarlo, crea otra copia de los datos actuales por si
necesitas volver atrás. La restauración no sustituye la revisión de que el
archivo elegido sea el correcto.

Las copias compatibles creadas anteriormente pueden seguir siendo importables.
No edites manualmente el JSON: un cambio aparentemente pequeño puede invalidar
la estructura o las referencias entre registros, clínicas y tratamientos.

### Elegir el archivo en Android

En Android, **Elegir copia de seguridad** abre el selector de documentos del
sistema. Busca la carpeta donde guardaste el archivo y selecciónalo. La
aplicación solo recibe el fichero que eliges para revisarlo.

Si cancelas el selector, vuelves atrás o no eliges un archivo, no se modifica
ningún dato. Si el teléfono vuelve a mostrar el bloqueo de la aplicación al
regresar del selector, desbloquéalo para continuar la revisión de la copia;
no se restaura nada hasta que la vista previa y la confirmación se completan.

## Exportar para consultar

### Registros detallados

1. Abre **Ajustes > Importar y exportar**.
2. En **Exportar para consultar**, selecciona **Libro Excel** o **CSV**.
3. En **Registros detallados**, pulsa **Descargar libro Excel** o **Descargar
   CSV**.
4. Lee el aviso de privacidad y elige el destino del archivo.

La exportación detallada puede incluir:

- número y fecha del registro;
- clínica, paciente y tratamiento;
- importe y laboratorio;
- base y mi factura calculadas;
- observaciones.

Para calcular **Mi factura**, las clínicas utilizadas por los registros deben
tener configurado su porcentaje personal. Si aparece un aviso sobre un
porcentaje pendiente, completa la configuración desde **Ajustes** y repite la
exportación.

En formato Excel se genera un libro con los registros. En formato CSV se
genera un archivo de registros. El nombre incluye la fecha de generación, pero
el archivo sigue conteniendo información que puede ser personal o profesional.

El Excel preparado desde **Registro** añade una fila **TOTAL** al final con la
suma de las actividades elegibles del filtro. No es una actividad adicional y
queda fuera del filtro del archivo.

### Resúmenes calculados

En la misma sección puedes descargar **Resúmenes calculados**. El Excel reúne
los resúmenes diario y mensual en hojas separadas. En CSV se generan dos
archivos, uno para cada resumen, y el selector de Android puede pedir un
destino para cada archivo.

Estos archivos son resultados calculados para consulta. No contienen el
conjunto de datos necesario para restaurar la aplicación.

## Privacidad y custodia

Los nombres de pacientes, tratamientos, observaciones, importes, facturas,
IBAN y configuración fiscal pueden ser información personal o profesional
sensible.

- No adjuntes copias JSON, Excel, CSV, PDF ni capturas identificables a una
  Issue pública.
- Para pedir ayuda, utiliza datos sintéticos y describe la plataforma, los
  pasos y el resultado observado.
- Protege las copias sin cifrar y las exportaciones con controles de acceso del
  dispositivo, la carpeta o el servicio donde las guardes.
- Una copia cifrada protege el archivo mientras permanece cifrado, pero los
  datos vuelven a ser legibles al restaurarlos o abrirlos con la passphrase.
- Para una vulnerabilidad, utiliza [`SECURITY.md`](../../SECURITY.md), nunca
  una Issue pública.

## Si algo falla

### La copia no se puede crear

Comprueba que hay espacio suficiente en el destino y vuelve a intentarlo. Si
cancelas el selector, no se considera guardada la copia; elige un destino y
confirma de nuevo.

### El archivo no es compatible

Confirma que has elegido una copia JSON de Mi Consulta y que no la has editado,
renombrado cambiando solo la extensión o truncado. Una exportación Excel/CSV y
un PDF no se pueden restaurar como copia.

### La restauración no cambia lo que esperabas

Revisa si elegiste **Añadir nuevos** o **Reemplazar**. En el primer modo se
omiten los elementos que ya estaban presentes; en el segundo se restauran los
datos del archivo después de la confirmación.

### La exportación no se descarga

Revisa la configuración de descargas del navegador o vuelve a elegir el
destino en Android. Si cancelaste el selector, la operación queda sin
completar. Para registros detallados, configura los porcentajes de las clínicas
utilizadas y vuelve a intentarlo.

### Faltan datos después de un cambio de dispositivo

La aplicación no puede recuperar datos que nunca se copiaron fuera del
dispositivo. Busca una copia válida, selecciónala desde **Restaurar una copia**
y revisa la vista previa antes de elegir el modo de restauración.

## Enlaces relacionados

- [Almacenamiento local y privacidad](README.md)
- [Registro de actividad](../uso/registro-de-actividad.md)
- [Facturas y rectificaciones](../uso/facturas-y-rectificaciones.md)
- [Solucionar problemas](../solucionar-problemas/README.md)
