# Inicio y dashboard

| Campo | Contenido |
|---|---|
| Ámbito | Indicadores de Inicio, filtros, evolución diaria y actividad reciente. |
| Plataforma | Android y web/PWA. |
| Última revisión | 2026-08-12 |
| Objetivo | Consultar la actividad por mes, año o periodo personalizado sin confundir los indicadores ni la factura personal. |

## Qué muestra Inicio

Inicio ofrece una vista resumida de los registros locales. Incluye:

- selector de **Mes actual**, **Año actual** o **Personalizado**;
- filtro de clínica;
- cinco indicadores del periodo;
- una evolución diaria o mensual según el periodo;
- un desglose anual por clínica cuando consultas **Año actual**;
- hasta tres registros recientes del periodo;
- un acceso para crear un registro o ver toda la actividad.

Las cifras se calculan en el dispositivo a partir de los registros y la configuración local. Mi Consulta no envía estos datos a un servidor para generar el dashboard.

## Indicadores

| Indicador | Qué significa |
|---|---|
| **Actividades** | Número de registros de actividad que tienen un paciente informado. No es un recuento de personas únicas: si una misma persona aparece en varias actividades, cada registro cuenta. |
| **Importe registrado** | Suma de los importes de las actividades incluidas en el periodo y clínica seleccionados. |
| **Laboratorio** | Suma de los costes de laboratorio registrados. Las actividades sin coste de laboratorio aportan cero. |
| **Base** | Facturación menos laboratorio. Es una cifra calculada para el flujo local de la aplicación. |
| **Mi factura** | Estimación de la parte personal: base multiplicada por el porcentaje configurado para cada clínica. No es una factura emitida ni asesoramiento fiscal. |

Los importes se muestran en euros y se redondean a dos decimales. Comprueba en **Ajustes** que el porcentaje de cada clínica esté configurado antes de utilizar **Mi factura** para tomar decisiones.

## Cambiar el periodo y la clínica

1. Elige **Mes actual** para consultar el mes en curso.
2. Elige **Año actual** para consultar del 1 de enero al 31 de diciembre y ver la evolución mensual.
3. Elige **Personalizado** si necesitas introducir **Desde** y **Hasta**.
4. Elige **Todas** para combinar las clínicas o selecciona una clínica concreta.

El intervalo personalizado incluye ambos días. Los periodos de hasta 31 días muestran una evolución diaria; los periodos más largos muestran una evolución mensual. Las cifras, el gráfico y los registros recientes se recalculan al cambiar el periodo o la clínica.

Cuando eliges una clínica, Inicio muestra también el porcentaje configurado para calcular **Mi factura**. Si una clínica con actividad no tiene porcentaje, aparece un aviso con un enlace para revisar sus datos fiscales.

### Si no hay actividad

El gráfico muestra **Sin actividad en este periodo** cuando no hay registros que cumplan las fechas y la clínica seleccionadas. Revisa el intervalo y la clínica; después confirma que el registro tiene un paciente informado. Los registros sin paciente no participan en los indicadores ni en los resúmenes.

## Evolución y desglose por clínica

La tarjeta de evolución muestra **Evolución diaria** o **Evolución mensual** según el periodo elegido. Cada punto representa el importe registrado y el número de actividades de ese día o mes. Pulsa una barra para consultar su periodo, importe y actividades.

Con **Año actual**, aparece **Desglose por clínica** con actividades, importe registrado, base, laboratorio y **Mi factura** de cada clínica que tenga actividad. El enlace **Ver resumen mensual** abre el detalle mensual.

## Últimos registros

La sección **Últimos registros** presenta una muestra de hasta tres actividades del mismo periodo y clínica. Pulsa **Ver todos** para abrir [Registro de actividad](registro-de-actividad.md) y buscar o filtrar el conjunto completo.

## Qué no cambia estas cifras

Marcar una actividad como **No facturable** no la borra y no la excluye automáticamente de Inicio, del resumen diario ni del resumen mensual. Ese estado afecta al trabajo pendiente de facturación y al Excel preparado desde Registro.

Del mismo modo, Inicio no es una bandeja de facturas emitidas ni una declaración fiscal. Para interpretar obligaciones de IVA, retenciones o conservación de documentos, consulta a tu asesoría.

## Relación con los otros resúmenes

- [Resumen diario](resumen-diario.md) desglosa la actividad por fecha y clínica.
- [Resumen mensual](resumen-mensual.md) agrupa un mes completo y ofrece el total y el detalle por clínica.

Los tres espacios usan los mismos registros y reglas de cálculo, pero presentan distinto nivel de detalle.

## Privacidad

Los indicadores pueden revelar información sobre la actividad profesional. No compartas capturas con nombres, tratamientos, importes o pacientes identificables. Para pedir ayuda, utiliza datos sintéticos y no adjuntes exportaciones reales.
