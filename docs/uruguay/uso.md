# Uso — Uruguay

Operación diaria con CFE ya configurado en **Testing** o en **Producción**.

!!! tip "Un solo camino"
    **Imprimir** y **Enviar** son los botones nativos de Odoo. No hay un segundo botón “PDF CFE”. Cuando el comprobante está emitido, el PDF default **es** el CFE.

---

## Factura de cliente

1. `Contabilidad → Clientes → Facturas` → Crear.

    ![Lista de facturas de cliente](img/odoo-facturas.jpg)
2. Elegí el **diario de ventas** CFE (define tipo e-Factura / e-Ticket y el punto).
3. Partner: RUT si es e-Factura; consumidor final si es e-Ticket (según reglas DGI).
4. Líneas, impuestos, plazo de pago.
5. **Confirmar.** Odoo arma el CFE y lo manda al conector (Testing o Producción según la compañía).
6. Esperá el estado (aceptado / observado / rechazado). **Pendiente de Aceptación Comprobante** es espera de DGI, no un rechazo: no reenvíes. El detalle queda en el historial del comprobante y en la pestaña de factura electrónica.

    ![Factura: Imprimir, Enviar y estado CFE](img/odoo-factura-form.jpg)

En la pestaña **Factura Electrónica** del mismo comprobante: serie, número, tipo CFE, sucursal y punto.

    ![Pestaña Factura Electrónica: serie, número y tipo](img/odoo-factura-cfe.jpg)

Si DGI/el conector **rechaza**: corregí el motivo y volvé a confirmar según el circuito del conector (no inventes un número a mano).

Un **e-Recibo** (cobranza) usa la misma serie que las facturas: ese número **no** deja la factura siguiente en rojo. Un hueco real sí.

### Imprimir

Botón **Imprimir** (nativo). Un solo PDF.

En compañía, **Reporte de comprobantes**:

- **Reporte genérico**: factura nativa de Odoo. Arriba a la izquierda van el logo y los datos de la compañía. A la derecha, una grilla con el RUT del emisor, el tipo, el número, la fecha de factura, el vencimiento, la moneda y la forma de pago. A la izquierda van los datos del comprador y a la derecha el RUT o la cédula. El fondo es blanco. Bubble y Wave redondean ese recuadro. El cuerpo también sigue el diseño: Bubble pinta el encabezado de las líneas y el total, Striped y Wave rayan las líneas, Bold marca el encabezado con una franja, Boxed enmarca la tabla. No se imprime el segundo total en pesos. La vista previa del asistente de diseño muestra una cotización, no la factura CFE. No se imprime la tira de fecha límite, entrega, origen y referencia. Después de los totales va el recuadro Adenda (el texto de la factura) y, si hay cuentas elegidas, el título Cuentas bancarias. El QR, el código de seguridad, el CAE y el vencimiento del CAE van al pie. El estilo (Light, Bubble, etc.) cambia bordes, color y tipografía.
- **Proveedor de factura electrónica**: el Print baja el PDF del conector. Queda de respaldo.

El estilo (Light, Bubble, Striped, etc.) es el de **Ajustes → Ajustes generales → Diseño de documentos**. En ese mismo wizard, **Cuentas bancarias** reemplaza el número de cuenta único: elegís una, varias o todas. En el PDF salen banco, número y moneda de cada cuenta.

Los comprobantes **recibidos** (bandeja) siguen usando el PDF del proveedor: es el comprobante del emisor, no una factura nuestra.

El cron **Descargar Comprobantes Recibidos** baja la bandeja solo. Pide los **últimos 45 días** hasta hoy (incluye el mes anterior el día 1). La fecha hasta se calcula al crear el lote, no al arrancar el servidor. Lo que ya estaba no se duplica. A mano, el formulario sigue proponiendo desde el día 1 del mes hasta hoy.

