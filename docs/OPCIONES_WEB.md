# Opciones para el sitio de Vera Congelados

> El diseño y el código los hacemos nosotros. No hay pago en línea: el pedido se cierra
> por WhatsApp. Cifras consultadas el 26-11-2026.

---

## Opción A — Catálogo + pedido por WhatsApp

**Qué incluye**
- Una página con el catálogo: foto, nombre, formato y precio de cada pack.
- Lista de pedido y botón "Pedir por WhatsApp" con el mensaje ya armado.
- Secciones de despacho y contacto.
- El dueño cambia precios y marca productos agotados en una planilla de Google, sin
  tocar código.

**Qué no incluye:** stock automático ni panel de administración.

**Trabajo:** 20 a 35 horas.

**Precio sugerido: $300.000 a $450.000.**

**Costo para el cliente:** dominio .cl $9.990 al año. Hosting gratis.

**Rama:** `feature/opcion-basica`.

---

## Opción B — Catálogo con stock y panel

**Qué incluye**
- Todo lo de A.
- Una ficha propia por producto.
- Stock por producto: se descuenta o se marca agotado.
- Panel con clave donde el dueño carga productos, fotos, precios y stock.

**Trabajo:** 70 a 120 horas.

**Precio sugerido: $900.000 a $1.300.000.**

**Costo para el cliente:** dominio $9.990 al año + base de datos ≈ $25.600 al mes
(Supabase Pro, US$25; el plan gratuito se pausa tras una semana sin uso y no tiene
respaldos).

**Rama:** `feature/opcion-catalogo-stock`.

---

## Cómo se calculó el precio

- Un freelance web en Chile cobra entre **$15.000 y $50.000 por hora** según
  experiencia ([Twine](https://www.twine.net/es/find/web-developers/cl); sin fecha ni
  fuente propia, solo referencia).
- El mercado paga **$150.000 a $500.000** por una web básica de pyme y **desde $500.000
  a $800.000** por una tienda online
  ([GoDaddy](https://www.godaddy.com/resources/latam/clientes/cuanto-cuesta-pagina-web-chile)).
- **A** calza con el mercado: a mitad de rango sale ≈ $13.600 por hora.
- **B** queda más bajo, ≈ $11.600 por hora a mitad de rango, porque el panel y la base
  de datos suman muchas horas. Cobrar más es justificable, pero supera lo que suele pagar un
  emprendimiento.

## Antes de cotizar

- Si emites boleta de honorarios, te retienen cerca de un 15 % (verificar el porcentaje
  2026 en el SII). Súmalo si quieres recibir esos montos líquidos.
- Deja por escrito cuántas rondas de cambios incluye el precio.
- Después de la entrega: mantención mensual fija o cobro por cambio (a definir).

## Recomendación

Partir con **A**. Hoy el negocio vende por WhatsApp y la acción principal del sitio es
"Pedir por WhatsApp". Si después necesita stock y panel, se pasa a B reutilizando el
diseño y la planilla (sus columnas se definen pensando en esa migración).

## Plan de implementación

**A — `feature/opcion-basica`**
- Carpeta `site/` con `index.html`, `styles/` (tokens, base, componentes y estilos del
  bosquejo), `scripts/` (catálogo desde la planilla y pedido por WhatsApp), `data/`
  (copia de respaldo del catálogo) e `img/`.
- Commit inicial: esqueleto con las secciones del bosquejo, el CSS copiado y el CSV
  del catálogo solo con encabezados.
- Pasos: columnas de la planilla → tarjetas generadas desde la planilla (estados
  agotado y sin foto del bosquejo) → pedido por WhatsApp → despacho y contacto con
  datos confirmados → publicar en Cloudflare Pages con el dominio.

**B — `feature/opcion-catalogo-stock`**
- Sitio igual a A, más una página de ficha por producto y un panel `/admin` con login.
- Productos, stock y fotos en Supabase.
- Commit inicial: esqueleto de A más el esquema de la base de datos (productos, stock).
- Pasos: base de datos → catálogo y fichas leyendo de la base → panel para el dueño →
  descuento de stock al confirmar un pedido → publicar.

## Bosquejo de hallmark

- **En A** se reutiliza casi entero; solo se agregan la planilla y el pedido.
- **En B** se reutiliza igual y además se diseñan la ficha de producto y el panel.
- `styles.css` del bosquejo está pensada primero para escritorio; al pasarla al sitio
  se ajusta para partir desde el celular.

## Pendiente (preguntar al dueño)

- Cuántos productos tiene y cada cuánto cambian precio y disponibilidad.
- Si el dominio .cl ya existe.
- Comunas, días y costo de despacho.
- Logo original y fotos de los productos (hoy solo hay capturas de Instagram).
