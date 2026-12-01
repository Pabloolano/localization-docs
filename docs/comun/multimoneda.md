# Segunda moneda

No es el tipo de cambio DNIT ni la diferencia de cambio de Uruguay o Paraguay. Es **otra moneda de presentación** (informes y precios). La factura no gana campos extra: la moneda del comprobante sigue siendo la de Odoo.

---

## Compañía y producto

1. `Ajustes → Empresas` → **Secondary Currency** (junto a la moneda funcional) y las políticas de TC (cierre / transacción) para Balance, P&L y cash flow.
2. En el producto: costo y precio en esa moneda (TC del día).

![Moneda secundaria en la empresa](img/odoo-segunda-moneda.jpg)

---

## Reportes

Dos vías (conviven):

| Vía | Qué ves |
|-----|---------|
| Informes hermanos | **Balance Sheet (USD)**, **Profit and Loss (USD)**, **Cash Flow Statement (USD)** (el código es el de la compañía) |
| Columnas extra | Debe, Haber y Saldo en la segunda moneda en mayor, balance de comprobación y antigüedad |

Si no hay segunda moneda, los informes hermanos quedan sin sufijo de moneda.

En los informes de Contabilidad, el filtro **Convertir a** admite **varias monedas a la vez**: cada una suma una columna. **Mostrar también en** (la moneda de la compañía) las deja lado a lado, por ejemplo pesos y dólares. **Sin conversión** vacía esa lista.

![Informe con columnas de segunda moneda](img/odoo-reporte-2m.jpg)

La diferencia de cambio **fiscal** sigue en [Uruguay](../uruguay/diferencia-cambio.md) o [Paraguay](../paraguay/tipo-cambio.md). No las mezcles con este reporte.
