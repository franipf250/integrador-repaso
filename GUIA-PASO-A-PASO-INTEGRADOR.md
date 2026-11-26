# Guía paso a paso – Integrador TLP II (Sistema de Gestión de Playlists)

Guía para resolver `integrador-base/` desde cero y probarlo. Cada paso indica:

- **Archivo**: dónde trabajar (rutas relativas a `integrador-base/`).
- **Qué pide**: la consigna del `// TODO n:`.
- **Código**: qué escribir y en qué lugar exacto.
- **Revisar**: el archivo equivalente en `integrador-resuelto/` para comparar.
- **Por qué**: el concepto detrás (lo importante para el examen).
- **Verificar**: cómo comprobar que funciona.

> **Regla de oro:** solo se modifican los archivos marcados con `// * ARCHIVO A COMPLETAR`. Los que dicen `// ! ARCHIVO BASE: no modificar` (app.js, config, helpers, middlewares, rutas, `SongModel` de Sequelize) **no se tocan**. Dejar los comentarios `// TODO n:` en su lugar y escribir el código **debajo** de cada uno.

---

## Índice

0. [Preparación del entorno](#paso-0--preparación-del-entorno)
1. [Git: repositorio y ramas](#paso-1--git-repositorio-y-ramas)
   - 1.4 Cuándo hacer un commit
   - 1.5 Plan de commits (10 commits)
2. [Modelos de Sequelize (MySQL)](#paso-2--modelos-de-sequelize-mysql)
3. [Modelos de Mongoose (MongoDB)](#paso-3--modelos-de-mongoose-mongodb)
4. [Validaciones (express-validator)](#paso-4--validaciones-express-validator)
5. [Controlador de autenticación](#paso-5--controlador-de-autenticación)
6. [Controlador de canciones](#paso-6--controlador-de-canciones)
7. [Datos de prueba en MongoDB](#paso-7--datos-de-prueba-en-mongodb)
8. [Pruebas con Postman](#paso-8--pruebas-con-postman)
   - 8.1 Cómo se conecta todo (recorrido de una request y relaciones)
   - 8.2 Importar y preparar la colección
   - 8.3 Probar cada endpoint (qué modificar y qué esperar)
   - 8.4 Pruebas integrales (cascada y eliminación lógica)
9. [Checklist final y entrega](#paso-9--checklist-final-y-entrega)
   - Merge final de develop hacia main (terminal o Pull Request)
10. [Errores frecuentes](#errores-frecuentes)

### Cómo leer los bloques de código de esta guía

Desde el Paso 2, el código se muestra **como queda el archivo**, con el código que ya existe alrededor y lo que hay que agregar **resaltado**. Se usa el formato *diff* (en la vista previa de VS Code —**Ctrl+Shift+V**— y en GitHub se ve en colores):

```diff
   código que YA ESTÁ en el archivo (sirve para ubicarse, no se toca)
+  código que HAY QUE AGREGAR (resaltado en verde)
-  código que HAY QUE QUITAR o REEMPLAZAR (resaltado en rojo)
   // ... (código sin cambios que se omitió para acortar)
```

Reglas para copiar:

- Copiar **solo las líneas con `+`**, y **sin** el signo `+` (es una marca, no es código).
- Las líneas con `-` existen en el archivo base y **se reemplazan** por las líneas `+` que están justo debajo.
- Las líneas sin signo **ya están** en el archivo: sirven para saber **dónde** pegar. No se copian.
- Los comentarios `// TODO` largos aparecen recortados con `...` para que entren en pantalla. En el archivo real se dejan completos.
- El archivo completo y resuelto siempre está en la misma ruta dentro de `integrador-resuelto/`.

### Mapa de archivos a completar

| Orden | Archivo                                       | TODOs |
| ----- | --------------------------------------------- | ----- |
| 2.1   | `src/models/sequelize/user.model.js`          | 1     |
| 2.2   | `src/models/sequelize/profile.model.js`       | 2     |
| 2.3   | `src/models/sequelize/playlist.model.js`      | 2     |
| 2.4   | `src/models/sequelize/playlist_song.model.js` | 4     |
| 3.1   | `src/models/mongoose/playlist.model.js`       | 3     |
| 3.2   | `src/models/mongoose/song.model.js`           | 2     |
| 3.3   | `src/models/mongoose/user.model.js`           | 3     |
| 4.1   | `src/middlewares/validations/auth.validation.js` | 3  |
| 4.2   | `src/middlewares/validations/song.validation.js` | 3  |
| 5     | `src/controllers/auth.controller.js`          | 5     |
| 6     | `src/controllers/songs.controller.js`         | 2     |

**¿Por qué este orden?** Los controladores dependen de las validaciones, y las validaciones dependen de los modelos (consultan la base para verificar unicidad). Construir de abajo hacia arriba permite probar cada capa apenas se termina.

---

## Paso 0 – Preparación del entorno

1. Instalar en VS Code la extensión **Better Comments** (Aaron Bond) para ver resaltados los `// !`, `// *` y `// TODO`.
2. Abrir una terminal en `integrador-base/` e instalar dependencias:

   ```bash
   npm install
   ```

3. Crear la base de MySQL con **XAMPP** y **phpMyAdmin**:

   1. Abrir el **XAMPP Control Panel** y presionar **Start** en la fila de **MySQL** (y de **Apache**, que es el que sirve phpMyAdmin). Ambos deben quedar en verde.
   2. Presionar **Admin** en la fila de MySQL, o entrar en el navegador a `http://localhost/phpmyadmin`.
   3. En el panel izquierdo hacer clic en **Nueva** (o ir a la pestaña **Bases de datos**).
   4. En **Nombre de la base de datos** escribir exactamente `integrador_playlists` (el mismo valor que irá en `DB_NAME`).
   5. En el desplegable de cotejamiento elegir `utf8mb4_general_ci` y presionar **Crear**.
   6. La base aparece vacía en el panel izquierdo. **No crear tablas a mano**: las crea Sequelize con `sync()` al levantar el servidor.

   > **Tip:** si el puerto 3306 está ocupado (por ejemplo, por otro MySQL instalado), XAMPP no logra iniciar MySQL. Detener el otro servicio, o cambiar el puerto en XAMPP y usar ese mismo número en `DB_PORT`.

4. Crear el archivo `.env`:

   1. En VS Code, en la raíz de `integrador-base/` (al mismo nivel que `app.js` y `.env.example`), hacer clic derecho → **New File** y nombrarlo exactamente **`.env`** (con el punto adelante y sin extensión).
   2. Abrir `.env.example`, seleccionar todo (**Ctrl+A**), copiar (**Ctrl+C**) y pegarlo (**Ctrl+V**) en el `.env` nuevo.
   3. Ajustar los valores. Con la instalación por defecto de XAMPP, el usuario es `root` **sin contraseña**, así que `DB_PASSWORD` queda vacío:

   ```
   PORT=3000
   DB_HOST=localhost
   DB_PORT=3306
   DB_NAME=integrador_playlists
   DB_USER=root
   DB_PASSWORD=
   JWT_SECRET=secreto
   MONGODB_URI=mongodb://127.0.0.1:27017/integrador_playlists
   ```

   4. Guardar (**Ctrl+S**).

   > **Ojo:** no crearlo con el Bloc de notas de Windows, que suele guardarlo como `.env.txt`, y entonces `dotenv` no lo encuentra. Si se le puso contraseña a `root` en XAMPP, escribirla en `DB_PASSWORD`.

   > **Ojo 2:** **no borrar ni vaciar `.env.example`**. Se entrega en el repositorio. El que **no** se sube es `.env` (ya está en `.gitignore`).

   > **Tip:** en `MONGODB_URI` usar `127.0.0.1` en lugar de `localhost`. En Node 18+ `localhost` puede resolverse a IPv6 (`::1`) y, si MongoDB solo escucha en IPv4, la conexión falla con `ECONNREFUSED`.

5. **Todavía no levantar el servidor.** Con los TODOs sin resolver la app arranca, pero los modelos de Sequelize están incompletos y `sync` crearía tablas sin las claves foráneas. Si ya se levantó por error, ver [Errores frecuentes](#errores-frecuentes) (borrar tablas).

---

## Paso 1 – Git: repositorio y ramas

La consigna exige:

- Dos ramas: **main** (entrega final) y **develop** (todo el desarrollo).
- Al menos **8 commits** con mensajes claros.
- Un **merge limpio** de develop hacia main al final (ver [Paso 9](#paso-9--checklist-final-y-entrega)).

> **Solo se corrige lo que esté en `main`.** Si el trabajo queda únicamente en develop, es desaprobación directa.

### 1.1 – Revisar el `.gitignore`

Abrir `integrador-base/.gitignore`. Debe contener:

```
node_modules/
.env
```

Así `git add .` nunca incluye las dependencias ni las credenciales. **Revisarlo antes del primer commit**: si `.env` entra en un commit, queda en el historial aunque después se agregue al `.gitignore`.

### 1.2 – Inicializar el repositorio y crear las ramas

Abrir una terminal en `integrador-base/` (en VS Code: **Terminal → New Terminal**):

```bash
git init
git status
git add .
git commit -m "chore: initial project structure"
git branch -M main
git checkout -b develop
```

| Comando | Qué hace |
|---------|----------|
| `git init` | Crea el repositorio local (carpeta oculta `.git`) |
| `git status` | Muestra qué se va a versionar: verificar que **no** aparezcan `.env` ni `node_modules/` |
| `git add .` | Prepara todos los archivos (respetando el `.gitignore`) |
| `git commit -m "..."` | Guarda una "foto" del proyecto con un mensaje → **commit 1** |
| `git branch -M main` | Renombra la rama actual a `main` (algunas instalaciones la crean como `master`) |
| `git checkout -b develop` | Crea `develop` a partir de main y se cambia a ella |

Comprobar con `git branch`: debe aparecer `* develop` (el asterisco marca la rama actual).

> **Desde acá, todo el trabajo se hace en `develop`.** No volver a `main` hasta el merge final. Si se hacen commits directamente en main durante el desarrollo, el merge final puede tener conflictos.

### 1.3 – Conectar con GitHub

1. En GitHub: **New repository** → nombre `integrador-tlp2-apellido-nombre` → marcar **Private** → **no** tildar "Add a README", ".gitignore" ni "license" (el repositorio tiene que nacer vacío; si no, el primer push es rechazado porque los historiales no coinciden).
2. Copiar la URL del repositorio y en la terminal:

   ```bash
   git remote add origin https://github.com/USUARIO/integrador-tlp2-apellido-nombre.git
   git push -u origin main
   git push -u origin develop
   ```

   El `-u` deja vinculada cada rama local con la remota: después alcanza con `git push`.

3. En GitHub: **Settings → Collaborators → Add people** y agregar los correos de la cátedra indicados en la consigna.

### 1.4 – Cuándo hacer un commit

**Regla:** un commit cada vez que se termina una unidad de trabajo **que funciona** (el servidor arranca y lo que se hizo se puede verificar). Cada commit debe poder explicarse en una frase.

| Momento | Por qué es un buen momento |
|---------|----------------------------|
| Al terminar cada archivo o bloque de un paso de la guía | Es una unidad completa y verificable |
| Después de verificar (el servidor arranca, la tabla se creó, la request responde bien) | El commit queda como "punto seguro" al que se puede volver |
| **Antes** de empezar algo arriesgado (por ejemplo, la cascada) | Si se rompe, `git restore .` descarta los cambios sin commitear y vuelve al último commit |

**Cuándo NO hacer un commit:**

- Con el servidor tirando errores o el código a medio escribir.
- Juntando todo el examen en un solo commit al final (no cumple los 8 commits y no muestra el proceso).
- Con mensajes como `"cambios"`, `"asd"` o `"final"`: el mensaje tiene que decir **qué** se hizo.

### 1.5 – Plan de commits de esta guía

Siguiendo la guía se llega a **10 commits**, todos en **develop**. Cada paso termina con un recordatorio del commit correspondiente.

| # | Al terminar | Mensaje sugerido |
|---|-------------|------------------|
| 1 | Paso 1.2 (estructura inicial) | `chore: initial project structure` |
| 2 | Paso 2.1 – User (paranoid) | `feat(sequelize): enable paranoid on User model` |
| 3 | Pasos 2.2 y 2.3 – Profile y Playlist | `feat(sequelize): add User-Profile 1:1 and User-Playlist 1:N relations` |
| 4 | Paso 2.4 – PlaylistSong | `feat(sequelize): add Playlist-Song N:M relation through PlaylistSong` |
| 5 | Paso 3.1 – Playlist (Mongoose) | `feat(mongoose): add embedded cover and references to Playlist schema` |
| 6 | Pasos 3.2 y 3.3 – Song y User (Mongoose) | `feat(mongoose): add playlists virtual populate to Song and User` |
| 7 | Paso 4.1 – validaciones de auth | `feat(validations): add register validations with uniqueness checks` |
| 8 | Paso 4.2 – validaciones de songs | `feat(validations): add song and mongo id validations` |
| 9 | Paso 5 – controlador de auth | `feat(auth): hash password, sign JWT and manage httpOnly cookie` |
| 10 | Paso 6 – controlador de songs | `feat(songs): list songs with playlists and cascade delete from playlists` |

Cada commit se hace siempre igual:

```bash
git status                 # 1. ver qué archivos cambiaron y confirmar "On branch develop"
git add .                  # 2. preparar los cambios
git commit -m "first commit"    # 3. guardar el commit
git push                   # 4. subirlo a GitHub como respaldo
```

> **Tip:** en los pasos siguientes aparece `git commit -am "..."`. La opción `-a` agrega automáticamente los archivos **ya versionados** que se modificaron (equivale a `git add` + `git commit`). Sirve en este proyecto porque todos los archivos a completar existen desde el commit 1. Si se crea un archivo nuevo, hay que usar `git add .` antes.

> **Tip:** hacer `git push` después de cada commit. Si la computadora falla durante el examen, el trabajo queda en GitHub.

---

## Paso 2 – Modelos de Sequelize (MySQL)

### Conceptos previos

- `sequelize.define(nombre, atributos, opciones)` recibe **tres** argumentos: el tercero es el objeto de **opciones del modelo** (`paranoid`, `timestamps`, etc.).
- `references: { model, key }` crea la **clave foránea a nivel de base de datos** (la restricción `FOREIGN KEY`).
- Las asociaciones (`hasOne`, `belongsTo`, `hasMany`, `belongsToMany`) le enseñan a **Sequelize** cómo unir los modelos (para `include`). Se declaran **en ambos sentidos** y con el mismo `foreignKey`.
- Este proyecto **no tiene `models/index.js`**: cada relación se define en el archivo indicado. `app.js` importa `playlist_song.model.js` y `profile.model.js`, y esos archivos importan a los demás; así se cargan todas las asociaciones antes del `sync`.

| Asociación | Dónde queda la FK |
|------------|-------------------|
| `A.hasOne(B)` | en B |
| `B.belongsTo(A)` | en B |
| `A.hasMany(B)` | en B |
| `A.belongsToMany(B, { through: C })` | en la tabla intermedia C |

---

### 2.1 – `src/models/sequelize/user.model.js`

**TODO 1:** activar el borrado lógico con `paranoid`.

**Dónde:** el comentario `// TODO 1` está ocupando el lugar del **tercer argumento** de `sequelize.define` (las opciones). Hay que **envolverlo** en un objeto `{ }` y agregar `paranoid: true` adentro.

**Cómo queda** (final del archivo):

```diff
     role: {
       type: DataTypes.ENUM("user", "administrator"),
       allowNull: false,
       defaultValue: "user",
     },
   },
+  {
     // TODO 1: En las opciones de `UserModel`, activar el borrado lógico (`paranoid`)...
+    paranoid: true,
+  },
 );
```

**Qué se agregó:**
- `{` antes del comentario y `},` después: abren y cierran el **objeto de opciones** (tercer argumento).
- `paranoid: true` dentro de ese objeto.
- El comentario `// TODO 1` queda adentro del objeto (se puede indentar con 2 espacios más para que quede prolijo).

> **Error común:** poner `paranoid: true` dentro del **segundo** objeto (junto a `username`, `email`...). Ahí Sequelize lo interpreta como una **columna** llamada `paranoid`, no como una opción.

**Por qué:** con `paranoid: true` Sequelize agrega la columna `deletedAt`. Un `destroy()` no borra la fila, solo completa `deletedAt`, y las consultas normales (`findOne`, `findAll`) **excluyen** automáticamente esas filas. Requiere `timestamps: true`, que es el valor por defecto.

**Revisar:** `integrador-resuelto/src/models/sequelize/user.model.js`.

---

### 2.2 – `src/models/sequelize/profile.model.js`

**TODO 1:** campo `user_id` (INTEGER, obligatorio, único, FK a User).
**TODO 2:** asociación 1:1 en ambos sentidos.

**Cómo queda:**

```diff
 import { DataTypes } from "sequelize";
 import { sequelize } from "../../config/sequelize.js";
 import { UserModel } from "./user.model.js";
 
 export const ProfileModel = sequelize.define("Profile", {
   // TODO 1: `user_id`: tipo `INTEGER`, obligatorio (`allowNull`), único (`unique`) y clave foránea...
+  user_id: {
+    type: DataTypes.INTEGER,
+    allowNull: false,
+    unique: true,
+    references: { model: UserModel, key: "id" },
+  },
   // * nickname, first_name, last_name y phone: ya implementados
   nickname: { type: DataTypes.STRING(30), allowNull: false, unique: true },
   first_name: { type: DataTypes.STRING(50), allowNull: false },
   last_name: { type: DataTypes.STRING(50), allowNull: false },
   phone: { type: DataTypes.STRING(20), allowNull: true },
 });
 
 // TODO 2: Relacionar `UserModel` y `ProfileModel` (1:1, en ambos sentidos)...
+UserModel.hasOne(ProfileModel, { as: "profile", foreignKey: "user_id" });
+ProfileModel.belongsTo(UserModel, { as: "user", foreignKey: "user_id" });
```

**Qué se agregó:**
- **TODO 1:** el atributo `user_id` como **primer campo** del objeto, **antes** de `nickname`. Termina en `},` porque le siguen más atributos.
- **TODO 2:** dos líneas al **final del archivo**, **fuera** del `define` (después del `});`).

**Por qué `unique: true`:** es lo que convierte la relación en **1:1** a nivel de base. Sin `unique`, dos perfiles podrían apuntar al mismo usuario (sería 1:N).

**Por qué el alias importa:** el controlador `register` crea usuario y perfil en una sola operación:

```js
UserModel.create({ ..., profile }, { include: [{ model: ProfileModel, as: "profile" }] });
```

Ese `include` con `as: "profile"` **solo funciona si existe** `UserModel.hasOne(ProfileModel, { as: "profile" })`. Si el alias no coincide exactamente, Sequelize lanza `SequelizeEagerLoadingError` y el registro devuelve 500.

> **Tip:** el `foreignKey` tiene que ser el mismo (`user_id`) en las dos asociaciones. Si se omite, Sequelize inventa uno (`UserId`) y aparecen dos columnas.

**Revisar:** `integrador-resuelto/src/models/sequelize/profile.model.js`.

---

### 2.3 – `src/models/sequelize/playlist.model.js`

**TODO 1:** campo `owner_id` (INTEGER, obligatorio, FK a User).
**TODO 2:** asociación 1:N en ambos sentidos.

**Cómo queda:**

```diff
 export const PlaylistModel = sequelize.define("Playlist", {
   // * id, name y visibility: ya implementados
   id: { type: DataTypes.INTEGER, primaryKey: true, autoIncrement: true },
   name: { type: DataTypes.STRING(100), allowNull: false, unique: true },
   visibility: {
     type: DataTypes.ENUM("private", "public"),
     allowNull: false,
     defaultValue: "private",
   },
   // TODO 1: `owner_id`: tipo `INTEGER`, obligatorio (`allowNull`) y clave foránea...
+  owner_id: {
+    type: DataTypes.INTEGER,
+    allowNull: false,
+    references: { model: UserModel, key: "id" },
+  },
 });
 
 // TODO 2: Relacionar `UserModel` y `PlaylistModel` (1:N, en ambos sentidos)...
+UserModel.hasMany(PlaylistModel, { as: "playlists", foreignKey: "owner_id" });
+PlaylistModel.belongsTo(UserModel, { as: "owner", foreignKey: "owner_id" });
```

**Qué se agregó:**
- **TODO 1:** `owner_id` como **último atributo**, después de `visibility` y **antes** del `});` que cierra el `define`.
- **TODO 2:** dos líneas al final del archivo, fuera del `define`.

**Diferencia con Profile:** acá **no** va `unique`, porque un usuario puede tener **muchas** playlists (1:N). Y se usa `hasMany` en lugar de `hasOne`.

**Revisar:** `integrador-resuelto/src/models/sequelize/playlist.model.js`.

---

### 2.4 – `src/models/sequelize/playlist_song.model.js`

**TODO 1:** `playlist_id` y `song_id` (en el objeto de **atributos**).
**TODO 2:** sin `createdAt`/`updatedAt` (en el objeto de **opciones**).
**TODO 3 y 4:** las dos asociaciones N:M.

**Cómo queda:**

```diff
 export const PlaylistSongModel = sequelize.define(
   "PlaylistSong",
   {
     // TODO 1: `playlist_id` y `song_id`: tipo `INTEGER`, obligatorios (`allowNull`) y claves foráneas...
+    playlist_id: {
+      type: DataTypes.INTEGER,
+      allowNull: false,
+      references: { model: PlaylistModel, key: "id" },
+    },
+    song_id: {
+      type: DataTypes.INTEGER,
+      allowNull: false,
+      references: { model: SongModel, key: "id" },
+    },
   },
   {
     // TODO 2: En las opciones del modelo, desactivar las columnas `createdAt` y `updatedAt` (`timestamps`).
+    timestamps: false,
   },
 );
 
 // TODO 3: Relacionar `PlaylistModel` con `SongModel` (N:M)...
+PlaylistModel.belongsToMany(SongModel, {
+  as: "songs",
+  through: PlaylistSongModel,
+  foreignKey: "playlist_id",
+  otherKey: "song_id",
+});
 
 // TODO 4: Relacionar `SongModel` con `PlaylistModel` (N:M)...
+SongModel.belongsToMany(PlaylistModel, {
+  as: "playlists",
+  through: PlaylistSongModel,
+  foreignKey: "song_id",
+  otherKey: "playlist_id",
+});
```

**Qué se agregó:**
- **TODO 1:** dentro del **primer** `{ }` (atributos), las dos columnas.
- **TODO 2:** dentro del **segundo** `{ }` (opciones), `timestamps: false`.
- **TODO 3 y 4:** al final del archivo, debajo de cada comentario.

**Por qué `foreignKey` y `otherKey` se invierten:** en `belongsToMany`, `foreignKey` es la columna de la tabla intermedia que apunta al modelo **desde el que se llama** (el de la izquierda) y `otherKey` la que apunta al **otro**. Desde `PlaylistModel` → `foreignKey: "playlist_id"`; desde `SongModel` → `foreignKey: "song_id"`.

> **Errores comunes:** poner `through` como string (`"PlaylistSong"`) en vez del modelo importado, u olvidar `otherKey` (Sequelize genera columnas extra `SongId` / `PlaylistId`).

**Revisar:** `integrador-resuelto/src/models/sequelize/playlist_song.model.js`.

### Verificar el Paso 2

1. Levantar el servidor: `npm run dev`. Debe imprimir `MySQL conectado`.

   > El servidor también intenta conectarse a MongoDB; si Mongo no está corriendo, el proceso termina (`process.exit(1)`). Tener ambos servicios levantados (MySQL desde XAMPP y MongoDB).

2. En **phpMyAdmin**, hacer clic en `integrador_playlists` en el panel izquierdo (si no aparecen las tablas, recargar con **F5**):

   | Qué revisar | Dónde | Qué debe verse |
   |-------------|-------|----------------|
   | Tablas creadas | Pestaña **Estructura** de la base | `users`, `profiles`, `playlists`, `songs`, `playlistsongs` |
   | Borrado lógico | Clic en `users` → **Estructura** | Existe la columna `deletedAt` |
   | 1:1 | Clic en `profiles` → **Estructura** | `user_id` con índice **UNIQUE** (sección *Índices*, abajo) |
   | Sin timestamps | Clic en `playlistsongs` → **Estructura** | Solo `playlist_id` y `song_id`, **sin** `createdAt`/`updatedAt` |
   | Claves foráneas | Clic en `playlists` → **Estructura** → **Vista de relaciones** | `owner_id` apunta a `users.id` |

   También se puede verificar desde la pestaña **SQL** de la base:

   ```sql
   SHOW TABLES;
   DESCRIBE users;
   DESCRIBE profiles;
   DESCRIBE playlistsongs;
   SHOW CREATE TABLE playlists;
   ```

   > Sequelize pluraliza los nombres de tabla (el modelo `User` crea `Users`). En XAMPP sobre Windows, MySQL/MariaDB los muestra **en minúsculas** (`users`); es normal y no afecta al proyecto.

3. Commits sugeridos (uno por archivo o uno por bloque):

   ```bash
   git commit -am "feat(sequelize): enable paranoid on User model"
   git commit -am "feat(sequelize): add User-Profile 1:1 and User-Playlist 1:N relations"
   git commit -am "feat(sequelize): add Playlist-Song N:M relation through PlaylistSong"
   ```

---

## Paso 3 – Modelos de Mongoose (MongoDB)

### Conceptos previos

- `new Schema(definición, opciones)`: el **segundo** objeto son las opciones (`timestamps`, `versionKey`, `toJSON`, `toObject`).
- **Embebido (1:1):** el subdocumento vive **dentro** del documento padre (no hay otra colección).
- **Referenciado:** se guarda el `ObjectId` y se usa `ref` con el **nombre del modelo** (el primer argumento de `model("Song", ...)`).
- **Virtual populate:** un campo que **no se guarda** en la base; Mongoose lo calcula buscando en otra colección. Se define con `schema.virtual(nombre, { ref, localField, foreignField })`.
- Los virtuals **no aparecen** en `res.json()` salvo que el schema tenga `toJSON: { virtuals: true }`. Es el error más común del examen.

---

### 3.1 – `src/models/mongoose/playlist.model.js`

**TODO 1:** `cover` como documento embebido 1:1.
**TODO 2:** `owner` (referencia a User).
**TODO 3:** `songs` (array de referencias a Song).

**Cómo queda:**

```diff
 import { Schema, model } from "mongoose";
 
+// Documento embebido (1:1)
+const coverSchema = new Schema(
+  {
+    color: {
+      type: String,
+      required: true,
+      enum: ["red", "blue", "green", "black"],
+    },
+    imageUrl: { type: String, required: true, trim: true },
+  },
+  { _id: false },
+);
+
 const playlistSchema = new Schema(
   {
     // * name y visibility: ya implementados
     name: {
       // ... (sin cambios)
     },
     visibility: {
       type: String,
       enum: ["private", "public"],
       default: "private",
     },
 
     // TODO 1: cover: documento embebido 1:1. El campo cover es un objeto que contiene dos campos...
     //   - color: String, obligatorio (`required`), valores permitidos (`enum`): [...]
     //   - imageUrl: String, obligatorio (`required`).
+    cover: { type: coverSchema, required: true },
 
     // TODO 2: owner (ObjectId, obligatorio (`required`), referencia (`ref`) al modelo User).
+    owner: {
+      type: Schema.Types.ObjectId,
+      ref: "User",
+      required: true,
+    },
 
     // TODO 3: songs (array de ObjectId con referencia (`ref`) al modelo Song).
+    songs: [{ type: Schema.Types.ObjectId, ref: "Song" }],
   },
   { timestamps: true, versionKey: false },
 );
```

**Qué se agregó:**
- **TODO 1 (en dos partes):**
  - **Arriba**, entre el `import` y `const playlistSchema`, el sub-schema `coverSchema` con sus dos campos.
  - **Abajo**, bajo el comentario `// TODO 1`, el campo `cover` que lo usa.
- **TODO 2:** `owner` bajo su comentario.
- **TODO 3:** `songs` bajo su comentario. Los corchetes `[ ]` indican que es un **array**.

**Alternativa válida para el TODO 1** (sin sub-schema, todo bajo el comentario):

```diff
     // TODO 1: cover: documento embebido 1:1...
+    cover: {
+      color: { type: String, required: true, enum: ["red", "blue", "green", "black"] },
+      imageUrl: { type: String, required: true },
+    },
```

**Tradeoff:** con el sub-schema, `cover` en sí es obligatorio y no genera un `_id` propio. Con el objeto anidado, son obligatorios los campos internos, pero no hay forma directa de marcar `cover` como `required`.

> **Tip:** `ref` es un **string** con el nombre exacto del modelo (`"User"`, `"Song"`), no la variable importada. Respetar mayúsculas.

**Revisar:** `integrador-resuelto/src/models/mongoose/playlist.model.js`.

---

### 3.2 – `src/models/mongoose/song.model.js`

**TODO 1:** virtual populate `playlists`.
**TODO 2:** `toJSON` y `toObject` con virtuals.

**Cómo queda:**

```diff
     artist: {
       type: String,
       required: true,
       trim: true,
       minlength: 2,
       maxlength: 50,
     },
   },
-  { timestamps: true, versionKey: false },
+  {
+    timestamps: true,
+    versionKey: false,
+    // TODO 2: configurar toJSON y toObject para que incluyan los virtuals (`virtuals`).
+    toJSON: { virtuals: true },
+    toObject: { virtuals: true },
+  },
 );
 
 // TODO 1: definir el virtual populate "playlists": playlists que incluyen esta canción en su array songs...
+songSchema.virtual("playlists", {
+  ref: "Playlist",
+  localField: "_id",
+  foreignField: "songs",
+});
 
-// TODO 2: configurar toJSON y toObject para que incluyan los virtuals (`virtuals`).
-
 const Song = model("Song", songSchema);
```

**Qué se modificó:**
- **TODO 2:** la línea de opciones `{ timestamps: true, versionKey: false },` (en rojo) se **reemplaza** por el objeto de varias líneas (en verde), que conserva `timestamps` y `versionKey` y agrega `toJSON` y `toObject`. El comentario `// TODO 2` se **mueve** adentro de ese objeto (así lo hace el resuelto).
- **TODO 1:** el virtual, bajo su comentario y **antes** de `const Song = model(...)`.

**Alternativa para el TODO 2** (sin tocar las opciones del Schema, escribiendo debajo del comentario):

```diff
 // TODO 2: configurar toJSON y toObject para que incluyan los virtuals (`virtuals`).
+songSchema.set("toJSON", { virtuals: true });
+songSchema.set("toObject", { virtuals: true });
 
 const Song = model("Song", songSchema);
```

Las dos formas son equivalentes. Lo importante es que se configuren **antes** de `model(...)`.

**Cómo leer el virtual:** "traer los documentos de `Playlist` cuyo campo `songs` contenga el `_id` de esta canción". Como `songs` es un array, Mongoose busca si el `_id` está **dentro** del array.

> **Tip:** el virtual tiene que declararse **antes** de `model("Song", songSchema)`. Si se declara después, el modelo ya fue compilado y el populate no encuentra el campo.

**Revisar:** `integrador-resuelto/src/models/mongoose/song.model.js`.

---

### 3.3 – `src/models/mongoose/user.model.js`

**TODO 1:** `deletedAt` (eliminación lógica).
**TODO 2:** virtual populate `playlists`.
**TODO 3:** `toJSON` y `toObject` con virtuals.

**Cómo queda:**

```diff
     profile: {
       type: new Schema(
         {
           // ... (sin cambios)
         },
         { _id: false },
       ),
       required: true,
     },
 
     // TODO 1: agregar el campo deletedAt para la eliminación lógica (tipo Date, valor por defecto null...).
+    deletedAt: { type: Date, default: null },
   },
-  { timestamps: true, versionKey: false },
+  {
+    timestamps: true,
+    versionKey: false,
+    // TODO 3: configurar toJSON y toObject para que incluyan los virtuals (`virtuals`).
+    toJSON: { virtuals: true },
+    toObject: { virtuals: true },
+  },
 );
 
 // TODO 2: definir el virtual populate "playlists": playlists cuyo campo owner referencia a este usuario...
+userSchema.virtual("playlists", {
+  ref: "Playlist",
+  localField: "_id",
+  foreignField: "owner",
+});
 
-// TODO 3: configurar toJSON y toObject para que incluyan los virtuals (`virtuals`).
-
 const User = model("User", userSchema);
```

**Qué se modificó:**
- **TODO 1:** `deletedAt` como último campo del schema, después de `profile`.
- **TODO 3:** igual que en Song, se reemplazan las opciones y el comentario se mueve adentro (o se usa la alternativa `userSchema.set(...)` debajo del comentario).
- **TODO 2:** el virtual, antes de `model(...)`.

**Por qué `deletedAt`:** Mongo no tiene `paranoid`. La eliminación lógica se implementa a mano: en lugar de borrar, se hace `updateOne({ _id }, { deletedAt: new Date() })` y las consultas filtran `{ deletedAt: null }`.

**Comparación con Song:** el virtual tiene la misma estructura, cambia solo `foreignField`: en Song se busca en `songs` (array → N:M), acá en `owner` (un único ObjectId → 1:N).

**Revisar:** `integrador-resuelto/src/models/mongoose/user.model.js`.

### Verificar el Paso 3

- `npm run dev` debe mostrar `MongoDB conectado` sin errores.
- La verificación real del virtual se hace en el Paso 8 (`GET /api/songs` debe devolver `playlists` en cada canción).
- Commits sugeridos:

  ```bash
  git commit -am "feat(mongoose): add embedded cover and references to Playlist schema"
  git commit -am "feat(mongoose): add playlists virtual populate to Song and User"
  ```

---

## Paso 4 – Validaciones (express-validator)

### Conceptos previos

- Cada `body("campo")` es una **cadena de validación**: se le encadenan métodos (`.trim()`, `.isLength()`, `.withMessage()`...).
- `.withMessage()` define el mensaje del validador **inmediatamente anterior**.
- `.custom(async (valor) => { ... })`: si lanza un error, falla la validación con ese mensaje; si retorna `true`, pasa.
- `.bail()`: corta la cadena si lo anterior falló (evita consultar la base con un valor que ya es inválido).
- El middleware `validator` (archivo base) ejecuta `validationResult` y responde **400** si hay errores. Ya está colocado en las rutas.
- **Unicidad:** `unique: true` en el modelo **no es una validación amigable**: la base rechaza el duplicado con un error que termina en 500. Por eso se valida antes con `custom` y se responde 400 con un mensaje claro.

**Cómo se transforma cada línea del archivo base:** los campos vienen así:

```js
  body("username"), // TODO 1: ...
```

La coma después de `body("username")` cierra el elemento del array **sin ninguna regla**. Para agregar reglas hay que:

1. **Mover** el comentario `// TODO` a la línea de arriba.
2. **Quitar** la coma que está después de `body("username")`.
3. **Encadenar** los métodos debajo, uno por línea, empezando con `.`.
4. **Terminar** la cadena con `,` (separa este elemento del siguiente en el array).

El patrón a imitar ya está en el mismo archivo: `body("profile.nickname")`.

---

### 4.1 – `src/middlewares/validations/auth.validation.js`

**TODO 1:** username · **TODO 2:** email · **TODO 3:** password.

**Cómo queda:**

```diff
 export const registerValidation = [
-  body("username"), // TODO 1: de 3 a 20 caracteres (`isLength`), alfanumérico (`isAlphanumeric`) y único...
+  // TODO 1: de 3 a 20 caracteres (`isLength`), alfanumérico (`isAlphanumeric`) y único...
+  body("username")
+    .trim()
+    .notEmpty()
+    .withMessage("El username es obligatorio")
+    .isLength({ min: 3, max: 20 })
+    .withMessage("El username debe tener entre 3 y 20 caracteres")
+    .isAlphanumeric()
+    .withMessage("El username solo puede contener letras y números")
+    .custom(async (username) => {
+      const found = await UserModel.findOne({
+        where: { username },
+        paranoid: false,
+      });
+      if (found) throw new Error("El username ya está en uso");
+      return true;
+    }),
 
-  body("email"), // TODO 2: email válido (`isEmail`) y único (`custom` con una consulta a la base...).
+  // TODO 2: email válido (`isEmail`) y único (`custom` con una consulta a la base...).
+  body("email")
+    .trim()
+    .isEmail()
+    .withMessage("El email no es válido")
+    .custom(async (email) => {
+      const found = await UserModel.findOne({
+        where: { email },
+        paranoid: false,
+      });
+      if (found) throw new Error("El email ya está en uso");
+      return true;
+    }),
 
-  body("password"), // TODO 3: con un mínimo de 8 caracteres (`isLength`).
+  // TODO 3: con un mínimo de 8 caracteres (`isLength`).
+  body("password")
+    .isLength({ min: 8 })
+    .withMessage("La password debe tener al menos 8 caracteres"),
 
   body("role")
     .optional()
     .isIn(["user", "administrator"])
     .withMessage("El role debe ser user o administrator"),
   // ... (profile.* y loginValidation sin cambios)
```

**Qué se modificó:** cada línea en rojo (`body("x"), // TODO`) se reemplaza por el bloque en verde: el comentario arriba, `body("x")` **sin coma** y la cadena de métodos que termina en `}),` o `),`.

**Por qué `paranoid: false`:** como `UserModel` es paranoid, un `findOne` normal **ignora** a los usuarios borrados lógicamente. Pero la fila sigue existiendo en la tabla con la restricción `UNIQUE`: si no se los incluye, la validación pasa, el `INSERT` choca contra el índice único y la respuesta es **500** en lugar de **400**.

> **Tip:** no aplicar `.trim()` a la password: se modificaría lo que escribió el usuario y después el login no coincidiría.

> **Tip:** revisar las comas. Un error de coma rompe todo el archivo con `SyntaxError` al arrancar el servidor.

**Revisar:** `integrador-resuelto/src/middlewares/validations/auth.validation.js`.

---

### 4.2 – `src/middlewares/validations/song.validation.js`

**TODO 1:** title · **TODO 2:** artist · **TODO 3:** id de la ruta.

**Cómo queda:**

```diff
 import { body, param } from "express-validator";
 import Song from "../../models/mongoose/song.model.js";
 
 export const createSongValidation = [
-  body("title"), // TODO 1: de 2 a 100 caracteres (`isLength`) y único (`custom` con una consulta a la base).
+  // TODO 1: de 2 a 100 caracteres (`isLength`) y único (`custom` con una consulta a la base).
+  body("title")
+    .trim()
+    .notEmpty()
+    .withMessage("El título es obligatorio")
+    .bail()
+    .isLength({ min: 2, max: 100 })
+    .withMessage("El título debe tener entre 2 y 100 caracteres")
+    .bail()
+    .custom(async (value) => {
+      const song = await Song.findOne({ title: value });
+      if (song) {
+        throw new Error("Ya existe una canción con ese título");
+      }
+      return true;
+    }),
 
-  body("artist"), // TODO 2: de 2 a 50 caracteres (`isLength`).
+  // TODO 2: de 2 a 50 caracteres (`isLength`).
+  body("artist")
+    .trim()
+    .notEmpty()
+    .withMessage("El artista es obligatorio")
+    .bail()
+    .isLength({ min: 2, max: 50 })
+    .withMessage("El artista debe tener entre 2 y 50 caracteres"),
 ];
 
 export const songIdValidation = [
-  param("id"), // TODO 3: ID de MongoDB válido (`isMongoId`).
+  // TODO 3: ID de MongoDB válido (`isMongoId`).
+  param("id").isMongoId().withMessage("El ID de la canción no es válido"),
 ];
```

**Qué se modificó:** lo mismo que en 4.1. El TODO 3 entra en una sola línea porque tiene un solo validador.

**Por qué `isMongoId`:** sin esta validación, un `DELETE /api/songs/123` llega al controlador, `findByIdAndDelete("123")` lanza `CastError` y la respuesta es 500. Con la validación, es un 400 claro.

**Diferencia con Sequelize:** acá la consulta es `Song.findOne({ title: value })` (sintaxis Mongoose, **sin** `where`). En Sequelize es `Model.findOne({ where: { ... } })`. Mezclarlas es un error común.

**Revisar:** `integrador-resuelto/src/middlewares/validations/song.validation.js`.

### Verificar el Paso 4

Todavía no se puede probar el registro completo (falta el controlador), pero sí las validaciones: un `POST /api/auth/register` con body `{}` debe responder **400** con la lista de errores, sin llegar al controlador.

Commits sugeridos:

```bash
git commit -am "feat(validations): add register validations with uniqueness checks"
git commit -am "feat(validations): add song and mongo id validations"
```

---

## Paso 5 – Controlador de autenticación

**Archivo:** `src/controllers/auth.controller.js`

La estructura (try-catch, `matchedData`, consultas y respuestas) ya está. Solo faltan las líneas de bcrypt, JWT y cookie. Las variables `hashedPassword`, `isMatch` y `token` ya se **usan** más abajo en el código base: el TODO consiste en **declararlas** con el valor correcto, con **ese nombre exacto**.

### register – TODO 1

**Cómo queda:**

```diff
 export const register = async (req, res) => {
   try {
     const { username, email, password, role, profile } = matchedData(req);
 
     // TODO 1: No guardar la contraseña recibida (`password`) en texto plano: transformarla...
+    const hashedPassword = await hashPassword(password);
 
     const user = await UserModel.create(
       { username, email, password: hashedPassword, role, profile },
       { include: [{ model: ProfileModel, as: "profile" }] },
     );
```

**Qué se agregó:** una línea, entre el comentario y el `UserModel.create`. Se ve en el contexto que `password: hashedPassword` ya espera esa variable.

**Por qué `await`:** `hashPassword` es `async` (devuelve una Promise). Sin `await`, `hashedPassword` sería una Promise y no el hash: lo que llega a `UserModel.create` no es un string válido para la columna `password`.

### login – TODO 2, 3 y 4

**Cómo queda:**

```diff
     const user = await UserModel.findOne({ where: { email } });
     if (!user) {
       return res
         .status(401)
         .json({ message: "Credenciales inválidas", data: null });
     }
 
     // TODO 2: Verificar con `comparePassword` si la contraseña enviada (`password`) corresponde...
+    const isMatch = await comparePassword(password, user.password);
     if (!isMatch) {
       return res
         .status(401)
         .json({ message: "Credenciales inválidas", data: null });
     }
 
     // TODO 3: Generar con `signToken` el token de sesión del usuario, con su `id` y su `role`...
+    const token = signToken({ id: user.id, role: user.role });
 
     // TODO 4: Entregar el token al cliente con `res.cookie`, en una cookie llamada `token`...
+    res.cookie("token", token, { httpOnly: true });
 
     return res.status(200).json({ message: "Login exitoso", data: null });
```

**Qué se agregó:** una línea debajo de cada comentario. Ojo con el **TODO 2**: va entre el comentario y el `if (!isMatch)`, que ya existe justo debajo.

**TODO 2 – orden de los argumentos:** primero la contraseña en texto plano que envió el cliente y después el hash guardado. Ver la firma en `src/helpers/bcrypt.helper.js`: `comparePassword(password, hashedPassword)`.

> **Tip:** el hash no se "desencripta". bcrypt es una función de un solo sentido: `compare` vuelve a hashear lo recibido con el mismo salt y compara.

**TODO 3 – por qué `id` y `role`:** el payload del JWT es lo que después lee `authMiddleware` (`req.user = verifyToken(token)`), y `adminMiddleware` pregunta `req.user?.role !== "administrator"`. Si el payload no lleva `role`, **ningún** usuario podrá crear canciones (403 siempre). `signToken` **no** lleva `await` porque es sincrónica.

> **Tip:** nunca poner la password (ni el hash) en el payload: un JWT está firmado, no cifrado; cualquiera puede leerlo en jwt.io.

**TODO 4 – por qué el nombre `token`:** `authMiddleware` lee exactamente `req.cookies?.token`. Con otro nombre, todas las rutas protegidas dan 401.

**Por qué `httpOnly`:** el navegador guarda la cookie y la envía en cada request, pero el JavaScript del cliente no puede leerla (`document.cookie`). Mitiga el robo del token por XSS.

### logout – TODO 1

**Cómo queda:**

```diff
 export const logout = async (req, res) => {
   try {
     // TODO 1: Cerrar la sesión del usuario en el cliente borrando la cookie `token` con `res.clearCookie`.
+    res.clearCookie("token");
 
     return res.status(204).send();
```

**Revisar:** `integrador-resuelto/src/controllers/auth.controller.js`.

### Verificar el Paso 5

Ver Paso 8 (requests 1 a 5 de la carpeta **Auth**). Además, en **phpMyAdmin**:

- Clic en la tabla `users` → pestaña **Examinar**: aparece el usuario registrado.
- Clic en la tabla `profiles` → pestaña **Examinar**: aparece su perfil.

O desde la pestaña **SQL** de la base `integrador_playlists`:

```sql
SELECT id, username, password, role, deletedAt FROM users;
SELECT * FROM profiles;
```

La password debe empezar con `$2b$10$` (hash bcrypt) y cada perfil debe tener su `user_id`.

Commit sugerido:

```bash
git commit -am "feat(auth): hash password, sign JWT and manage httpOnly cookie"
```

---

## Paso 6 – Controlador de canciones

**Archivo:** `src/controllers/songs.controller.js`. `create` ya está resuelto.

### getAll – TODO 1

**Cómo queda:**

```diff
 export const getAll = async (req, res) => {
   try {
     let songs;
 
     // TODO 1: consultar todas las canciones con populate de su virtual playlists (traer solo name y visibility)...
+    songs = await Song.find().populate("playlists", "name visibility");
 
     return res
       .status(200)
       .json({ message: "Canciones obtenidas correctamente", data: songs });
```

**Qué se agregó:** una línea. **Sin** `const` ni `let`: la variable `songs` ya está declarada arriba con `let songs;`, acá solo se le **asigna** el valor. Si se escribe `const songs = ...`, se crea otra variable distinta y la respuesta devuelve la de afuera, que sigue en `undefined`.

**Cómo funciona:** `populate("playlists", ...)` usa el **virtual** definido en el Paso 3.2. El segundo argumento es la **proyección**: solo trae `name` y `visibility` de cada playlist (más el `_id`, que siempre viene).

> **Tip:** si la respuesta no muestra el campo `playlists`, revisar `toJSON: { virtuals: true }` en `song.model.js`. El populate se ejecuta, pero `res.json()` lo descarta.

### remove – TODO 2 (eliminación en cascada)

**Cómo queda (opción A, la del resuelto):**

```diff
 export const remove = async (req, res) => {
   try {
     const { id } = matchedData(req);
     let song = null;
 
     // TODO 2: eliminar la canción por id y, en cascada, quitarla del array songs de todas las playlists...
+    song = await Song.findByIdAndDelete(id);
+
+    if (song) {
+      const playlists = await Playlist.find({ songs: song._id });
+
+      for (const playlist of playlists) {
+        playlist.songs = playlist.songs.filter(
+          (songId) => songId.toString() !== song._id.toString(),
+        );
+        await playlist.save();
+      }
+    }
 
     if (!song) {
       return res
         .status(404)
         .json({ message: "Canción no encontrada", data: null });
     }
```

**Qué se agregó:** todo el bloque entre el comentario y el `if (!song)`, que ya existe. Igual que en `getAll`, `song` ya está declarada con `let song = null;`, así que se **asigna** sin `const`.

**Opción B – una sola operación con `$pull`:**

```diff
     // TODO 2: eliminar la canción por id y, en cascada, quitarla del array songs de todas las playlists...
+    song = await Song.findByIdAndDelete(id);
+
+    if (song) {
+      await Playlist.updateMany({ songs: song._id }, { $pull: { songs: song._id } });
+    }
 
     if (!song) {
```

| | Opción A (`find` + `save`) | Opción B (`updateMany` + `$pull`) |
|---|---|---|
| Consultas | 1 + N (una por playlist) | 1 |
| Corre validaciones y middlewares del schema | Sí (`save`) | No |
| Lectura para el examen | Más explícita, se ve el algoritmo | Más concisa, requiere conocer `$pull` |

Ambas cumplen la consigna. Lo importante es entender **qué** se quita y de **dónde**.

**Por qué `.toString()` en la opción A:** los elementos de `songs` son `ObjectId` (objetos). Comparar dos objetos con `!==` compara **referencias**, no valores: siempre serían distintos y no se quitaría nada.

**Por qué el `if (song)`:** si el id no existe, `findByIdAndDelete` devuelve `null`; el código base ya responde 404 en ese caso. No tiene sentido limpiar playlists de una canción que no existía.

**Revisar:** `integrador-resuelto/src/controllers/songs.controller.js`.

Commit sugerido:

```bash
git commit -am "feat(songs): list songs with playlists and cascade delete from playlists"
```

---

## Paso 7 – Datos de prueba en MongoDB

La API **no** tiene endpoints para usuarios ni playlists de Mongo: se cargan a mano con `mongosh` (o MongoDB Compass → pestaña *mongosh*).

1. Crear primero una canción desde la API (Paso 8, request "Crear canción") y copiar su `_id`.
2. En mongosh:

   ```js
   use integrador_playlists

   db.users.insertOne({
     username: "usuario1",
     email: "usuario1@mail.com",
     profile: { nickname: "user1", firstName: "Ana", lastName: "Gomez" },
     deletedAt: null,
   });
   // Copiar el insertedId que devuelve

   db.playlists.insertOne({
     name: "Mi playlist",
     visibility: "public",
     cover: { color: "blue", imageUrl: "https://example.com/cover.jpg" },
     owner: ObjectId("ID_DEL_USUARIO"),
     songs: [ObjectId("ID_DE_LA_CANCION")],
   });
   ```

> **Ojo:** `insertOne` desde mongosh **no pasa por Mongoose**, así que no se aplican sus validaciones (`required`, `enum`). Si se carga un `color: "yellow"`, Mongo lo acepta; pero después, en el `remove` con la opción A, `playlist.save()` sí valida y fallaría con 500. Cargar datos que respeten el schema.

> **Ojo 2:** los ids van con `ObjectId("...")`, no como string. Si se guardan como string, el virtual populate y la cascada no los encuentran (se compara ObjectId contra string).

---

## Paso 8 – Pruebas con Postman

Este paso tiene cuatro partes:

- **8.1** Cómo se conecta todo: qué recorre una request desde Postman hasta la base.
- **8.2** Importar y preparar la colección.
- **8.3** Probar cada endpoint: qué enviar, qué modificar y qué esperar.
- **8.4** Pruebas integrales (cascada y eliminación lógica).

---

### 8.1 – Cómo se conecta todo

Antes de probar, hay que entender **qué archivos atraviesa una request**. Si algo falla, este recorrido indica en qué capa buscar.

#### El recorrido de una request

```
Postman
  │  POST http://localhost:3000/api/songs   (+ cookie token, + body JSON)
  ▼
app.js
  │  express.json()   → convierte el body JSON en req.body
  │  cookieParser()   → convierte la cookie en req.cookies.token
  │  app.use("/api/songs", songsRoutes)   → elige el router por prefijo
  ▼
src/routes/songs.routes.js
  │  router.post("/", authMiddleware, adminMiddleware, createSongValidation, validator, create)
  │  Se ejecutan EN ORDEN, de izquierda a derecha. Cada uno llama a next() o responde y corta.
  ▼
1. authMiddleware        (middlewares/auth.middleware.js)
  │  ¿Hay req.cookies.token?          NO → 401 "No autorizado"
  │  ¿verifyToken(token) es válido?   NO → 401 "Token inválido"
  │  SÍ → req.user = { id, role }  → next()
  ▼
2. adminMiddleware       (middlewares/admin.middleware.js)
  │  ¿req.user.role === "administrator"?   NO → 403 "Acceso denegado"
  ▼
3. createSongValidation  (middlewares/validations/song.validation.js)
  │  Ejecuta las reglas y ANOTA los errores en req (todavía no responde)
  ▼
4. validator             (middlewares/validator.middleware.js)
  │  validationResult(req): ¿hay errores?   SÍ → 400 "Errores de validación"
  ▼
5. create                (controllers/songs.controller.js)
  │  matchedData(req) → solo los campos validados
  │  Song.create(data) → models/mongoose/song.model.js → MongoDB
  ▼
Respuesta 201 { message, data }  → Postman
```

**Lo clave:** el orden de los middlewares en la ruta determina **qué código HTTP sale primero**. Por ejemplo, un usuario sin sesión que envía un título inválido recibe **401**, no 400, porque `authMiddleware` corta antes de llegar a las validaciones.

#### Mapa de cada endpoint

| Endpoint | Ruta (archivo) | Middlewares en orden | Controlador | Modelo / Base |
|----------|----------------|----------------------|-------------|---------------|
| `POST /api/auth/register` | `auth.routes.js` | `registerValidation` → `validator` | `register` | `UserModel` + `ProfileModel` → MySQL |
| `POST /api/auth/login` | `auth.routes.js` | `loginValidation` → `validator` | `login` | `UserModel` → MySQL |
| `POST /api/auth/logout` | `auth.routes.js` | `authMiddleware` | `logout` | — |
| `GET /api/songs` | `songs.routes.js` | `authMiddleware` | `getAll` | `Song` (+ virtual `playlists`) → MongoDB |
| `POST /api/songs` | `songs.routes.js` | `authMiddleware` → `adminMiddleware` → `createSongValidation` → `validator` | `create` | `Song` → MongoDB |
| `DELETE /api/songs/:id` | `songs.routes.js` | `authMiddleware` → `adminMiddleware` → `songIdValidation` → `validator` | `remove` | `Song` + `Playlist` → MongoDB |

#### Cómo se relacionan los endpoints entre sí

Los endpoints **no son independientes**: cada uno produce algo que otro consume.

```
register (role: "administrator")
   │  crea el usuario en MySQL con su password hasheada y su role
   ▼
login
   │  compara la password, firma un JWT con { id, role }
   │  y lo deja en la cookie "token"  ──────────────┐
   ▼                                                │  Postman guarda la cookie
GET / POST / DELETE /api/songs                      │  y la reenvía sola en
   │  authMiddleware lee la cookie  ◄───────────────┘  cada request siguiente
   │  adminMiddleware lee el role que va DENTRO del JWT
   ▼
POST /api/songs  → devuelve data._id  → Postman lo guarda en {{songId}}
   ▼
DELETE /api/songs/{{songId}}  → usa ese id
   ▼
logout → borra la cookie → las rutas protegidas vuelven a dar 401
```

Consecuencias prácticas:

- **Sin login no se puede probar nada de Songs.** Todas sus rutas tienen `authMiddleware`.
- **El role sale del JWT, no de la base.** Si se cambia el role de un usuario en MySQL, hay que **volver a hacer login** para que el nuevo token lo lleve.
- **Hay una sola cookie `token` por dominio.** El último login "pisa" al anterior: si se hace Login (user) después de Login (admin), la sesión activa pasa a ser la del user.
- **Las dos bases no se relacionan.** Los usuarios de MySQL (los del register) **no** son los usuarios de MongoDB (los cargados con mongosh). El `owner` de una playlist de Mongo apunta a un `_id` de la colección `users` de Mongo, nunca a un `id` de MySQL.

#### Cómo se relacionan los modelos (lo que se ve en las respuestas)

```
MySQL (Sequelize)                         MongoDB (Mongoose)
─────────────────                         ──────────────────
Users ──1:1── Profiles  (user_id)         users { profile: {...} }   ← embebido
  │                                         │
  └─1:N── Playlists (owner_id)              └─1:N── playlists.owner  ← referencia
              │                                        │
              └─N:M── Songs                            └─N:M── playlists.songs[] ← array de referencias
                 (tabla PlaylistSongs:                          │
                  playlist_id, song_id)                songs ◄──┘ virtual "playlists" (no se guarda,
                                                                  se calcula con populate)
```

- En el **register**, la relación 1:1 User–Profile es la que permite crear los dos registros en un solo `create` con `include`. La respuesta trae `data.profile` gracias al alias `"profile"`.
- En el **GET /api/songs**, la relación N:M de Mongo se recorre "al revés": la canción no guarda sus playlists; el virtual las busca en `playlists.songs`.
- En el **DELETE /api/songs/:id**, como la relación vive en el array `playlists.songs`, borrar la canción deja ids "huérfanos" en ese array. Por eso la cascada se programa a mano.

---

### 8.2 – Importar y preparar la colección

#### Importar

1. Abrir Postman → botón **Import** (arriba a la izquierda), o arrastrar el archivo a la ventana.
2. Seleccionar `integrador-base/Integrador.postman_collection.json`.
3. Confirmar con **Import**. Aparece en **Collections** como *Integrador TLP II - API de Playlists (MySQL + MongoDB)*, con dos carpetas: **Auth** y **Songs**.

#### Revisar las variables de la colección

Hacer clic en el **nombre de la colección** → pestaña **Variables**:

| Variable | Valor inicial | Para qué sirve | ¿Se modifica? |
|----------|---------------|----------------|---------------|
| `baseUrl` | `http://localhost:3000` | Prefijo de todas las URLs | Solo si `PORT` en `.env` no es 3000 |
| `runId` | (vacío) | Sufijo único para no repetir username/email/nickname/title | No, lo completa un script |
| `adminEmail` | (vacío) | Email del admin de esta corrida | No, lo completa un script |
| `adminPassword` | `Admin1234` | Password del admin | Opcional (mínimo 8 caracteres) |
| `userEmail` | (vacío) | Email del user de esta corrida | No, lo completa un script |
| `userPassword` | `User1234` | Password del user | Opcional (mínimo 8 caracteres) |
| `songId` | (vacío) | `_id` de la última canción creada | No, lo completa un script |
| `ownerId` | `PEGAR_AQUI_EL_ID_DE_UN_USUARIO` | Solo referencia para armar la playlist de prueba en mongosh | Opcional |

> **Tip:** después de cambiar una variable, guardar con **Ctrl+S**. Postman usa el **Current value**; si se edita solo el *Initial value*, puede seguir usando el valor viejo.

#### Los scripts que vienen en la colección

Hay que conocerlos para no "romper" las pruebas sin querer. Se ven en cada request, pestaña **Scripts** (en versiones viejas de Postman: **Pre-request Script** y **Tests**):

| Request | Script | Qué hace |
|---------|--------|----------|
| Register (administrator) | **Pre-request** | Genera `runId` con los últimos 8 dígitos de `Date.now()` y arma `adminEmail` = `admin<runId>@mail.com` y `userEmail` = `user<runId>@mail.com` |
| Crear canción | **Post-response** | Guarda `data._id` de la respuesta en `songId` |
| Todas | **Post-response** | `pm.test("Status XXX")`: verifica el código esperado (resultado en la pestaña **Test Results**) |

**Consecuencia importante:** `runId` y los emails **solo se generan al ejecutar "Register (administrator)"**. Si se abre Postman y se ejecuta primero "Register (user)" o un Login, las variables están vacías y la API responde **400** (email inválido). **Siempre empezar por Register (administrator).**

#### Verificar las cookies

Las cookies `httpOnly` **no se ven** en el body ni en los headers de la request, sino en:

- La pestaña **Cookies** de la respuesta (debajo del body, junto a *Headers*).
- El enlace **Cookies** debajo del botón **Send** → dominio `localhost` → cookie `token`.

Desde ese mismo panel se puede **borrar** la cookie a mano para simular "sin sesión".

#### Antes de empezar

- [ ] `npm run dev` corriendo, con `MySQL conectado` y `MongoDB conectado` en la consola.
- [ ] Todos los TODOs de los Pasos 2 a 6 resueltos.

---

### 8.3 – Probar cada endpoint

Para cada request: **qué hace**, **qué se envía**, **qué se espera**, **qué modificar para probar los errores** y **dónde buscar si falla**. Conviene **duplicar** la request (clic derecho → **Duplicate**) para los casos de error, así la original queda intacta.

---

#### Auth 1 – Register (administrator)

`POST {{baseUrl}}/api/auth/register` · Body → raw → JSON:

```json
{
  "username": "adm{{runId}}",
  "email": "{{adminEmail}}",
  "password": "{{adminPassword}}",
  "role": "administrator",
  "profile": {
    "nickname": "adm{{runId}}",
    "first_name": "Ada",
    "last_name": "Lovelace",
    "phone": "3704123456"
  }
}
```

**Respuesta esperada – 201:**

```json
{
  "message": "Usuario registrado correctamente",
  "data": {
    "id": 1,
    "username": "adm12345678",
    "email": "admin12345678@mail.com",
    "role": "administrator",
    "profile": { "id": 1, "user_id": 1, "nickname": "adm12345678", "first_name": "Ada", ... },
    ...
  }
}
```

**Qué confirmar:**
- `data` **no** trae `password` (el controlador la quita con destructuring).
- `data.profile` existe y su `user_id` coincide con `data.id` → la relación 1:1 funciona.
- En phpMyAdmin, tabla `users` → **Examinar** (o `SELECT password FROM users;` en la pestaña **SQL**) → empieza con `$2b$10$` → el hash funciona.

**Casos de error (duplicar y modificar el body):**

| Modificación | Esperado | Qué valida |
|--------------|----------|------------|
| Enviar el mismo request dos veces **sin** volver a ejecutar el pre-request (desactivarlo o copiar los valores fijos) | 400 "El username ya está en uso" / "El email ya está en uso" / "El nickname ya está en uso" | `custom` de unicidad |
| `"username": "ab"` | 400 "entre 3 y 20 caracteres" | `isLength` |
| `"username": "ana_perez"` | 400 "solo puede contener letras y números" | `isAlphanumeric` (el `_` no es alfanumérico) |
| `"email": "noesunmail"` | 400 "El email no es válido" | `isEmail` |
| `"password": "1234"` | 400 "al menos 8 caracteres" | `isLength({ min: 8 })` |
| `"role": "superadmin"` | 400 "El role debe ser user o administrator" | `isIn` |
| Quitar todo el objeto `profile` | 400 en `profile.nickname`, `first_name`, `last_name` | reglas de profile |
| `"phone": "370-412"` | 400 "solo puede contener números" | `isNumeric` |

> **Tip:** al ejecutar "Register (administrator)" **cada vez** se genera un `runId` nuevo, así que nunca se repite. Para probar la unicidad hay que reenviar valores **fijos**: por ejemplo, copiar del body de la respuesta anterior el `username` y el `email` reales, y pegarlos en la request duplicada.

**Si falla:**

| Síntoma | Dónde mirar |
|---------|-------------|
| 500 con `ReferenceError: hashedPassword is not defined` en la consola | `auth.controller.js` → TODO 1 de `register` |
| 500 con `SequelizeEagerLoadingError` | `profile.model.js` → TODO 2 (alias `profile`) |
| 500 con `SequelizeUniqueConstraintError` | `auth.validation.js` → falta `custom` o `paranoid: false` |
| 201 con usernames inválidos (`"ab"`) | `auth.validation.js` → el `body("username")` sigue sin reglas |

> **Regla general:** ante un 500, **mirar la terminal donde corre `npm run dev`**. Los controladores hacen `console.error(error)`; ahí está el error real. Postman solo muestra "Error interno del servidor".

---

#### Auth 2 – Register (user)

Mismo endpoint, **sin** `role` en el body.

**Esperado – 201** con `data.role: "user"`. Confirma el `defaultValue: "user"` de `UserModel`.

---

#### Auth 3 – Login (user)

`POST {{baseUrl}}/api/auth/login`

```json
{ "email": "{{userEmail}}", "password": "{{userPassword}}" }
```

**Esperado – 200** `{ "message": "Login exitoso", "data": null }` **y** la cookie `token` en la pestaña **Cookies** de la respuesta, con `HttpOnly` marcado.

**Ver qué lleva el token:** copiar el valor de la cookie y pegarlo en [jwt.io](https://jwt.io). En el *payload* debe aparecer:

```json
{ "id": 2, "role": "user", "iat": ..., "exp": ... }
```

Si falta `role`, el `adminMiddleware` va a rechazar a todos. `exp - iat = 3600` (1 hora, definido en `jwt.helper.js`).

**Casos de error:**

| Modificación | Esperado | Qué valida |
|--------------|----------|------------|
| `"password": "otraClave123"` | 401 "Credenciales inválidas" | `comparePassword` |
| `"email": "noexiste@mail.com"` | 401 "Credenciales inválidas" | `findOne` sin resultado |
| `"email": "malformado"` | 400 | `loginValidation` |
| `"password": ""` | 400 "La password es obligatoria" | `loginValidation` |

> **Por qué el mismo mensaje para email inexistente y password incorrecta:** si la API dijera "el email no existe", un atacante podría averiguar qué emails están registrados (enumeración de usuarios).

**Si falla:**

| Síntoma | Dónde mirar |
|---------|-------------|
| 500 `isMatch is not defined` | `login` → TODO 2 |
| 401 siempre, aunque la password sea correcta | ¿Se registró con la password hasheada? ¿Están invertidos los argumentos de `comparePassword`? |
| 200 pero no aparece la cookie | `login` → TODO 4 (`res.cookie`) |

---

#### Auth 4 – Login (admin)

Igual que el anterior con `{{adminEmail}}` / `{{adminPassword}}`. **Esperado – 200.** La cookie `token` ahora es la del admin (reemplazó a la del user). En jwt.io, `role: "administrator"`.

---

#### Auth 5 – Logout

`POST {{baseUrl}}/api/auth/logout` · sin body.

**Esperado – 204** sin cuerpo, y la cookie `token` desaparece del panel **Cookies**.

**Casos de error:**

| Modificación | Esperado | Qué valida |
|--------------|----------|------------|
| Ejecutar Logout dos veces seguidas | La segunda da 401 "No autorizado" | `authMiddleware` (ya no hay cookie) |
| Editar la cookie en el panel **Cookies** y cambiar un carácter del token | 401 "Token inválido" | `verifyToken` detecta la firma alterada |

**Si falla:** 204 pero la cookie sigue → `logout` → TODO 1 (el nombre en `clearCookie` debe ser exactamente `"token"`).

---

#### Songs 1 – Login (admin)

Es el mismo login de la carpeta Auth. Está repetido porque la carpeta Auth termina con **Logout**: para Songs hace falta volver a tener sesión, y de admin.

---

#### Songs 2 – Crear canción (administrator)

`POST {{baseUrl}}/api/songs`

```json
{ "title": "Canción {{runId}}", "artist": "Artista Uno" }
```

**Esperado – 201** con `data._id`, `title`, `artist`, `createdAt`, `updatedAt`. El script guarda `data._id` en `{{songId}}` (verificarlo en la pestaña **Variables** de la colección).

**Casos de error:**

| Modificación | Esperado | Qué valida |
|--------------|----------|------------|
| Enviar la misma request dos veces (mismo `runId`) | La segunda da 400 "Ya existe una canción con ese título" | `custom` de unicidad |
| `"title": "A"` | 400 "entre 2 y 100 caracteres" | `isLength` |
| `"title": ""` | 400 "El título es obligatorio" (y **solo** ese mensaje) | `notEmpty` + `bail()` |
| `"artist": "X"` | 400 "entre 2 y 50 caracteres" | `isLength` |
| Agregar `"genre": "rock"` al body | 201, pero la respuesta **no** trae `genre` | `matchedData` descarta lo que no se validó |
| Hacer **Login (user)** y reenviar | **403** "Acceso denegado" | `adminMiddleware` |
| Borrar la cookie (o hacer Logout) y reenviar | **401** "No autorizado" | `authMiddleware` |
| Logout + body inválido (`"title": "A"`) | **401**, no 400 | Orden de los middlewares (ver 8.1) |

> **Tip:** después de probar con Login (user), volver a ejecutar **Login (admin)** antes de seguir, o las siguientes requests darán 403.

**Si falla:**

| Síntoma | Dónde mirar |
|---------|-------------|
| 403 siendo admin | Payload del JWT sin `role` (TODO 3 de `login`), o el usuario no se registró con `"role": "administrator"` |
| 500 `E11000 duplicate key` | Falta la validación de unicidad de `title` en `song.validation.js` |

---

#### Songs 3 – Listar canciones

`GET {{baseUrl}}/api/songs` · sin body · requiere sesión (cualquier role).

**Esperado – 200:**

```json
{
  "message": "Canciones obtenidas correctamente",
  "data": [
    {
      "_id": "6745...",
      "title": "Canción 12345678",
      "artist": "Artista Uno",
      "createdAt": "...",
      "updatedAt": "...",
      "playlists": [],
      "id": "6745..."
    }
  ]
}
```

**Qué confirmar:**
- Existe la clave `playlists` en cada canción. Si la canción no está en ninguna playlist, es `[]`, pero **tiene que aparecer**.
- Aparece también `id` (string, igual a `_id`): es un virtual que Mongoose agrega cuando `toJSON` tiene `virtuals: true`. Es una buena señal de que la configuración está aplicada.
- Para ver `playlists` con datos, cargar la playlist de prueba del **Paso 7** usando el `songId` de esta corrida y volver a listar:

  ```json
  "playlists": [
    { "_id": "6745...", "name": "Mi playlist", "visibility": "public", "songs": [...] }
  ]
  ```

  > Mongoose puede incluir también `songs` dentro de cada playlist poblada: lo necesita para saber a qué canción pertenece cada una. No es un error.

**Casos de error:**

| Modificación | Esperado |
|--------------|----------|
| Sin cookie | 401 |
| Con Login (user) | **200** (esta ruta no tiene `adminMiddleware`) |

**Si falla:**

| Síntoma | Dónde mirar |
|---------|-------------|
| `data` es `undefined` / no aparece | `getAll` → TODO 1 sin resolver (`songs` quedó sin asignar) |
| No aparece la clave `playlists` | `song.model.js` → falta `toJSON: { virtuals: true }` |
| `playlists` siempre `[]` aunque hay playlist cargada | Ids guardados como string en mongosh, `foreignField` mal escrito, o la playlist apunta a otra canción |
| 500 `Cannot populate path 'playlists'` | El virtual no está definido, o se definió **después** de `model()` |

---

#### Songs 4 – Eliminar canción (administrator)

`DELETE {{baseUrl}}/api/songs/{{songId}}` · sin body.

**Esperado – 200** "Canción eliminada correctamente".

**Casos de error (editar la URL):**

| Modificación | Esperado | Qué valida |
|--------------|----------|------------|
| Ejecutar dos veces seguidas | La segunda da **404** | `findByIdAndDelete` devuelve `null` |
| `/api/songs/123` | **400** "El ID de la canción no es válido" | `isMongoId` |
| `/api/songs/000000000000000000000000` (24 ceros) | **404** | Formato válido pero inexistente |
| Con Login (user) | **403** | `adminMiddleware` |
| Sin cookie | **401** | `authMiddleware` |

> **Tip:** la diferencia entre 400 y 404 es conceptual: **400** = "lo que enviaste está mal formado"; **404** = "está bien formado, pero no existe".

**Si falla:**

| Síntoma | Dónde mirar |
|---------|-------------|
| 404 con un id que sí existe | `remove` → TODO 2 sin resolver (`song` queda en `null`) |
| 500 `CastError` con `/123` | Falta `isMongoId` en `songIdValidation` |
| 200 pero la playlist sigue teniendo el id | La cascada (ver 8.4) |

---

#### Ejecutar todo de una vez (Collection Runner)

1. Clic derecho sobre la colección → **Run collection** (o botón **Run** en la vista de la colección).
2. Dejar todas las requests tildadas y en el orden original.
3. **Run**. Cada request muestra sus tests (`Status 201`, `Status 200`...).
4. Resultado esperado: **todos en verde**. Si una falla, las siguientes que dependen de ella también pueden fallar (por ejemplo, si falla el login, Songs da 401 en cadena). **Arreglar siempre el primer fallo de la lista.**

> Si en el Runner las rutas protegidas dan 401 pero ejecutándolas a mano funcionan, revisar en **Cookies → Manage cookies** que `localhost` no esté bloqueado, y que el Runner no tenga deshabilitado el uso de cookies en su configuración.

---

### 8.4 – Pruebas integrales

#### Cascada de punta a punta

1. **Login (admin)** → **Crear canción** → copiar `songId` (pestaña Variables de la colección).
2. En mongosh, cargar usuario y playlist (Paso 7) usando ese id: `songs: [ObjectId("<songId>")]`.
3. **Listar canciones** → la canción muestra `playlists: [{ name: "Mi playlist", ... }]`.
4. En mongosh, confirmar el estado previo:

   ```js
   db.playlists.findOne({ name: "Mi playlist" }).songs   // contiene el id
   ```

5. **Eliminar canción** → 200.
6. En mongosh:

   ```js
   db.songs.findOne({ _id: ObjectId("<songId>") })        // null
   db.playlists.findOne({ name: "Mi playlist" }).songs   // ya NO contiene el id
   ```

Si el paso 6 muestra que la canción se borró pero el id sigue en `songs`, la eliminación funciona pero la **cascada no**: revisar el TODO 2 de `remove` (comparación sin `.toString()`, o la búsqueda de playlists).

> Para repetir la prueba, la playlist ya existe y `name` es `unique`: modificarla con `db.playlists.updateOne({ name: "Mi playlist" }, { $push: { songs: ObjectId("<nuevoSongId>") } })` en lugar de insertarla de nuevo.

#### Eliminación lógica en MySQL (paranoid)

No hay endpoint de borrado de usuarios; se simula desde **phpMyAdmin**:

- **Opción A (visual):** tabla `users` → **Examinar** → **Editar** (lápiz) en la fila del usuario → en `deletedAt` elegir **NOW** en la columna *Función* → **Continuar**.
- **Opción B (SQL):** pestaña **SQL** de la base:

  ```sql
  UPDATE users SET deletedAt = NOW() WHERE email = 'el_email_del_user';
  ```

Luego, en Postman:

| Request | Esperado | Por qué |
|---------|----------|---------|
| Login con ese usuario | **401** | `findOne` normal **excluye** las filas con `deletedAt` (paranoid) |
| Register con ese mismo email | **400** "El email ya está en uso" | La validación usa `paranoid: false` y sí lo encuentra |

Si el Register da **500** en vez de 400, falta `paranoid: false` en el `custom` del email: la validación no ve al usuario "borrado", pero la base sí, y el `UNIQUE` rechaza el INSERT.

Para restaurarlo: editar la fila y tildar **Nulo** en `deletedAt`, o ejecutar `UPDATE users SET deletedAt = NULL WHERE email = '...';`

---

## Paso 9 – Checklist final y entrega

### Código

- [ ] Ningún archivo `// ! ARCHIVO BASE` fue modificado (comparar con el `.rar` original si hay dudas).
- [ ] Todos los TODOs resueltos; `grep -rn "TODO" src` solo muestra comentarios con código debajo.
- [ ] `npm run dev` arranca sin errores y muestra `MySQL conectado` y `MongoDB conectado`.
- [ ] Todos los controladores conservan su `try-catch`.
- [ ] Solo `import` / `export` (nada de `require`).
- [ ] Todos los requests de la colección Postman responden con el código esperado.

### Merge final de develop hacia main

Se hace **una sola vez**, al terminar todo y con las pruebas de Postman en verde.

**1. Dejar develop limpio y subido**

```bash
git status
```

Debe decir `On branch develop` y `nothing to commit, working tree clean`. Si hay cambios pendientes, hacer el último commit. Después:

```bash
git push
git log --oneline
```

`git log --oneline` muestra un commit por línea: contar que haya **al menos 8**. Salir con la tecla **q** si la lista no entra en pantalla.

**2. Cambiar a main**

```bash
git checkout main
```

Ahora los archivos del editor muestran el estado de main, es decir, **el proyecto base sin resolver**. Es normal: el trabajo sigue en develop y llega en el paso siguiente.

**3. Traer develop a main**

```bash
git merge develop
```

Como en main no se hizo ningún commit desde que se creó develop, Git hace un **fast-forward**: simplemente "adelanta" main hasta el último commit de develop. La terminal muestra `Fast-forward` y la lista de archivos modificados. **No hay conflictos posibles** si se respetó la regla de trabajar solo en develop.

> Si se abre un editor pidiendo un mensaje de merge (pasa cuando main tiene commits propios), guardar y cerrar: en el editor `vim`, escribir `:wq` y presionar **Enter**.

> Si aparece `CONFLICT`, se commitearon cambios en main durante el desarrollo. Abrir los archivos marcados, quedarse con la versión correcta (VS Code ofrece **Accept Incoming Change** = la de develop), y luego `git add .` y `git commit`.

**4. Subir main a GitHub**

```bash
git push
```

(Si es el primer push de main desde esta PC: `git push -u origin main`.)

**5. Verificar en GitHub**

1. Abrir el repositorio. En el selector de ramas (arriba a la izquierda) elegir **main**.
2. Entrar a `src/controllers/auth.controller.js` y confirmar que tiene el código resuelto, no solo los TODO.
3. En **Commits** (o en la cantidad de commits junto al selector de ramas), comprobar que main muestra los **8 o más** commits.
4. Confirmar que **no** aparecen `.env` ni `node_modules/`.

**6. Volver a develop (opcional)**

```bash
git checkout develop
```

Así, si hay que corregir algo después, se hace en develop y se repite el merge (pasos 1 a 4).

#### Alternativa: merge con Pull Request desde GitHub

1. En el repositorio: **Pull requests → New pull request**.
2. **base:** `main` ← **compare:** `develop`.
3. Debe decir *Able to merge*. **Create pull request** → **Merge pull request** → **Confirm merge**.
4. En la PC, para tener main actualizado: `git checkout main` y `git pull`.

Ambos caminos dejan el mismo resultado en main. El de la terminal es el que se practica en clase; el Pull Request deja el merge visible en GitHub.

### Checklist de entrega

- [ ] Repositorio **privado** con nombre `integrador-tlp2-apellido-nombre`.
- [ ] Colaboradores de la cátedra agregados (Settings → Collaborators).
- [ ] Al menos **8 commits** con mensajes descriptivos.
- [ ] Ramas `main` y `develop` existen en GitHub.
- [ ] Merge de develop hacia main hecho y **subido** (`git push` en main).
- [ ] Incluye `.env.example`; **no** incluye `.env` ni `node_modules`.
- [ ] El código final se ve en GitHub **en la rama main**.
- [ ] Enlace entregado en Google Classroom antes del horario límite.

---

## Errores frecuentes

| Síntoma | Causa probable | Solución |
|---------|----------------|----------|
| `ReferenceError: hashedPassword is not defined` (o `isMatch`, `token`) | TODO del controlador sin resolver o con otro nombre de variable | Declarar la variable con **ese** nombre exacto |
| `SequelizeEagerLoadingError: Profile is associated to User using an alias...` | Alias distinto de `"profile"` o asociación no definida | Revisar `hasOne(..., { as: "profile" })` |
| Register responde 500 con `SequelizeUniqueConstraintError` | Falta la validación de unicidad o falta `paranoid: false` | Paso 4.1 |
| Columnas `UserId`, `SongId` duplicadas en las tablas | Asociación sin `foreignKey` / `otherKey` | Indicar las claves en ambos sentidos |
| Las tablas no cambian después de corregir un modelo | `sync()` sin `alter` **no modifica** tablas existentes | En phpMyAdmin: base `integrador_playlists` → **Estructura** → **Marcar todos** → *Para los elementos que están marcados:* **Eliminar** → confirmar. Reiniciar el servidor para que se creen de nuevo |
| `GET /api/songs` no muestra `playlists` | Falta `toJSON: { virtuals: true }` o el virtual se definió después de `model()` | Paso 3.2 |
| `playlists` aparece siempre vacío | Los ids en Mongo se guardaron como string, o `foreignField` mal escrito | Paso 7 (usar `ObjectId(...)`) |
| `POST /api/songs` siempre 403 | El JWT no lleva `role`, o el usuario se registró sin `"role": "administrator"` | Paso 5 TODO 3 |
| Siempre 401 en rutas protegidas | La cookie no se llama `token`, o se hizo logout | Paso 5 TODO 4 |
| La cascada no quita la canción | Comparación de `ObjectId` sin `.toString()` | Paso 6 |
| `SequelizeConnectionRefusedError` / `ECONNREFUSED 127.0.0.1:3306` | MySQL no está iniciado en XAMPP | XAMPP Control Panel → **Start** en MySQL |
| `Access denied for user 'root'@'localhost'` | `DB_PASSWORD` no coincide con la de XAMPP | Por defecto XAMPP usa `root` **sin** contraseña: dejar `DB_PASSWORD=` vacío |
| `Unknown database 'integrador_playlists'` | La base no se creó o `DB_NAME` tiene otro nombre | Crearla en phpMyAdmin (Paso 0) con el mismo nombre que `DB_NAME` |
| `MongooseServerSelectionError` / `ECONNREFUSED ::1:27017` | Mongo apagado o `localhost` resolviendo a IPv6 | Usar `127.0.0.1` en `MONGODB_URI` |
| `SyntaxError` al arrancar en un archivo de validación | Coma faltante o sobrante entre cadenas `body(...)` | Revisar el array |
