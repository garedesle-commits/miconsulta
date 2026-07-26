# Documentación pública

Este directorio reúne únicamente guías de uso y soporte de Mi Consulta. El contenido debe poder leerse sin conocer el código fuente ni la documentación interna del proyecto.

## Secciones

- [Primeros pasos](primeros-pasos/README.md): instalación, primera configuración y actualización.
- [Uso diario](uso/README.md): registro, inicio, resúmenes, clínicas, tratamientos y facturación local.
- [Datos y privacidad](datos-y-privacidad/README.md): copias, restauración, PIN, privacidad y borrado local.
- [Solucionar problemas](solucionar-problemas/README.md): diagnóstico y problemas conocidos.
- [Versiones](versiones/README.md): cambios públicos por versión.
- [Vídeos](videos/README.md): tutoriales publicados en YouTube.

Cada sección reúne guías orientadas a una tarea concreta. No se deben incluir datos clínicos reales, capturas identificables, credenciales, secretos, código ni decisiones internas de desarrollo.

El backlog de trabajo permanece local en `docs/backlog/` y está excluido mediante el `.gitignore` de la raíz.

## Formato común de las guías

Cada guía funcional debe comenzar indicando:

| Campo | Contenido |
|---|---|
| Ámbito | Funcionalidad general o flujo concreto que cubre la guía. |
| Plataforma | Android, web o ambas. |
| Última revisión | Fecha de revisión del contenido. |
| Objetivo | Qué tarea resuelve la guía. |

Después debe incluir pasos numerados, resultado esperado, solución si algo falla, límites conocidos y enlaces relacionados. Las guías no deben depender de nombres de componentes, rutas de código o historias internas.
