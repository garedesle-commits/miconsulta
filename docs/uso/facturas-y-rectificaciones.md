# Emitir y rectificar facturas locales

Última revisión: 12 de agosto de 2026.

Mi Consulta permite preparar y registrar facturas en el dispositivo. Este flujo es local: la aplicación no envía la factura a la Agencia Tributaria ni muestra una aceptación oficial de la AEAT. La persona que utiliza la aplicación debe revisar sus obligaciones y conservar los documentos según corresponda.

## Antes de empezar

Completa la [configuración fiscal local](configuracion-fiscal-local.md) antes de intentar emitir una factura. Deben estar disponibles los requisitos comunes y el perfil de la clínica elegida:

- los datos de la persona o entidad emisora;
- la clínica que figurará como destinataria;
- el tratamiento fiscal y la retención;
- la serie ordinaria del año de la factura.

La identidad profesional y los datos para cobrar son opcionales. Solo se incorporan a facturas nuevas si se activan en **Facturación fiscal**.

Si falta un requisito común o un dato de la clínica elegida, la pantalla informa del motivo concreto y ofrece abrir directamente el bloque correspondiente. Que otra clínica tenga datos pendientes no impide facturar una clínica que sí esté preparada.

## Emitir una factura ordinaria

1. Abre **Facturación** y entra en **Nueva factura**.
2. Selecciona una clínica y el período de trabajo. La aplicación muestra las actividades de esa clínica que todavía no están vinculadas a una factura y no se han marcado como no facturables. Solo podrás continuar si los requisitos comunes y los de esa clínica están completos.
3. Revisa las actividades incluidas. Puedes quitar actividades individuales o seleccionar todas las actividades elegibles del período.
4. Pulsa **Revisar factura**. Comprueba la destinataria, las líneas y los importes de base imponible, IVA, retención de IRPF y total a cobrar. Si necesitas usar otra base, puedes ajustarla antes de emitir.
5. Si los datos son correctos, pulsa **Emitir factura** y confirma la operación.

Mientras seleccionas y revisas las actividades estás preparando la operación. La factura no entra en el registro local ni consume numeración hasta que confirmas **Emitir factura**.

Al confirmar:

- se asigna el siguiente número disponible de la serie ordinaria correspondiente al año de la factura;
- las actividades seleccionadas quedan vinculadas a la factura;
- la información fiscal queda congelada en el registro emitido;
- la factura aparece en el registro local de este dispositivo.

La emisión se realiza en una operación local para evitar que quede una factura guardada sin su numeración o que una misma actividad se facture dos veces.

## Ajustar la base imponible antes de emitir

En la pantalla **Comprueba la factura**, la aplicación muestra la base calculada a partir de las actividades seleccionadas. Si necesitas aplicar otra base a esa factura ordinaria:

1. Pulsa **Ajustar base imponible**.
2. Introduce la base ajustada en euros, con un máximo de dos decimales.
3. Pulsa **Aplicar base** y revisa los importes recalculados.
4. Comprueba la base, el IVA, la retención de IRPF y el total a percibir antes de pulsar **Emitir factura**.

La factura conserva la base calculada y, cuando existe, la relación con la base ajustada. El ajuste recalcula IVA, IRPF y total, pero no modifica las actividades originales ni sus importes.

## Revisar una factura emitida

En **Facturación** puedes abrir una factura del registro local para consultar:

- identificador, fecha y tipo de factura;
- emisor y destinataria;
- conceptos e importes;
- el periodo de servicio mostrado por mes y año, o por un intervalo de meses y años;
- base imponible, IVA, retención y total;
- referencia de la factura corregida, si es rectificativa.

Si se activaron datos opcionales al emitir, la factura conserva una instantánea de la identidad profesional y de los datos para cobrar que aparecerán en la vista previa y el PDF. Cambiar posteriormente la configuración no modifica esa factura ya emitida.

La vista también identifica el documento como local y permite consultar su registro técnico mediante **Ver registro**. Ese registro técnico ayuda a identificar la factura en el dispositivo; no equivale a una validación o aceptación de la AEAT.

## Guardar el PDF

Desde el detalle de una factura emitida, pulsa **Guardar PDF**. La aplicación genera el documento bajo demanda y prepara un archivo con el identificador de la factura como nombre.

Si la factura tiene una base ajustada, antes de generar el archivo podrás elegir entre **Base calculada** y **Base ajustada**. La elección solo afecta a ese PDF: IVA, IRPF y total se recalculan según la base elegida, mientras la factura local conserva sus valores.

El PDF no se conserva automáticamente dentro de Mi Consulta. Guarda el archivo en una ubicación que controles y establece tu propia política de copias, acceso y conservación. Si necesitas enviarlo o compartirlo, hazlo después desde el sistema de archivos o la aplicación que utilices para custodiarlo.

Si la preparación o el guardado falla, inténtalo de nuevo y comprueba que el dispositivo permita guardar archivos y tenga espacio disponible.

## Corregir una factura con una rectificativa

Una factura ordinaria emitida no se edita ni se elimina. Si necesitas corregirla, abre su detalle y pulsa **Rectificar factura**.

La rectificativa:

- crea un nuevo documento con su propia numeración rectificativa;
- referencia el identificador de la factura original;
- solicita un motivo obligatorio;
- compensa completamente los importes de la factura original con importes de signo contrario;
- conserva la factura original sin modificarla;
- no vuelve a facturar directamente las actividades originales.

La serie rectificativa del año debe estar configurada antes de confirmar. Si falta, el detalle de la factura ofrece abrir la configuración para prepararla.

Al crearla debes elegir qué ocurre con las actividades de la factura original:

- **Solo rectificar y cerrar**: la rectificativa compensa la factura y las actividades permanecen cerradas para una nueva facturación.
- **Rectificar y volver a facturar**: la rectificativa compensa la factura y las actividades vuelven a quedar disponibles para corregirlas y emitir una nueva factura ordinaria.

La aplicación evita crear otra rectificativa para una factura ordinaria que ya tiene una rectificación registrada en el dispositivo.

## Qué hacer si no puedes emitir o rectificar

- **Falta configuración fiscal**: revisa los datos del emisor, la clínica, la regla fiscal y la serie del año.
- **No hay actividades pendientes**: cambia el período o revisa si las actividades ya están facturadas o se marcaron como no facturables.
- **La serie no corresponde al año o al tipo de documento**: configura una serie ordinaria o rectificativa para el año de la operación.
- **La factura original no está disponible para rectificar**: comprueba que siga registrada en este dispositivo y que sea una factura ordinaria emitida localmente.
- **No se puede guardar el PDF**: revisa el almacenamiento y los permisos del dispositivo, y vuelve a intentarlo.

## Responsabilidades y límites

Mi Consulta organiza y registra información localmente, pero no sustituye el criterio de una asesoría fiscal o jurídica. Revisa los datos antes de confirmar, conserva tus copias y verifica por separado cualquier requisito legal, contable o de comunicación que sea aplicable a tu actividad.
