# Registro de actividad

| Campo | Contenido |
|---|---|
| Ámbito | Alta, consulta, edición, eliminación y preparación de exportaciones desde Registro. |
| Plataforma | Android y web/PWA. |
| Última revisión | 2026-08-10 |
| Objetivo | Mantener la actividad organizada y encontrar cada registro sin introducir información innecesaria. |

## Antes de registrar

Configura al menos una clínica y un tratamiento desde **Ajustes**. El formulario de Registro solo permite seleccionar las clínicas y tratamientos disponibles para nuevos registros.

Los nombres de pacientes, tratamientos, observaciones e importes pueden constituir información profesional o revelar datos relacionados con la salud. Para probar la aplicación utiliza datos sintéticos y no compartas registros reales en GitHub ni por canales de soporte.

## Crear un registro

1. Abre **Registro** desde la navegación principal.
2. Pulsa **Añadir registro**.
3. Completa el formulario:

   | Campo | Uso y validación |
   |---|---|
   | Fecha | Obligatoria. Se propone la fecha actual, pero puedes elegir otra. |
   | Clínica | Obligatoria. Selecciona una clínica disponible. |
   | Paciente | Obligatorio. Escribe el nombre que necesites para identificar el registro localmente. |
   | Tratamiento | Obligatorio. Selecciona un tratamiento disponible. |
   | Importe | Numérico y no negativo. Se expresa en EUR. |
   | Laboratorio | Opcional; si se introduce, debe ser numérico y no negativo. Se expresa en EUR. |
   | Notas | Opcional. Puede contener información especialmente sensible. |

4. Pulsa **Guardar**.

### Resultado esperado

El diálogo se cierra y el nuevo registro aparece en la lista de actividad. La aplicación asigna su número de registro y actualiza los datos locales.

Si falta un campo obligatorio o hay un importe negativo, el formulario muestra el error y no guarda el registro. Corrige el campo y vuelve a pulsar **Guardar**.

## Buscar y filtrar

La pantalla muestra inicialmente la actividad del mes actual. Puedes combinar la búsqueda y el intervalo de fechas:

1. Escribe en **Buscar paciente o tratamiento** para buscar por paciente, tratamiento o notas.
2. Usa **Desde** y **Hasta** para limitar el periodo.
3. Si hay más de diez resultados, cambia de página con el paginador.
4. Para volver a ver todo el periodo, pulsa **Borrar fechas** y elimina el texto de búsqueda.

### Si no aparece un registro

- Amplía el intervalo: un registro de otro mes queda fuera del filtro inicial.
- Borra la búsqueda y revisa que el texto coincida con el paciente, tratamiento o nota guardados.
- Si aparece **No hay registros para estos filtros**, hay datos pero ninguno cumple los filtros actuales.
- Si aparece **Todavía no hay registros**, crea el primero con **Añadir registro**.
- Si el formulario no ofrece clínica o tratamiento, configúralos antes desde **Ajustes**.

## Editar un registro

1. Localiza el registro con la búsqueda o los filtros de fecha.
2. Pulsa el icono de edición de esa fila.
3. Modifica los campos necesarios.
4. Pulsa **Guardar**.

El registro conserva su identidad y vuelve a cargarse en la lista con los datos modificados. Si un tratamiento que ya no está disponible aparece en una edición histórica, la aplicación lo mantiene como opción para no perder la referencia del registro.

## Eliminar un registro

1. Localiza el registro.
2. Pulsa el icono de papelera.
3. Revisa el aviso de confirmación.
4. Pulsa **Eliminar** solo si estás seguro.

La eliminación es una acción irreversible desde la aplicación. Antes de borrar información que puedas necesitar, crea una copia local desde **Ajustes > Importar/Exportar**.

## Marcar como no facturable

Marcar una actividad como **No facturable** la excluye de los trabajos pendientes de factura; no la elimina ni modifica una factura existente.

1. En un registro que todavía no tenga factura asociada, pulsa la acción de bloqueo.
2. Revisa el aviso **¿Marcar como no facturable?**.
3. Introduce un motivo si quieres conservarlo como referencia local.
4. Pulsa **Sí, marcar como no facturable**.