Al crear la factura desde un CFE recibido, el impuesto de cada línea lo manda el comprobante: exento queda exento, tasa mínima 10%, tasa básica 22% y lo no facturable va sin impuesto, aunque el producto tenga otro impuesto cargado. El impuesto del producto solo se conserva si es de la misma compañía y su tasa coincide con la del comprobante. Las retenciones u otros impuestos que no son IVA quedan como están en el producto: no los define el comprobante y no entran en esa comparación de IVA. Si hay más de un impuesto configurado para el mismo tratamiento, o el IVA creado no coincide con el del comprobante, la línea queda en **Procesado con problemas** y en la factura se arma una actividad **Por hacer** con el motivo: revisar los impuestos antes de validarla.

### Enviar

Botón **Enviar** (asistente nativo `account.move.send`). Usá una **plantilla de correo** de la compañía (asunto y cuerpo editables). No hardcodear el mail al cliente en código.

---

## Pedido de venta

En el pedido, **Orden de compra** del cliente pasa a la factura y al XML CFE.

**Aplicar redondeo** aparece si en `Ajustes → Ventas` está **Habilitar redondeo en la venta** (solo compañía Uruguay). Hace falta un producto tildado **Es producto de redondeo**. El botón agrega o ajusta esa línea.

El redondeo automático de la moneda (método en la ficha de moneda) solo se aplica a **ventas**. Las facturas de proveedor no lo heredan.

---

## Nota de crédito y débito

DGI valida el vínculo en el XML (`Referencia` / `IndGlobal`). Creá la NC/ND
desde la factura original (o cargá el origen a mano en borrador). Odoo **ya
no corta la firma** si falta origen: si DGI observa, corregís y reenvías.

1. Desde la factura: acción nativa **Nota de crédito** (o débito, si aplica).
2. Mismo diario / familia de tipo (NC de e-Factura vs NC de e-Ticket).

    ![Nota de crédito vinculada al comprobante original](img/odoo-nc.jpg)

---

## Factura de proveedor

1. `Contabilidad → Proveedores → Facturas`.
2. Diario de compras. Si llegó por bandeja CFE, suele crearse en borrador: revisá cuentas e impuestos y confirmá.
3. Serie, número y tipo DGI del **proveedor** (numeración ajena).
4. Conciliación contra el listado DGI: ver [Conciliación](conciliacion.md).

    ![Factura de proveedor con pestaña Factura Electrónica](img/odoo-factura-prov.jpg)

---

## e-Remito (181)

**Validar** el albarán no emite el CFE. Primero queda Hecho; después **Emitir Comprobante**.

En el tipo de operación (`Inventario → Configuración → Tipos de operación`): **Utiliza Facturación electrónica**, sucursal y punto.

1. Entrega / transferencia con ese tipo. **Validar** (estado Hecho).
2. Revisá tipo 181, sucursal y punto.
3. **Emitir Comprobante.** Esperá estado DGI. Pestaña Factura Electrónica + PDF.
4. **Imprimir** usa la representación del remito (sin importes de venta).
5. **Anular e-Remito** (indicador DGI 8). Cancelar el albarán no alcanza.

![Transferencia validada: Anular e-Remito](img/odoo-remito.jpg)

---

## Pagos electrónicos (e-Factura cobranza)

Recibo que el proveedor ya emitió (`IndCobPropia=1`). No es la factura de la mercadería y la compañía no emite otro CFE al aprobarlo.

Menú: `Contabilidad → Proveedores → Pagos electrónicos`.

1. Al bajar el CFE, Odoo pide el PDF y avisa que hay un pago para procesar. Hay una sola línea por serie, tipo y número.
2. En **Aprobar** se ve el total y, factura por factura, el importe del comprobante. La suma de esa columna es el monto del pago.
3. Si ya hay un pago confirmado del mismo importe imputado a esas facturas, **Aprobar** lo trae elegido en **Pago ya registrado**. El saldo en cero de esas facturas no es un error. **Conciliar con pago existente** solo vincula el CFE; no vuelve a avisar a Proinfo.
4. Si no existe, **Crear pago interno** abre el registro de pago nativo (diario, método e imputación por factura con los mismos importes). Al confirmar queda publicado, imputado y vinculado al CFE. El comprobante del medio queda solo en el pago.
5. **Factura** abre las facturas de proveedor y **Pago** abre el pago. Debajo del nombre del pago figura **Pago electrónico Nº** con serie, tipo y número. El PDF del recibo queda como **adjunto principal** de la línea (y se copia al pago). La pestaña **XML** muestra el XML.

