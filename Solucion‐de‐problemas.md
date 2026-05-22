# Solución de problemas

---

## El plugin de Velocity no carga

**Error en la consola de Velocity:**
```
Unable to load plugin plugins/InventorySync-1.0.0.jar
Did not find a valid velocity-plugin.json.
```

**Causa:** Subiste el mod de NeoForge (`InventorySync-1.0.0.jar`) a la carpeta de plugins de Velocity en lugar del plugin correcto.

**Solución:** El archivo correcto para Velocity tiene `-velocity-` en el nombre:
```
❌ InventorySync-1.0.0.jar           (mod de NeoForge, NO va en Velocity)
✅ InventorySync-velocity-1.0.0.jar  (plugin de Velocity, este es el correcto)
```

---

## MongoDB aparece como DESCONECTADO en `/invsync status`

**Posibles causas y soluciones:**

### 1. La URI es incorrecta
Verifica que la URI en `cretaniasync-server.toml` es correcta. Pruébala desde la terminal:
```bash
mongosh "mongodb://invsync_user:TU_CONTRASEÑA@127.0.0.1:27017/inventorysync"
```
Si no conecta, el problema está en MongoDB, no en el mod.

### 2. MongoDB no está corriendo
```bash
# Linux
sudo systemctl status mongod
sudo systemctl start mongod

# Windows: busca el servicio "MongoDB" en servicios de Windows
```

### 3. El firewall bloquea el puerto 27017
Si los servidores NeoForge están en máquinas distintas a MongoDB, verifica que el puerto 27017 está abierto entre ellas:
```bash
# Desde el servidor NeoForge, probar conexión al servidor MongoDB:
telnet IP_DEL_MONGO 27017
```

### 4. El usuario de MongoDB no tiene permisos
Conéctate a MongoDB y verifica:
```javascript
use inventorysync
db.getUsers()
```
Si `invsync_user` no aparece o no tiene rol `readWrite`, vuelve a crearlo siguiendo la guía de [Configurar MongoDB](Configurar-MongoDB).

---

## El inventario no se sincroniza al cambiar de servidor

### Verificación 1: ¿`serverName` coincide con el nombre en Velocity?

Abre `velocity.toml` y busca la sección `[servers]`. El nombre exacto que aparece ahí es el que debes usar en `serverName`.

```toml
# velocity.toml
[servers]
survival_1 = "127.0.0.1:25566"   # ← el nombre es "survival_1"
```

```toml
# cretaniasync-server.toml del servidor survival_1
[sync]
serverName = "survival_1"   # ← debe ser exactamente igual, con guión bajo
```

### Verificación 2: ¿`inventoryScope` coincide entre los servidores?

Si quieres que `survival_1` y `survival_2` compartan inventario, ambos deben tener el mismo scope:

```toml
# survival_1
inventoryScope = "survival"

# survival_2
inventoryScope = "survival"   ← mismo valor
```

### Verificación 3: ¿El grupo en `inventory-groups.properties` coincide con el scope?

```properties
# inventory-groups.properties
server.survival_1 = survival   ← "survival" debe ser igual al inventoryScope del mod
server.survival_2 = survival
```

---

## El jugador se desconecta al entrar al servidor

Esto ocurre cuando `kickOnFailure = true` y la sincronización falló. Las causas más comunes son:

1. **MongoDB no responde** — Revisa la conexión (sección anterior).
2. **Timeout demasiado corto** — Aumenta `timeoutSeconds` de 10 a 20 o 30 si tu MongoDB está en otro servidor y tiene latencia.
3. **El mod tardó en inicializar** — Puede pasar en el primer arranque. Intenta entrar de nuevo.

---

## El inventario del lobby aparece vacío

Esto es **comportamiento correcto** si:
- `inventoryScope` está vacío (`""`) en el servidor de lobby
- `clearInventoryWhenNotSynced = true`

El lobby no forma parte de ningún grupo de sincronización, por lo que el inventario compartido no se muestra ahí. Es la configuración recomendada para evitar que los jugadores vean items de supervivencia en el lobby.

Si **no** quieres que se limpie, cambia:
```toml
clearInventoryWhenNotSynced = false
```

---

## El inventario se carga pero con objetos incorrectos o del servidor anterior

**Causa probable:** Dos o más servidores tienen el mismo `serverName`.

Cada servidor debe tener un `serverName` **único**. Verifica que no hay dos servidores con el mismo nombre.

---

## Cómo ver los logs del mod

Los mensajes del mod empiezan con `[Cretania]`. Busca esa cadena en los logs del servidor:

```bash
# Linux
grep "\[Cretania\]" logs/latest.log

# O en tiempo real:
tail -f logs/latest.log | grep "\[Cretania\]"
```

Los mensajes de error tendrán `ERROR` o `WARN` antes del `[Cretania]`.
