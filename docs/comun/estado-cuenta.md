# Estado de cuenta del contacto

Módulo `account_partner_statement` (localization-common).

Cuenta corriente por **moneda del comprobante**, separando lado Cliente y Proveedor.

El informe lee el **mayor**: todas las líneas publicadas de la cuenta a cobrar (Cliente) o a pagar (Proveedor) del contacto y sus contactos hijos, sea cual sea el tipo de asiento: facturas, notas de crédito, pagos, recibos manuales, ajustes, canjes y saldos iniciales.

---

## Dónde está

- Menú **Contabilidad → Informes → Partners → Estado de Cuenta del Contacto**
- En la ficha del contacto: botón **Estado de cuenta** (abre **este** informe, no el nativo de Odoo)

---

## Uso

1. Elegí partner, compañía y lado (Cliente / Proveedor). **Período** es un solo rango (desde–hasta). Debajo: **Año en curso**, después **Todos los movimientos**.
2. **Actualizar** arma el listado (saldo inicial + movimientos del período).
3. **PDF** / **Excel** / **Enviar por mail** usan el mismo contenido.

![Estado de cuenta: Período, PDF y Excel](img/odoo-estado-cuenta.jpg)

Columnas:

| Columna | Contenido |
|--------|-----------|
| Fecha | Fecha del comprobante |
| Concepto | Factura, nota de crédito, pago o asiento (enlace al documento) |
| Comprobantes | En filas de **pago**: facturas o bills conciliados (nativo). Varios en la misma celda, separados por coma; en pantalla cada uno es enlace |
| Lado | Solo con **Incluir canjes**: Cliente (cuenta a cobrar) o Proveedor (cuenta a pagar) |
| Debe / Haber / Saldo | Importes en la moneda del movimiento |

Las diferencias de cambio **realizadas** (las que crea Odoo al conciliar) no tienen importe en la moneda del comprobante: no aparecen como fila y no cambian el saldo en moneda extranjera.

El PDF usa el **layout de reporte de la compañía** (logo, dirección y pie nativos). No hay un segundo logo en el cuerpo del informe.

---

## Incluir canjes

Marcá **Incluir canjes** para traer también la cuenta del otro lado del contacto (viendo como cliente, su cuenta a pagar, y al revés). La columna **Lado** dice de qué cuenta viene cada fila.

Una factura de canje y el pago que la cancela aparecen los dos y se netean. Un asiento que toca las dos cuentas (por ejemplo un canje que cancela una factura de venta contra una de compra) sale en dos filas, una por lado.

Las **notas de crédito** (devolución al cliente o del proveedor) entran con el signo que corresponde a ese lado. Un cobro de devolución no se omite.

Si el listado está paginado, **Descartar** no pierde las líneas ni tira error.

## Revaluaciones no realizadas

En **Contabilidad → Configuración → Ajustes**, bloque *Cuentas por defecto*, **Estado de cuenta del contacto**: elegí los diarios de revaluación (se pueden elegir diarios archivados).

Las líneas **sin conciliar** de esos diarios no entran al informe: son revaluaciones de cambio de fin de mes, no deuda del contacto. Si una línea de esos diarios está conciliada con una factura o un pago, sí aparece.

## Aviso de saldo

Si el saldo final por moneda no coincide con el saldo pendiente del mayor del contacto, el formulario muestra un aviso con las dos cifras. Aparece, por ejemplo, cuando:

- hay revaluaciones excluidas que todavía están en el mayor;
- una factura en una moneda se pagó en otra (el informe separa por moneda; el mayor no).

El control se hace solo si el período llega hasta hoy (o no tiene fecha final). El aviso no sale en el PDF ni en el Excel.

## Notas

- Pagos sin conciliación dejan **Comprobantes** vacío.
- Un pago sin asiento contable (diario sin cuenta de pagos pendientes) no mueve el mayor y no aparece hasta que se concilia con el banco.
