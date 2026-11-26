# Vera Congelados — guía para agentes

Propuesta de sitio web para **vera_congelados**, emprendimiento que vende frutas,
verduras y otros productos congelados. Proyecto en fase de levantamiento: aún no hay
stack ni código.

## Lee antes de tocar código

1. [docs/PROPUESTA.md](docs/PROPUESTA.md) — alcance y propuesta al cliente (pendiente).
2. [base_knowledge/README.md](base_knowledge/README.md) — material entregado por el cliente.
3. Tu tarea en [docs/tasks/](docs/tasks/README.md).

## Reglas duras

- `base_knowledge/` es material de referencia del cliente: no se modifica ni se
  importa en runtime. Cualquier asset que use el sitio se copia/optimiza a la carpeta
  del proyecto que corresponda.
- No inventar datos del negocio (precios, productos, horarios, zonas de despacho,
  contacto). Si falta un dato ⇒ se marca como pendiente, nunca se rellena.
- Textos de UI en español es-CL, tono cercano y claro.
- Código comentado; docstrings en inglés.

## Diseño

Skill **hallmark** (v2.0.0, Nutlope/hallmark) instalada en `.claude/skills/hallmark`
(local, no versionada). Su "Floor" es obligatorio en toda página: tokens en `:root`,
foco visible, `prefers-reduced-motion`, nada de métricas/testimonios inventados.
Lint: `node .claude/skills/hallmark/scripts/sloplint.mjs <archivo> [--render]`.
El render usa `puppeteer-core` instalado dentro de la carpeta de la skill (con su
propio `package.json`) y el Chrome del sistema; no es dependencia del sitio.

## Stack

**Pendiente.** Se decide cuando esté definido cómo compran los clientes
(catálogo + pedido por WhatsApp, carro con pago en línea, etc.) y quién actualiza
precios y stock.

## Comandos

**Pendiente** (se definen junto con el stack).
