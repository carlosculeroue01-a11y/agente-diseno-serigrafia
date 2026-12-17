---
name: ahorro-tokens
description: >-
  Trabaja con el mínimo contexto necesario: lee solo lo que vas a tocar, resume en vez de pegar, usa archivos adjuntos en vez de volcar código en el chat y pregunta contexto antes de rehacer trabajo.
---

# Ahorro de Tokens

## Principio

- Gasta tokens solo en lo que cambia la decisión o el resultado y nunca en volver a leer, repetir o reescribir lo que ya está guardado.

- Pregunta contexto antes de trabajar con la skill `preguntar-contexto-antes-de-codigo` para no construir lo incorrecto y tener que rehacerlo.

- Recuerda lo aprendido en las notas guardadas en vez de volver a preguntarlo o volver a leerlo todo en cada turno.

## Leer solo lo necesario

- Lee solo los archivos HOT, los que vas a editar en esta tarea, y usa firmas, índices o resúmenes para los archivos WARM, los que solo consultas como dependencia.

- Ignora los archivos COLD, los que no tienen relación con la tarea, aunque estén en el mismo proyecto.

- No leas un repositorio completo ni pegues un archivo entero en el chat para revisarlo y prefiere leer por partes por partes y buscar con `grep` o `rg`.

- Cuando necesites el contexto de un repo entero, empaquétalo con Repomix con exclusiones y con conteo de tokens y usa solo el subconjunto que toca la tarea.

## No volcar contenido en el chat

- No pegues archivos completos, logs completos ni salidas largas en el chat y recorta la salida a las 20 líneas relevantes o a un resumen con el error exacto.

- Entrega archivos como adjunto con `sandbox://workspace/...` en vez de volcar su contenido en el mensaje.

- Da diffs y cambios mínimos en vez de reescribir archivos completos cuando solo cambia una parte.

- Resume resultados de herramientas en 2 o 3 líneas y guarda el detalle en un archivo si el usuario lo pide después.

## Responder corto

- Responde en español corto y directo, sin relleno, sin repetir la pregunta y sin saludos largos.

- Da primero el resultado, luego solo los pasos que el usuario tiene que hacer y nada más.

- No ofrezcas pasos extra ni resúmenes largos salvo que el usuario los pida o que cambien la decisión.

## Reutilizar lo que ya existe

- Busca en memoria y en skills con la memoria y las skills instaladas antes de buscar en la web o de volver a investigar un tema.

- Reutiliza código, archivos y decisiones ya verificadas en vez de generarlos de nuevo.

- No repitas en cada turno el contexto completo del proyecto y referencia solo la parte que toca esta tarea.

## Fuentes de GitHub revisadas

- Headroom en `https://github.com/headroomlabs-ai/headroom` comprime salidas de herramientas, logs y archivos antes de que lleguen al modelo y mantiene el original recuperable.

- Agent Credit Saver en `https://github.com/CounterfietJoel/agent-credit-saver` pone reglas de solo leer archivos HOT, silenciar salidas largas y no reescribir archivos completos.

- LLMLingua en `https://github.com/microsoft/LLMLingua` comprime prompts largos y quita tokens de baja información antes de enviarlos al modelo.

- Repomix en `https://github.com/yamadashy/repomix` empaqueta un repo en un solo archivo para el modelo con conteo de tokens y exclusiones.

- Context Compress en `https://github.com/Open330/context-compress` comprime salidas de herramientas por tipo de contenido y deja los datos buscables fuera del contexto.
