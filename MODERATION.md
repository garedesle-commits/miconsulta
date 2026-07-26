# Moderación y ciclo de Issues

Las Issues son un canal público y no cuentan con aprobación previa. Por eso la moderación es reactiva: una publicación puede ser visible antes de que un mantenedor la revise.

## Flujo recomendado

1. Una nueva Issue recibe `triage`.
2. Un mantenedor comprueba que el formulario contiene información suficiente y que no expone datos sensibles.
3. Se confirma que el asunto corresponde a un bug, una consulta de uso, una mejora o una vulnerabilidad.
4. Se añaden o corrigen etiquetas y se solicita información adicional con `needs-info` cuando sea necesario.
5. Si el fallo puede reproducirse o queda verificado, se añade `confirmed`.
6. La Issue se mantiene abierta mientras exista trabajo o investigación pendiente.
7. Una consulta fuera del alcance del soporte se cierra con una explicación breve y, cuando exista, un enlace al canal o documentación adecuados.
8. Se cierra al resolverla, duplicarla, descartarla o incumplir las normas.

## Clasificación inicial

- `bug`: comportamiento incorrecto o fallo reproducible.
- `support`: duda sobre el uso de la aplicación o la documentación.
- `enhancement`: propuesta de cambio o nueva capacidad.
- Seguridad: posible vulnerabilidad; no se investiga en público y se deriva a [`SECURITY.md`](SECURITY.md).

## Estados de triaje

- `triage`: pendiente de la revisión inicial.
- `needs-info`: falta información para reproducir o valorar el asunto. La Issue puede cerrarse si no se recibe tras una solicitud razonable.
- `confirmed`: el fallo ha sido reproducido o verificado por un mantenedor.
- `duplicate`: ya existe otra Issue para el mismo asunto; se enlaza la original antes de cerrar.
- `wontfix`: el asunto se ha revisado, pero no se aplicará el cambio por ahora. Se explica el motivo cuando sea posible.

## Transiciones recomendadas

| Situación | Acción | Resultado habitual |
|---|---|---|
| Issue nueva | Revisar contenido, alcance y privacidad | `triage` |
| Falta información reproducible | Pedir solo información no sensible | `needs-info` |
| Bug reproducido o verificado | Documentar la comprobación | `confirmed` |
| Asunto ya existente | Enlazar la Issue original | `duplicate` y cierre |
| Fuera de alcance o no previsto | Explicar la decisión | `wontfix` y cierre |
| Posible vulnerabilidad | No investigar detalles en público | Derivar a [`SECURITY.md`](SECURITY.md) |

## Respuesta inicial sugerida

> Gracias por el reporte. Lo hemos recibido y lo revisaremos con la etiqueta `triage`.
>
> Si falta información para reproducirlo, añadiremos `needs-info` y pediremos únicamente datos no sensibles. No publiques datos de pacientes, credenciales, tokens ni detalles de seguridad.

## Ciclo de decisión de mejoras

Las propuestas no forman un roadmap público comprometido. La respuesta debe indicar uno de estos estados:

- **Recibida**: la propuesta llegó correctamente y queda pendiente de revisión inicial.
- **En estudio**: se ha revisado la necesidad, el alcance, las alternativas y el impacto, pero todavía no existe una decisión final.
- **Aceptada**: se considera alineada con el producto y puede incorporarse al trabajo futuro, sin prometer una fecha.
- **Descartada**: no se incorporará por ahora; se explica el motivo de forma breve y respetuosa cuando sea posible.

Respuesta sugerida para una propuesta:

> Gracias por la propuesta. La hemos marcado como **[recibida / en estudio / aceptada / descartada]**. Esta respuesta refleja la decisión actual y no implica una fecha de implementación.

## Medidas de moderación

Según la gravedad y el contexto, los mantenedores pueden:

- editar o eliminar contenido sensible u ofensivo;
- bloquear una conversación para detener respuestas;
- cerrar una Issue fuera de alcance, duplicada o abusiva;
- bloquear a una cuenta que incumpla repetidamente las normas;
- trasladar las vulnerabilidades al canal privado de [`SECURITY.md`](SECURITY.md).

El repositorio no utiliza aprobación previa para las publicaciones públicas. La moderación se realiza después de que la Issue aparezca y debe priorizar la retirada o edición de datos sensibles, el cierre de contenido abusivo y el bloqueo de conversaciones o cuentas cuando sea necesario.

## Etiquetas base

Las etiquetas se mantienen con nombres estables y estos colores de referencia:

| Etiqueta | Color | Uso |
|---|---|---|
| `bug` | `#d73a4a` | Comportamiento incorrecto o fallo reproducible. |
| `documentation` | `#0075ca` | Cambio o ampliación de documentación. |
| `duplicate` | `#cfd3d7` | Asunto ya tratado en otra Issue. |
| `enhancement` | `#a2eeef` | Propuesta de mejora o nueva capacidad. |
| `good first issue` | `#7057ff` | Tarea adecuada para una primera contribución. |
| `help wanted` | `#008672` | Se necesita ayuda adicional. |
| `invalid` | `#e4e669` | El asunto no es válido o no corresponde al repositorio. |
| `question` | `#d876e3` | Consulta general. |
| `support` | `#0e8a16` | Consulta de uso de la aplicación o la documentación. |
| `triage` | `#fbca04` | Pendiente de revisión inicial. |
| `needs-info` | `#d4c5f9` | Requiere más información. |
| `confirmed` | `#1d76db` | Fallo reproducido o verificado. |
| `wontfix` | `#ffffff` | No se aplicará por ahora. |

Las etiquetas `security` y similares no deben utilizarse para publicar detalles de una vulnerabilidad. Los avisos de seguridad se tramitan de forma privada.

## Vistas y filtros de trabajo

GitHub puede guardar estos filtros como vistas de Issues:

- [Triaje pendiente](https://github.com/garedesle-commits/miconsulta/issues?q=is%3Aissue+is%3Aopen+label%3Atriage): Issues abiertas que esperan revisión inicial.
- [Falta información](https://github.com/garedesle-commits/miconsulta/issues?q=is%3Aissue+is%3Aopen+label%3Aneeds-info): Issues abiertas cuya investigación está bloqueada por información pendiente.
- [Bugs confirmados](https://github.com/garedesle-commits/miconsulta/issues?q=is%3Aissue+is%3Aopen+label%3Aconfirmed): bugs verificados que siguen abiertos.