La fila muestra **No facturable**. Para deshacerlo, pulsa la acción de restaurar de esa misma fila. Si el registro ya tiene una factura asociada, la aplicación no ofrece marcarlo como no facturable.

## Preparar un Excel para una clínica

El botón **Preparar Excel** está en la cabecera de Registro. Sirve para preparar una lista de trabajo por clínica y periodo, no para crear una copia de seguridad.

1. Ajusta **Desde** y **Hasta** al periodo que necesitas. Si no usas fechas, se considera todo el periodo.
2. Pulsa **Preparar Excel**.
3. Selecciona una clínica con actividades pendientes.
4. Comprueba el número de actividades mostrado.
5. Lee el aviso de privacidad y pulsa **Continuar**.
6. Elige dónde guardar el archivo cuando el dispositivo lo solicite.

El Excel preparado desde Registro incluye las columnas **N.**, **Fecha**, **Clínica**, **Paciente**, **Tratamiento** e **Importe**. Solo incorpora actividades de la clínica y periodo seleccionados que todavía no tienen factura asociada y no están marcadas como no facturables. No incluye laboratorio, base, mi factura ni notas.

Al final del archivo aparece una fila **TOTAL** con la suma numérica de los importes incluidos. Está redondeada a dos decimales, no representa una actividad adicional y queda fuera del filtro para permanecer visible.

El archivo sigue conteniendo nombres de pacientes, por lo que no es anónimo. Guárdalo en un destino protegido y no lo adjuntes a una Issue pública.

### Cuando no hay actividades para preparar

El selector muestra **No hay actividades pendientes de facturar en este periodo** cuando no existe ninguna actividad elegible. Revisa el intervalo de fechas, la clínica y si los registros ya tienen factura o están marcados como no facturables.

## Diferencia entre exportaciones

| Acción | Dónde está | Contenido | Para qué sirve |
|---|---|---|---|
| Excel preparado desde Registro | **Registro > Preparar Excel** | Actividades pendientes de una clínica y periodo; incluye paciente, tratamiento, importe y una fila **TOTAL**. | Revisar o preparar el trabajo de una clínica. |
| Exportación detallada | **Ajustes > Importar/Exportar > Exportar para consultar > Registros detallados** | Todos los registros; puede incluir fecha, clínica, paciente, tratamiento, importe, laboratorio, base, mi factura y observaciones. | Consultar los datos completos en Excel o CSV. |
| Copia de seguridad | **Ajustes > Importar/Exportar > Copia de seguridad** | Datos necesarios para conservar o restaurar la instalación. | Recuperar o trasladar los datos locales. No es un informe. |

La exportación detallada y la copia de seguridad muestran una confirmación de privacidad antes de guardar. Elige siempre un destino protegido y evita compartir estos archivos por canales no seguros.

## Si algo falla

### No se puede guardar

Revisa los mensajes del formulario: fecha, clínica, paciente y tratamiento son obligatorios; importe y laboratorio no pueden ser negativos. Si el error continúa, conserva los datos sintéticos utilizados y abre una Issue con los pasos para reproducirlo.

### El Excel no se descarga

Comprueba que aceptaste la confirmación de privacidad y que elegiste un destino en el selector del dispositivo. Si cancelas el selector, la aplicación no considera completada la exportación. En Android, si no aparece el selector **Guardar en…**, consulta [Solucionar problemas](../solucionar-problemas/README.md).

### La exportación detallada pide configurar un porcentaje

La exportación detallada necesita que las clínicas utilizadas por los registros tengan configurado su porcentaje de factura personal. Completa esa configuración desde **Ajustes** antes de volver a exportar.

## Privacidad y soporte

No incluyas nombres, tratamientos, observaciones, importes, capturas identificables, Excel, CSV, PDF ni copias JSON reales en una Issue. Si necesitas ayuda, sustituye los datos por valores sintéticos e indica únicamente la plataforma, los pasos y el resultado observado.

Para problemas de funcionamiento, consulta [Solucionar problemas](../solucionar-problemas/README.md). Para una vulnerabilidad, utiliza [`SECURITY.md`](../../SECURITY.md), nunca una Issue pública.
