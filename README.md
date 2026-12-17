# Agente de Diseño y Serigrafía/Sublimado

## Instalación en un paso con tu Muse

¿Te regalaron este paquete? No tienes que instalar nada a mano. Solo copia el texto de abajo, pégalo en tu Muse y él hace todo: instala las skills, crea tu oficina, te pregunta los modelos de tus máquinas y te da el tutorial completo paso a paso.

```text
Hola. Quiero instalar este regalo: mi Oficina de Diseño y Serigrafía.
Este es el repositorio: https://github.com/carlosculeroue01-a11y/agente-diseno-serigrafia
Por favor lee el archivo INSTALAR.md de ese repositorio y sigue todos sus pasos en orden, sin saltarte ninguno: instala las skills, crea mi oficina, pregúntame los modelos de mis máquinas y dame el tutorial completo paso a paso. Háblame en español simple y confírmame cada paso cuando quede terminado.
```

Eso es todo. Tu Muse sigue las instrucciones de [INSTALAR.md](INSTALAR.md) y al final te guía con [TUTORIAL.md](TUTORIAL.md). Si algo falla en el camino, el mismo archivo trae la alternativa: la oficina portable en un solo archivo, sin internet.

## Qué es este paquete

Un agente de IA dedicado a **diseño gráfico e impresión textil**: serigrafía, sublimación, DTF, vinil/HTV, diseño de playeras y merch, preparación de archivos para impresión y print on demand.

No es un programa: es un paquete de **skills** (archivos `SKILL.md`) que le enseñan a un agente de IA — Muse, Muse u otro compatible con el formato Agent Skills — a trabajar como diseñador gráfico y técnico de impresión. El skill maestro (`agente-diseno-serigrafia`) define el rol y dice qué skill usar según el encargo; los demás skills traen el conocimiento técnico de cada tema.

## Qué puede hacer

- Elegir la técnica correcta según prenda, cantidad, colores y presupuesto (serigrafía vs sublimación vs DTF vs vinil).
- Diseñar playeras y merch, logos e identidad visual, pósters y arte generativo.
- Preparar archivos de producción: separación de colores y semitonos para serigrafía, arte en espejo con plantilla para sublimar, PNG transparente para DTF, SVG por capas para corte de vinil.
- Dar parámetros de producción: mallas y tintas, temperaturas, tiempos y presión de plancha, curado.
- Resolver problemas de impresión (ghosting, colores apagados, desregistro, despegue al lavar).
- Cotizar pedidos textiles con desglose.

## La oficina portable (un solo archivo, sin internet)

El paquete incluye **`oficina-portable.html`**: la oficina completa del taller en un solo archivo, pensado para compartir o regalar. No necesita internet ni instalar nada.

**Cómo abrirla:**
- **En el teléfono:** guarda el archivo (por ejemplo, el que te mandaron por WhatsApp) y ábrelo con el navegador (Chrome, Safari…). Si solo se descarga, búscalo en Descargas/Archivos y tócalo; elige abrirlo con el navegador.
- **En la computadora:** doble clic al archivo; se abre en tu navegador.

**Qué trae adentro:**
- **Puestos por técnica** — Serigrafía, Sublimado, DTF, Diseño y vectorización, Preprensa y Vinil/Cricut — cada uno con qué hace y encargos rápidos típicos (playera, taza, logo, mockup, separación de colores…).
- **Registro de máquinas:** agregas las máquinas de tu taller eligiendo el tipo (pulpo de serigrafía, plancha de sublimado, impresora DTF, plotter de corte, horno…) y escribiendo el **modelo exacto**, con notas. La lista se puede editar y borrar. Con los modelos registrados, el agente ajusta temperaturas, tiempos, presión y demás parámetros a **tus** máquinas en vez de dar valores genéricos.
- **Encargos** por puesto, con estado pendiente / en proceso / terminado.
- La lista de los **skills incluidos** en el paquete, agrupados por técnica.
- Botón **«Copiar resumen para mi agente»**: copia tus máquinas y encargos activos en texto, listo para pegárselo a tu agente de IA en el chat.

Tus máquinas y encargos se guardan **solo en el navegador donde abriste el archivo** (localStorage): no se suben a ningún servidor. Si cambias de teléfono o navegador, empiezas con la lista vacía en ese navegador.

## Skills incluidos

### Agente maestro
| Skill | Para qué sirve |
|---|---|
| `agente-diseno-serigrafia` | El puesto completo: rol, qué técnica para qué trabajo, flujo y estándar de calidad. Empieza por aquí. |

