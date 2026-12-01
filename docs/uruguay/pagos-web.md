# Pago en la tienda (Handy)

Cierra la compra del **carrito** del sitio con la pantalla de **Handy**. El comprador no elige la pasarela en Odoo: si Handy está activo, **Pagar** abre esa pantalla y ahí carga la tarjeta, la red de cobranza o la transferencia.

No aparece en el botón **Pagar** de una factura ni en el enlace de pago de un pedido que no salió de la tienda.

---

## Configurar

1. `Contabilidad → Configuración → Proveedores de pago` → **Handy**.
2. Estado **Modo de prueba** o **Habilitado**.
3. **Secret del comercio.** En prueba lo publica el manual del botón v2.0 de Handy. En producción lo pide el comercio a Handy.
4. Al pasar de deshabilitado a prueba o habilitado, queda activo el medio **Pago en línea**.

Modo de prueba usa el entorno de prueba de Handy. Habilitado usa el de producción.

El sitio de la tienda tiene que ser accesible desde internet: si Odoo solo está en la red local, se genera el link de pago pero Handy no puede confirmar el pedido.

---

## Qué ve el comprador

1. Arma el carrito, la dirección y el envío.
2. En el pago hay un solo medio, **Pago en línea**, si Handy es el único proveedor publicado en el sitio.
3. **Pagar** abre la pantalla de Handy. Ahí elige el medio y carga los datos.
4. **Volver al comercio** lo trae a la página de estado. La compra se cierra cuando Handy confirma, aunque cierre la pestaña.

| Resultado | Pedido |
|-----------|--------|
| Pago exitoso | Se confirma |
| Pendiente (por ejemplo Redpagos) | Sigue en borrador hasta un pago exitoso |
| Rechazado | Sigue en borrador. Puede volver a pagar |

Monedas: pesos y dólares.

Si en Ventas está activa la factura automática, al confirmar el pago Odoo factura el pedido por el circuito que ya tenga la compañía.

---

## Devolución

Desde la transacción de pago, **una sola vez** y solo si el medio fue **tarjeta**. Redes de cobranza y transferencias no se devuelven por esta vía.

---

## Véase también

- [Uso](uso.md)
- [Pagos](../comun/pagos.md)
