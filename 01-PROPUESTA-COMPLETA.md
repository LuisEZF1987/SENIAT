# Sistema Nacional de Facturación Electrónica de Venezuela (FEN)
## Documento de Propuesta — Programa Nacional

**Presentado a:** Presidencia de la República Bolivariana de Venezuela
**Programa:** FEN — Facturación Electrónica Nacional
**Versión:** 1.0 — Julio 2026

> **Nota de lectura.** Los puntos marcados **`[SUP]`** (supuesto) son decisiones de diseño
> que asumen aspectos técnicos que el SENIAT aún **no publica** de forma abierta. Están
> construidos para ser intercambiables sin rehacer el sistema, y deben cerrarse contra el
> esquema oficial una vez firmado el marco de colaboración. Su presencia es una muestra de
> rigor, no de improvisación: el diseño ya prevé dónde encaja el dato oficial.

---

## 1. Marco legal vigente

Venezuela **ya tiene** un régimen de facturación digital en vigor. La plataforma propuesta
no inventa una obligación: **ordena, unifica y hace cumplible** una obligación que ya existe.

| Norma | Qué establece | Relevancia |
|---|---|---|
| **Providencia SNAT/2024/000102** (Gaceta Oficial 43.032, 19-dic-2024) | Regula la emisión de facturas y documentos fiscales por medios digitales. | Marco central de la factura digital. |
| **Providencia SNAT/2024/000121** | Exige **homologación** del software de facturación ante el SENIAT; proveedor **domiciliado en Venezuela**; prohíbe que el software permita acceso a la base de datos, anulación de facturas o modificación del programa. | Define quién puede proveer el software y bajo qué reglas. |
| **Providencia SNAT/2014/0032** | Regula a las **imprentas digitales** (entidad autorizada para asignar el número de control). | Base legal del rol que operaría la empresa. |
| **Providencia SNAT/2011/0071** y **SNAT/2018/0141** | Régimen de **máquinas fiscales** (impresoras fiscales, cajas registradoras, POS fiscal). | Coexisten con la factura digital; exigen registro separado. |

**Calendario de obligatoriedad:**
- **19 de marzo de 2025** — obligatoria para quienes venden **exclusivamente** por medios
  electrónicos (tiendas en línea, redes sociales).
- **19 de marzo de 2026** — obligatoria para **toda operación** realizada por canal
  electrónico.

**Conclusión:** el cumplimiento ya es exigible y está en marcha. Lo que falta es la
**infraestructura nacional** que lo haga viable para todos, incluidos quienes no tienen
condiciones técnicas ni energía estable. Ese es el vacío que llena FEN.

---

## 2. El modelo propuesto: imprenta digital (PAC/OSE)

Venezuela adoptó —igual que México (PAC) y Perú (OSE)— un **modelo de intermediario**: la
validez fiscal de una factura no la da el emisor por sí solo, sino el **número de control**
que le asigna una **imprenta digital autorizada** por el SENIAT. Este modelo es más robusto
que el de transmisión directa, porque interpone un validador de confianza entre millones de
emisores y el Estado.

### Actores del sistema

```
        ┌──────────────────────── PKI Nacional (SUSCERTE) ────────────────────────┐
        │   Raíz del Estado → PSC acreditado → certificado del emisor y del nodo   │
        └─────────────────────────────────────────────────────────────────────────┘

   (1) EMISOR                     (2) IMPRENTA DIGITAL              (3) NÚCLEO SENIAT
   Software homologado            Nodo autorizado                  Repositorio nacional
   ┌────────────────┐  factura    ┌────────────────────┐  registro ┌───────────────────┐
   │ Comercio/PYME  ├────────────►│ Asigna Nº de control│─────────►│ Repositorio +     │
   │ emite su       │             │ Valida (IVA, RIF)   │  acuse   │ validación        │
   │ documento      │◄────────────┤ Sella con firma HSM │◄─────────┤ Portal contribuy. │
   │                │  Nº control │ Registro inalterable│          │ Declaración       │
   │                │  + PDF      └────────────────────┘          │ pre-llenada       │
   └───────┬────────┘                                             └───────────────────┘
           │
           └─► SIN INTERNET: usa números de control pre-autorizados guardados localmente;
               factura igual; al reconectar, sube todo en orden y sin duplicar.
```

