# Configuración fiscal local

| Campo | Contenido |
|---|---|
| Ámbito | Facturación local de Mi Consulta |
| Plataforma | aplicación web y APK |
| Última revisión | 12 de agosto de 2026 |
| Objetivo | Preparar y revisar los datos que la aplicación necesita para generar facturas locales. |

## Qué hace y qué no hace esta configuración

La configuración fiscal reúne los datos del emisor, de las clínicas a las que se factura, la regla de IVA e IRPF y la numeración anual. La aplicación guarda esta información en el dispositivo y la utiliza para preparar y registrar facturas locales.

Esta pantalla no sustituye la revisión de una asesoría. Mi Consulta no decide qué tratamiento fiscal corresponde a una actividad, qué porcentaje debe aplicarse ni qué datos debe conservar cada profesional. Si tienes dudas sobre IVA, exenciones, IRPF, numeración o conservación, confirma la configuración con tu asesoría antes de emitir.

La app no remite facturas ni registros a la AEAT desde este flujo. Una factura con estado local queda registrada en el dispositivo; descargarla o compartirla tampoco la envía automáticamente a ningún organismo.

## Abrir Facturación fiscal

1. Abre **Ajustes**.
2. En **Facturación**, selecciona **Facturación fiscal**.
3. Completa los bloques en el orden que te resulte más cómodo.
4. Guarda cada bloque y revisa el panel superior **Configuración lista** o **Aún no se puede emitir**.

Desde la pantalla de preparación de una factura también puedes abrir la configuración cuando falte algún requisito.

## 1. Completar tu identidad fiscal

El bloque **Tu identidad fiscal** contiene los datos fiscales de la persona o entidad que factura:

- **Nombre fiscal**.
- **NIF**.
- **Domicilio fiscal:** vía y número, código postal, localidad y provincia.
- **Correo y teléfono de contacto**, que son datos de contacto y no sustituyen a los datos fiscales obligatorios.

El nombre fiscal, el NIF y todos los campos del domicilio deben estar completos para que la configuración pueda quedar lista. Revisa la escritura antes de guardar, especialmente el NIF y el domicilio que aparecerán en el documento.

## 2. Añadir identidad profesional opcional

En **Identidad profesional** puedes guardar:

- número de colegiado;
- colegio profesional;
- la opción **Incluir identidad profesional en facturas nuevas**.

Estos datos son opcionales. Solo se incorporan a facturas nuevas si activas la opción de inclusión. No modifican facturas ya emitidas. Se guardan localmente y no se consulta ningún colegio profesional.

## 3. Añadir datos para cobrar

En **Datos para cobrar** puedes indicar una cuenta para el pago por transferencia bancaria:

- IBAN español válido;
- nombre del banco, opcional;
- observaciones para el pago, opcionales.

Activa **Incluir datos para cobrar en facturas nuevas** cuando quieras que aparezcan en las facturas posteriores. La aplicación valida el formato y los dígitos de control del IBAN, pero no comprueba la titularidad ni consulta el banco. No escribas datos sensibles en las observaciones.

## 4. Configurar las clínicas destinatarias

Cada clínica activa de **Ajustes > Clínicas** puede requerir un perfil fiscal para actuar como destinataria de la factura. En **Facturación fiscal**, selecciónala en **Clínicas destinatarias** y completa:

- **Razón social**.
- **NIF**.
- **Domicilio fiscal:** vía y número, código postal, localidad y provincia.

La clínica debe tener también configurado su porcentaje personal en la gestión de clínicas. Si aparece como **Pendiente**, complétalo desde [Gestionar clínicas](gestion-clinicas.md). Ese porcentaje se usa para calcular la parte personal de las líneas de factura; no es un tipo de IVA ni una retención.

Las clínicas activas sin perfil completo aparecen como **Pendiente** y generan avisos concretos en el panel de configuración. Las clínicas inactivas no se consideran destinatarios activos para nuevas facturas. La falta de datos de una clínica no impide preparar una factura para otra clínica que sí esté lista.

