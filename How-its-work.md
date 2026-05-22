# Cómo funciona InventorySync

## Idea general

Cuando un jugador se mueve de un servidor a otro dentro de tu red Velocity, InventorySync se asegura de que **su inventario, vida, experiencia y efectos activos** se guarden antes de salir y se carguen al llegar.

Todo ocurre **en el lado del servidor**. Los jugadores no necesitan instalar nada.

---

## El flujo paso a paso

```
Jugador cambia de servidor (A → B)
         │
         ▼
  [Velocity detecta el cambio]
         │
         ├─► Avisa al Servidor A: "guarda el inventario"
         │         │
         │         ▼
         │   Servidor A guarda inventario en MongoDB
         │
         └─► Avisa al Servidor B: "el jugador viene, carga su inventario"
                   │
                   ▼
             Servidor B carga inventario desde MongoDB
             y lo aplica al jugador al instante
```

---

## Protección durante la sincronización

Mientras el inventario se está cargando, el jugador queda **temporalmente protegido**. Esto evita que pierda objetos o muera durante esos pocos segundos:

- ❌ No puede recibir daño
- ❌ No puede tirar objetos
- ❌ No puede usar objetos
- ❌ No puede interactuar con bloques o entidades
- ❌ No puede abrir cofres u otros contenedores

En cuanto la carga termina, todo vuelve a la normalidad automáticamente.

---

## Componentes del sistema

| Componente | Dónde va | Para qué sirve |
|---|---|---|
| `InventorySync-*.jar` | `mods/` de cada servidor NeoForge | Guarda y carga el inventario |
| `InventorySync-velocity-*.jar` | `plugins/` de Velocity | Coordina el momento exacto del guardado/carga |
| MongoDB | Tu servidor o uno externo | Almacena los inventarios |

> **Importante:** Los tres componentes son necesarios. Si falta cualquiera, la sincronización no funcionará.