### Flujo en palabras

1. El comercio emite su factura con **software homologado**.
2. La **imprenta digital** le asigna el **número de control** (lo que le da validez fiscal),
   la valida y la **sella electrónicamente**.
3. El documento queda registrado en el **repositorio nacional del SENIAT**, disponible para
   el emisor, el receptor y la administración tributaria.
4. Con esos datos, el SENIAT **pre-llena las declaraciones** de ambas partes.

---

## 3. Arquitectura técnica

### 3.1 Componentes

**Lado del emisor (software homologado — implementaciones de referencia):**
- **FEN-Web** — emisor web para comercios y PYMES.
- **FEN-Móvil** — app para el pequeño comerciante y el sector informal (funciona sin PC y
  sin conexión permanente). **Camino gratuito**, clave para la inclusión.
- **FEN-POS / Puente Fiscal** — integración con **máquinas fiscales** (HKA, Bematech, Epson)
  para la venta presencial, con el registro separado que exige la norma.
- **FEN-API** — integración para ERPs y sistemas de terceros.

**Nodo Imprenta Digital (el rol autorizado):**
- Asignación de números de control, validación fiscal, firma en **HSM** (módulo de hardware
  de seguridad), **registro inalterable**, y sincronización con el SENIAT.

**Núcleo Nacional SENIAT:**
- Repositorio nacional de documentos, revalidación, portal del contribuyente y **motor de
  declaraciones pre-llenadas**.

### 3.2 Estándar del documento

- **Modelo interno canónico: UBL 2.1** (el estándar internacional usado por Colombia y Perú),
  transformado por un **adaptador de perfil** al formato oficial del SENIAT. Esto permite que,
  cuando se conozca el esquema real `[SUP]`, se ajuste **un solo componente** sin rehacer el
  resto.
- Documentos soportados: factura, nota de crédito, nota de débito, comprobante de retención
  (IVA e ISLR) y guía de despacho.
- **Firma electrónica XAdES-BES** sobre la cadena de confianza **SUSCERTE**.

### 3.3 Multi-moneda (realidad venezolana)

- La moneda fiscal es el **Bolívar (VES)**; el IVA y el ISLR se liquidan en Bs.
- Cada documento registra la **tasa oficial del BCV** del día (tomada de un feed oficial, no
  fijada libremente por el emisor) y puede expresar totales en **USD** en paralelo.
- Se modela explícitamente el **IGTF (3%)** sobre pagos en divisas.

---

## 4. Emisión sin luz y sin internet (el diferenciador venezolano)

Ningún sistema de facturación en línea tradicional sobrevive a los cortes eléctricos e
intermitencia de conexión del país. FEN se diseña **al revés**: asume que la falla es la
norma y garantiza que **el comercio nunca deja de facturar**.

### Folios delegados (números de control pre-autorizados)

Inspirado en el sistema de **folios CAF de Chile**, el mecanismo funciona en dos niveles:

1. El SENIAT autoriza a la imprenta digital un **bloque de numeración**.
2. La imprenta entrega a cada emisor un **lote de números de control pre-autorizados y
   firmados**, que el software guarda **localmente**.

Con ese lote, el emisor puede **facturar completamente sin conexión**: toma un número de
control de su lote local, firma la factura con su certificado (la firma no necesita
internet) y entrega el comprobante al cliente.

### Reconciliación al reconectar

Cuando vuelve la conexión, el sistema **sube automáticamente** las facturas emitidas offline,
**en orden** y **sin duplicar** (cada documento tiene una huella única —CUFE— que impide el
doble registro). La validez fiscal nunca se pierde, porque nació de un número de control ya
autorizado más la firma del emisor.

