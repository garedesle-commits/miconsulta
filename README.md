# Mi Consulta — documentación y soporte

Este repositorio contiene la documentación pública y el soporte comunitario de Mi Consulta.

El código de la aplicación y la documentación interna viven en un repositorio separado. Este repositorio no incluye un backend, no modifica la APK y no sustituye los canales privados necesarios para tratar vulnerabilidades.

Este es el punto público de entrada para recibir ayuda, consultar guías, revisar cambios de versión y comunicar bugs o propuestas. La documentación de este repositorio debe estar escrita para personas usuarias, no para desarrollar la aplicación.

## Contenido

- [`Primeros pasos`](docs/primeros-pasos/README.md): instalación, primera configuración y actualización.
- [`Uso diario`](docs/uso/README.md): registro, inicio, resúmenes, clínicas, tratamientos y facturación local.
- [`Datos y privacidad`](docs/datos-y-privacidad/README.md): copias, restauración, PIN, privacidad y borrado local.
- [`Solucionar problemas`](docs/solucionar-problemas/README.md): diagnóstico antes de abrir una Issue.
- [`Versiones`](docs/versiones/README.md): cambios públicos y límites de cada release.
- [`Vídeos`](docs/videos/README.md): tutoriales publicados en YouTube.
- [`Índice de documentación`](docs/README.md): mapa completo de las secciones.
- [`SUPPORT.md`](SUPPORT.md): cómo pedir ayuda y qué información incluir.
- [`SECURITY.md`](SECURITY.md): cómo comunicar vulnerabilidades de forma privada.
- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md): normas de convivencia.
- [`MODERATION.md`](MODERATION.md): criterios de moderación y ciclo de las Issues.

## Frontera del repositorio

### Sí pertenece aquí

- Guías de instalación, configuración y uso.
- Privacidad, copias, restauración y solución de problemas.
- Notas públicas de versión y enlaces a vídeos de ayuda.
- Formularios, políticas y conversaciones de soporte.

### No pertenece aquí

- Código fuente, dependencias o tests.
- Historias internas, ADRs, contratos, runbooks de desarrollo o evidencias privadas.
- APKs de desarrollo, claves, tokens, datos de pacientes o exportaciones reales.
- Backlog de trabajo local: `docs/backlog/` está excluido por `.gitignore`.

La fuente técnica de la aplicación y su documentación interna permanecen fuera
de este repositorio. La documentación pública de soporte se publica aquí una
vez revisada.

## Flujo de trabajo

El repositorio usa un flujo Gitflow sencillo:

- `main`: contenido público publicado.
- `develop`: integración de cambios de soporte.
- `codex/feature/*`: rama de trabajo de cada historia o funcionalidad completa.
- `release/*`: preparación de una versión pública antes de integrarla en `main`.

Cada cambio funcional de documentación se completa y valida en su rama. Después se integra en `develop`; el versionado y la publicación se realizan mediante una rama `release/*` cuando el conjunto está listo.

La publicación pública de GitHub se limita a `main`. Las ramas `develop`,
`codex/feature/*`, `codex/fix/*` y `release/*` se mantienen localmente y no se
suben al repositorio público. El corte de publicación debe contener solo el
contenido de soporte aprobado.

## Crear una Issue

Las Issues libres están deshabilitadas. Usa el formulario que corresponda:

- [Reportar un bug](../../issues/new?template=bug_report.yml)
- [Consultar sobre el uso](../../issues/new?template=support_question.yml)
- [Proponer una mejora](../../issues/new?template=feature_request.yml)

Para una vulnerabilidad, no abras una Issue pública: sigue [`SECURITY.md`](SECURITY.md) y utiliza el aviso privado de GitHub.

Antes de abrir una Issue, consulta [`Solucionar problemas`](docs/solucionar-problemas/README.md) y [`SUPPORT.md`](SUPPORT.md).

No incluyas nombres de pacientes, historias clínicas, capturas identificables, contraseñas, tokens ni ningún otro dato personal o secreto.

## Moderación

Las conversaciones públicas pueden ser editadas, etiquetadas, bloqueadas o cerradas cuando sea necesario. El objetivo es mantener un espacio útil, respetuoso y seguro. Los detalles de seguridad nunca deben publicarse en una Issue.

## Coste y alcance

El soporte se basa en GitHub Docs e Issues Forms, sin backend propio ni cambios en la APK. Es una solución de bajo coste, pero el contenido es público y la moderación es reactiva: una publicación puede ser visible antes de ser moderada.
