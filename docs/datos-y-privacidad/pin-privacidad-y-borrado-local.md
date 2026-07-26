# PIN, privacidad y borrado local

| Campo | Contenido |
|---|---|
| Ámbito | Bloqueo con PIN, aviso de privacidad y restablecimiento de los datos locales. |
| Plataforma | Android y web/PWA. |
| Última revisión | 2026-07-26 |
| Objetivo | Proteger el acceso casual y entender qué se conserva o elimina antes de una acción destructiva. |

## Idea principal

El PIN es un bloqueo de acceso dentro de Mi Consulta. Sirve para dificultar que
otra persona abra la aplicación en un dispositivo que ya está desbloqueado,
pero no es un cifrado de la base local, no sustituye el bloqueo del teléfono y
no impide capturas de pantalla.

El borrado local es una acción diferente y permanente para esa instalación:
elimina los datos guardados por Mi Consulta en el dispositivo y devuelve la
aplicación al inicio. Antes de usarlo, conserva fuera de la aplicación las
copias y documentos que necesites.

## Activar el PIN

1. Abre **Ajustes > Privacidad**.
2. Activa **Usar PIN**.
3. Introduce un PIN numérico de 4 a 6 cifras.
4. Repítelo para confirmar.
5. Elige cuándo bloquear la aplicación: **1 min**, **5 min** o **15 min**.
6. Pulsa **Guardar PIN**.

El PIN se solicita al volver a abrir Mi Consulta después de salir de la
aplicación y cuando transcurre el tiempo de inactividad elegido. El valor del
PIN no se guarda como texto legible; aun así, el PIN no debe compartirse y el
dispositivo debe mantenerse protegido.

## Cambiar o quitar el PIN

### Cambiarlo

Desde **Ajustes > Privacidad**:

1. En **PIN activo**, pulsa **Cambiar**.
2. Introduce el PIN actual.
3. Introduce y repite el nuevo PIN.
4. Ajusta, si lo necesitas, el tiempo de bloqueo.
5. Pulsa **Actualizar PIN**.

Si el PIN actual no es correcto, el cambio no se guarda y el PIN anterior
continúa activo.

### Quitar el bloqueo

1. Abre **Ajustes > Privacidad**.
2. Pulsa **Quitar PIN**.
3. Introduce el PIN actual.
4. Confirma **Quitar PIN**.

Quitar el PIN no elimina actividades, pacientes, clínicas, tratamientos,
facturas ni copias. Solo deja de solicitar el bloqueo de Mi Consulta. Si el PIN
actual se ha olvidado, la aplicación no ofrece una recuperación ni una clave
maestra. No borres la instalación si todavía necesitas conservar los datos.

## Qué protege y qué no protege el PIN

El PIN protege la entrada normal a la interfaz de Mi Consulta cuando la
aplicación se bloquea. No protege por sí solo:

- la base local frente a una persona con acceso técnico al dispositivo;
- el contenido de un JSON, Excel, CSV o PDF que ya se haya guardado fuera de la
  aplicación;
- las capturas de pantalla, el historial de notificaciones o las copias del
  propio sistema operativo;
- una passphrase de una copia cifrada.

Para proteger una copia que vaya a salir del dispositivo, utiliza [Copias
cifradas](copias-cifradas.md). La passphrase de esa copia es independiente del
PIN.

## Revisar el aviso de privacidad

En **Ajustes > Privacidad**, abre **Ver aviso de privacidad** para consultar el
uso local de los datos, la conservación y los límites del PIN. El aviso explica
que Mi Consulta no necesita una cuenta ni envía automáticamente los datos a un
servidor propio. Esto no elimina la responsabilidad de proteger el dispositivo,
las exportaciones y los destinos donde se guarden copias.

Mi Consulta no borra datos automáticamente. La persona responsable de la
instalación debe conservar las facturas, justificantes, copias y demás
documentos que necesite según su situación profesional y sus obligaciones. El
aviso de la aplicación no sustituye una revisión legal, fiscal o de protección
de datos adaptada a cada caso.

