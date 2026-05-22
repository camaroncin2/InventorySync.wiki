# Requisitos

Antes de instalar InventorySync, asegúrate de tener todo lo siguiente.

---

## Software necesario

| Requisito | Versión mínima | Notas |
|---|---|---|
| Java | 21 | Debe ser Java 21 o superior |
| NeoForge | 21.1.72+ | Para Minecraft 1.21.1 |
| Velocity | 3.3.0+ | El proxy de tu red |
| MongoDB | 5.0+ | La base de datos |

---

## Estructura de red requerida

Tu red **debe** usar Velocity como proxy. InventorySync no funciona con BungeeCord ni con servidores independientes sin proxy.

```
Internet
   │
   ▼
Velocity (proxy)
   ├── Servidor NeoForge 1
   ├── Servidor NeoForge 2
   └── ... más servidores
```

---

## Configuración de Velocity obligatoria

En el archivo `velocity.toml` de tu Velocity, el modo de forwarding **debe** ser `modern`:

```toml
player-info-forwarding-mode = "modern"
```

> ⚠️ Si tienes otro modo (`none`, `legacy`, `bungeeguard`), el plugin no podrá coordinar la sincronización correctamente.

---

## Configuración de cada servidor NeoForge

En el archivo `server.properties` de **cada** servidor NeoForge:

```properties
online-mode=false
enforce-secure-profile=false
```

Esto es necesario porque los jugadores llegan a través de Velocity, no directamente desde Mojang.

---

## Acceso a MongoDB

Necesitas un servidor MongoDB accesible desde todos tus servidores NeoForge. Puede ser:

- **Local:** MongoDB en la misma máquina que los servidores (ideal para redes pequeñas)
- **Servidor separado:** MongoDB en otra máquina de tu red
- **En la nube:** MongoDB Atlas u otro servicio gestionado

> 💡 Si todos tus servidores están en la misma máquina, instala MongoDB localmente y usa `127.0.0.1` como dirección.