Si falta el PDF, el comprobante del medio, una factura citada, o el monto no coincide con el saldo, no se registra un pago nuevo.

---

## Recibo de pago (sin CFE)

**Imprimir** en un cobro o pago que **no** es resguardo ni CFE baja **Recibo de Pago**. El archivo se llama `Recibo …`, no Resguardo.

En el PDF: domicilio de la compañía (calle + complemento), **Forma de pago** = nombre del **diario**, y las facturas conciliadas (número CFE; si la factura no tiene CFE, su referencia). Sin facturas, el memo.

---

## e-Resguardo (182)

Retenciones en el circuito de pagos. Diario con flag **diario resguardo**.
En la pestaña **Retenciones** cargá una o más líneas (código DGI + importe),
como en Biller. Esas líneas alimentan el 1146 / 1144 / 2183.

| Menú | Qué es |
|------|--------|
| `Contabilidad → Proveedores → Resguardos emitidos` | 182 que emitís al pagar a un proveedor |
| `Contabilidad → Clientes → Resguardos recibidos` | 182 que te emitieron (bandeja CFE) |
| `Contabilidad → Proveedores → Anulación de resguardos` | anulación de un resguardo emitido |

1. Crear el resguardo (o llega por XML).
2. Confirmar / publicar: emite el CFE.
3. Anular: **Anular Resguardo** arma el documento de anulación. La conciliación del original **no** se revierte sola: hay que desconciliar a mano.

El PDF de representación puede tener límites: priorizá XML y estado DGI.

![Resguardo emitido](img/odoo-resguardo.jpg)

---

## e-Boleta de cambio de divisas (151)

Llega por la bandeja de **Comprobantes recibidos** (Proinfo), igual que una factura de proveedor.

1. Descargá el lote y **Crear comprobantes** (o **Reintentar crear** en la línea).
2. Si el banco emisor está configurado (`Contabilidad → Configuración → E-Boletas → Configuración de bancos`), Odoo genera el asiento en el diario **BCDIV**, baja el **PDF** del CFE (Proinfo) y lo deja en el chatter de la línea y del asiento, igual que una factura o pago electrónico recibido. En la línea se ve la **fecha del comprobante** (emisión del CFE).
3. **Imprimir** en el asiento BCDIV también abre ese PDF del CFE (no el asiento contable genérico).
4. Si falta el PDF: **Reintentar PDF** en la línea.
5. Menú `Contabilidad → Proveedores → Boletas Cambio Divisas`: líneas 151 en `done` o esperando TC BCU. Las sin banco van a `Boletas sin identificar` (mismo menú Proveedores).

Sin configuración de banco, la línea queda en **Boletas sin identificar** para revisión manual (wizard de dirección compra/venta).

---

## Consulta RUT en el día a día

En el contacto: tipo RUT + número → **Consulta RUT**. Sirve antes de facturar para no emitir contra un RUT inválido.

![Contacto con tipo RUT y botón Consulta RUT](img/odoo-consulta-rut.jpg)

---

## Cheques

Gestión de cheques propios y de terceros: [Cheques](cheques.md).

---

## Reportes DGI

El circuito completo (calcular, aprobar, TXT / 1376) está en [Reportes DGI](reportes.md). El menú: `Contabilidad → Uruguay`.

---

## Véase también

- [Configuración](configuracion.md)
- [Conciliación DGI](conciliacion.md)
- [Reportes DGI](reportes.md)
- [Diferencia de cambio](diferencia-cambio.md)
- [Cheques](cheques.md)
- [Pago en la tienda](pagos-web.md)
