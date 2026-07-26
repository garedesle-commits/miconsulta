# Aviso público de privacidad y datos locales

| Campo | Contenido |
|---|---|
| Ámbito | Funcionamiento local de Mi Consulta, copias, exportaciones y responsabilidades de custodia. |
| Plataforma | Android y web/PWA. |
| Versión del documento | 1.0.0 |
| En vigor desde | 22/07/2026 |
| Última revisión | 26/07/2026 |
| Contacto público | [Soporte y formularios de GitHub](../../SUPPORT.md) |

## Resumen práctico

Mi Consulta está diseñada para trabajar con los datos en el dispositivo o en
el almacenamiento local del navegador. No necesitas crear una cuenta para usar
las funciones principales y la aplicación no envía automáticamente tus
registros a un servidor propio.

Esto no convierte el dispositivo ni las copias externas en espacios sin
riesgo. La persona que utiliza la aplicación debe proteger el dispositivo,
decidir qué información introduce y custodiar cualquier archivo que exporte o
comparta.

## Qué datos pueden guardarse

La información que introduzcas puede incluir datos profesionales, fiscales y
de actividad. Según el uso que hagas de la aplicación, la copia local puede
contener:

- fechas, clínicas, tratamientos, importes, costes, laboratorios,
  observaciones y resúmenes;
- nombres de pacientes y cualquier observación que decidas registrar;
- datos de facturación, configuración profesional, configuración fiscal,
  series y facturas locales;
- preferencias de privacidad, estado del PIN y metadatos de configuración.

Algunos nombres, tratamientos u observaciones pueden revelar información
relacionada con la salud. No introduzcas más información de la necesaria para
la tarea que quieras realizar.

## Dónde se guardan

Los datos operativos se guardan en el almacenamiento local del dispositivo
Android o del navegador, según la forma en que uses Mi Consulta. La aplicación
no realiza copias remotas automáticas ni necesita una cuenta para su flujo
principal.

Mi Consulta no envía automáticamente los registros a servidores propios,
publicidad, analítica, redes sociales u otros terceros. Si eliges una acción de
exportar, guardar o compartir, el archivo sale del ámbito local de la
aplicación y pasa a depender del destino que hayas seleccionado.

## Copias y exportaciones

Puedes crear copias JSON, incluidas copias cifradas, y exportar información a
Excel, CSV o PDF según el flujo de la aplicación.

- Una copia cifrada protege el archivo mientras permanece cifrado, pero no
  convierte automáticamente en cifrada la base local, el dispositivo ni otros
  archivos exportados.
- La passphrase de una copia cifrada es independiente del PIN de la
  aplicación. Mi Consulta no puede recuperarla si se pierde.
- Al guardar una copia en una carpeta sincronizada, correo, mensajería,
  memoria externa o nube, el proveedor y las personas con acceso a ese destino
  pueden tratar el archivo según sus propias reglas.
- No compartas una copia, una exportación o un PDF con más personas de las
  necesarias y evita ubicaciones compartidas cuando contengan datos de
  pacientes.

Consulta [Copias y exportaciones](copias-y-exportaciones.md) y [Copias
cifradas](copias-cifradas.md) para los pasos de cada operación.

## PIN y seguridad local

El PIN local reduce el acceso casual a la interfaz cuando la aplicación está
bloqueada. No sustituye el bloqueo del sistema operativo, no protege frente a
una persona con acceso técnico al dispositivo y no cifra por sí mismo la base
local ni las copias exportadas.

Protege el teléfono, usa una passphrase distinta para cada copia cifrada y no
publiques contraseñas, copias ni capturas identificables en GitHub.

## Conservación y eliminación

Mi Consulta no elimina datos automáticamente por antigüedad ni fija un plazo
universal para todas las actividades profesionales.

En **Ajustes > Privacidad** puedes usar **Borrar datos del dispositivo**. Es un
restablecimiento total e irreversible de la instalación local: elimina
actividades, pacientes, clínicas, tratamientos, configuración fiscal, facturas
locales, PIN, configuración inicial y metadatos locales.

El restablecimiento no elimina los archivos JSON, Excel, CSV o PDF que hayas
guardado fuera de la aplicación. Antes de restablecer, desinstalar o cambiar de
dispositivo, crea una copia válida y conserva los documentos que necesites.

## Responsabilidad sobre los datos

Mi Consulta no decide por ti qué datos necesitas, para qué finalidad los
utilizas, cuánto tiempo debes conservarlos, cómo debes informar a las personas
afectadas ni cómo debes atender sus solicitudes. Esas decisiones corresponden
a la persona profesional o entidad responsable de la actividad en la que se
utilice la aplicación.

Este documento describe el funcionamiento local de Mi Consulta. No sustituye
la política de privacidad, la información a pacientes, el análisis de riesgos
ni el asesoramiento jurídico, fiscal o profesional que pueda corresponder a
cada consulta o entidad.

La aplicación tampoco ofrece diagnóstico, tratamiento médico, consejo
sanitario, asesoramiento fiscal o asesoramiento jurídico.

## Contacto y soporte

Para dudas generales sobre la instalación o el uso, consulta [SUPPORT.md](../../SUPPORT.md)
y utiliza el [formulario público de soporte](https://github.com/garedesle-commits/miconsulta/issues/new/choose).
Describe el problema con datos sintéticos y no adjuntes información personal.

Las solicitudes relacionadas con datos de pacientes deben dirigirse a la
persona profesional o entidad responsable de esa actividad; este repositorio
no recibe los datos locales ni puede acceder a ellos. Las vulnerabilidades
deben comunicarse únicamente mediante el canal privado indicado en
[`SECURITY.md`](../../SECURITY.md).

## Referencias informativas

Estas referencias ayudan a entender los principios generales, pero no
sustituyen una evaluación adaptada al uso concreto:

- [AEPD: protección de datos por defecto](https://www.aepd.es/derechos-y-deberes/cumple-tus-deberes/medidas-de-cumplimiento/proteccion-de-datos-por-defecto).
- [AEPD: guía para profesionales del sector sanitario](https://www.aepd.es/documento/guia-profesionales-sector-sanitario.pdf).
- [RGPD, artículo 25, en EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj/spa#d1e2351-1-1).

## Cambios del documento

La versión `1.0.0` traslada al soporte público los hechos del aviso local de
privacidad vigente desde el 22/07/2026. Si cambia el almacenamiento, el envío
de datos, el alcance de las exportaciones o el borrado local, se revisará esta
nota y se actualizará su versión antes de comunicar el cambio como vigente.
