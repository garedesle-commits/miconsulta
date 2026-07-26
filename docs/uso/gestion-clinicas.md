# Gestionar clínicas

| Campo | Contenido |
|---|---|
| Ámbito | Alta, búsqueda, edición, activación y desactivación de clínicas. |
| Plataforma | Android y web/PWA. |
| Última revisión | 2026-07-26 |
| Objetivo | Mantener las clínicas disponibles para registrar actividad y calcular la parte personal. |

## Abrir la gestión de clínicas

1. Abre **Ajustes**.
2. Pulsa **Clínicas**.

La pantalla separa las clínicas **Activas** de las **Inactivas**. Si hay muchas, utiliza la búsqueda o el paginador.

## Añadir una clínica

1. Pulsa **Añadir clínica**.
2. Escribe el nombre de la clínica. Debe tener al menos dos caracteres.
3. Introduce **Mi factura (%)** si ya conoces el porcentaje que corresponde a tu parte.
4. Si todavía no lo has confirmado, deja el porcentaje vacío.
5. Pulsa **Guardar**.

La nueva clínica queda activa. El porcentaje, cuando se informa, debe estar entre 0 y 100. Puedes escribir decimales con punto o coma según el teclado del dispositivo.

### Qué significa el porcentaje

**Mi factura (%)** es el porcentaje que la aplicación utiliza para estimar tu parte a partir de la base de una clínica. No es un porcentaje de IVA, una retención ni una confirmación de obligaciones fiscales.

Si lo dejas vacío, la clínica aparece como **Pendiente de confirmar**. Completa el valor antes de interpretar **Mi factura** en Inicio o en los resúmenes y antes de realizar exportaciones detalladas que dependan de ese cálculo.

## Editar una clínica

1. Localiza la clínica con la búsqueda si es necesario.
2. Pulsa el icono de edición.
3. Cambia el nombre o el porcentaje.
4. Pulsa **Guardar**.

Editar no crea otra clínica ni cambia su referencia local. Si cambias el nombre, las pantallas y exportaciones posteriores mostrarán el nombre actualizado para esa referencia.

## Desactivar y reactivar

Desactivar sirve para retirar temporalmente una clínica del trabajo habitual sin borrar sus datos.

1. En **Activas**, pulsa la acción de visibilidad de la clínica.
2. La clínica pasa a **Inactivas**.
3. Para recuperarla, abre el panel **Inactivas** y pulsa la acción de activación.

Una clínica inactiva no se ofrece como opción activa para nuevos registros y deja de aparecer en los filtros que solo muestran clínicas activas. Las actividades históricas conservan su referencia local; desactivar no elimina esas actividades ni sus datos.

No existe una acción de borrado en esta pantalla. Si una clínica ya tiene actividad asociada, utiliza **Desactivar** para conservar el histórico.

## Buscar y resolver estados vacíos

- La búsqueda encuentra coincidencias en el nombre y no distingue mayúsculas ni acentos.
- Si aparece **No hay resultados**, limpia la búsqueda o prueba con otra parte del nombre.
- Si aparece **Aún no tienes clínicas**, crea la primera con **Añadir clínica**.
- Si una clínica no aparece entre las opciones de Registro, revisa el panel **Inactivas** y vuelve a activarla si corresponde.

## Privacidad y soporte

Los nombres de clínicas y sus porcentajes pueden ser información profesional o fiscal. No publiques nombres reales, capturas ni exportaciones en una Issue. Para soporte, usa nombres sintéticos y describe solo los pasos y el resultado observado.

La gestión de clínicas no sustituye la confirmación con tu asesoría de los porcentajes, impuestos o reglas de facturación aplicables a tu actividad.
