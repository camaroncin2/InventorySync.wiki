# Comando /invsync

El mod incluye un comando para verificar en tiempo real que todo está funcionando correctamente.

---

## Uso

```
/invsync status
```

**Requiere:** Nivel de operador 2 o superior.

---

## Ejemplo de salida

Cuando todo está bien configurado:

```
--- InventorySync Status ---
Mod: ACTIVO
MongoDB: CONECTADO
Scope: survival
Servidor: survival_1
Proxy coordinator: true
Kick on failure: true
```

Cuando MongoDB no está disponible:

```
--- InventorySync Status ---
Mod: ACTIVO
MongoDB: DESCONECTADO (no inicializado)
Scope: survival
Servidor: survival_1
Proxy coordinator: true
Kick on failure: true
```

---

## Qué significa cada línea

| Campo | Qué indica |
|---|---|
| **Mod** | Siempre `ACTIVO` si el comando responde. Si no puedes ejecutarlo, el mod no cargó. |
| **MongoDB** | Estado real de la conexión con un ping activo a la base de datos. |
| **Scope** | El grupo de inventario configurado. Si aparece `(vacío)`, este servidor no sincroniza. |
| **Servidor** | El nombre configurado en `serverName`. Verifica que coincide con el de Velocity. |
| **Proxy coordinator** | Si está esperando la señal de Velocity para cargar inventarios. |
| **Kick on failure** | Si desconectará jugadores cuando falle la sincronización. |

---

## Estados posibles de MongoDB

| Estado | Significado |
|---|---|
| `CONECTADO` | El mod se conectó y MongoDB responde correctamente. ✅ |
| `INICIALIZADO (MongoDB sin respuesta)` | El cliente se creó pero MongoDB no responde al ping. Puede ser un problema de red o que MongoDB se cayó. ⚠️ |
| `DESCONECTADO (no inicializado)` | El mod nunca pudo conectarse. Revisa la URI en la configuración. ❌ |
