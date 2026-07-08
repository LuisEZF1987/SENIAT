# dimed-seniat — Propuesta de Facturación Electrónica Nacional para Venezuela (FEN)

Documentos de la propuesta de un **Sistema Nacional de Facturación Electrónica** para
Venezuela, para presentar a la Presidencia. Producto nuevo e independiente de la suite Dimed.

## Contenido

| Archivo | Para qué |
|---|---|
| **00-RESUMEN-EJECUTIVO.md** | 1–2 páginas para la primera reunión / apertura de la presentación. |
| **01-PROPUESTA-COMPLETA.md** | Documento completo: marco legal, modelo, arquitectura, offline, seguridad, valor tributario, hardware, fases, riesgos. |
| **02-TRAZABILIDAD-REGULATORIA.md** | Mapa exigencia legal → componente, supuestos a cerrar, y fuentes. |

## En una frase

Operar como **imprenta digital autorizada + software homologado** (modelo tipo PAC/OSE) para
darle a Venezuela una plataforma nacional de facturación que **funciona sin luz ni internet**
(folios delegados + reconciliación) y que **pre-llena las declaraciones** de IVA/ISLR —
subiendo la recaudación y bajando el costo de cumplir, sobre infraestructura soberana.

## Estado

- **Entregable actual:** documento de propuesta (sin prototipo aún, por decisión del sponsor).
- **Sector piloto elegido:** comercio general / PYMES.
- **Requisito ya cubierto:** empresa venezolana con RIF (domicilio exigido por SNAT/2024/000121).

## Advertencia

Todos los puntos marcados `[SUP]` dependen del esquema técnico del SENIAT, que **no es
público**. Deben cerrarse mediante memorando de entendimiento con el SENIAT (o alianza con una
imprenta digital ya autorizada) y **revisarse con un asesor tributario/legal venezolano**
antes de cualquier compromiso formal.

## Exportar a PDF (para presentar)

Si tienes `pandoc` instalado:

```bash
pandoc 00-RESUMEN-EJECUTIVO.md 01-PROPUESTA-COMPLETA.md 02-TRAZABILIDAD-REGULATORIA.md \
  -o Propuesta-FEN-Venezuela.pdf --toc --pdf-engine=xelatex
```
