# Copias cifradas

| Campo | Contenido |
|---|---|
| Ámbito | Crear y restaurar copias protegidas con una contraseña propia. |
| Plataforma | Android y web/PWA. |
| Última revisión | 2026-07-26 |
| Objetivo | Proteger el archivo de copia fuera del dispositivo sin confundir esa protección con el PIN o con el cifrado de los datos locales. |

## Qué protege una copia cifrada

Una copia cifrada es un archivo externo cuyo contenido se protege con una
contraseña o **passphrase**. La aplicación necesita esa misma passphrase para
abrirlo y validar sus datos antes de ofrecer la restauración.

La protección se aplica al archivo de copia mientras permanece cifrado. No
significa que:

- la base de datos local del navegador o de la aplicación esté cifrada;
- el PIN de acceso local sea la passphrase de la copia;
- los Excel, CSV o PDF exportados estén protegidos por esta copia;
- una persona pueda leer los datos después de restaurarlos y desbloquear la
  aplicación.

El PIN ayuda a impedir el acceso casual a la aplicación, pero no sustituye la
passphrase ni cifra automáticamente el almacenamiento local. Usa ambos como
medidas distintas.

La copia cifrada es la opción recomendada para guardar una copia fuera del
dispositivo. La copia JSON sin cifrar sigue disponible como formato legible y
de compatibilidad, pero cualquier persona que obtenga ese archivo puede leer
su contenido.

## Crear una copia cifrada

1. Abre **Ajustes > Importar y exportar**.
2. En **Copia de seguridad**, pulsa **Crear copia cifrada**.
3. Introduce una passphrase de al menos 12 caracteres.
4. Repite la passphrase exactamente cuando la aplicación lo solicite.
5. Lee el aviso de privacidad y confirma que el destino es adecuado.
6. Guarda el archivo y conserva la passphrase en un lugar protegido y
   separado del archivo cuando sea posible.

La aplicación no guarda la passphrase en Mi Consulta, en los datos locales, en
el nombre del archivo ni en un servidor. El archivo suele terminar con
`.encrypted.json` y su nombre no incluye pacientes ni clínicas.

### Elegir una buena passphrase

Usa una passphrase larga, única para esta copia y que puedas recuperar de forma
segura. Un gestor de contraseñas puede ayudarte, siempre que también tengas un
plan para acceder a él cuando necesites restaurar los datos.

No la envíes junto al archivo por el mismo canal, no la publiques en GitHub y
no la escribas en una Issue. Si pierdes la passphrase, Mi Consulta no puede
restaurar esa copia ni generar una nueva clave a partir del PIN.

### Dónde se guarda

- En **Android**, el selector del sistema permite elegir la carpeta y el
  nombre del archivo.
- En **web/PWA**, el navegador inicia la descarga y aplica su configuración de
  descargas.

La aplicación no sube el archivo a una nube ni elige un proveedor de
almacenamiento por ti. Si lo guardas en una carpeta sincronizada, una memoria
externa, un correo o una aplicación de mensajería, protege también ese destino
y revisa quién puede acceder a él.

## Restaurar una copia cifrada

La aplicación no restaura el contenido directamente al seleccionar el archivo.
Primero debe descifrarlo, comprobar que la passphrase es correcta, validar la
estructura y mostrar la vista previa.

1. Abre **Ajustes > Importar y exportar**.
2. Pulsa **Elegir copia de seguridad**.
3. Selecciona el archivo `.encrypted.json`.
4. Introduce la passphrase que usaste al crear esa copia.
5. Revisa el nombre del archivo y los recuentos mostrados en la vista previa.
6. Elige **Añadir nuevos** o **Reemplazar** según el resultado que necesites.
7. Si eliges **Reemplazar**, revisa la confirmación reforzada y confirma solo
   después de haber creado una copia de los datos actuales.
8. Pulsa **Restaurar copia**.

