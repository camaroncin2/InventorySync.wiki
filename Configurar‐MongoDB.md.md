# Configurar MongoDB

MongoDB es la base de datos donde se guardan los inventarios. Solo necesitas configurarla **una vez**.

---

## Opción A — MongoDB local (recomendado para empezar)

### 1. Descarga e instala MongoDB

Ve a [mongodb.com/try/download/community](https://www.mongodb.com/try/download/community) y descarga **MongoDB Community Edition** para tu sistema operativo.

- En Linux (Ubuntu/Debian), también puedes instalarlo con:
  ```bash
  sudo apt install mongodb
  ```

- El puerto por defecto es **27017**. No necesitas cambiarlo.

### 2. Verifica que MongoDB está corriendo

```bash
# Linux
sudo systemctl status mongod

# Windows: busca el servicio "MongoDB" en el Administrador de tareas
```

Si está activo, verás `active (running)`.

### 3. Conéctate al shell de MongoDB

```bash
mongosh
```

Si el comando no existe, prueba con `mongo`.

### 4. Crea la base de datos y el usuario

Copia y pega esto en el shell de MongoDB. Cambia `TU_CONTRASEÑA` por una contraseña segura:

```javascript
use inventorysync

db.createUser({
  user: "invsync_user",
  pwd:  "TU_CONTRASEÑA",
  roles: [{ role: "readWrite", db: "inventorysync" }]
})
```

Si ves `{ ok: 1 }`, el usuario se creó correctamente.

### 5. Anota la URI de conexión

La URI que usarás en la configuración del mod será:

```
mongodb://invsync_user:TU_CONTRASEÑA@127.0.0.1:27017
```

> ⚠️ Guarda esta URI. La necesitarás al configurar el mod en cada servidor.

---

## Opción B — MongoDB en otro servidor de tu red

Si MongoDB está en una máquina distinta a los servidores NeoForge:

1. Sigue los mismos pasos de la Opción A pero en la máquina del servidor de base de datos.

2. Por defecto MongoDB solo escucha en `127.0.0.1`. Para que acepte conexiones externas, edita el archivo de configuración de MongoDB:

   ```yaml
   # /etc/mongod.conf  (Linux)
   net:
     bindIp: 0.0.0.0   # Acepta conexiones desde cualquier IP
     port: 27017
   ```

   Luego reinicia MongoDB:
   ```bash
   sudo systemctl restart mongod
   ```

3. Asegúrate de que el firewall permite el puerto 27017 **solo desde las IPs de tus servidores NeoForge**.

4. La URI será:
   ```
   mongodb://invsync_user:TU_CONTRASEÑA@IP_DEL_SERVIDOR_MONGO:27017
   ```

---

## Opción C — MongoDB Atlas (nube)

1. Crea una cuenta en [cloud.mongodb.com](https://cloud.mongodb.com) (tiene capa gratuita).
2. Crea un cluster y un usuario de base de datos.
3. En **Network Access**, añade las IPs de tus servidores NeoForge.
4. Obtén la URI de conexión desde el panel de Atlas. Tendrá esta forma:
   ```
   mongodb+srv://invsync_user:TU_CONTRASEÑA@cluster0.xxxxx.mongodb.net
   ```

---

## Verificar la conexión

Antes de continuar, verifica que puedes conectarte desde el servidor donde está NeoForge:

```bash
mongosh "mongodb://invsync_user:TU_CONTRASEÑA@127.0.0.1:27017/inventorysync"
```

Si ves el prompt `inventorysync>`, la conexión funciona y puedes continuar.
