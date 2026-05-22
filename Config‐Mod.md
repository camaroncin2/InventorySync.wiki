# Configurar el Mod (NeoForge)

Cada servidor NeoForge tiene su propio archivo de configuración. **No compartas el mismo archivo entre servidores**, ya que cada uno tiene un nombre diferente.

---

## Dónde está el archivo

Después de iniciar el servidor por primera vez con el mod instalado, el archivo se genera automáticamente en:

```
tu_servidor/
└── config/
    └── cretaniasync-server.toml
```

Si el archivo no existe, inicia el servidor una vez y luego detente.

---

## El archivo completo explicado

A continuación está el archivo completo con explicación de cada línea. Copia esto como base y ajusta los valores marcados con `⬅ CAMBIA ESTO`:

```toml
# ============================================================
#  InventorySync — Configuración del servidor
# ============================================================

# ── BASE DE DATOS ────────────────────────────────────────────
[mongodb]

    # La URI de conexión a MongoDB.
    # Es la dirección completa con usuario, contraseña y host.
    #
    # Formato:  mongodb://USUARIO:CONTRASEÑA@HOST:PUERTO
    # Ejemplo:  mongodb://invsync_user:miPassword@127.0.0.1:27017
    #
    # Si usas MongoDB Atlas:
    #   mongodb+srv://usuario:contraseña@cluster.mongodb.net
    #
    uri = "mongodb://invsync_user:TU_CONTRASEÑA@127.0.0.1:27017"   # ⬅ CAMBIA ESTO

    # Nombre de la base de datos.
    # Usa el mismo nombre en todos los servidores.
    database = "inventorysync"   # ⬅ Cambia solo si usaste otro nombre al crear el usuario


# ── SINCRONIZACIÓN ───────────────────────────────────────────
[sync]

    # Nombre de ESTE servidor.
    # Debe coincidir EXACTAMENTE con el nombre que tiene en velocity.toml.
    #
    # Ejemplo en velocity.toml:
    #   [servers]
    #   survival_1 = "127.0.0.1:25566"
    #
    # En ese caso, pon: serverName = "survival_1"
    #
    serverName = "survival_1"   # ⬅ CAMBIA ESTO (diferente en cada servidor)

    # Grupo de inventario de este servidor.
    # Servidores con el MISMO valor comparten el mismo inventario.
    # Si lo dejas vacío (""), este servidor NO sincroniza inventario.
    #
    # Ejemplos:
    #   inventoryScope = "survival"    → comparte inventario con otros servidores "survival"
    #   inventoryScope = "minigames"   → grupo separado para minijuegos
    #   inventoryScope = ""            → sin sincronización (útil para lobby)
    #
    inventoryScope = "survival"   # ⬅ CAMBIA ESTO según tu red

    # Esperar confirmación de Velocity antes de cargar el inventario.
    # Deja esto en true si el servidor está detrás de Velocity (caso normal).
    waitForProxyCoordinator = true

    # Si inventoryScope está vacío, limpiar el inventario del jugador al entrar.
    # Útil para el lobby: evita que el jugador vea items de otro servidor.
    clearInventoryWhenNotSynced = true

    # Segundos máximos esperando que MongoDB responda.
    # Si en ese tiempo no hay respuesta, se considera un fallo.
    timeoutSeconds = 10

    # Si la sincronización falla, ¿desconectar al jugador?
    # true  → más seguro, evita que el jugador entre con inventario incorrecto
    # false → el jugador entra pero puede perder o duplicar objetos
    kickOnFailure = true
```

---

## Resumen rápido: qué cambiar en cada servidor

| Configuración | ¿Igual en todos? | Descripción |
|---|---|---|
| `uri` | ✅ Sí | Misma base de datos para todos |
| `database` | ✅ Sí | Mismo nombre de BD para todos |
| `serverName` | ❌ No | Único por servidor (igual que en Velocity) |
| `inventoryScope` | Depende | Igual si comparten inventario, distinto si no |

---

## Errores frecuentes al configurar

### ❌ El mod dice "DESCONECTADO" en `/invsync status`

Verifica que la URI es correcta y que MongoDB está corriendo. Puedes probar la URI desde la terminal:

```bash
mongosh "mongodb://invsync_user:TU_CONTRASEÑA@127.0.0.1:27017/inventorysync"
```

### ❌ El inventario no se carga al cambiar de servidor

Probablemente `serverName` no coincide con el nombre en `velocity.toml`. Son **sensibles a mayúsculas**: `Survival_1` ≠ `survival_1`.

### ❌ El inventario se queda vacío en el lobby

Eso es correcto si configuraste `inventoryScope = ""` y `clearInventoryWhenNotSynced = true`. El lobby no forma parte de ningún grupo de sincronización.
