# Inicio y dashboard

| Campo | Contenido |
|---|---|
| Ámbito | Indicadores de Inicio, filtros, evolución diaria y actividad reciente. |
| Plataforma | Android y web/PWA. |
| Última revisión | 2026-07-26 |
| Objetivo | Interpretar las cifras del periodo seleccionado sin confundir actividad, facturación o factura personal. |

## Qué muestra Inicio

Inicio ofrece una vista resumida de los registros locales. Incluye:

- filtros de fechas y clínica;
- cinco indicadores del periodo;
- una evolución diaria de la facturación;
- hasta tres registros recientes del periodo;
- un acceso para crear un registro o ver toda la actividad.

Las cifras se calculan en el dispositivo a partir de los registros y la configuración local. Mi Consulta no envía estos datos a un servidor para generar el dashboard.

## Indicadores

| Indicador | Qué significa |
|---|---|
| **Pacientes** | Número de registros de actividad que tienen un paciente informado. No es un recuento de personas únicas: si una misma persona aparece en varias actividades, cada registro cuenta. |
| **Facturación** | Suma de los importes de las actividades incluidas en el periodo y clínica seleccionados. |
| **Laboratorio** | Suma de los costes de laboratorio registrados. Las actividades sin coste de laboratorio aportan cero. |
| **Base** | Facturación menos laboratorio. Es una cifra calculada para el flujo local de la aplicación. |
| **Mi factura** | Estimación de la parte personal: base multiplicada por el porcentaje configurado para cada clínica. No es una factura emitida ni asesoramiento fiscal. |

Los importes se muestran en euros y se redondean a dos decimales. Comprueba en **Ajustes** que el porcentaje de cada clínica esté configurado antes de utilizar **Mi factura** para tomar decisiones.

## Cambiar el periodo y la clínica

1. En **Desde**, selecciona el primer día que quieras consultar.
2. En **Hasta**, selecciona el último día.
3. Elige **Todas** para combinar las clínicas o selecciona una clínica concreta.

El intervalo incluye ambos días. Al abrir Inicio, el periodo propuesto es el mes actual. Si cambias de mes, las cifras, el gráfico y los registros recientes se recalculan con el nuevo periodo.

### Si no hay actividad

El gráfico muestra **Sin actividad en este periodo** cuando no hay registros que cumplan las fechas y la clínica seleccionadas. Revisa el intervalo y la clínica; después confirma que el registro tiene un paciente informado. Los registros sin paciente no participan en los indicadores ni en los resúmenes.

## Evolución diaria y últimos registros

La tarjeta **Evolución diaria** muestra hasta siete fechas con actividad dentro del periodo elegido, ordenadas de la más antigua a la más reciente. Sirve para observar la tendencia de facturación, no para sustituir el resumen diario ni mostrar todos los días sin actividad.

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
