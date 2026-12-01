# Estado de cuenta del contacto

Módulo `account_partner_statement` (localization-common).

Cuenta corriente por **moneda del comprobante**. Lee el **mayor**: todas las líneas **publicadas** de la cuenta a cobrar o a pagar del contacto comercial y de sus contactos hijos. Entran facturas, notas de crédito, pagos, recibos manuales, ajustes, canjes y saldos iniciales. El tipo de asiento no filtra.

---

## Dónde está

- Menú `Contabilidad → Informes → Partners → Estado de Cuenta del Contacto`
- En la ficha del contacto: botón **Estado de cuenta** (abre **este** informe, no el nativo de Odoo)

Si elegís un contacto hijo, el informe usa el comercial.

---

## Uso

1. **Contacto** y, si hay varias compañías, **Empresa** (con una sola queda fija).
2. **Ver como:** **Cliente (lo que nos debe)** o **Proveedor (lo que le debemos)**.
3. **Período** es un solo rango (desde–hasta). Debajo: **Año en curso**, después **Todos los movimientos**.
4. **Actualizar** arma el listado (saldo inicial + movimientos del período).
5. **PDF** / **Excel** / **Enviar por mail** usan el mismo contenido. El mail adjunta PDF y Excel a la plantilla *Estado de cuenta*.

![Estado de cuenta: Período, PDF y Excel](img/odoo-estado-cuenta.jpg)

Columnas:

| Columna | Contenido |
|--------|-----------|
| Fecha | Fecha del comprobante |
| Concepto | Factura, nota de crédito, pago o asiento (enlace al documento) |
| Comprobantes | En filas de **pago**: facturas o bills conciliados (nativo). Varios en la misma celda, separados por coma; en pantalla cada uno es enlace |
| Lado | Solo con **Incluir canjes**: Cliente o Proveedor |
| Debe / Haber / Saldo | Importes en la moneda del movimiento. Por moneda hay encabezado, saldo inicial si aplica, movimientos y **Subtotal** |

Las diferencias de cambio **realizadas** (las que crea Odoo al conciliar) no tienen importe en la moneda del comprobante: no aparecen como fila y no cambian el saldo en moneda extranjera.

El PDF usa el **layout de reporte de la compañía** (logo, dirección y pie nativos). No hay un segundo logo en el cuerpo del informe.

---

## Incluir canjes

Marcá **Incluir canjes** para traer también la cuenta del otro lado (viendo como cliente, su cuenta a pagar, y al revés). La columna **Lado** dice de qué cuenta viene cada fila.

Una factura de canje y el pago que la cancela aparecen los dos y se netean. Un asiento que toca las dos cuentas (por ejemplo un canje que cancela una factura de venta contra una de compra) sale en dos filas, una por lado.

Las **notas de crédito** (devolución al cliente o del proveedor) entran con el signo que corresponde a ese lado. Un cobro de devolución no se omite.

Si el listado está paginado, **Descartar** no pierde las líneas ni tira error.

---

## Revaluaciones no realizadas

`Contabilidad → Configuración → Ajustes`, bloque **Estado de cuenta del contacto**: elegí los diarios de revaluación (se pueden elegir diarios archivados).

Las líneas **sin conciliar** de esos diarios no entran al informe: son revaluaciones de cambio de fin de mes, no deuda del contacto. Si una línea de esos diarios está conciliada con una factura o un pago, sí aparece.

---

## Aviso de saldo

Si el saldo final por moneda no coincide con el residual del mayor del contacto, el formulario muestra un aviso con las dos cifras. Aparece, por ejemplo, cuando:

- hay revaluaciones excluidas que todavía están en el mayor;
- una factura en una moneda se pagó en otra (el informe separa por moneda; el mayor no).

El control se hace solo si el período llega hasta hoy (o no tiene fecha final). El aviso no sale en el PDF ni en el Excel.

---

## Notas

- Pagos sin conciliación dejan **Comprobantes** vacío.
- Un pago sin asiento contable (diario sin cuenta de pagos pendientes) no mueve el mayor y no aparece hasta que se concilia con el banco.

---

## Véase también

- [Pagos](pagos.md)
- [Segunda moneda](multimoneda.md)
