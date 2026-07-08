# Trazabilidad Regulatoria y Fuentes

Este anexo respalda la propuesta: mapea cada componente de FEN a la exigencia legal que
cumple, y lista las fuentes consultadas. Es material de apoyo para la revisión por un asesor
tributario/legal venezolano.

---

## 1. Mapa exigencia legal → componente de FEN

| Exigencia (norma) | Componente FEN que la cumple | Sección |
|---|---|---|
| Emisión de factura por medios digitales (SNAT/2024/000102) | Emisores homologados FEN-Web / Móvil / POS / API | §3.1 |
| Software **homologado** ante SENIAT (SNAT/2024/000121) | Implementaciones de referencia sujetas a homologación y re-homologación por versión | §5 |
| Proveedor **domiciliado en Venezuela** (000121) | Empresa proponente venezolana con RIF activo | §9 |
| **No** acceso a base de datos (000121) | Servicio con permisos mínimos (solo DML); sin consola SQL | §5 |
| **No** anulación de facturas (000121) | Registro append-only; corrección solo por nota de crédito | §5 |
| **No** modificación del programa (000121) | Versiones firmadas, versionadas y re-homologadas | §5 |
| **Número de control** asignado por imprenta digital (SNAT/2014/0032) | Nodo Imprenta Digital (asignación + folios delegados) | §2, §4 |
| Coexistencia con **máquinas fiscales** y registro separado (SNAT/2011/0071, 2018/0141) | FEN-POS / Puente Fiscal con registro separado | §3.1 |
| Firma electrónica con validez legal | XAdES-BES sobre PKI **SUSCERTE** | §3.2 |
| Liquidación fiscal en Bolívares | Moneda fiscal VES + tasa BCV + IGTF | §3.3 |

---

## 2. Calendario normativo

| Fecha | Hito |
|---|---|
| 19-dic-2024 | Publicación de SNAT/2024/000102 (Gaceta Oficial 43.032) |
| 19-mar-2025 | Obligatoria para vendedores exclusivamente electrónicos + exigencia de sistema homologado |
| 19-mar-2026 | Obligatoria para toda operación por canal electrónico |

---

## 3. Supuestos `[SUP]` a cerrar contra el esquema oficial

Estos puntos dependen de información que el SENIAT no publica abiertamente. El diseño los
aísla para que se resuelvan sin rehacer el sistema:

1. **Formato exacto del documento** (esquema XML / campos obligatorios del SENIAT).
2. **Formato y algoritmo del número de control** (estructura, dígito verificador).
3. **Existencia y contrato de un API** de la imprenta digital / SENIAT (o si es 100%
   intermediado por imprentas autorizadas).
4. **Algoritmo de firma exigido** (SHA-256/RSA vs. otro) y perfil XAdES aceptado.
5. **Momento legal de la validez fiscal** — si se acepta el modelo offline (tipo Chile) o se
   exige validación en línea (tipo México), lo que define cómo se regula la contingencia.
6. **Ruta de acreditación** como imprenta digital (SNAT/2014/0032) y ante SUSCERTE.
7. **Listado oficial** de sistemas/imprentas ya homologados (posibles aliados o competencia)
   — publicado en el portal del SENIAT.

**Cómo se cierran:** memorando de entendimiento con el SENIAT, y/o alianza con una imprenta
digital ya autorizada que ceda el acceso al esquema y al API reales.

---

## 4. Fuentes consultadas (julio 2026)

Régimen y providencias:
- Gálac — *Nuevas providencias SENIAT sobre facturación y otros documentos fiscales*:
  https://galac.com/galac-blog/providencias-seniat-facturacion/
- EDICOM — *Digital Invoicing in Venezuela (SENIAT)*:
  https://edicomgroup.com/blog/digital-invoicing-venezuela
- Lixie — *Cambios SENIAT 2026: facturación digital y homologación*:
  https://www.lixie.io/blog/el-blog-de-lixie-1/cambios-seniat-2026-todo-lo-que-tu-empresa-debe-saber-sobre-facturacion-digital-y-homologacion-103
- Nayma Consultores — *SENIAT publica listado de sistemas de facturación homologados (PA/00121)*:
  https://naymaconsultores.com/seniat-publica-listado-de-sistemas-de-facturacion-homologados-pa-00121/
- Portal SENIAT (fuente oficial, listado de sistemas homologados y máquinas fiscales):
  https://declaraciones.seniat.gob.ve/portal

Máquinas fiscales:
- POSVenezuela — *Equipos fiscales autorizados por el SENIAT*:
  https://posvenezuela.com/equipos-fiscales-autorizados-por-el-seniat/
- Gerencia y Tributos — *Tipos de máquinas fiscales autorizadas SENIAT*:
  https://gerenciaytributos.blogspot.com/2022/03/tipos-de-maquinas-fiscales-autorizadas-SENIAT.html

Condiciones de operación (energía / conectividad):
- Alta Densidad — *Starlink disponible oficialmente en Venezuela*:
  https://altadensidad.com/starlink-disponible-oficialmente-en-venezuela-internet-satelital-llega-con-planes-comerciales-tras-apertura-del-servicio/
- AKX Generator — *Beneficios de los inversores eléctricos para negocios en Venezuela*:
  https://akxgenerator.com/beneficios-de-los-inversores-electricos-para-negocios-en-venezuela/

> Nota: las fuentes secundarias (consultoras, proveedores) sirven de orientación. Antes de
> cualquier compromiso, **contrastar contra la Gaceta Oficial y el portal del SENIAT**, y
> validar con un asesor tributario/legal venezolano.
