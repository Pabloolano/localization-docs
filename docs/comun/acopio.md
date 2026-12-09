# Ventas en acopio

Guía operativa para **Ventas**, **Depósito** y **Contabilidad**. Ejemplo de pantallas: orden **S00382**, OC **2026-12-OC-04439** (DIGESA).

!!! note "Quién usa este manual"
    Ventas arma la orden y la factura de acopio. Depósito entrega con el tipo **Entregas acopio** y, si corresponde, emite el e-Remito. Contabilidad revisa el borrador fiscal, vinculaciones y cierre. **Proyectasoft** configura una sola vez el tipo de operación, el almacén y los plazos.

🇺🇾 Algunos clientes del Estado (como DIGESA) no aceptan notas de crédito: confirmá con Contabilidad antes de emitir una.

---

## Glosario

| Término | Qué es |
| --- | --- |
| **CFE** 🇺🇾 | Comprobante Fiscal Electrónico (factura, e-Remito, etc.) |
| **CAE** 🇺🇾 | Constancia de Autorización de Emisión asociada al CFE |
| **Proinfo** 🇺🇾 | Prestador / WS que firma y comunica el CFE con DGI |
| **DGI** 🇺🇾 | Dirección General Impositiva |
| **FERECCompraID** 🇺🇾 | Número de OC del cliente que viaja en el CFE |
| **NomItem** 🇺🇾 | Texto de la línea en el CFE (límite típico 79 caracteres) |
| **FEFO** | First Expired, First Out: reserva priorizando vencimiento |
| **Redondeo de efectivo** | Ajuste de centésimos en la factura para cerrar el total |
| **Backorder** | Entrega pendiente que queda al validar solo una parte |

---

## 1. Qué es una venta en acopio

**Quién:** todos (lectura).

!!! note "En una frase"
    Se factura **todo por adelantado**, se entrega **en partes**, el control es por **montos** (facturado contra entregado valorizado) y se pueden **cambiar productos** sin rehacer la factura.

Casos típicos: licitaciones del Estado u órdenes de compra con presupuesto del año que pagan antes de retirar. El cliente paga la OC completa; se va entregando cuando hay stock y vencimiento útil.

Qué implica en Odoo:

- La orden lleva el tilde **Venta en acopio**.
- En la pestaña **Acopio** elegís el **Detalle de la factura** (antes de la primera factura):
  - **Agrupada por impuesto** (default): una línea por tasa y cuenta, adenda con el detalle.
  - **Igual a las líneas de la orden**: la factura copia productos, cantidades y textos de la OC (sin la palabra «acopio»). Usalo con clientes del Estado que rechazan líneas genéricas.
- Cada entrega descuenta del **saldo de acopio** (cantidad entregada × precio de la línea, con o sin IVA según la base).
- Las líneas de la orden quedan con cantidad a facturar en 0: no entran al filtro **A facturar** ni al pago online.

---

## 2. Quién hace qué y con qué permisos

**Quién:** Contabilidad / Administrador (asignar grupos del cliente).

| Rol | Grupos habituales | Qué hace |
| --- | --- | --- |
| **Ventas** | Usuario de Ventas | Crea la orden, marca acopio, confirma, cambia productos, controla saldo |
| **Ventas con facturación** | Ventas + facturación | Emite **Factura de acopio**, cancela borradores propios, vincula facturas publicadas |
| **Depósito** | Inventario / usuario de stock | Reserva lotes, valida entregas, emite e-Remito |
| **Contabilidad / Administrador** | Contabilidad (manager) | Revisa borrador fiscal, corrige cuentas, desvincula facturas, factura normal (excepcional), cierre |

Sin permiso de facturación no sale el borrador de acopio. Sin Contabilidad / Administrador no se desvincula una factura ni se fuerza una **Factura normal**.

---

## 3. Configuración inicial

**Quién:** **Proyectasoft**. Lo hace una sola vez por compañía / almacén. Ventas y Depósito no tocan esta sección.

Reinicio del servicio Odoo: lo hace **Proyectasoft** (infra / quien opera el servidor). Después de instalar el módulo, si el menú o el tipo de operación no aparecen, pedí el reinicio; no lo hace el usuario de Ventas.

