# Uso — Paraguay

Día a día con SIFEN en **Testing** (o Producción, solo si esa compañía ya hizo el cambio explícito).

!!! tip "Un solo camino"
    **Imprimir** y **Enviar** son los nativos. Con el DE **aprobado**, el PDF default es el **KuDE**. No hay botón paralelo “KuDE”.

---

## Factura de cliente (DE emitido)

1. `Contabilidad → Clientes → Facturas` → Crear.

    ![Lista de facturas: número FE y Estado SIFEN](img/odoo-facturas.jpg)
2. Diario de ventas, contacto con tipo de documento, calle y **número de puerta**. Si el país es Paraguay: geo DNIT. Si el país es otro: no hace falta departamento ni ciudad DNIT (la operación sale B2F).
3. Líneas e IVA (10 / 5 / exento). Un **descuento** en la línea o en el comprobante se informa en el XML (NT 13); no hace falta retocar importes a mano para que SIFEN acepte. Los montos contables no cambian.
4. En **borrador**, pestaña SIFEN: tipo de DE, condición de venta, presencia, cuotas si aplica, documento asociado si es NC/ND. Esa pestaña (y Fiscal PY) la ve el grupo **Facturación**; sin ese grupo se puede armar el borrador, no confirmar ni tocar SIFEN.
5. **Confirmar.** Odoo publica el número (`FE 001-001-…`) y envía el lote a SIFEN.
6. Los datos SIFEN del comprobante quedan de **solo lectura** (ya se transmitió).

    ![Factura aprobada: Imprimir, Enviar, SIFEN TEST](img/odoo-factura-form.jpg)

    ![Pestaña SIFEN del comprobante: tipo DE, est, punto, estado](img/odoo-factura-sifen.jpg)

### Receptor

El tipo de documento del contacto (catálogo Paraguay, no el de otro país) define qué va en el DE:

| Tipo en el contacto | Qué manda SIFEN |
|---------------------|-----------------|
| RUC | B2B, con RUC y DV |
| RUC + operación **ente público** | B2G |
| CI | B2C, cédula paraguaya |
| Pasaporte, cédula extranjera, carnet de residencia, tarjeta diplomática, otro | B2C si el país es Paraguay; **B2F** si el país es otro |
| Innominado | B2C, nombre `Sin Nombre` y documento `0` |

**Operación SIFEN** en el contacto queda vacía salvo el ente público: Odoo infiere el resto. Un número con guión que no es RUC (un CUIT, por ejemplo) no se manda como RUC.

El número de puerta se carga también cuando el cliente es del exterior, siempre que la compañía activa sea fiscal Paraguay. Departamento y ciudad DNIT solo si el contacto es de Paraguay. El nombre del país que viaja es el del catálogo DNIT, no el texto de la ficha.

La nota de remisión sigue pidiendo departamento y ciudad DNIT del lugar de entrega.

Envío **asíncrono** por defecto: SIFEN devuelve ticket de lote; Odoo consulta el resultado.

| Estado SIFEN | Qué hacer |
|--------------|-----------|
| Enviado | Esperar cron (15 min) o **Consultar lote SIFEN**. |
| Aprobado | XML + KuDE en el clip / chatter. Imprimir / Enviar. |
| Rechazado | Si el envío falló, vuelve a **borrador** (conserva el número). Corregí y **Confirmá de nuevo**. Si ya se transmitió (enviado / aprobado / cancelado) no hay **Restablecer a borrador**. |

En la lista: columna **Estado SIFEN**. El XML crudo está en el smart button SIFEN.

!!! note "Adenda"
    El texto de términos y condiciones va al **KuDE PDF**. No se manda como información adicional en el XML: DNIT lo rechaza.

---

## Nota de crédito / débito

Documento asociado al DE original (referencia SIFEN). Mismo circuito de lote. No armes una NC sin vínculo: DNIT la rechaza.

---

## Imprimir y enviar

1. **Imprimir:** KuDE (PDF con QR) si el DE está aprobado. Con muchas líneas el cuerpo se estira; no se recorta la tabla.
2. **Enviar:** asistente nativo. Adjuntos: KuDE + XML, según la plantilla de **Correo SIFEN**.
3. Mail automático: al pasar a Aprobado, si la compañía tiene el toggle y el tipo marcado.

En el encabezado del KuDE: si la compañía tiene logo propio, se muestra; si no subió ninguno (o quedó el placeholder “Your logo” de Odoo), se muestra el **nombre de la compañía**.

Recordatorios de cobro: **Seguimiento de pagos** nativo, no un segundo wizard.

---

## Cancelar o inutilizar

`Contabilidad → Paraguay → Facturación electrónica`.

**Cancelar factura** es un **botón en el DE aprobado** (no hay menú Cancelar). Ventana DNIT: **48 h** desde la aprobación, con CDC. Motivo mínimo 5 caracteres → **Enviar a SIFEN**. Después de las 48 h: nota de crédito. No vuelve a borrador.

**Inutilizar numeración** (`Contabilidad → Paraguay → Facturación electrónica → Inutilizar numeración`): hueco de correlativo. Timbrado, establecimiento, punto, tipo de DE, número desde / hasta, motivo. No “tapés” el hueco con una factura ficticia.

![Wizard Inutilizar numeración](img/odoo-inutilizar.jpg)

---

## Intercambios SIFEN

`Contabilidad → Paraguay → Facturación electrónica → Intercambios SIFEN`.

Lista de request/response (lote, evento, consulta). Columnas: fecha, operación, código, mensaje, severidad, CDC, protocolo.

Si la factura quedó en **Enviado**:

1. **Consultar lote SIFEN** en el comprobante.
2. Si el lote no existe o hay timeout, abrí el intercambio de esa factura.
3. No cambies el CDC a mano.

![Lista de intercambios SIFEN](img/odoo-intercambios.jpg)

---

## Véase también

- [Configuración](configuracion.md)
- [Compras (papel y XML)](compras.md)
- [Reportes DNIT](reportes.md)
- [Tipo de cambio](tipo-cambio.md)
