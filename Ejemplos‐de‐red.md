# Ejemplos de red

Aquí tienes configuraciones completas listas para copiar y adaptar.

---

## Ejemplo 1 — Red simple (survival + lobby)

La red más básica: un servidor de supervivencia y un lobby que no sincroniza inventario.

### velocity.toml
```toml
[servers]
lobby     = "127.0.0.1:25565"
survival  = "127.0.0.1:25566"
```

### inventory-groups.properties (Velocity)
```properties
server.lobby    =
server.survival = survival
```

### config/cretaniasync-server.toml — Lobby
```toml
[mongodb]
    uri      = "mongodb://invsync_user:CONTRASEÑA@127.0.0.1:27017"
    database = "inventorysync"

[sync]
    serverName               = "lobby"
    inventoryScope           = ""
    waitForProxyCoordinator  = true
    clearInventoryWhenNotSynced = true
    timeoutSeconds           = 10
    kickOnFailure            = true
```

### config/cretaniasync-server.toml — Survival
```toml
[mongodb]
    uri      = "mongodb://invsync_user:CONTRASEÑA@127.0.0.1:27017"
    database = "inventorysync"

[sync]
    serverName               = "survival"
    inventoryScope           = "survival"
    waitForProxyCoordinator  = true
    clearInventoryWhenNotSynced = true
    timeoutSeconds           = 10
    kickOnFailure            = true
```

---

## Ejemplo 2 — Red mediana (survival con tienda + minijuegos + lobby)

### velocity.toml
```toml
[servers]
lobby      = "127.0.0.1:25565"
survival_1 = "127.0.0.1:25566"
survival_2 = "127.0.0.1:25567"
tienda     = "127.0.0.1:25568"
minijuegos = "127.0.0.1:25569"
```

### inventory-groups.properties (Velocity)
```properties
# Survival y tienda comparten inventario
server.survival_1 = survival
server.survival_2 = survival
server.tienda     = survival

# Minijuegos tiene su propio inventario separado
server.minijuegos = minigames

# Lobby sin sincronización
server.lobby      =
```

### config/cretaniasync-server.toml — Survival 1
```toml
[mongodb]
    uri      = "mongodb://invsync_user:CONTRASEÑA@127.0.0.1:27017"
    database = "inventorysync"

[sync]
    serverName     = "survival_1"
    inventoryScope = "survival"
    waitForProxyCoordinator     = true
    clearInventoryWhenNotSynced = true
    timeoutSeconds = 10
    kickOnFailure  = true
```

### config/cretaniasync-server.toml — Survival 2
```toml
[mongodb]
    uri      = "mongodb://invsync_user:CONTRASEÑA@127.0.0.1:27017"
    database = "inventorysync"

[sync]
    serverName     = "survival_2"   ← solo cambia esto
    inventoryScope = "survival"
    waitForProxyCoordinator     = true
    clearInventoryWhenNotSynced = true
    timeoutSeconds = 10
    kickOnFailure  = true
```

### config/cretaniasync-server.toml — Tienda
```toml
[mongodb]
    uri      = "mongodb://invsync_user:CONTRASEÑA@127.0.0.1:27017"
    database = "inventorysync"

[sync]
    serverName     = "tienda"       ← solo cambia esto
    inventoryScope = "survival"
    waitForProxyCoordinator     = true
    clearInventoryWhenNotSynced = true
    timeoutSeconds = 10
    kickOnFailure  = true
```

### config/cretaniasync-server.toml — Minijuegos
```toml
[mongodb]
    uri      = "mongodb://invsync_user:CONTRASEÑA@127.0.0.1:27017"
    database = "inventorysync"

[sync]
    serverName     = "minijuegos"
    inventoryScope = "minigames"    ← grupo distinto al de survival
    waitForProxyCoordinator     = true
    clearInventoryWhenNotSynced = true
    timeoutSeconds = 10
    kickOnFailure  = true
```

---

## Regla de oro

Para verificar que lo tienes bien configurado, responde estas preguntas por cada par de servidores:

| Pregunta | Si la respuesta es... |
|---|---|
| ¿Quiero que estos dos servidores compartan inventario? | `inventoryScope` igual en ambos, mismo valor en `inventory-groups.properties` |
| ¿Quiero inventarios separados? | `inventoryScope` diferente en cada uno |
| ¿No quiero que sincronice? | `inventoryScope = ""` (vacío) |