> **Este es el corazón de la propuesta.** Es lo que hace que el sistema funcione en Maracaibo
> un día de racionamiento eléctrico igual que en una oficina de Caracas con fibra óptica.

---

## 5. Seguridad y cumplimiento

La Providencia 000121 impone prohibiciones estrictas al software. FEN las cumple **por
arquitectura**, no por promesa:

| Exigencia de la norma | Cómo lo garantiza FEN |
|---|---|
| El software **no** debe permitir acceso a la base de datos | El servicio corre con permisos mínimos (solo lectura/escritura de datos, nunca modificar estructuras); no hay consola de base de datos expuesta. |
| **No** se pueden anular facturas | Registro **solo-agregar** (append-only): no existe función de borrado. Una corrección se hace con **nota de crédito**, nunca eliminando. |
| **No** se puede modificar el programa de facturación | Cada versión se **firma, versiona y re-homologa**; se registra la huella del binario. |

Además:
- **HSM** (módulo de hardware de seguridad) resguarda las claves de firma del nodo: nunca
  salen del hardware.
- **Registro encadenado por huella (hash):** alterar un documento rompería toda la cadena
  posterior — es **evidencia de manipulación** automática.
- **Doble factor (2FA)**, control de acceso por roles y **auditoría completa** de cada acción.

---

## 6. El valor tributario: declaración casi automática

Este es el argumento decisivo, tanto para el Estado como para el ciudadano.

Como el sistema conoce **todas las facturas emitidas y recibidas de cada RIF**, puede armar
solo la declaración:

- **IVA (Forma 00030 mensual):** débito fiscal (lo que facturó) − crédito fiscal (lo que le
  facturaron) + retenciones. El contribuyente recibe un **borrador pre-llenado**.
- **ISLR:** acumula ingresos y retenciones para el borrador anual.
- **Retenciones:** el comprobante de retención alimenta automáticamente a ambas partes.

**Resultado:** el contribuyente **revisa y confirma** en lugar de transcribir. Esto reduce
el error, baja el costo de cumplir, y —como todo está cruzado— **reduce la evasión y sube la
recaudación** sin necesidad de crear ni subir un solo impuesto.

---

## 7. Hardware e infraestructura

### 7.1 Núcleo nacional (soberano)

Por el contexto de sanciones, se **evita nube estadounidense** (AWS/Azure) y se prioriza
**infraestructura soberana**:
- Dos sitios (alta disponibilidad + recuperación ante desastres), idealmente en datacenter
  del Estado (p. ej. infraestructura CANTV).
- Servidores de origen **no estadounidense** (Huawei, Inspur, Lenovo).
- Almacenamiento de objetos soberano (MinIO) con réplica triple para el repositorio nacional.
- **HSM de red** (p. ej. Utimaco, de origen europeo) para el sellado nacional.

### 7.2 Nodo Imprenta Digital

- Servidores redundantes + **HSM** dedicado + base de datos del registro + respaldo de energía.

### 7.3 Punto del contribuyente (PYME) + Kit de Resiliencia Venezuela

Este kit es lo que hace la propuesta **realista** para el país:

| Componente | Función | Referencia |
|---|---|---|
| Mini-PC + software homologado | Emisión | Intel N100, 8–16 GB |
| Máquina fiscal (si vende presencial) | Registro fiscal presencial | HKA, Bematech, Epson |
| **Regulador de voltaje (AVR)** | Protege de la inestabilidad de tensión | 1–2 kVA |
| **Inversor + batería LiFePO4** | Mantiene POS y router durante apagones | Inversor 1–2 kVA + batería 100 Ah |
| **Starlink** | Internet primario donde no hay fibra | ~$60/mes, consumo 50–75 W |
| **Router 4G dual-SIM** | Respaldo de conexión automático | Digitel / Movistar / Movilnet |
| **Panel solar 400 W + MPPT** (opcional) | Independencia de la red eléctrica | Recarga la batería |

Para el pequeño comerciante e informal: **solo un teléfono Android** con **FEN-Móvil**
(gratuito, offline). Sin PC, sin máquina fiscal, sin barrera de entrada.

