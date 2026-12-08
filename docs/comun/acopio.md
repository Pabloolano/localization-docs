# Ventas en acopio

!!! note "En resumen"
    Un acopio es una venta que el cliente paga por adelantado y retira de a poco. La factura sale de la orden, con **Factura de acopio**. El control es en **montos**: cada entrega descuenta del saldo facturado.

La mercadería se entrega después, durante el plazo de la orden. El cliente puede cambiar productos: el control no es por cantidad, es por **monto**.

---

## Cómo se factura

1. Armá la orden con los productos y los precios de la OC del cliente.
2. Marcá **Venta en acopio**. Se puede tildar también con la orden ya confirmada. En una orden cancelada no.
3. En la pestaña **Acopio**, elegí la **base del saldo**: **Neto sin IVA** (viene así) o **Total con IVA**. La fecha de entrega sigue siendo la de la orden (**Fecha de compromiso**).
4. Confirmá la orden.
5. **Crear factura** → **Factura de acopio**. Lo puede hacer un usuario de Ventas con permiso de facturación. Queda en borrador, ya vinculada a la orden.
6. Revisá el borrador: una línea por tasa (sin producto, cantidad 1, el neto pendiente), la adenda y la OC. Corregí lo que haga falta.
7. Confirmá la factura. A partir de ahí se entrega y el saldo se controla en la pestaña **Acopio**.

La factura trae la OC de la orden (`ref` y, en Uruguay, el número que viaja al CFE), el plazo de pago y la posición fiscal. La adenda lista cantidad, producto y neto de las líneas. El importe sale de la moneda de la orden y del idioma del cliente (en pesos uruguayos, `$ 148.200,00`). Se puede editar mientras la factura está en borrador.

Quien emitió el borrador (Ventas con permiso de facturación) puede **cancelarlo**. Al cancelarlo se desvincula solo de la orden.

Si la línea tiene más de un impuesto, la factura de acopio no se genera: hay que dejar un impuesto por línea. Si a un producto le falta la cuenta de ingreso, la orden lo avisa y la factura se rechaza al crearla.

Si esa factura es por la diferencia (ya había otra vinculada), la adenda se titula **Detalle de la orden de compra (total)** y lista igual todas las líneas de la orden.

Si después se agregan líneas a la orden, otra **Factura de acopio** factura solo la diferencia. Si no queda saldo pendiente, da error.

![Alertas de acopio arriba del formulario](img/odoo-acopio-alertas.jpg)

!!! warning "Al confirmar la factura se firma el CFE"
    En el borrador aparece el aviso. Al confirmar se firma el comprobante y no se puede modificar. Una factura de acopio ya confirmada no vuelve a borrador: para corregirla, Contabilidad / Administrador primero la desvincula.

Mientras sea acopio, la orden **no queda a facturar**: las líneas no tienen cantidad a facturar y no entra en el filtro **A facturar**. El botón de facturas de la orden muestra también la factura de acopio.

**Factura normal** (la de Odoo, línea por producto) solo la crea Contabilidad / Administrador, marcando la confirmación en el asistente. Anticipo por porcentaje o por importe fijo no se ofrece y Odoo no lo deja.

Si se facturan varias órdenes juntas y la selección está mezclada, las de acopio quedan afuera y aparece un aviso. Si todas son de acopio, se emite una factura de acopio por orden. El pago online no factura una orden de acopio.

---

## Cambio de producto

Para cambiar un producto: desbloqueá la orden, bajá la cantidad (o ponela en 0) de la línea que sale, agregá la línea nueva con su precio y volvé a bloquear. El bloqueo de la orden es el de Odoo.

!!! warning "El precio de la línea nueva sale de la tarifa"
    Al agregar un producto, Odoo toma el precio de la tarifa, no el de la orden de compra del cliente. Cargá a mano el precio de la OC. Una línea mal cargada (por ejemplo, a $ 1) **no da ningún error** y deja mal el saldo.

    En una orden confirmada aparece un aviso al elegir el producto. Si alguna línea queda con el precio de lista o en 1, arriba del formulario aparece **Hay líneas con precio de tarifa o en 1**. El aviso se va cuando se corrige el precio.

Bajar la cantidad de una línea, incluso a cero, no cambia el **precio unitario** ni el **descuento**. Si se cargaron mal, se corrigen editándolos a mano. Si se cambia el producto o la unidad de medida, el precio y el descuento se vuelven a calcular.

---

## Facturas emitidas por fuera

Si la factura ya se emitió fuera del módulo, se vincula a mano en la pestaña **Acopio**, **Facturas vinculadas**:

- factura de cliente o nota de crédito;
- publicada;
- mismo cliente (la entidad comercial) y la misma moneda que la orden.

La nota de crédito **resta**. La que se hace revirtiendo una factura de acopio ya vinculada queda vinculada sola a la misma orden. Una factura solo puede estar en una orden de acopio.

Vincular lo hace un usuario de Ventas que también tenga permiso de facturación. **Desvincular** solo lo puede hacer **Contabilidad / Administrador**.

Mientras la orden tenga facturas vinculadas no se puede destildar **Venta en acopio**. Primero se desvinculan y después se destilda.

La orden y la factura se ven una a la otra con el botón **Acopio**.

---

## Saldo

| Campo | Qué suma |
| --- | --- |
| Facturado neto | Suma de las líneas de producto de las facturas vinculadas **publicadas**. Un borrador no entra. No entra el redondeo ni las líneas que no son de producto. La nota de crédito resta |
| Facturado total | Total de la factura, con IVA |
| Entregado neto / total | Cantidad entregada × precio con descuento, y el IVA de la línea |
| Saldo | Facturado − entregado, en la base elegida |

La pestaña **Acopio** repite el resumen en un recuadro fijo, y cada campo explica en su ayuda (**?**) qué es y cómo se calcula.

![Pestaña Acopio](img/odoo-acopio-pestana.jpg)

Estados:

- **Sin factura vinculada**: todavía no hay facturas en la pestaña. No es un acopio agotado. Arriba del formulario aparece **Emití la factura de acopio desde Crear factura**.
- **Factura de acopio en borrador**: hay una factura vinculada sin confirmar, o un borrador que cambia lo que queda por facturar. El saldo sigue mostrando solo lo publicado, así que no figura el importe del borrador. El borrador sí cuenta para no emitir dos veces lo mismo.
- **Con saldo**: queda monto publicado sin entregar.
- **Agotado**: hay facturas y el saldo es cero (con la tolerancia de la moneda).
- **Excedido**: se entregó más valor del facturado. Arriba del formulario aparece un aviso rojo.

El **desglose por impuesto** muestra la base facturada, la base entregada y la diferencia de cada tasa. Sirve cuando se cambia un producto del 22% a uno del 10%, o al revés: el saldo total puede cerrar y el IVA no.

Si una misma línea tiene dos impuestos, el facturado neto cuenta esa base una sola vez y el desglose la muestra en cada impuesto. La suma de las bases del desglose puede ser mayor que el neto.

---

## Entregas

Validar el remito no controla precios: el remito no cambia.

Si con esa entrega el saldo pasa a **Excedido**, la entrega **igual se valida**. Queda una nota en el chatter de la orden y un aviso en pantalla con el exceso.
