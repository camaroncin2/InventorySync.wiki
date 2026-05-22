# Instalación

Sigue estos pasos **en orden**. No saltes ninguno.

---

## Paso 1 — Instala el plugin en Velocity

1. Copia el archivo `InventorySync-velocity-*.jar` en la carpeta `plugins/` de tu servidor Velocity.

   ```
   velocity/
   └── plugins/
       └── InventorySync-velocity-1.0.0.jar   ✅
   ```

2. **No copies** el archivo `InventorySync-*.jar` (sin `-velocity-`) aquí. Ese es el mod de NeoForge y no funcionará en Velocity.

3. Reinicia Velocity. Deberías ver en la consola algo como:

   ```
   [InventorySync] Inventory groups loaded from plugins/...
   ```

---

## Paso 2 — Instala el mod en cada servidor NeoForge

Repite esto en **cada** servidor NeoForge de tu red:

1. Copia `InventorySync-*.jar` en la carpeta `mods/` del servidor.

   ```
   servidor_survival/
   └── mods/
       └── InventorySync-1.0.0.jar   ✅
   ```

2. Inicia el servidor **una vez** para que genere el archivo de configuración. Verás este mensaje en la consola:

   ```
   [Cretania] Inicializando sistema de sincronización Server-Side...
   ```

3. El servidor se iniciará pero **no se conectará a MongoDB todavía** porque aún no has puesto la configuración. Esto es normal.

4. Detén el servidor. Ahora ve a configurar MongoDB y luego el mod.

---

## Paso 3 — Configura MongoDB

Ve a la página [Configurar MongoDB](Configurar-MongoDB).

---

## Paso 4 — Configura el mod en cada servidor

Ve a la página [Configurar el Mod](Configurar-Mod).

---

## Paso 5 — Configura los grupos de inventario en Velocity

Ve a la página [Configurar el Plugin de Velocity](Configurar-Plugin-Velocity).

---

## Paso 6 — Verifica que todo funciona

Inicia todos los servidores y Velocity. Luego entra a un servidor NeoForge y ejecuta:

```
/invsync status
```

Deberías ver:

```
--- InventorySync Status ---
Mod: ACTIVO
MongoDB: CONECTADO
Scope: survival
Servidor: survival_1
```

Si MongoDB aparece como `DESCONECTADO`, revisa la página [Solución de problemas](Solucion-de-problemas).