---

## 8. Despliegue por fases

Alineado al calendario del SENIAT y al segmento elegido para arrancar (**comercio general /
PYMES**):

| Fase | Alcance | Horizonte |
|---|---|---|
| **0 — Piloto** | Comercio general / PYMES en una región o gremio acotado; flujo completo end-to-end. | Q4 2026 |
| **1 — Obligados actuales** | E-commerce y contribuyentes especiales (ya obligados desde 2025). | H1 2027 |
| **2 — Grandes contribuyentes + máquina fiscal** | ERPs vía API; integración de impresoras fiscales con registro separado. | H2 2027 |
| **3 — General + sector informal** | FEN-Móvil gratuito, campaña de adopción, cobertura nacional. | 2028 |

---

## 9. Rol de la empresa y lo que se solicita al Estado

**Rol propuesto:** la empresa proponente —**venezolana, domiciliada, con RIF activo**
(requisito de la Providencia 000121)— opera como **imprenta digital autorizada + proveedor de
software homologado**, en **colaboración público-privada** con el SENIAT.

**Lo que se solicita del Estado:**
1. **Acceso al esquema técnico oficial** del SENIAT (formato del documento y del número de
   control) mediante memorando de entendimiento.
2. **Acreditación** como imprenta digital (SNAT/2014/0032) y ante la PKI nacional **SUSCERTE**.
3. **Respaldo institucional** para el piloto y el marco de colaboración.

---

## 10. Riesgos y mitigación

| Riesgo | Mitigación |
|---|---|
| El esquema técnico del SENIAT **no es público** | Arquitectura de **adaptador** (el formato oficial es un solo componente intercambiable); firmar MOU con el SENIAT o **aliarse con una imprenta digital ya autorizada** para obtener el esquema real. |
| **Sanciones** que afectan compra de nube y hardware | Infraestructura **soberana / no estadounidense**; documentar cadena de suministro. |
| **Acreditación PKI (SUSCERTE)** en ruta crítica | Iniciarla de forma temprana; usar certificados de prueba en el piloto. |
| **Domicilio del proveedor** en Venezuela | Ya cubierto: empresa venezolana con RIF. |
| **Re-homologación** por cada versión ralentiza cambios | Ciclo de versiones firmadas y congeladas en producción; pipeline de homologación. |
| **Adopción del sector informal** | FEN-Móvil gratuito y offline; el Kit de Resiliencia subsidiado en puntos críticos. |

---

## 11. Ventaja de ejecución: la base ya existe

No se parte de cero. La empresa proponente **ya opera en producción** componentes centrales
de un sistema de facturación electrónica (para otro país), lo que reduce el tiempo y el
riesgo:

| Activo probado en producción | Aporte a FEN |
|---|---|
| Motor de **firma electrónica XAdES** + manejo de certificados | Se adapta a la cadena SUSCERTE. |
| Algoritmo de **dígito verificador (módulo-11)** | Reutilizable para el número de control. |
| Patrón de **cola con reintentos e idempotencia** | Base del modo contingencia (offline). |
| Generación de **PDF** y motor de **reportes fiscales agregados** | Representación impresa y pre-llenado de declaraciones. |
| Plataforma web con **doble factor, auditoría y registro inalterable** | Esqueleto del software homologado. |

---

## 12. Próximos pasos

1. **Reunión inicial** con la Presidencia / SENIAT para presentar esta propuesta y acordar el
   marco de colaboración.
2. **Memorando de entendimiento** que dé acceso al esquema técnico oficial.
3. **Definición del piloto** (región/gremio de PYMES) y del cronograma detallado.
4. **Acreditación** como imprenta digital y ante SUSCERTE (ruta crítica, iniciar de inmediato).

---

*Documento preparado como base para la presentación ante la Presidencia. Todos los supuestos
técnicos `[SUP]` deben cerrarse contra el esquema oficial del SENIAT y ser revisados por un
asesor tributario y legal venezolano antes de cualquier compromiso formal.*