## Borrar todos los datos del dispositivo

Esta acción elimina la copia local completa. No la uses para quitar solo una
actividad o una factura.

### Antes de confirmar

1. Abre [Copias y exportaciones](copias-y-exportaciones.md) y crea una copia
   que puedas conservar fuera de la aplicación. Una copia cifrada es preferible
   si el destino no es completamente privado.
2. Guarda fuera de Mi Consulta las facturas, justificantes y documentos que
   necesites conservar.
3. Comprueba que no necesitas consultar nada más en la instalación actual.
4. Recuerda que el borrado local no se puede deshacer desde Mi Consulta.

### Confirmar el borrado

1. Abre **Ajustes > Privacidad**.
2. En **Borrar datos del dispositivo**, pulsa **Borrar todos los datos**.
3. Revisa el inventario de información que se va a eliminar.
4. Marca **He guardado fuera de la app lo que necesito conservar**.
5. Escribe `ELIMINAR` en el campo de confirmación.
6. Pulsa **Borrar todo** y espera a que termine el proceso.

La aplicación debe volver a mostrar el inicio de la configuración. El PIN
anterior deja de ser válido porque también se elimina la política local de
privacidad.

### Se elimina

El restablecimiento elimina de la instalación local:

- actividades, pacientes, clínicas y tratamientos;
- configuración fiscal, series y facturas locales;
- PIN, estado de configuración inicial, aviso de privacidad reconocido y
  metadatos locales;
- datos locales heredados que Mi Consulta conserve únicamente para migración.

El alcance incluye la información fiscal local. Las facturas emitidas no se
eliminan individualmente desde Mi Consulta; solo desaparecen de la instalación
como parte del restablecimiento total.

### No se elimina

Mi Consulta no puede borrar archivos que estén fuera de su almacenamiento local.
El restablecimiento no elimina:

- copias JSON, cifradas o sin cifrar;
- libros Excel ni archivos CSV;
- facturas PDF;
- archivos guardados en Descargas, Drive, correo, WhatsApp u otra aplicación.

Esos archivos deben localizarse y gestionarse por separado. Si contienen datos
personales o profesionales, protégelos y elimínalos únicamente cuando ya no
sean necesarios.

## Si algo falla

### El PIN no funciona

Comprueba que introduces el PIN actual y no la passphrase de una copia cifrada.
El PIN distingue entre el bloqueo de la aplicación y la contraseña del archivo.
Si lo has olvidado, no intentes adivinarlo repetidamente ni borres la
instalación antes de verificar que tienes una copia externa válida.

### El borrado no termina

No comuniques que se ha completado si aparece un error o la aplicación no vuelve
al inicio. Cierra otras pestañas o instancias de Mi Consulta que puedan estar
usando el mismo almacenamiento local y vuelve a intentarlo desde **Privacidad**.
Conserva la copia externa y, si solicitas ayuda, indica solo la plataforma, los
pasos realizados y el mensaje mostrado. No envíes pacientes, DNI, facturas ni
capturas identificables.

Cancelar la hoja, cerrar el diálogo, no marcar la casilla o escribir una
confirmación distinta de `ELIMINAR` debe conservar los datos locales.

### Necesito recuperar los datos después del borrado

Solo podrás recuperarlos si conservas una copia compatible. Usa [Copias y
exportaciones](copias-y-exportaciones.md) para restaurarla. Los PDF, Excel y CSV
no reconstruyen la instalación completa.

## Seguridad y soporte

No publiques en una Issue el PIN, la passphrase, copias, exportaciones,
capturas identificables ni datos de pacientes. Para una posible vulnerabilidad,
utiliza [`SECURITY.md`](../../SECURITY.md) y comunícala de forma privada.

## Enlaces relacionados

- [Copias y exportaciones](copias-y-exportaciones.md)
- [Copias cifradas](copias-cifradas.md)
- [Solucionar problemas](../solucionar-problemas/README.md)
