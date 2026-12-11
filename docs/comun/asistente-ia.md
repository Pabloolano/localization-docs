# Asistente IA

Conectá un cliente de IA (Claude, Cursor u otro con MCP) a Odoo. El asistente consulta y crea **solo borradores**; no confirma pedidos, no publica facturas y no emite CFE/SIFEN.

!!! note "Para la prueba"
    Con OAuth apagado (default) alcanza una **key** por usuario y la URL del servidor MCP. Pedile a Proyectasoft la URL pública de tu base (`https://…/proyecta/mcp`).

---

## 1. Qué se instala

| Módulo | Para qué |
| --- | --- |
| **Asistente IA** | App, keys, auditoría, reglas y herramientas base |
| **Asistente IA — Ventas** | Clientes, productos, stock, precios y pedidos |
| **Asistente IA — Facturas** | Estado de factura y borradores de factura |
| **Asistente IA — Uruguay** | RUT/CI y consulta DGI (si el módulo de consulta está instalado) |
| **Asistente IA — Paraguay** | RUC/CI, padrón TuRUC y facturas de proveedor recibidas |

Sin Ventas/Facturas el núcleo sigue activo (`quien_soy`, adjuntos, alias de mail).

Los puentes de país se instalan solos si están las localizaciones. El país lo define la **compañía fiscal de la key** (no un parámetro de la llamada). En una base uruguaya o paraguaya sin el puente correspondiente, el alta de contacto y la factura de proveedor avisan el módulo que falta.

---

## 2. Permisos

`Ajustes → Usuarios y compañías → Usuarios` → el usuario → privilegio **Asistente IA**:

| Grupo | Puede |
| --- | --- |
| **Usuario IA** | Crear y revocar **sus** keys, ver **su** auditoría, usar el MCP |
| **Administrador** | Ajustes, herramientas, reglas, clientes/tokens OAuth, auditoría de todos |

El usuario también necesita los permisos normales de Odoo (Ventas, Facturación, contactos, etc.) para lo que vaya a hacer el asistente.

---

## 3. Crear una key (camino recomendado para probar)

1. Entrá a Odoo con el usuario que va a conectar la IA.
2. Abrí la app **Asistente IA → Keys**.
3. Creá una key: nombre (para qué la usás), **compañía** (si hay más de una) y vencimiento.
4. Copiá el valor **en el momento**. No se vuelve a mostrar ni queda en texto plano.
5. Si la perdés o ya no la usás: **Revocar** en la misma lista.

La key fija la **compañía de trabajo**. No se cambia por parámetro en cada llamada.

---

## 4. Conectar el cliente de IA

Datos que necesitás:

- **URL del MCP:** `https://<tu-odoo>/proyecta/mcp`
- **Autenticación:** header `Authorization: Bearer <tu-key>`

En clientes con soporte MCP / “conectores personalizados”, cargá esa URL y la key como Bearer. El detalle del JSON de config depende del producto (Claude Desktop local, Cursor, etc.); lo estable es siempre la URL y el Bearer.

### Claude.ai / Claude Desktop (conector remoto)

Claude habla con el servidor **desde la nube de Anthropic**, no desde tu PC. La URL tiene que ser pública por **HTTPS en el puerto 443** (sin `:8074`, sin VPN, sin red solo interna).

Camino recomendado (OAuth apagado en Odoo):

1. En Claude: **Customize → Connectors → Add custom connector**.
2. Pegá la URL exacta: `https://…/proyecta/mcp` (sin barra final).
3. En **Sign-in method** elegí **API key** (no dejes que quede en OAuth si OAuth está apagado en Odoo).
4. Pegá la key y enviála como **Authorization: Bearer**.
5. Probá “¿quién soy?”.

Si Claude muestra “Couldn't reach” o falla el handshake: DNS público a IP routable, sin redirect a otro host, sin WAF que bloquee a Anthropic, y URL sin puerto raro.

### Si preferís OAuth (opcional)

1. En Odoo: **Asistente IA → Ajustes** → **OAuth habilitado** y, si Claude se registra solo, **registro dinámico**.
2. `web.base.url` en `https://…` y proxy con `proxy_mode` (si no, el discovery sale en `http` y Claude corta).
3. Redirect de Claude: `https://claude.ai/api/mcp/auth_callback`.
4. En Claude elegí sign-in **OAuth** (DCR o CIMD).

!!! warning "HTTPS"
    En producción la URL tiene que ser `https`. Si el cliente de IA se queja del discovery OAuth o de redirecciones en `http`, revisá con quien administre el servidor que `web.base.url` esté en `https://…` y que el proxy pase el esquema correctamente (`proxy_mode`).

---

## 5. Qué puede hacer (herramientas)

Las herramientas se activan o apagan en **Asistente IA → Herramientas** (Administrador). Si está apagada, el cliente no la ve.

### Núcleo

| Herramienta | Uso |
| --- | --- |
| `quien_soy` | Usuario y compañía de la credencial |
| `descargar_adjunto` | Listar o bajar un archivo ya guardado |
| `subir_adjunto` | Preparar la carga de un archivo a un registro |
| `direccion_email_documento` | Alias de correo de un pedido/factura/registro |