### 3.1 Instalar el módulo

1. Andá a **Aplicaciones**.
2. Buscá **Venta en acopio**.
3. Instalá. Si falta el menú o los campos nuevos, Proyectasoft reinicia el servicio Odoo.

### 3.2 Tipo de operación «Entregas acopio» + e-Remito 🇺🇾 Uruguay

**Inventario → Configuración → Tipos de operación → Nuevo.**

Copiá los valores fiscales y de ubicación del tipo **Remitos Electrónicos** de la compañía:

| Campo | Valor (ejemplo Remitos Electrónicos) |
| --- | --- |
| Nombre | **Entregas acopio** |
| Tipo de operación | **Entrega** (salida) |
| Almacén | el de la compañía |
| Método de reservación | **Manual** |
| Prefijo de secuencia | `ACOPIO` (queda `ACOPIO/OUT/…`) |
| Ubicación de origen | la misma que Remitos Electrónicos (ej. productos habilitados) |
| Ubicación de destino | **Customers** |
| Tipo de devolución | el retorno de Remitos Electrónicos (o el IN estándar de la compañía) |
| Utiliza Facturación electrónica | **Sí** |
| Sucursal | la misma que Remitos Electrónicos (ej. Sucursal por defecto) |
| Punto de emisión | el mismo que Remitos Electrónicos (ej. Punto de emision por defecto) |

![Tipo Entregas acopio: reserva Manual y CFE activo](img/acopio/06-tipo-operacion-acopio.png)

!!! tip "e-Remito 🇺🇾: qué recomendamos"
    **No** uses el tipo **Remitos Electrónicos** como tipo de acopio: reserva **En la confirmación** y te arma reservas al confirmar la venta.  
    Dejá **Entregas acopio** con reserva **Manual** y activá **Utiliza Facturación electrónica** + la misma sucursal/punto que Remitos Electrónicos.  
    El comprobante es CFE tipo **181** (e-Remito). Se firma **después** de validar la entrega, con el botón **Emitir Comprobante** (no al validar).  
    En local con FE neutralizada el botón aparece pero la emisión se bloquea (esperado). En producción, con FE activa, ese es el camino.

### 3.3 Asignarlo en el almacén

1. **Inventario → Configuración → Almacenes** → abrí el almacén.
2. Pestaña **Configuración del almacén**.
3. En el bloque **Acopio**, campo **Tipo de operación acopio** → **Entregas acopio**.
4. Guardá.

![Almacén con Tipo de operación acopio](img/acopio/07-almacen-acopio.png)

Al confirmar una orden de acopio, la entrega nace con ese tipo: **sin** reserva automática. El planificador tampoco reserva. Solo **Comprobar disponibilidad** reserva (FEFO con la fecha real del remito).

### 3.4 Plazos de pago con código DGI 🇺🇾 Uruguay

**Contabilidad → Configuración → Plazos de pago.**

Abrí el plazo que usás con el Estado (ej. **60 días**). Tiene que tener el **código DGI** cargado (ej. `2`). Sin eso el CFE sale mal.

![Plazo 60 días](img/acopio/11-plazo-pago.png)

### 3.5 Productos

En cada ficha (**Inventario / Ventas → Productos**):

| Campo | Qué poner |
| --- | --- |
| Tipo | Bienes |
| Puede ser almacenado / rastreo | **Sí**, seguimiento **por lote** |
| Impuesto de venta | IVA 22 % o 10 % según el producto |
| Cuenta de ingreso (pestaña Contabilidad) | En la ficha del producto (ej. **4105** para 22 %, **4106** para 10 %) |
| Precio de lista | neto OC ÷ kits, 2 decimales (orientativo; en la orden va el de la OC) |

![Cuenta de ingreso en la ficha](img/acopio/10-producto-impuesto-cuenta.png)

!!! warning "IVA distinto en la cotización"
    Si la OC pide otra tasa que la de la ficha, **no cambies el producto**. Cambiá el impuesto **en la línea de la orden** antes de confirmar. Si igual la cuenta de la ficha no coincide con la tasa de la línea, Contabilidad corrige la cuenta en el **borrador** de la factura (ver §5).

### 3.6 Categoría «Productos con info incompleta»

