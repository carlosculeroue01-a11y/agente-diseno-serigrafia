# Créditos y licencias

Este repositorio integra skills de terceros con skills originales. Cada skill de terceros se reproduce con atribución y conserva su licencia de origen. Los textos completos de licencia están en la carpeta `licenses/`.

## Skills originales de este repositorio (MIT)

| Skill | Autor |
|---|---|
| `agente-diseno-serigrafia` | Integración original de este repositorio |
| `serigrafia-tecnica` | Original de este repositorio |
| `sublimacion-textil` | Original de este repositorio |
| `dtf-impresion` | Original de este repositorio |
| `preguntar-contexto-antes-de-codigo` | Original de este repositorio (ahorro de tokens) |
| `ahorro-tokens` | Original de este repositorio (ahorro de tokens) |
| `compresion-mensajes` | Original de este repositorio (ahorro de tokens) |

## Skills de terceros

| Skill | Origen | Licencia |
|---|---|---|
| `t-shirt-designer` | [FerroxLabs/murage](https://github.com/FerroxLabs/murage) — `skills-library/t-shirt-designer` | Apache-2.0 declarado en el archivo; el repositorio de origen se distribuye bajo AGPL-3.0 (ver nota abajo) |
| `merch-designer` | [FerroxLabs/murage](https://github.com/FerroxLabs/murage) — `skills-library/merch-designer` | Apache-2.0 declarado en el archivo; repo AGPL-3.0 |
| `print-design-spec` | [FerroxLabs/murage](https://github.com/FerroxLabs/murage) — `skills-library/print-design-spec` | Apache-2.0 declarado en el archivo; repo AGPL-3.0 |
| `logo-design-brief` | [FerroxLabs/murage](https://github.com/FerroxLabs/murage) — `skills-library/logo-design-brief` | Apache-2.0 declarado en el archivo; repo AGPL-3.0 |
| `print-on-demand-creator` | [FerroxLabs/murage](https://github.com/FerroxLabs/murage) — `skills-library/print-on-demand-creator` | Apache-2.0 declarado en el archivo; repo AGPL-3.0 |
| `alterlab-vcd-packaging` | [AlterLab-IEU/AlterLab-FC-Skills](https://github.com/AlterLab-IEU/AlterLab-FC-Skills) — `skills/vcd/alterlab-vcd-packaging` | MIT — Copyright (c) 2026 Cem İpek / AlterLab Creative Technologies Laboratory |
| `print-packaging-production` | [10210STUDIO/studio-kit](https://github.com/10210STUDIO/studio-kit) — `templates/skills/print-packaging-production` | MIT — Copyright (c) 2026 All Black Studio Ltd |
| `visual-identity-marks` | [10210STUDIO/studio-kit](https://github.com/10210STUDIO/studio-kit) — `templates/skills/visual-identity-marks` | MIT — Copyright (c) 2026 All Black Studio Ltd |
| `cricut-design` | [stimma-ai/stimma-skills](https://github.com/stimma-ai/stimma-skills) — `stimma-cricut/skills/cricut-design` | Apache-2.0 |
| `stickers` | [dtj0108/sticker-skill](https://github.com/dtj0108/sticker-skill) — `stickers` | MIT — Copyright (c) 2026 Andrew Baskin |
| `graphic-designer` | [wonsukchoi/domain-experts](https://github.com/wonsukchoi/domain-experts) — `roles/graphic-designer` | MIT — Copyright (c) 2026 Wonsuk Choi and Domain Experts contributors |
| `prepress-technician` | [wonsukchoi/domain-experts](https://github.com/wonsukchoi/domain-experts) — `roles/prepress-technician` | MIT — Copyright (c) 2026 Wonsuk Choi and Domain Experts contributors |
| `operator-screen-printing` | [apanchoo/agency-agents-professions](https://github.com/apanchoo/agency-agents-professions) — `extensions/professions/skills/operator-of-screen-printing-machines-e1316` (renombrado) | MIT — Copyright (c) 2025 AgentLand Contributors |
| `canvas-design` | [anthropics/skills](https://github.com/anthropics/skills) — `skills/canvas-design` | Apache-2.0 — Anthropic |
| `algorithmic-art` | [anthropics/skills](https://github.com/anthropics/skills) — `skills/algorithmic-art` | Apache-2.0 — Anthropic |
| `print-materials` | [Anglesite/anglesite-skills](https://github.com/Anglesite/anglesite-skills) — `skills/print` (renombrado) | ISC — Copyright (c) 2025-2026 David W. Keith |

## Nota sobre los skills de FerroxLabs

Los cinco skills de FerroxLabs declaran `license: Apache-2.0` en su propio archivo, pero el repositorio de origen (`FerroxLabs/murage`) se distribuye bajo la GNU Affero General Public License v3.0. Para no perder ninguna de las dos atribuciones, aquí se conservan tal cual con esta nota: si vas a redistribuirlos o modificarlos, cumple la licencia más estricta aplicable (AGPL-3.0) y conserva los avisos de origen. El texto de la AGPL-3.0 está en https://www.gnu.org/licenses/agpl-3.0.txt

## Cambios hechos al integrar

- Se agregó al final de cada skill de terceros una sección «Origen y licencia» con su procedencia.
- En 7 skills de terceros que mencionaban archivos acompañantes no incluidos en este paquete (`algorithmic-art`, `stickers`, `print-materials`, `canvas-design`, `graphic-designer`, `operator-screen-printing`, `prepress-technician`) se agregó al inicio una «Nota de integración de este paquete» que indica la alternativa para trabajar sin esos archivos.
- Dos skills se renombraron para que el nombre coincida con su carpeta: `operator-of-screen-printing-machines-e1316` → `operator-screen-printing` y `print` → `print-materials` (solo cambió el campo `name`).
- El resto del contenido de terceros no se modificó.
