# Instalación y primera configuración

| Campo | Contenido |
|---|---|
| Ámbito | Instalación del APK y configuración inicial de Mi Consulta. |
| Plataforma | Android. |
| Última revisión | 2026-07-26 |
| Objetivo | Instalar la edición release y preparar el espacio local sin introducir datos reales. |

## Antes de empezar

- Necesitas un dispositivo Android 7.0 (API 24) o posterior.
- Descarga el APK únicamente desde la [página oficial de descarga](https://miconsulta.app/descargar/).
- En esa página comprueba el nombre del archivo, el identificador de aplicación y el hash SHA-256 publicado antes de abrirlo.
- Instala únicamente el APK **release**. Una APK debug es para pruebas y no debe utilizarse como instalación de trabajo.
- Para la primera configuración utiliza un nombre y datos de prueba. No introduzcas datos reales de pacientes hasta haber comprobado que la instalación funciona y haber revisado la información de privacidad.

Mi Consulta no requiere crear una cuenta ni iniciar sesión. El flujo principal guarda los datos en el dispositivo y no depende de una conexión a Internet después de descargar la aplicación.

## Instalar el APK

1. Abre la [página oficial de descarga](https://miconsulta.app/descargar/) desde el dispositivo Android y guarda el APK.
2. Comprueba que el archivo procede de la fuente oficial y que sus datos coinciden con los publicados en esa página.
3. Abre el archivo desde el navegador o desde el gestor de archivos.
4. Si Android muestra un aviso sobre instalaciones desde esa fuente, permite temporalmente que el navegador o gestor de archivos instale aplicaciones. Concede el permiso solo si reconoces el archivo y su procedencia.
5. Confirma la instalación y abre Mi Consulta desde el icono de la aplicación.

La instalación release no debe mezclarse con una APK debug. Sus firmas son diferentes. Si Android informa de que no puede actualizar la aplicación, no desinstales todavía: conserva primero una copia de tus datos y revisa que el paquete y la firma correspondan a la misma edición.

## Revisar la privacidad local

Después de completar los cuatro pasos iniciales, Mi Consulta muestra el aviso de privacidad antes de abrir el espacio de trabajo. Léelo y confirma que lo has revisado para continuar. La aplicación informa de que:

- los datos principales se guardan localmente en el dispositivo;
- no se crea una cuenta ni se activa una nube propia;
- no se realizan copias automáticas remotas;
- las copias y archivos que exportes quedan bajo tu custodia.

Si no quieres continuar, cierra la aplicación sin introducir datos. Para conocer los límites de este modelo, consulta [Qué es Mi Consulta y cuáles son sus límites](que-es-mi-consulta.md) y [Datos y privacidad](../datos-y-privacidad/README.md).

## Completar la primera configuración

El recorrido inicial tiene cuatro pasos:

1. **Bienvenida.** Pulsa **Empezar** después de revisar la información inicial y la nota sobre almacenamiento local.
2. **Nombre local.** Escribe el nombre que quieres ver en tu espacio de trabajo. Debe tener al menos dos caracteres y se guarda solo en el dispositivo.
3. **PIN opcional.** Puedes introducir un PIN de 4 a 6 números y repetirlo para activar la protección local, o pulsar **Ahora no** para continuar sin PIN. Si lo omites, podrás configurarlo más adelante desde **Privacidad**.
4. **Revisión.** Comprueba que el nombre es correcto y pulsa **Entrar en Mi Consulta**.

Al pulsar **Entrar en Mi Consulta**, la aplicación muestra el aviso de privacidad. Después de revisarlo, abre el espacio de trabajo. La configuración de clínicas, tratamientos y datos fiscales puede completarse después desde **Ajustes**; no es necesario inventar datos profesionales durante la primera entrada.

## Comprobación rápida

Después de entrar:

1. Confirma que aparece tu nombre local.
2. Abre **Ajustes** y localiza las opciones de clínicas, tratamientos, privacidad e importación/exportación.
3. Crea una actividad de prueba con datos sintéticos.
4. Comprueba que puedes volver a abrir la aplicación sin perder esa información.
5. Antes de trabajar con datos reales, prepara una copia desde **Importar/Exportar** y guárdala en un destino que controles.

## Si algo falla

### Android no permite instalar el APK

Comprueba que el archivo procede de la página oficial y vuelve a abrirlo desde la misma fuente. Si Android solicita permiso para instalar desde el navegador o gestor de archivos, habilítalo solo para esa instalación. Si el aviso menciona un archivo dañado, incompleto o no verificable, elimina esa descarga y vuelve a descargarla; no fuerces la instalación.

### Android indica que la aplicación no se puede actualizar

Puede tratarse de una diferencia entre la edición debug y la release, una firma distinta o un paquete diferente. No desinstales sin conservar antes una copia. Si necesitas cambiar de edición, exporta los datos, desinstala la edición anterior, instala la release oficial e importa la copia solo después de comprobarla.

### La aplicación vuelve a mostrar la primera configuración

Completa el recorrido y pulsa **Entrar en Mi Consulta**. Si el problema se repite, no borres los datos de la aplicación: abre una Issue con el modelo de Android, el origen del APK y los pasos realizados, sin adjuntar datos personales ni archivos exportados.

### No recuerdas si configuraste el PIN

No compartas el PIN en una Issue. Consulta la información de privacidad de la aplicación y describe el problema sin revelar credenciales, nombres de pacientes ni copias de datos.

## Límites de esta guía

Esta guía cubre la instalación y el primer acceso. No sustituye las instrucciones para registrar actividad, configurar facturación, gestionar copias o resolver problemas específicos; consulta las secciones correspondientes de la [documentación pública](../README.md).