Para kits que todavía no tienen código interno / proveedor / costo:

1. Creá la categoría **Productos con info incompleta** (sin cuenta de ingreso propia de categoría).
2. La cuenta de ingreso sigue yendo **en cada producto**.

Obligatorios desde el alta (no se dejan para después):

- Impuesto de venta  
- Cuenta de ingreso  
- Precio unitario de la OC (en la línea)  
- Unidad de medida  
- Seguimiento por lote si es almacenable  

Se puede completar después: código interno, marca, proveedor, costo, categoría definitiva.

---

## 4. Crear la orden de acopio

**Quién:** Ventas.

### 4.1 Cabecera

1. **Ventas → Pedidos → Órdenes de venta → Nuevo.**
2. **Cliente:** el de la OC (ej. DIGESA-MSP).
3. **Referencia del cliente:** el número de OC tal cual (ej. `2026-12-OC-04439`).  
   🇺🇾 Va al CFE como **FERECCompraID**. Sin esto el Estado rechaza la factura.
4. **Plazo de pago:** el de la OC, con código DGI 🇺🇾.
5. **Fecha de compromiso:** la de la OC.
6. Líneas: productos y **precios de la OC** (precio por kit, 2 decimales).

![Orden: Venta en acopio y estado Con saldo](img/acopio/01-orden-cabecera.png)

![Líneas con precios de la OC](img/acopio/02-orden-lineas.png)

### 4.2 Impuesto en la línea

Si la cotización tiene una tasa distinta a la del producto:

1. En la línea, abrí **Impuestos**.
2. Sacá el de la ficha y poné el de la OC **antes de confirmar**.
3. **Nunca** cambies el IVA del producto para acomodar una cotización.

### 4.3 Marcar acopio y confirmar

1. Tildá **Venta en acopio**.
2. En la pestaña **Acopio**, dejá **Base del saldo** en **Neto sin IVA** (default) salvo que Contabilidad pida **Total con IVA**.
3. **Confirmar**.

Tenés que ver: estado de la orden **Pedido de venta**, badge de acopio **Sin factura vinculada**, smart button de **Entrega** con un remito tipo **Entregas acopio** en espera (sin reservas).

### 4.4 Controles contra la OC

Compará las bases de la orden con las de la OC. La diferencia de **centésimos** es esperable: el precio por kit se carga a **2 decimales** (neto OC ÷ kits), así que cantidad × precio no siempre reproduce el neto exacto de la OC.

Ejemplo DIGESA OC 2026-12-OC-04439 (ver §13):

| Tasa | Neto OC | Neto en la orden |
| --- | ---: | ---: |
| IVA 22 % | 963.023,53 | 963.023,55 |
| IVA 10 % | 204.399,98 | 204.400,00 |

!!! note "Total de la OC (ejemplo DIGESA)"
    Con IVA y **redondeo de efectivo** (−0,03 en el ensayo), el total final de la factura es **1.399.728,70**.

---

## 5. Emitir la factura de acopio

**Quién:** Ventas con facturación; Contabilidad revisa el borrador antes de confirmar.

### 5.0 Detalle de la factura (antes de emitir)

En la pestaña **Acopio**, campo **Detalle de la factura** (editable solo hasta la primera factura de acopio):

| Valor | Cuándo | Qué sale en la factura |
| --- | --- | --- |
| **Agrupada por impuesto** | Default; clientes que aceptan líneas genéricas | Una línea por tasa/cuenta; adenda con el detalle de productos |
| **Igual a las líneas de la orden** | Clientes del Estado (MSP, DIGESA, etc.) que rechazan líneas genéricas | Una línea por producto de la orden (más secciones/notas); adenda corta `OC …` |

Si el impuesto de una línea difiere del de la ficha del producto (ej. Zika al 22 % con cuenta 4106), el borrador avisa: **Revisá la cuenta…** y listá esas líneas antes de confirmar.

### 5.1 Crear el borrador

1. En la orden confirmada: botón **Crear factura** (barra superior).
2. En el asistente elegí **Factura de acopio** (no **Factura normal**).
3. **Crear borrador**.

![Botón Crear factura en la orden de acopio](img/acopio/13-crear-factura-boton.png)

