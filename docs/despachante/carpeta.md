# Despachante de aduana

Módulo `customs_broker`, repo `custom_broker`. App **Despachante**.

Sirve para cualquier despachante. No envía el trámite a la aduana: la liquidación se anota a mano.

---

## Carpeta y despacho

`Despachante → Carpetas → Nuevo`. El número que aparece es el **correlativo**. Al oficializar se carga el **número oficial** en esa misma carpeta. Una salida es otra carpeta.

La carátula, el canal, el levante y el provisorio están en la misma ficha. El menú es `Despachante → Carpetas`.

1. Estado **Cotización**. En la pestaña Cotización van el tributo estimado, los gastos y el honorario. **Enviar cotización** abre el correo con el correlativo. El texto del mail se edita en la plantilla Cotización de la carpeta.
2. **Documentos.** Una ficha por documento, con su imagen. En la factura, **Leer factura** extrae las líneas de ese archivo. El NCM propuesto sale del catálogo de ese cliente o del código impreso en la factura. **Confirmar** lo ratifica. El RADE se ve solo si la compañía es de Uruguay. Depósito, número, contenedor y manifiesto se anotan en el documento con el que tienen que coincidir.
3. **Armar ítems** agrupa las líneas confirmadas de la factura que tiene imagen. Una partida del catálogo que no está en esa factura no entra. El estado no se puede saltar.
4. **Pasar a provisorio** pide la referencia y la liquidación.
5. **Pedir fondos**, después **Oficializar** con el número de aduana. Después de oficializar, ese número no se cambia.
6. Canal y fecha de levante. **Registrar levante**.
7. Pestaña **Stock**: depósito, número de stock, manifiesto, contenedor y precinto. Tienen que estar en un documento de la carpeta. El contenedor tiene que cerrar el dígito. Cada fila tiene su saldo. La salida elige la fila de stock de la carpeta de ingreso y la cantidad que saca.

**Cerrar sin despacho** deja el correlativo ocupado. No pide levante.

---

## Fondos

En la compañía, grupo Despachante:

- **Fondos de terceros:** pasivo corriente.
- **Adelantos por cuenta de clientes:** activo.
- **Cuenta de anticipo:** la de Ventas. Tiene que ser un pasivo corriente. Ahí va el anticipo de honorarios, no el tributo.

En la carpeta:

1. **Honorarios** abre un pedido de venta de esa carpeta. Si ese pedido está cancelado, abre uno nuevo. Las líneas quedan en la cuenta analítica de la carpeta, en el plan Despachante. El anticipo y la factura son los botones del pedido. El interés, si se cobra, es otra línea con el importe que cargue el usuario.
2. **Fondos de terceros** abre un cobro del cliente. No es una factura.
3. **Pago a la aduana** abre un pago de proveedor. El contacto de la aduana se elige en ese pago.

**Saldo financiado** es lo adelantado a la aduana menos lo cobrado de terceros. La deuda del honorario no entra en ese saldo.

---

## Canal y cierres

En la carpeta:

- **Canal:** verde, naranja o rojo.
- **Levante:** la fecha en que la mercadería salió del control.
- **Cierre operativo.** Exige el levante. Si la carpeta abrió stock, el saldo tiene que estar en cero y cada salida en cierre operativo. No factura.
- **Cierre administrativo.** Exige el cierre operativo, el saldo financiado en cero y la factura de honorarios publicada. Si hay salidas, cada una tiene que estar cerrada en lo administrativo. No vuelve a pedir el levante.

El aviso del formulario lo dice: nada de esto sale hacia la aduana.

---

## NCM

En la compañía, **Dígitos del NCM** (grupo Despachante). Paraguay: 8. Uruguay: 10. Si queda vacío, Odoo usa 8.

El código se guarda sin puntos. Si el largo no coincide, Odoo no deja grabar la línea.

---

## Configuración

`Despachante → Configuración`.

- **Destinaciones.** Paraguay trae las de uso diario (IC04, EC01, IDA3 y las de esa lista). Se pueden agregar.
- **Aduanas.** Se cargan a mano, con país.

La destinación y la aduana tienen que ser del mismo país que la compañía, y la destinación del mismo tipo que la carpeta.
