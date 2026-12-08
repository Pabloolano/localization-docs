# Ventas en acopio

!!! note "En resumen"
    Un acopio es una venta que el cliente paga por adelantado y retira de a poco. La orden **no se factura**: la factura se carga aparte y se vincula. El control es en **montos**: cada entrega descuenta del saldo facturado.

Una venta en acopio se factura por adelantado y la mercadería se entrega después, durante el plazo de la orden. El cliente puede cambiar productos: el control no es por cantidad, es por **monto**.

El módulo es `sale_acopio`.

---

## Marcar la orden

En el presupuesto o en la orden confirmada:

1. Marcá **Venta en acopio**. Se puede tildar también con la orden ya confirmada. En una orden cancelada no.
2. En la pestaña **Acopio**, elegí la **base del saldo**:
    - **Neto sin IVA** (viene así).
    - **Total con IVA**.
3. La fecha de entrega sigue siendo la de la orden (**Fecha de compromiso**).

Para cambiar un producto: desbloqueá la orden, bajá la cantidad (o ponela en 0) de la línea que sale, agregá la línea nueva con su precio y volvé a bloquear. El bloqueo de la orden es el de Odoo.

!!! warning "El precio de la línea nueva sale de la tarifa"
    Al agregar un producto, Odoo toma el precio de la tarifa, no el de la orden de compra del cliente. Cargá a mano el precio de la OC. Una línea mal cargada (por ejemplo, a $ 1) **no da ningún error** y deja mal el saldo.

    En una orden confirmada aparece un aviso al elegir el producto. Si alguna línea queda con el precio de lista o en 1, arriba del formulario aparece **Hay líneas con precio de tarifa o en 1**. El aviso se va cuando se corrige el precio.

![Alertas de acopio arriba del formulario](img/odoo-acopio-alertas.jpg)

---

## Vincular la factura

La factura de acopio suele cargarse a mano, con líneas genéricas, y ya estar publicada. No tiene que haber salido de la orden.

En la pestaña **Acopio**, **Facturas vinculadas**:

- factura de cliente o nota de crédito;
- publicada;
- mismo cliente (la entidad comercial) y la misma moneda que la orden.

La nota de crédito **resta**. Una factura solo puede estar en una orden de acopio.

Vincular lo hace un usuario de Ventas que también tenga permiso de facturación. **Desvincular** una factura solo lo puede hacer **Contabilidad / Administrador**.

Una factura vinculada **no se puede pasar a borrador**. Para corregirla, primero hay que desvincularla.

Mientras la orden tenga facturas vinculadas no se puede destildar **Venta en acopio**. Primero Contabilidad / Administrador desvincula las facturas; después se destilda.

La orden y la factura se ven una a la otra con el botón **Acopio**.

---

## Saldo

| Campo | Qué suma |
| --- | --- |
| Facturado neto | Suma de las líneas de producto de las facturas vinculadas. No entra el redondeo ni las líneas que no son de producto. La nota de crédito resta |
| Facturado total | Total de la factura, con IVA |
| Entregado neto / total | Cantidad entregada × precio con descuento, y el IVA de la línea |
| Saldo | Facturado − entregado, en la base elegida |

La pestaña **Acopio** repite el resumen en un recuadro fijo, y cada campo explica en su ayuda (**?**) qué es y cómo se calcula.

![Pestaña Acopio](img/odoo-acopio-pestana.jpg)

Estados:

- **Sin factura vinculada**: todavía no hay facturas en la pestaña. No es un acopio agotado. Arriba del formulario aparece **Vinculá la factura de acopio para que el saldo sea correcto**.
- **Con saldo**: queda monto facturado sin entregar.
- **Agotado**: hay facturas y el saldo es cero (con la tolerancia de la moneda).
- **Excedido**: se entregó más valor del facturado. Arriba del formulario aparece un aviso rojo.

Bajar la cantidad de una línea, incluso a cero, no cambia el **precio unitario** ni el **descuento**. Si se cargaron mal, se corrigen editándolos a mano. Si se cambia el producto o la unidad de medida, el precio y el descuento se vuelven a calcular. Una línea nueva toma el precio, el descuento y los impuestos del producto.

El **desglose por impuesto** muestra la base facturada, la base entregada y la diferencia de cada tasa. Sirve cuando se cambia un producto del 22% a uno del 10%, o al revés: el saldo total puede cerrar y el IVA no.

Si una misma línea tiene dos impuestos, el facturado neto cuenta esa base una sola vez y el desglose la muestra en cada impuesto. La suma de las bases del desglose puede ser mayor que el neto.

---

## Qué no hace la orden

Mientras sea acopio, la orden **no queda a facturar**: las líneas no tienen cantidad a facturar y no entra en el filtro **A facturar**. El botón **Crear factura** no se muestra.

Crear la factura desde la orden (o desde el asistente) está bloqueado. **Contabilidad / Administrador** puede crear la factura normal igual: el botón vuelve a aparecer y, en el asistente, hay que marcar **Confirmo facturar esta orden de acopio**. Al publicarla queda vinculada al acopio, aunque la publique un usuario de Contabilidad sin permisos de Ventas. Anticipo por porcentaje o por importe fijo no se ofrece y el servidor lo rechaza.

Si se facturan varias órdenes juntas desde la lista, las de acopio **se excluyen**: se facturan las demás y aparece un aviso con las órdenes de acopio que quedaron afuera. Si todas las seleccionadas son de acopio, da error. El pago online tampoco factura una orden de acopio.

---

## Entregas

Validar el remito no controla precios: el remito no cambia.

Si con esa entrega el saldo pasa a **Excedido**, la entrega **igual se valida**. Queda una nota en el chatter de la orden y un aviso en pantalla con el exceso.