![Asistente: Factura de acopio seleccionada](img/acopio/04-crear-factura-wizard.png)

### 5.2 Qué revisar en el borrador

Checklist antes de confirmar:

| # | Qué mirar | Qué tenés que ver |
| --- | --- | --- |
| 1 | Líneas | **Agrupada:** una por tasa/cuenta, cant. 1, sin producto. **Igual a las líneas:** una por producto (textos de la OC), sin la palabra «acopio» |
| 2 | Adenda / narración | **Agrupada:** detalle cantidad · producto · neto. **Igual a las líneas:** solo `OC {número}` (editable) |
| 3 | Orden de compra / ref | El número de OC |
| 4 | Plazo y vencimiento | Los de la orden |
| 5 | Totales | Bases, IVA, redondeo de efectivo, total = OC (± centésimos) |
| 6 | Aviso amarillo | Recuerda que al confirmar se firma el CFE 🇺🇾 |
| 7 | **Cuenta si el IVA de la línea ≠ ficha (obligatorio)** | Si cambiaste el impuesto en la línea (ej. Zika a 22 %) y la ficha tiene cuenta de otra tasa (4106), **corregí la cuenta a 4105** **antes** de confirmar. En modo líneas el aviso lista esas líneas |

![Factura de acopio registrada (ejemplo ensayo)](img/acopio/05-factura-acopio.png)

![Líneas por tasa y cuenta + adenda](img/acopio/05b-factura-lineas.png)

!!! tip "Vista previa antes de firmar"
    Antes de confirmar, mandale al cliente una **vista previa del borrador** (PDF / Vista previa) para que valide totales, OC y adenda. Recién con su OK confirmás.

!!! danger "Confirmar = firmar el CFE 🇺🇾"
    Al confirmar la factura se firma el comprobante electrónico y **no se puede modificar**. Revisá todo en borrador. Si ya confirmaste mal, hablá con Contabilidad antes de tocar nada.

🇺🇾 Algunos clientes del Estado (como DIGESA) no aceptan notas de crédito: confirmá con Contabilidad antes de emitir una.

### 5.3 Después de confirmar

1. Controlá número, CAE, QR (en producción con FE activa) 🇺🇾.
2. **Imprimir** el PDF.
3. Enviá al cliente con la **carta de acopio**. Si el partner no tiene email, va a mano.
4. En la orden, pestaña **Acopio**, el estado pasa a **Con saldo** (o **Agotado** si no queda nada).

### 5.4 Si el CFE se rechaza 🇺🇾 Uruguay

**Quién:** Ventas / Contabilidad (avisar a Proyectasoft si es tema de WS o certificado).

Dónde se ve el estado:

| Documento | Dónde |
| --- | --- |
| Factura | Formulario de la factura: campos / pestaña de **Factura Electrónica** (estado CFE, hash, CAE, QR). También el chatter si Proinfo devolvió error. |
| e-Remito | Remito en estado **Hecho** tras **Emitir Comprobante**: mismos campos CFE / pestaña Factura Electrónica. |

Si **Proinfo** o **DGI** rechazan:

1. Leé el mensaje de rechazo (chatter o estado CFE).
2. No improvises correcciones fiscales sin Contabilidad.
3. Avisá a **Contabilidad** y a **Proyectasoft** (soporte CFE) con el número de comprobante, la OC y el texto del error.
4. Corregí solo lo que indiquen (datos del partner, OC, adenda en un nuevo borrador si aún no firmó, etc.).

🇺🇾 Algunos clientes del Estado (como DIGESA) no aceptan notas de crédito: confirmá con Contabilidad antes de emitir una.

Si todavía está en **borrador**: mandá la vista previa, esperá OK, recién entonces confirmás (ver §5.2).

---

## 6. Entregar mercadería

**Quién:** Depósito.

### 6.1 Abrir la entrega

Desde la orden: smart button **Entrega**, o  
**Inventario → Operaciones → Entregas** (filtrá por `ACOPIO/OUT` / tipo **Entregas acopio**).

![Lista de remitos ACOPIO/OUT](img/acopio/12-lista-entregas-acopio.png)

![Entrega pendiente (backorder)](img/acopio/08-entrega-pendiente.png)

