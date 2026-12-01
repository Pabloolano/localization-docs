# COMEX

Módulos `comex` y `comex_quote`. Todo vive en el menú **Comex** (tablero, embarques, carpetas y **Cotización**). No es una app aparte.

Sirve para agrupar una importación o exportación (OC/OV, facturas, recepciones, DUA y prorrateo de costos) y armar un presupuesto de importación a partir de una factura comercial.

<div class="grid cards" markdown>

-   **[Carpetas](carpetas.md)**

    ---

    Tablero, embarques, estados, DUA, facturas y costo en destino.

-   **[Cotizador](cotizador.md)**

    ---

    Presupuesto desde PDF/imagen, NCM con IA y costos.

</div>

!!! note "Depósito fiscal"
    El módulo `comex_bonded` (stock no nacionalizado) es una extensión. No se documenta acá hasta que el circuito esté cerrado.

!!! warning
    Claves de IA, DUA reales, RUC y nombres de un cliente no se publican. En las capturas se tapó la compañía.

## Qué no va aquí

- Cavas Marcela y cualquier menú de un solo cliente
- Liquidación Handy de un cliente (el checkout: [Pago en la tienda](../uruguay/pagos-web.md))
- `l10n_uy_gov_reference` (todavía verde)
- Onboarding de empresa (descartado)
