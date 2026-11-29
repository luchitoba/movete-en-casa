# Movete en casa: cómo subirla a GitHub Pages

## 1. Crear el repositorio
1. Entrá a github.com con tu usuario **luchitoba**.
2. Tocá **New repository** y ponele de nombre `movete-en-casa`.
3. Dejalo en **Public** y tocá **Create repository**.

## 2. Subir los archivos
1. En el repo nuevo, tocá **uploading an existing file** (o **Add file → Upload files**).
2. Arrastrá **todos** los archivos de esta carpeta, sueltos (no la carpeta ni el ZIP):
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` (este LEEME es opcional).
3. Tocá **Commit changes**.

## 3. Activar GitHub Pages
1. En el repo: **Settings → Pages**.
2. En **Source** elegí **Deploy from a branch**, rama **main**, carpeta **/ (root)**, y **Save**.
3. En uno o dos minutos queda en: **https://luchitoba.github.io/movete-en-casa/**

## 4. Instalarla en el celular
1. Abrí ese link en **Chrome**.
2. Tocá el botón **Instalar la app en el celular** (o menú ⋮ → **Instalar app** / **Agregar a pantalla principal**).
3. Queda con su ícono y funciona sin internet.

## 5. Pasar tu progreso desde la versión de Claude
1. En la versión de Claude: **Respaldo de tu progreso → Copiar respaldo** (o Descargar archivo).
2. En la app nueva: **Importar pegando el texto** (o Importar archivo) y confirmá.

## Para actualizarla más adelante
Subí el `index.html` nuevo y, en `sw.js`, cambiá `movete-v1` por `movete-v2` (y así). La próxima vez que la abras con internet toma la versión nueva.

## Usarla en el celular y la tablet con el mismo progreso
1. En github.com: tu foto → **Settings** → **Developer settings** → **Personal access tokens → Tokens (classic)** → **Generate new token (classic)**.
2. Note: "Movete en casa". Expiration: "No expiration". Tildá **solo "gist"**. Tocá **Generate token**.
3. Copiá el código (empieza con `ghp_`) y guardalo en una nota: GitHub lo muestra una sola vez.
4. En la app, sección **Celular y tablet**: pegá el código y tocá **Conectar**. Hacé lo mismo en el otro dispositivo.
5. Listo: se sincroniza solo al abrir la app y cada vez que terminás una sesión, anotás agua o cambiás el peso. Si no hay internet, se sincroniza cuando vuelva.

Tu progreso queda en un gist **privado** de tu cuenta llamado "Movete en casa: progreso (no borrar)".