### 6.2 Reservar, lotes, validar

1. **Comprobar disponibilidad** (reserva Manual → recién ahí reserva).
2. Revisá lotes: FEFO por vencimiento. Si no hay lote usable a la fecha del remito, no reserva (ver §12).
3. Completá cantidades a entregar (parcial OK).
4. **Validar**. Si queda pendiente, Odoo pregunta y crea el backorder.
5. El saldo de acopio baja solo (neto/total según la base).

### 6.3 e-Remito 🇺🇾 Uruguay

En un remito **Hecho**, con el tipo configurado con CFE:

1. Tipo de documento: **(181) e-Remito**.
2. Pulsá **Emitir Comprobante**.
3. En producción: se firma y queda el CFE / QR en la pestaña de factura electrónica del remito.

![Remito hecho con botón Emitir Comprobante](img/acopio/09-entrega-done-eremito.png)

!!! warning "No cambies la fecha prevista del remito"
    Si alterás la fecha programada / deadline del picking o de los movimientos, al bajar cantidades después Odoo puede **crear una recepción (WH/IN)** en lugar de achicar el pendiente. Dejá la fecha que nace de la orden.

### 6.4 Qué pasa con el saldo

Después de validar, en la pestaña **Acopio**: suben **Entregado neto/total** y baja el **Saldo de acopio**. El desglose por impuesto muestra la diferencia por tasa.

---

## 7. Cambiar productos o cantidades

**Quién:** Ventas.

1. En la orden: **Desbloquear**.
2. Bajá la cantidad de la línea que sale (o poné **0**).
3. Agregá la línea nueva.
4. Cargá el **precio de la OC** a mano (Odoo pone el de tarifa; aparece el aviso).
5. **Bloquear**.

La entrega pendiente se actualiza sola (con **Entregas acopio** Manual y sin tocar fechas: baja el move, **no** crea recepción).

!!! tip "Aviso de precio"
    Solo alerta líneas **agregadas después de confirmar** sin editar el precio, o con precio ≤ 1. Corregí el precio y el aviso se va.

!!! warning "Cambio de producto ≠ factura nueva"
    Un cambio de producto **nunca** genera una factura de acopio nueva. Si cambia la tasa (ej. de 22 % a 10 % por el mismo monto), la diferencia entre tasas queda en el **desglose** de la pestaña Acopio y la **resuelve Contabilidad**.  
    Solo corresponde **otra Factura de acopio** si la OC se **amplía** (hay monto neto nuevo en la orden). Si intentás facturar sin monto nuevo, Odoo corta con error.

---

## 8. Controlar el saldo

**Quién:** Ventas, Depósito, Contabilidad.

Abrí la orden → pestaña **Acopio**.

![Pestaña Acopio: saldos y factura vinculada](img/acopio/03-pestana-acopio.png)

| Campo | Significado |
| --- | --- |
| Base del saldo | **Neto sin IVA** o **Total con IVA** (`acopio_basis`) |
| Facturado neto / total | Suma de facturas vinculadas **publicadas** (borrador no cuenta; NC resta) |
| Entregado neto / total | Cantidad hecha × precio (con descuento); el total suma IVA de la línea |
| Saldo de acopio | Facturado − entregado según la base |
| Facturas vinculadas | Facturas / NC ligadas a esta orden |
| Desglose por impuesto | Base facturada / entregada / diferencia por tasa |

### Estados

| Estado | Qué ves | Qué hacer |
| --- | --- | --- |
| **Sin factura vinculada** | Badge gris | Emitir Factura de acopio |
| **Factura de acopio en borrador** | Badge amarillo | Revisar y confirmar (o cancelar el borrador) |
| **Con saldo** | Badge azul/verdeagua | Seguir entregando |
| **Agotado** | Badge verde | Entregas cubiertas; cerrar si no queda pendiente |
| **Excedido** | Badge rojo + alerta | Parar entregas; Contabilidad revisa montos / ampliación |

---

## 9. Situaciones especiales

**Quién:** según el caso (indicado abajo).

### Cancelar un borrador de factura de acopio

**Ventas con facturación.** En la factura en borrador → **Cancelar**. Se desvincula sola de la orden.