La passphrase correcta no restaura nada por sí sola: la vista previa, la
validación y la elección del modo siguen siendo obligatorias. La aplicación no
escribe en los datos locales hasta que el archivo se ha autenticado y se ha
confirmado la operación correspondiente.

Para conocer con detalle qué conserva cada modo, consulta [Copias y
exportaciones](copias-y-exportaciones.md). En resumen:

- **Añadir nuevos** conserva los registros locales, incorpora elementos que no
  existen y omite duplicados.
- **Reemplazar** elimina los datos locales incluidos en el alcance de la copia
  y los restaura desde el archivo, después de una confirmación explícita.

## Si la passphrase no funciona

Cuando la aplicación no puede abrir la copia, muestra un mensaje genérico que
indica revisar la passphrase o el archivo. No diferencia públicamente entre:

- una passphrase incorrecta;
- un archivo truncado o dañado;
- un archivo cuyo contenido se ha manipulado;
- un archivo que ya no conserva una estructura cifrada válida.

Esta respuesta evita revelar si el archivo llegó a descifrarse parcialmente.
Comprueba lo siguiente:

1. Escribe la passphrase exacta, respetando mayúsculas, minúsculas, espacios y
   símbolos.
2. Confirma que seleccionaste la copia correcta.
3. Vuelve a obtener el archivo desde su ubicación original si sospechas que la
   copia transferida está incompleta.
4. No edites el JSON ni intentes reparar el contenido a mano.
5. No elimines la copia original hasta haber comprobado otra copia válida.

Si la passphrase se ha perdido, no hay un PIN de respaldo, clave maestra del
desarrollador ni recuperación remota. Las alternativas son encontrar la
passphrase correcta, utilizar otra copia válida o conservar los datos que aún
permanezcan en el dispositivo original.

## Otros errores

### El archivo no es una copia cifrada compatible

Comprueba que has seleccionado el archivo generado por **Crear copia cifrada**
y que mantiene su contenido completo. Un JSON sin cifrar, un Excel, un CSV o un
PDF siguen flujos diferentes y no pueden abrirse con la passphrase de una copia
cifrada.

### El archivo es demasiado grande

La aplicación rechaza copias que superan el tamaño admitido para procesarlas en
memoria. No intentes dividir ni modificar el archivo: busca una copia válida o
crea una nueva con los datos locales actuales.

### El dispositivo no puede cifrar localmente

Si el navegador o el dispositivo no ofrece las funciones criptográficas
necesarias, la copia cifrada no se crea. Actualiza el navegador o utiliza la
instalación compatible de Mi Consulta; mientras tanto, no trates una copia sin
cifrar como si estuviera protegida.

### Cancelaste el selector o la ventana de contraseña

Cancelar la selección, cerrar la ventana de passphrase o cancelar la
confirmación no modifica los datos locales y no completa la creación o la
restauración. Puedes iniciar de nuevo la operación.

## Límites de seguridad

La copia cifrada protege el archivo que guardas fuera de la aplicación, pero la
seguridad completa depende también de:

- la calidad y custodia de la passphrase;
- la protección del dispositivo donde se introduzca;
- los permisos de la carpeta o servicio donde se guarde el archivo;
- no compartir después los datos restaurados mediante exportaciones sin
  protección.

No adjuntes una copia cifrada, su passphrase, capturas identificables ni
exportaciones reales a una Issue pública. Aunque el contenido cifrado no sea
legible sin la passphrase, el archivo sigue siendo información privada y su
publicación facilita ataques de fuerza bruta o la exposición posterior de los
datos.

Para vulnerabilidades, utiliza [`SECURITY.md`](../../SECURITY.md), nunca una
Issue pública.

## Enlaces relacionados

- [Copias y exportaciones](copias-y-exportaciones.md)
- [Almacenamiento local y privacidad](README.md)
- [Solucionar problemas](../solucionar-problemas/README.md)
