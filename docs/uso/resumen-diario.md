# Resumen diario

| Campo | Contenido |
|---|---|
| Ámbito | Actividad agrupada por día y clínica. |
| Plataforma | Android y web/PWA. |
| Última revisión | 2026-07-26 |
| Objetivo | Revisar cómo se distribuyen la actividad y los importes en cada fecha. |

## Abrir el resumen

1. Abre **Resumen diario** desde la navegación principal.
2. Si estás en el resumen mensual, pulsa la pestaña **Diario**.
3. Selecciona **Desde** y **Hasta**.
4. Elige **Todas** o una clínica activa.

Al abrirlo, el periodo propuesto es el mes actual. El intervalo incluye las fechas seleccionadas.

## Cómo leer cada tarjeta

La aplicación muestra una tarjeta por combinación de fecha y clínica que tenga actividad válida. Cada tarjeta incluye:

- fecha y clínica;
- número de registros con paciente informado;
- **Facturación**: suma de importes;
- **Laboratorio**: suma de costes de laboratorio;
- **Base**: facturación menos laboratorio;
- **Mi factura**: estimación calculada con el porcentaje de la clínica.

El número mostrado como pacientes representa actividades con paciente informado, no personas únicas. Para conocer el significado de cada importe, consulta [Inicio y dashboard](inicio.md).

## Si no aparece una tarjeta

El mensaje **No hay actividad para estos filtros** significa que no hay registros válidos dentro del intervalo y clínica seleccionados. Comprueba:

1. que las fechas incluyan el día de la actividad;
2. que esté seleccionada la clínica correcta o **Todas**;
3. que el registro tenga un paciente informado;
4. que la actividad se haya guardado correctamente en [Registro](registro-de-actividad.md).

Los registros marcados como **No facturable** continúan formando parte del resumen diario porque siguen siendo actividad local.

## Diferencia con Inicio y el resumen mensual

- **Inicio** concentra los totales del periodo, una evolución de hasta siete fechas y una muestra de registros.
- **Resumen diario** muestra el detalle de cada fecha y clínica del intervalo.
- **Resumen mensual** condensa un mes y permite revisar el total y el detalle de cada clínica.

Todas las cifras se calculan localmente. No confundas **Mi factura** con una factura emitida ni con una liquidación fiscal.

## Privacidad

Una combinación de fecha, clínica, paciente e importe puede ser información profesional o relacionada con la salud. No publiques capturas ni exportaciones reales en una Issue. Usa datos ficticios al solicitar soporte.