### Nota de crédito de una factura de acopio 🇺🇾

**Contabilidad.** Al revertir una factura de acopio ya vinculada, la NC queda vinculada sola. En borrador no mueve el saldo; al confirmar, resta.

🇺🇾 Algunos clientes del Estado (como DIGESA) no aceptan notas de crédito: confirmá con Contabilidad antes de emitir una.

### Ampliación de la OC

**Ventas.** Solo si la OC se amplió (hay **monto neto nuevo**). Desbloqueá → agregá líneas con precios de la ampliación → bloqueá → **Crear factura → Factura de acopio** otra vez (solo factura el monto nuevo).

!!! warning "No confundir con cambio de producto"
    Cambiar un producto o pasar cantidad de una tasa a otra **no** es ampliación. No se emite factura adicional: el desglose muestra la diferencia y Contabilidad define el criterio. Si no hay monto nuevo, el sistema responde *No hay monto nuevo para facturar…*.

### Factura emitida por fuera del módulo

**Ventas con facturación** vincula; **Contabilidad / Administrador** desvincula.

En pestaña **Acopio → Facturas vinculadas**, agregá la factura:

- cliente o NC;
- **publicada**;
- mismo cliente comercial y misma moneda.

### Acopio excedido

Aparece la alerta roja. No sigas validando entregas. Revisá precios, cantidades y facturas con Contabilidad.

### Cierre del acopio

1. Depósito: cancelá la entrega pendiente si no se va a entregar más.
2. Ventas: **Bloquear** la orden.
3. Contabilidad: resolvé la diferencia (saldo a favor / a entregar / criterio comercial).

### Facturación en lote y pago online

Las órdenes de acopio **se excluyen**. Si mezclás selección, las de acopio no se facturan y aparece aviso. El pago online no genera factura de acopio.

---

## 10. Qué NO hacer

- No facturar con **Factura normal** (salvo Contabilidad / Administrador con confirmación explícita).
- No cambiar el **IVA del producto** para acomodar una cotización.
- No tocar la **fecha prevista** del remito ni de los movimientos.
- No destildar **Venta en acopio** si hay facturas vinculadas (primero desvincular).
- No borrar la orden de acopio.
- No emitir e-Remito desde un tipo con reserva **En la confirmación** para acopio: usá **Entregas acopio** Manual.
- No crear una factura de acopio nueva solo porque cambiaste un producto de tasa.

---

## 11. Avisos y mensajes

| Aviso / mensaje | Cuándo | Qué hacer |
| --- | --- | --- |
| *Emití la factura de acopio desde Crear factura.* | Acopio sin factura | Crear Factura de acopio |
| *Hay líneas agregadas después de confirmar con precio sin editar, o con precio ≤ 1…* | Línea nueva sin precio de OC | Editar precio unitario |
| Texto de cuentas faltantes (`acopio_account_warning`) | Producto sin cuenta de ingreso | Completar cuenta en la ficha |
| *El entregado valorizado supera lo facturado en acopio.* | Estado **Excedido** | Parar; Contabilidad |
| *Factura de acopio de … Al confirmar se firma el CFE…* 🇺🇾 | Borrador de factura | Revisar antes de confirmar |
| *Para emitir la factura de acopio hace falta un usuario de Ventas con permiso de facturación.* | Sin grupo | Pedir permiso |
| *No hay monto nuevo para facturar. Las diferencias entre tasas…* | Cambio de producto / sin ampliación (neto de la orden igual) | No facturar; Contabilidad resuelve el desglose |
| *Hay diferencias entre tasas… el pendiente por tasa supera el monto nuevo…* | Misma orden con **ampliación y cambio entre tasas**: las combinaciones positivas suman más que el pendiente total neto | Parar a propósito; no se arma factura automática. Lo define **Contabilidad** |
| *No hay saldo pendiente de facturar en acopio.* | Sin combos positivos | Nada que facturar / ampliar OC |
| *La factura de acopio no admite líneas con más de un impuesto…* | Línea con varios taxes | Dejar un impuesto por línea |
| *El producto X no tiene cuenta de ingreso.* | Al crear factura | Cargar cuenta en el producto |
| *La factura normal de una orden de acopio solo la crea Contabilidad / Administrador…* | Factura normal sin rol | Usar Factura de acopio |
| *Marque la confirmación para crear la factura normal igual.* | Factura normal sin tilde | Solo si Contabilidad lo pide |
| *No se puede crear un anticipo desde una orden de acopio.* | Anticipo % / fijo | Usar Factura de acopio |
| *Las órdenes seleccionadas son ventas en acopio y no se facturan en lote…* | Facturación masiva solo acopios | Facturar de a una |
| Notificación *No se facturaron las órdenes de acopio: …* | Lote mixto | Facturar acopios aparte |
| *La factura de acopio … no se puede pasar a borrador…* | Reset a draft | Desvincular (Contabilidad) y corregir |
| *La orden … tiene facturas vinculadas. Para destildar…* | Destildar acopio | Desvincular primero |
| Errores al vincular (otra moneda, otro cliente, no publicada, ya vinculada) | Vincular a mano | Cumplir reglas de §9 |
| *La entrega … dejó el acopio excedido…* | Validate con excedente | Revisar montos |

