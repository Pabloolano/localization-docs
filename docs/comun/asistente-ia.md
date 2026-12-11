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

En clientes con soporte MCP / “conectores personalizados”, cargá esa URL y la key como Bearer. El detalle del JSON de config depende del producto (Claude Desktop, Cursor, etc.); lo estable es siempre la URL y el Bearer.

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
| `alta_cliente` | Alta con documento válido del país de la compañía; pide confirmación si hay parecidos. En Paraguay: `es_empresa` opcional (si falta, usa el padrón o queda persona) |
| `buscar_producto` | Nombre, referencia o código de barras (sin costo) |
| `consultar_stock` | Disponible y previsto por almacén |
| `consultar_precio` | Precio de lista del cliente (no el costo) |
| `crear_pedido_borrador` | Pedido en borrador; no confirma ni manda mail |
| `estado_pedido` | Por número; opcional con líneas |

### Facturas (si está el módulo)

| Herramienta | Uso |
| --- | --- |
| `estado_factura` | Por número; opcional con líneas |
| `crear_factura_borrador` | Cliente o proveedor en borrador; **no publica** ni genera CFE/SIFEN. Proveedor Paraguay: número `001-001-0000001`, `timbrado` y `tipo_documento` |

Todo lo creado queda marcado para revisión humana (borrador / “Creado por IA” según la configuración del módulo).

---

## 6. Menús del administrador

| Menú | Para qué |
| --- | --- |
| **Ajustes** | Límites, retención, orígenes permitidos, OAuth |
| **Herramientas** | Encender / apagar cada herramienta |
| **Reglas** | Instrucciones que ve el asistente |
| **Clientes OAuth** / **Tokens OAuth** | Solo si encendés OAuth |
| **Auditoría** | Llamadas, errores y tiempos |

---

## 7. OAuth (opcional)

Por defecto **OAuth está apagado**: solo keys.

Para probar con un cliente que hable OAuth/PKCE:

1. **Asistente IA → Ajustes** → activá **OAuth habilitado**.
2. Si el cliente se registra solo, también **registro dinámico**.
3. El usuario inicia sesión en Odoo, elige alcance y compañía, y autoriza.
4. Podés revocar tokens en **Tokens OAuth**.

Con OAuth apagado, las rutas `/.well-known/oauth-*` y `/proyecta/oauth/*` no se publican.

---

## 8. Checklist rápido para el cliente de prueba

1. Usuario con grupo **Usuario IA** (+ Ventas/Facturación si aplica).
2. Módulos Ventas/Facturas del asistente instalados si vas a probar esos flujos; puente UY o PY si la compañía es de ese país.
3. Key creada, copiada y asociada a la compañía correcta (define el país fiscal).
4. Cliente de IA apuntando a `https://…/proyecta/mcp` con Bearer.
5. Probar: “¿quién soy?” → buscar un cliente → consultar un precio o estado.
6. Revisar en Odoo el borrador (pedido/factura/contacto) y la **Auditoría**.
7. Revocar la key al terminar la prueba si no sigue en uso.