### Ventas (si está el módulo)

| Herramienta | Uso |
| --- | --- |
| `buscar_cliente` | Por nombre, documento, email o teléfono |
| `alta_cliente` | Alta con documento válido del país de la compañía; pide confirmación si hay parecidos. Ver reglas UY/PY abajo |
| `buscar_producto` | Nombre, referencia o código de barras (sin costo) |
| `consultar_stock` | Disponible y previsto por almacén |
| `consultar_precio` | Precio de lista del cliente (no el costo) |
| `crear_pedido_borrador` | Pedido en borrador; no confirma ni manda mail |
| `estado_pedido` | Por número; opcional con líneas |

### Facturas (si está el módulo)

| Herramienta | Uso |
| --- | --- |
| `estado_factura` | Por número; opcional con líneas |
| `crear_factura_borrador` | Cliente o proveedor en borrador; **no publica** ni genera CFE/SIFEN. Parámetros extras solo según el país de la key |

Todo lo creado queda marcado para revisión humana (borrador / “Creado por IA” según la configuración del módulo).

### Uruguay (puente)

- Documento: RUT/CI según la localización.
- La factura de proveedor no agrega `timbrado` / `tipo_documento` / `cdc`.

### Paraguay (puente)

**Alta de contacto (`alta_cliente`):**

- Descripción del documento: RUC con guion (`8056621-9`); CI sin guion.
- Con guion o con 9 dígitos: se trata como RUC (valida dígito verificador).
- Sin guion y ≤ 8 dígitos: si pasa el DV de RUC → error de ambigüedad (mandalo con guion o `tipo='ruc'`; si es CI, `tipo='ci'`). Si no pasa el DV → CI.
- Parámetro opcional `tipo` (`ruc` \| `ci`): manda sobre la heurística.
- `es_empresa` opcional; si falta, usa el padrón o queda persona. Aviso de “persona” solo si el padrón no devolvió datos.

**Factura de proveedor:**

- Solo comprobantes en **papel** con timbrado. Si el comprobante tiene CDC (44 dígitos, factura electrónica o KuDE), **no** la cargues por acá: entra por **DE recibidos**.
- Obligatorios: número `001-001-0000001`, `timbrado` (exactamente 8 dígitos, se ignoran puntos/guiones) y `tipo_documento`.
- `tipo_documento`: `invoice`, `debit_note` y `sales_receipt` → factura de proveedor; `credit_note` → nota de crédito de proveedor (resta deuda).
- Parámetro opcional `cdc`: si viene, la herramienta **no crea** nada y deriva a DE recibidos.
- En una key de otro país, `timbrado` / `tipo_documento` / `cdc` no aparecen en la herramienta; si los mandás, la llamada se rechaza.

---

## 6. Menús del administrador

| Menú | Para qué |
| --- | --- |
| **Ajustes** | Límites, retención, orígenes permitidos, OAuth |
| **Herramientas** | Encender / apagar cada herramienta |
| **Reglas** | Instrucciones que ve el asistente |
| **Clientes OAuth** / **Tokens OAuth** | Solo si encendés OAuth |
| **Auditoría** | Llamadas, errores y tiempos |

**Origins permitidos:** lista separada por comas. Si el request trae header `Origin` y no está en la lista (o la lista está vacía), se rechaza. Las llamadas sin `Origin` (típico del conector remoto de Claude) siguen. No hace falta cargar `https://claude.ai` salvo que veas 403 por Origin en auditoría.

---

## 7. OAuth (opcional)

Por defecto **OAuth está apagado**: solo keys.

Para probar con un cliente que hable OAuth/PKCE:

1. **Asistente IA → Ajustes** → activá **OAuth habilitado**.
2. Si el cliente se registra solo, también **registro dinámico**.
3. El usuario inicia sesión en Odoo, elige alcance y compañía, y autoriza.
4. Podés revocar tokens en **Tokens OAuth**.

Con OAuth apagado, las rutas `/.well-known/oauth-*` y `/proyecta/oauth/*` no se publican. Si Claude quedó en modo OAuth y Odoo tiene OAuth apagado, el discovery da 404: cambiá el conector a **API key** o encendé OAuth.

---

## 8. Checklist rápido para el cliente de prueba

1. Usuario con grupo **Usuario IA** (+ Ventas/Facturación si aplica).
2. Módulos Ventas/Facturas del asistente instalados si vas a probar esos flujos; puente UY o PY si la compañía es de ese país.
3. Key creada, copiada y asociada a la compañía correcta (define el país fiscal).
4. URL pública `https://…/proyecta/mcp` (puerto 443) y Bearer / API key en el cliente.
5. En Claude: sign-in **API key** + Bearer, salvo que hayas encendido OAuth a propósito.
6. Probar: “¿quién soy?” → buscar un cliente → consultar un precio o estado.
7. Revisar en Odoo el borrador (pedido/factura/contacto) y la **Auditoría**.
8. Revocar la key al terminar la prueba si no sigue en uso.
