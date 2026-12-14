# Asistente IA

Conectá un cliente de IA (Claude, Cursor u otro compatible) a Odoo. El asistente consulta y crea **solo borradores**: no confirma pedidos, no publica facturas y no emite CFE ni SIFEN.

!!! note "Para empezar"
    Pedile a Proyectasoft la URL pública del asistente (`https://…/proyecta/mcp`) y creá una **key** en Odoo (abajo).

---

## Qué hace (y qué no)

| Puede | No puede |
| --- | --- |
| Buscar clientes, productos, stock y precios | Confirmar un pedido |
| Dar de alta un contacto | Publicar una factura |
| Armar un **pedido** o una **factura** en borrador | Emitir CFE (UY) o SIFEN (PY) |
| Consultar el estado de un pedido o factura | Borrar registros ni saltarse permisos de Odoo |

Todo lo creado queda para revisión humana en Odoo.

---

## Crear una key

1. Entrá a Odoo con el usuario que va a usar la IA.
2. Abrí **Asistente IA → Keys** (o Preferencias → Asistente IA → Nueva key).
3. Completá nombre, **compañía** (si hay más de una) y vencimiento.
4. Copiá el valor **en el momento**: no se vuelve a mostrar.
5. Si la perdés o ya no la usás: **Revocar**.

La key fija la compañía de trabajo. El país de esa compañía define las reglas (Uruguay o Paraguay).

---

## Conectar Claude

1. En Claude: **Customize → Connectors → Add custom connector**.
2. URL: `https://…/proyecta/mcp` (la que te dio Proyectasoft; pública, HTTPS).
3. Método de acceso: **API key**, enviada como **Authorization: Bearer**.
4. Pegá la key y probá: «¿quién soy?».

La URL tiene que ser alcanzable desde internet (no sirve una dirección solo de tu red local).

Otros clientes (Cursor, Claude Code, etc.) usan la misma URL y el mismo Bearer; el formato del archivo de config depende del producto.

---

## Permisos

En el usuario, privilegio **Asistente IA**:

| Grupo | Puede |
| --- | --- |
| **Usuario IA** | Sus keys, su auditoría, usar el asistente |
| **Administrador** | Ajustes, herramientas, reglas y auditoría de todos |

También hacen falta los permisos normales de Odoo (Ventas, Facturación, contactos, etc.) para lo que vaya a hacer el asistente.

---

## Uruguay y Paraguay

Cada key trabaja en **una compañía**. El país de esa compañía define cómo se validan documentos y facturas de proveedor.

Si en la base falta el módulo de país correspondiente, el asistente avisa qué falta (no sigue con reglas genéricas).

### Uruguay

- Documento: RUT o CI.
- Puede consultar el padrón DGI cuando ese servicio está disponible.
- Pedidos y facturas de cliente/proveedor en borrador como en el resto del asistente.

### Paraguay

**Contactos**

- RUC con guion (ej. `8056621-9`); CI sin guion.
- Si un número sin guion puede ser RUC o CI, hay que aclararlo (RUC con guion, o indicar el tipo).
- El padrón puede completar datos; se puede indicar si es empresa o persona.

**Facturas de proveedor**

- Solo comprobantes en **papel**, con número tipo `001-001-0000001`, timbrado de 8 dígitos y tipo de comprobante.
- La nota de crédito resta deuda del proveedor.
- Si el comprobante es electrónico (tiene CDC / KuDE), **no** lo cargues por el asistente: entra por **DE recibidos**.
- Si la compañía tiene varios puntos de expedición, puede hacer falta elegir el punto en Odoo antes de confirmar.

---

## Checklist rápido

1. Usuario con **Usuario IA** (+ Ventas/Facturación si aplica).
2. Key creada para la compañía correcta.
3. Claude (u otro cliente) con la URL y el Bearer.
4. Probar: «¿quién soy?» → buscar un cliente → un precio o un borrador.
5. Revisar el borrador y la **Auditoría** en Odoo.
6. Revocar la key cuando termine la prueba si no sigue en uso.