## 5. Definir la regla fiscal

El bloque **Cómo se calcula tu factura** contiene una regla local con estos datos:

### IVA

Indica una de las opciones que ofrece la pantalla:

- **A confirmar**: deja la emisión bloqueada.
- **Sí, lleva IVA**: completa el porcentaje que corresponda.
- **Exento**: completa la referencia legal de la exención.
- **No sujeto**: no se calcula IVA.

No elijas una opción por intuición. La aplicación puede calcular importes a partir de la opción guardada, pero no verifica que sea la correcta para tu situación.

### Retención IRPF

Indica si la clínica aplica retención:

- **A confirmar**: deja la emisión bloqueada.
- **Sí, se aplica**: completa el porcentaje de retención.
- **No se aplica**: no se descuenta retención.

Cuando se aplica, la retención se resta del total a cobrar según el porcentaje guardado. Confirma el porcentaje con tu asesoría.

### Vigencia y confirmación

Completa **Vigente desde** con la fecha que corresponda a la regla y marca la casilla de confirmación cuando hayas revisado el IVA y la retención aplicables a tu actividad.

La confirmación es una declaración de revisión por parte de la persona usuaria. No es una certificación de la aplicación ni de Mi Consulta. Mientras la regla esté pendiente de confirmar, no se pueden emitir facturas.

## 6. Preparar la numeración anual

El bloque **Numeración anual** permite guardar una serie para cada tipo de documento:

- **Facturas ordinarias**.
- **Facturas rectificativas**.

Para cada serie indica:

- **Año**.
- **Serie**, por ejemplo `2026` o `FAC`.
- **Próximo número**, que debe ser mayor que cero.

La pantalla muestra una vista previa con la serie y el próximo número. Solo puede existir una numeración del mismo tipo para cada año. La serie debe corresponder al año de la fecha de la factura. Para rectificar una factura necesitarás además una serie rectificativa configurada para el año correspondiente.

## Qué significa “Aún no se puede emitir”

La aplicación revisa localmente los requisitos antes de permitir la emisión. El panel enlaza cada pendiente con el bloque que debes revisar. Los motivos habituales son:

- falta el nombre fiscal, NIF o domicilio del emisor;
- falta un requisito fiscal común para la fecha de la factura;
- falta la razón social, NIF o domicilio de una clínica activa;
- una clínica activa no tiene porcentaje personal configurado;
- no hay una serie anual válida;
- el tratamiento de IVA sigue en **A confirmar** o no está confirmado;
- falta el tipo de IVA o la referencia de exención;
- la retención sigue en **A confirmar** o falta su porcentaje cuando se aplica.

Completa el dato indicado, pulsa **Guardar** y vuelve al panel. Que aparezca **Configuración lista** significa que los requisitos funcionales locales están completos; no significa que la configuración haya sido validada por la AEAT ni por una asesoría.

## Si aparece un error al guardar

Comprueba que:

1. No has dejado vacíos los campos obligatorios.
2. El porcentaje de IVA o IRPF no es negativo.
3. El próximo número de la serie es mayor que cero.
4. No estás intentando crear otra serie del mismo tipo para el mismo año.
5. La clínica que quieres facturar sigue activa y tiene su porcentaje configurado.

Si el problema continúa, abre una incidencia desde el [centro de soporte](../README.md) e indica el bloque afectado, el mensaje visible y los pasos que lo reproducen. No incluyas NIF, domicilios, datos de pacientes ni copias de seguridad.

## Datos locales y copias

Los datos fiscales forman parte de la información local de la aplicación. Antes de cambiar de dispositivo o restablecer la instalación, revisa las indicaciones de la sección [Datos y privacidad](../datos-y-privacidad/README.md) y conserva la copia en un lugar seguro. No compartas una copia con datos fiscales sin revisar su contenido y destinatario.

Para conocer el tratamiento general de la información local, consulta [Privacidad](../datos-y-privacidad/README.md).