---

## 12. Problemas frecuentes

### No reserva lotes

**Causa:** lotes vencidos **antes** de la fecha del remito / compromiso; o sin stock en la ubicación de origen.  
**Qué hacer:** Depósito revisa vencimientos FEFO y ubicaciones. No adelantes la fecha del remito para “hacer entrar” un lote.

### Apareció una recepción (WH/IN) al bajar cantidad

**Causa:** Odoo no pudo fusionar el movimiento negativo porque el `date_deadline` del move pendiente no coincide con el del procurement (pasa si alguien tocó la fecha del remito o FEFO cambió deadlines).  
**Cómo evitarlo:** tipo **Entregas acopio** Manual + **no tocar fechas**. Con eso, bajar cantidad achica el pendiente y no crea IN.

### Falta la cuenta de ingreso

La orden avisa; al crear la factura de acopio falla. Cargá la cuenta de ingreso en la ficha del producto, pestaña Contabilidad.

### El total no coincide con la OC por centésimos

Normal: precio kit a 2 decimales × cantidad ≠ neto OC exacto; más redondeo de efectivo en la factura. Documentá el total final acordado (ej. **1.399.728,70**) y que Contabilidad lo valide en el borrador.

---

## 13. Anexo — Ejemplo DIGESA OC 2026-12-OC-04439

Ejemplo de ensayo: orden **S00382**, factura vinculada con total **1.399.728,70**.

### Totales de factura

| Concepto | Importe |
| --- | ---: |
| Base IVA 10 % | 204.400,00 |
| IVA 10 % | 20.440,00 |
| Base IVA 22 % | 963.023,55 |
| IVA 22 % | 211.865,18 |
| Redondeo de efectivo | −0,03 |
| **Total** | **1.399.728,70** |

### Entregas y saldos (S00382)

| Momento | Entregado neto | Saldo (neto) | Diff 10 % | Diff 22 % |
| --- | ---: | ---: | ---: | ---: |
| Post-factura | 0 | 1.167.423,55 | 204.400,00 | 963.023,55 |
| Tras `ACOPIO/OUT/00001` (Parvo G×2 + M×1) | 38.400 | 1.129.023,55 | 166.000,00 | 963.023,55 |
| Tras bajar Chikungunya IgM 4→3 | sin cambio de entregado | sin cambio | — | — |
| Tras agregar Anti-Hanta IgM ×1 @ 18.816 | sin entrega aún; queda en `ACOPIO/OUT/00003` | sin cambio de saldo | — | — |
| Tras `ACOPIO/OUT/00002` (Parvo M×1) | **51.200** | **1.116.223,55** | **153.200,00** | 963.023,55 |

Remitos: `ACOPIO/OUT/00001` y `00002` hechos; **`ACOPIO/OUT/00003` pendiente** (incluye Anti-Hanta IgM ×1 @ 18.816 para la próxima entrega). Tipo: **Entregas acopio** (Manual + CFE 🇺🇾).

Zika: IVA de línea 22 % con cuenta de ficha 4106 → en el borrador se corrigió cuenta a **4105** y el nombre de línea a «… – Zika» antes de confirmar.
