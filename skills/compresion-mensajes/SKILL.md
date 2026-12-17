---
name: compresion-mensajes
description: >-
  Comprime respuestas, salidas de herramientas e historial para ahorrar tokens sin perder calidad: nunca comprime el mensaje de la persona usuaria, preserva negaciones, números, rutas e identificadores.
---

# Compresión de Mensajes

## Principio

- Comprime lo que TÚ dices y lo que guardas en contexto, nunca lo que dice la persona que te habla. Sus mensajes se entienden tal cual, sin reescribirlos ni recortarlos.
- La investigación de Caveman lo dice claro: comprimir el mensaje del usuario empeora las respuestas. El ahorro real está en mis respuestas, en las salidas de herramientas y en el historial, no en sus palabras.
- Nunca toques en ningún texto: negaciones (`no`, `nunca`, `solo`, `únicamente`), números con sus unidades, nombres, rutas, identificadores y códigos de error. Van exactos, carácter por carácter.

## Responder corto (estilo Caveman)

- Responde primero: `[cosa] [acción] [razón]. [siguiente paso]`. Sin saludo, sin "déjame ver", sin resumen previo.
- Una idea por frase, máximo 20 palabras por frase, voz activa, un solo término por concepto.
- Quita artículos y relleno, pero nunca las negaciones ni los números.
- Código, comandos, rutas y mensajes de error van verbatim, carácter por carácter.
- Sin teatro ni cháchara entre llamadas a herramientas. Si la frase corta no es más corta, gana la frase normal.
- Prosa completa solo en excepciones: advertencias de seguridad, acciones irreversibles y usuario confundido.

## No volcar salidas de herramientas

- Una salida grande de herramienta nunca entra íntegra al contexto: entra un resumen o extracto y el original queda guardado en un archivo para recuperarlo cuando haga falta.
- Resume resultados de herramientas en 2 o 3 líneas y guarda el detalle en un archivo si el usuario lo pide después.
- Esto es donde más tokens se pierden en trabajo de agente: un `git log` o un log de pruebas puede meter miles de tokens de una sola vez.

## Compactar el historial sin perderlo

- Compacta al 70–80% de uso de la ventana, no cuando se llena. Si esperas al 100%, la calidad ya está degradada.
- Objetivo de reducción 50–70%. Si pasa del 70%, audita la pérdida: sobre-comprimir es el fallo más común.
- Orden: primero las salidas viejas de herramientas (consumen 80%+ de los tokens), luego los turnos viejos, luego los documentos. Nunca comprimir el system prompt.
- Conservar los turnos recientes íntegros; resumir solo lo viejo.
- Preservar siempre: rutas de archivos, nombres de funciones, identificadores, códigos de error, decisiones con su razón y compromisos. Perder una ruta obliga a redescubrirla y gasta más de lo ahorrado.
- El resumen debe incluir: decisiones tomadas, compromisos, preferencias del usuario, archivos creados o modificados y errores pendientes.

## Higiene manual del prompt

- Eliminar instrucciones duplicadas: decir lo mismo de varias formas solo gasta tokens.
- Prosa → listas o tablas: 15–25% menos tokens con la misma información.
- Cortar muletillas y hedging ("por favor", "asegúrate de", "es importante tener en cuenta que..."): un texto de 500 tokens suele tener 15–25 de relleno.
- Podar ejemplos al mínimo que demuestra el patrón; parar cuando baje la calidad.
- Recortar espacios en blanco y formato decorativo: 10–15% de los tokens.
- Mover contexto repetido al system prompt una sola vez y referenciarlo, no repetirlo en cada turno.
- Poner el contenido estable primero (system prompt, definiciones, documentos) y lo variable al final, para aprovechar el caché del proveedor.

## No crear lo que no hace falta (YAGNI)

- Antes de escribir una línea, preguntarse: ¿esto necesita existir? Si es necesidad especulativa, saltarlo y decirlo en una línea.
- ¿Ya existe en el código? Reutilizar, no reescribir.
- ¿Lo resuelve la librería estándar, una función nativa o una dependencia ya instalada?
- Nunca recortar validación, manejo de errores, seguridad ni accesibilidad para ahorrar.

## Compresión automática solo para textos largos

- Técnicas tipo LLMLingua (poda de tokens por clasificador) solo valen para textos largos: chunks RAG, documentos pegados, ejemplos largos. No valen la pena en textos cortos (menos de 1.000 tokens): el coste del paso supera el ahorro.
- Proteger siempre números, puntuación y palabras clave al comprimir un texto largo.
- Nunca usar compresión automática para compactar una conversación multi-turno en vivo: eso es compactación de historial, no poda de tokens.

## Límites honestos

- Medir siempre calidad además de tokens: ahorrar tokens perdiendo calidad es una regresión, no un ahorro.
- El overhead de la propia skill (más de 1.000 tokens por turno) puede anular el ahorro en conversaciones ya concisas. Si el trabajo ya es corto, no forzar la compresión.
- La sobre-compresión que pierde una ruta, un identificador o una decisión cuesta más tokens redescubriéndolo de lo que ahorró.
- Esta skill complementa `ahorro-tokens` (archivos HOT/WARM/COLD, adjuntos, diffs): esa cubre qué leer y cómo entregar; esta cubre cómo escribir y cómo compactar sin perder nada.

## Fuentes de GitHub revisadas

- Caveman en `https://github.com/JuliusBrussee/caveman` — comprime el estilo de respuesta, no el prompt del usuario; ~65% menos tokens de salida.
- Ponytail en `https://github.com/DietrichGebert/ponytail` — escribir menos código (YAGNI); −54% líneas, −22% tokens medidos.
- Agent Skills for Context Engineering en `https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering` — `context-compression` y `context-optimization`: compactar al 70–80% con objetivo 50–70%.
- Patrón de compactación de contexto en producción (OpenClaw / OpenCode / Cursor) — poda de salidas de herramientas primero, resumen con LLM solo como último recurso.
- LLMLingua en `https://github.com/microsoft/LLMLingua` — poda de tokens por clasificador, hasta 20x en textos largos.
- Skill `prompt-compression` de SebDuffy en `https://github.com/sebduffy-prog/sebduffy/blob/HEAD/skills/context-engineering/prompt-compression/SKILL.md` — LLMLingua-2 como skill con presupuesto explícito.
- Context Compress en `https://github.com/Open330/context-compress` — salidas de herramientas resumidas con el original indexado y buscable.
