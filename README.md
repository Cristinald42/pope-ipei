# Portafolio personal de Cristina Lorente Díaz

Página web estática de una sola página, creada con HTML, CSS y JavaScript, sin
dependencias externas ni proceso de compilación. Está pensada para publicarse en
GitHub Pages y abrirse directamente en cualquier navegador.

- **Web publicada:** <https://cristinald42.github.io/pope-ipei/>
- **Repositorio:** <https://github.com/Cristinald42/pope-ipei>

## Contenido

- `index.html` — estructura y textos del portafolio.
- `styles.css` — estilos, diseño responsive y versión para imprimir.
- `script.js` — menú móvil, animaciones de entrada y enlace activo del menú.
- `.nojekyll` — evita que GitHub Pages procese los archivos con Jekyll.

## Ver la web en local

Haz doble clic en `index.html`. Se abrirá en el navegador con todos los estilos y
el JavaScript funcionando, sin necesidad de instalar nada.

## Publicarla en GitHub Pages

> El repositorio ya está creado y la web publicada. Esta sección queda como
> referencia por si necesitas recrearlo o moverlo a otra cuenta.

### 1. Crear el repositorio

Entra en <https://github.com/new> y crea un repositorio público con el nombre que
prefieras. Por ejemplo:

- `portfolio` → la web quedará en `https://cristinald42.github.io/portfolio/`
- `cristinald42.github.io` → la web quedará en `https://cristinald42.github.io/`

### 2. Subir los archivos

**Opción A — desde la web de GitHub (la más sencilla):**

1. Abre el repositorio recién creado.
2. Pulsa **Add file → Upload files**.
3. Arrastra `index.html`, `styles.css`, `script.js` y `README.md`. El archivo
   `.nojekyll` es opcional: si tu sistema no muestra archivos ocultos, puedes
   omitirlo sin problema.
4. Pulsa **Commit changes**.

**Opción B — desde la terminal (Git):**

```bash
cd portfolio
git init
git add .
git commit -m "Portafolio personal"
git branch -M main
git remote add origin https://github.com/cristinald42/TU-REPOSITORIO.git
git push -u origin main
```

### 3. Activar GitHub Pages

1. En el repositorio, entra en **Settings → Pages**.
2. En **Build and deployment**, elige **Deploy from a branch**.
3. Selecciona la rama `main` y la carpeta `/ (root)`.
4. Pulsa **Save** y espera un par de minutos.

La dirección aparecerá en esa misma pantalla. A partir de ahí puedes abrirla
desde cualquier dispositivo y compartirla.

## Cómo actualizar los textos

Todo el contenido está en `index.html`, organizado por secciones con comentarios
(`<!-- ============ ... ============ -->`):

- Portada
- Sobre mí
- Formación
- Experiencia
- Habilidades
- Proyectos
- Logros
- Contacto

Para cambiar colores, tipografías o tamaños, edita las variables del principio de
`styles.css` (bloque `:root`).

## Notas

- Los archivos deben conservar exactamente los nombres en minúsculas
  (`index.html`, no `Index.html`): GitHub Pages distingue mayúsculas y minúsculas.
- Si quieres añadir tu CV en PDF, guárdalo en esta carpeta (por ejemplo
  `cv.pdf`) y enlázalo desde la portada con
  `<a class="btn btn-ghost" href="cv.pdf">Descargar CV</a>`.
- No se ha incluido ninguna foto ni dato sensible más allá del correo de contacto
  y el perfil público de GitHub.
