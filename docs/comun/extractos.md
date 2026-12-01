# Extracto Itaú

Módulo `account_bank_statement_import_itau` (localization-common).

Importa el **.xls** de Itaú Uruguay **tal como lo baja el banco**, sin recortar la cabecera a mano.

---

## Uso

1. En el diario de banco: **Importar extracto** (flujo nativo de Odoo).
2. Elegí el archivo Itaú. Odoo descarta el bloque de cuenta anterior a la grilla, las columnas vacías y la fila **SALDO FINAL**.
3. En **Concepto** queda el texto del banco más la **Referencia** (es lo que identifica el movimiento al conciliar).

Si el archivo no trae las columnas Fecha / Concepto / Débito / Crédito / Saldo, se importa como un CSV común.

No publica número de cuenta ni datos del extracto en este manual.
