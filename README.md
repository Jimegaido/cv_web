# CV Web — Jimena Gaido

Sitio web minimalista para GitHub Pages con paleta **celeste #A8D8EA + verde pastel #B8E0D2 + arena cálida #F2E8D5** sobre base off-white.

## Vista previa
Abre `index.html` directamente en el navegador o sirve localmente:

```bash
cd cv-web
python -m http.server 8000
# -> http://localhost:8000
```

## Publicar en GitHub Pages (3 pasos)

### Opción A — Repositorio nuevo `username.github.io`
1. Crea un repositorio llamado `TU_USUARIO.github.io` en GitHub
2. Sube los archivos:
   ```bash
   git init
   git add index.html README.md
   git commit -m "feat: cv web minimalista"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/TU_USUARIO.github.io.git
   git push -u origin main
   ```
3. Ve a **Settings → Pages → Source: Deploy from branch → main / root** → tu web estará en `https://TU_USUARIO.github.io`

### Opción B — Repositorio existente `cv` o `portfolio`
1. Crea un repo `cv` o `portfolio`
2. Sube `index.html` a la rama `main` (en la raíz o en `/docs`)
3. En **Settings → Pages** selecciona `main` y carpeta `/root` (o `/docs`) → tu web quedará en `https://TU_USUARIO.github.io/cv`

> El sitio es **100% estático** (solo HTML/CSS/JS), no necesita Jekyll. Si GitHub te da error de Jekyll, añade un archivo vacío `.nojekyll` en la raíz.

## Personalización rápida

- **Colores**: edita las variables CSS en `:root` al inicio de `index.html`:
  ```css
  --celeste:#A8D8EA;
  --verde:#B8E0D2;
  --arena:#F2E8D5;
  ```
- **Foto**: reemplaza el bloque `.avatar-circle` por:
  ```html
  <img src="assets/foto.jpg" alt="Jimena Gaido" style="width:100%;height:100%;object-fit:cover;border-radius:50%">
  ```
  y pon tu foto en `assets/foto.jpg` (cuadrada, 600x600px).

- **CV en PDF**: pon tu PDF en `assets/CV_Jimena_Gaido.pdf` y descomenta / añade el botón:
  ```html
  <a href="assets/CV_Jimena_Gaido.pdf" download class="btn btn-ghost btn-small">Descargar CV</a>
  ```

- **Idioma por defecto**: cambia `let currentLang = 'es'` a `'en'` en el `<script>` final si quieres inglés por defecto.

- **Dominio propio**: añade un archivo `CNAME` con tu dominio (ej: `jimenagaido.com`) y configúralo en tu DNS.

## Estructura
```
cv-web/
├─ index.html   # todo el sitio (single-file, fácil de desplegar)
├─ assets/      # pon aquí foto.jpg y CV.pdf
└─ README.md
```

## Créditos
Diseño minimalista inspirado en estética escandinava / lab-clean. Tipografías: DM Sans + Instrument Serif (Google Fonts). Paleta pensada para transmitir calma, ciencia y calidez.
