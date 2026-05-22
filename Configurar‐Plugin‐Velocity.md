# Configurar el Plugin de Velocity

El plugin de Velocity no necesita acceder a MongoDB. Su único trabajo es **decirle a cada servidor NeoForge cuándo guardar y cuándo cargar** el inventario del jugador.

---

## El archivo de grupos

Después de iniciar Velocity con el plugin instalado, se genera automáticamente este archivo:

```
velocity/
└── plugins/
    └── cretania-velocity-sync/
        └── inventory-groups.properties   ← este archivo
```

---

## Cómo funciona la lógica de grupos

La regla es simple:

> **Si dos servidores tienen el mismo valor, comparten el mismo inventario.**
> **Si el valor está vacío, ese servidor no sincroniza nada.**

```properties
# Formato:
# server.NOMBRE_EN_VELOCITY = NOMBRE_DEL_GRUPO

server.survival_1 = survival     # ┐
server.survival_2 = survival     # ┤ Estos tres comparten el mismo inventario
server.tienda     = survival     # ┘

server.minijuegos = minigames    # ┐ Estos dos tienen su propio inventario
server.pvp        = minigames    # ┘ separado del de survival

server.lobby      =              # Sin grupo → no sincroniza, inventario limpio
```

> ⚠️ El nombre a la izquierda del `=` debe coincidir **exactamente** con el nombre del servidor en `velocity.toml`.

---

## Cómo encontrar el nombre exacto de tus servidores

Abre `velocity.toml` y busca la sección `[servers]`:

```toml
[servers]
survival_1 = "127.0.0.1:25566"
survival_2 = "127.0.0.1:25567"
tienda     = "127.0.0.1:25568"
lobby      = "127.0.0.1:25565"
```

Los nombres de la izquierda (`survival_1`, `survival_2`, etc.) son los que debes usar en el archivo de grupos:

```properties
server.survival_1 = survival
server.survival_2 = survival
server.tienda     = survival
server.lobby      =
```

---

## ¿Necesito reiniciar Velocity al cambiar los grupos?

**No.** El plugin recarga el archivo cada vez que un jugador cambia de servidor. Puedes editar los grupos en caliente sin reiniciar nada.

---

## Verificar que el plugin cargó correctamente

En la consola de Velocity al iniciar deberías ver:

```
[InventorySync] Inventory groups loaded from plugins/cretania-velocity-sync/inventory-groups.properties
```

Si no aparece este mensaje, el plugin no cargó. Verifica que subiste el archivo `-velocity-` correcto (no el mod de NeoForge).