### Técnicas de impresión
| Skill | Para qué sirve |
|---|---|
| `serigrafia-tecnica` | Serigrafía textil: separación de colores, semitonos, mallas, tintas, quemado, registro, curado. (Original, en español.) |
| `sublimacion-textil` | Sublimación en poliéster y productos rígidos: temperaturas, tiempos, espejo, perfil ICC, ghosting. (Original, en español.) |
| `dtf-impresion` | DTF textil: PNG transparente, gang sheets, polvo adhesivo, curado y aplicación. (Original, en español.) |
| `operator-screen-printing` | Rol de operador de máquinas de serigrafía: preparación y entregables de producción. |
| `prepress-technician` | Preprensa: preflight de archivos, perfiles ICC, causas de variación de color. |
| `print-design-spec` | Especificaciones listas para imprenta: medidas, sangrado, CMYK, resolución, marcas. |
| `print-packaging-production` | Producción para papel y packaging: cuatricromía, spot, sobreimpresión, dielines. (En italiano.) |
| `alterlab-vcd-packaging` | Diseño de packaging: jerarquía, textos legales, Pantone, método de producción. |
| `print-materials` | Materiales impresos (tarjetas, volantes) desde la identidad de marca. |

### Diseño de producto y merch
| Skill | Para qué sirve |
|---|---|
| `t-shirt-designer` | Diseño de playeras por método (DTG, serigrafía, sublimación), mockups, plataformas POD y archivos. |
| `merch-designer` | Diseño de mercancía: principios por producto, plataforma, mockups, precios. |
| `print-on-demand-creator` | Negocio print on demand completo, sin inventario. |
| `cricut-design` | Archivos para corte: stickers, vinil, HTV/iron-on, plantillas, capas. |
| `stickers` | Stickers troquelados desde foto o logo: quitar fondo, borde blanco, hoja imprimible. |

### Diseño gráfico e identidad
| Skill | Para qué sirve |
|---|---|
| `graphic-designer` | Criterio de diseñador gráfico: identidad, tipografía, color, crítica. |
| `logo-design-brief` | Brief de logo: símbolo, estilo, color, usos, tamaños y variantes. |
| `visual-identity-marks` | Construcción de marcas e identidad visual. (En italiano.) |
| `canvas-design` | Arte visual estático (póster, pieza gráfica) en PNG/PDF. |
| `algorithmic-art` | Arte generativo con p5.js para fondos y patrones. |

### Ahorro de tokens (siempre activos)
| Skill | Para qué sirve |
|---|---|
| `preguntar-contexto-antes-de-codigo` | Pregunta el contexto que falta antes de trabajar (producto, cantidad, técnica, fecha) para no rehacer nada. |
| `ahorro-tokens` | Trabaja con el mínimo contexto necesario: lee solo lo que se toca y resume en vez de pegar archivos enteros. |
| `compresion-mensajes` | Respuestas y salidas comprimidas sin perder negaciones, números ni identificadores. |

## Cómo instalarlo

Cada skill es una carpeta con un `SKILL.md`. Copia las carpetas de `skills/` a la carpeta de skills de tu agente:

- **Muse**: `~/workspace/custom-skills/` (una carpeta por skill).
- **Claude Code**: `.claude/skills/` dentro de tu proyecto, o `~/.claude/skills/` para tenerlos en todos.
- **Otros agentes compatibles con Agent Skills**: la carpeta de skills que indique su documentación.

Ejemplo desde terminal:

```bash
git clone https://github.com/carlosculeroue01-a11y/agente-diseno-serigrafia.git
mkdir -p ~/.claude/skills
cp -r agente-diseno-serigrafia/skills/* ~/.claude/skills/
```

## Cómo usarlo

Pídele el encargo completo al agente, por ejemplo:

- «Quiero 50 playeras negras con este logo a 2 colores, ¿serigrafía o DTF y cuánto cobro?»
- «Prepárame la separación de colores de este diseño para serigrafía con base blanca.»
- «Voy a sublimar tazas con esta foto, ¿qué tamaño, temperatura y tiempo uso?»
- «Ármame un gang sheet DTF de 30 cm con estos tres diseños.»
- «Hazme un logo para un taller de serigrafía y dame las variantes para impresión y vinil.»

El agente maestro elige la técnica y carga el skill que toca. Antes de producir, confirma prenda/producto, cantidad, tamaño y fecha: esos datos cambian la técnica y el precio.

**Cuéntale tus máquinas:** la primera vez, dile qué máquinas tienes y el modelo exacto de cada una (o pégale el resumen de la oficina portable). Con los modelos registrados ajusta temperaturas, tiempos y parámetros a tu taller; sin ellos solo puede dar valores genéricos.

## Créditos y licencias

Este repositorio integra skills de terceros junto con skills originales. Cada skill conserva su licencia de origen; el detalle completo (autor, repositorio y licencia de cada uno) está en [CREDITS.md](CREDITS.md) y los textos de licencia en la carpeta `licenses/`.

- Skills originales de este repo (`agente-diseno-serigrafia`, `serigrafia-tecnica`, `sublimacion-textil`, `dtf-impresion`, `preguntar-contexto-antes-de-codigo`, `ahorro-tokens`, `compresion-mensajes`), la oficina portable y la integración: licencia MIT (ver [LICENSE](LICENSE)).
- Skills de terceros: MIT, Apache-2.0, ISC y AGPL-3.0 según el caso; ver CREDITS.md antes de redistribuir.
