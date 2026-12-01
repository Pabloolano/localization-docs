# Pago en la tienda (Handy)

Módulo `payment_handy_button` (**Pasarela Handy**). Cierra la compra del **carrito** del sitio. El comprador no elige la pasarela en Odoo: si este proveedor está activo, **Pagar** abre la pantalla de Handy y ahí carga la tarjeta, la red de cobranza o la transferencia.

No aparece en el botón **Pagar** de una factura ni en el enlace de pago de un pedido que no salió de la tienda.

---

## Configurar

1. Instalar **Pasarela Handy**.
2. `Contabilidad → Configuración → Proveedores de pago` → **Handy**.
3. Estado **Modo de prueba** o **Habilitado**.
4. **Secret del comercio**. En prueba lo publica el manual del botón v2.0 de Handy. En producción lo pide el comercio a Handy. No va a este sitio.
5. Al pasar de deshabilitado a prueba o habilitado, queda activo el medio **Pago en línea**.

Modo de prueba usa el API de prueba de Handy. Habilitado usa el de producción.

El aviso de pago tiene que poder entrar a `/payment/handy_button/webhook` desde internet. Un Odoo solo en la red local genera el link, pero no confirma el pedido solo.

---

## Qué ve el comprador

1. Arma el carrito, la dirección y el envío.
2. En el pago hay un solo medio, **Pago en línea**, si Handy es el único proveedor publicado en el sitio.
3. **Pagar** abre la pantalla de Handy. Ahí elige el medio y carga los datos.
4. **Volver al comercio** lo trae a la página de estado. La compra se cierra cuando llega el aviso, aunque cierre la pestaña.

| Aviso | Pedido |
|-------|--------|
| Pago exitoso | Se confirma |
| Pendiente (por ejemplo Redpagos) | Sigue en borrador hasta un aviso de pago exitoso |
| Rechazado | Sigue en borrador. Puede volver a pagar |

Monedas: pesos y dólares.

Si en Ventas está activa la factura automática, al confirmar el pago Odoo factura el pedido por el circuito que ya tenga la compañía.

---

## Devolución

Desde la transacción de pago, **una sola vez** y solo si el medio fue **tarjeta**. Redes de cobranza y transferencias no se devuelven por esta API.

---

## Véase también

- [Uso](uso.md)
- [Pagos](../comun/pagos.md)
