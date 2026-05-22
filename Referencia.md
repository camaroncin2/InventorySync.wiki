# Referencia completa de configuración

---

## cretaniasync-server.toml

### Sección `[mongodb]`

| Opción | Tipo | Por defecto | Descripción |
|---|---|---|---|
| `uri` | texto | `mongodb://127.0.0.1:27017` | URI completa de conexión a MongoDB. Incluye usuario, contraseña, host y puerto. |
| `database` | texto | `cretania` | Nombre de la base de datos MongoDB. Debe ser el mismo en todos los servidores. |

### Sección `[sync]`

| Opción | Tipo | Por defecto | Descripción |
|---|---|---|---|
| `serverName` | texto | `unknown` | Nombre de este servidor. Debe coincidir **exactamente** con el nombre en `velocity.toml`. |
| `inventoryScope` | texto | *(vacío)* | Grupo de inventario. Servidores con el mismo valor comparten inventario. Vacío = sin sincronización. |
| `waitForProxyCoordinator` | booleano | `true` | Espera confirmación de Velocity antes de cargar. Siempre `true` si usas Velocity. |
| `clearInventoryWhenNotSynced` | booleano | `true` | Limpia el inventario del jugador si `inventoryScope` está vacío. Útil para el lobby. |
| `timeoutSeconds` | número | `10` | Segundos máximos esperando respuesta de MongoDB. Rango válido: 3–60. |
| `kickOnFailure` | booleano | `true` | Si la sincronización falla, desconectar al jugador. Recomendado `true` para evitar duplicaciones. |

---

## inventory-groups.properties (Velocity)

| Formato | Efecto |
|---|---|
| `server.NOMBRE = GRUPO` | El servidor pertenece al grupo `GRUPO` y comparte inventario con otros del mismo grupo. |
| `server.NOMBRE =` | El servidor no pertenece a ningún grupo. No sincroniza inventario. |

### Reglas importantes

- El `NOMBRE` debe coincidir exactamente con el nombre en `velocity.toml`.
- El `GRUPO` puede ser cualquier texto. Solo importa que sea el mismo en los servidores que quieres sincronizar.
- Se puede editar sin reiniciar Velocity.

---

## Colección en MongoDB

El mod crea automáticamente la colección `player_inventory_data` con este esquema:

| Campo | Tipo | Descripción |
|---|---|---|
| `uuid` | string | UUID del jugador |
| `inventoryScope` | string | Grupo de inventario |
| `playerName` | string | Nombre del jugador (para referencia) |
| `nbtData` | string | Inventario serializado en Base64+NBT |
| `lastServer` | string | Último servidor donde se guardó |
| `updatedAt` | date | Fecha y hora del último guardado |

> El par `(uuid, inventoryScope)` es único. Si un jugador tiene inventario en dos grupos distintos, se guardan como dos documentos separados.
