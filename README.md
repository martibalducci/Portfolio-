# Portfolio — Martiniano Balducci

Portfolio profesional one-page. Deployado en GitHub Pages.

**URL:** https://martibalducci.github.io/portfolio/

## Setup rápido

### 1. Reemplazar la foto de perfil
Copiá tu foto como `foto.jpg` en la raíz del repositorio. Debe ser cuadrada (mínimo 400×400px). Si no existe, el sitio muestra un fallback elegante con las iniciales "MB".

```bash
cp tu-foto.jpg foto.jpg
```

### 2. Configurar Formspree (formulario de contacto)
1. Creá una cuenta en [formspree.io](https://formspree.io)
2. Creá un nuevo formulario y copiá el ID (ej: `xpzgkwjr`)
3. En `index.html`, buscá esta línea y reemplazá `PLACEHOLDER`:
   ```html
   <form action="https://formspree.io/f/PLACEHOLDER" method="POST">
   ```
   Por:
   ```html
   <form action="https://formspree.io/f/xpzgkwjr" method="POST">
   ```

### 3. Activar GitHub Pages
1. Ir a **Settings → Pages**
2. En "Source": seleccionar **Deploy from a branch**
3. Branch: **main**, carpeta: **/ (root)**
4. Guardar — en ~60 segundos el sitio estará en `https://martibalducci.github.io/portfolio/`

## Agregar proyectos
En `index.html`, dentro de `.projects-grid`, copiá el bloque de una `.project-card` existente y modificá el contenido.

## Archivos
```
portfolio/
├── index.html      # Estructura y contenido
├── style.css       # Estilos y diseño
├── script.js       # Navbar, scroll, animaciones
├── foto.jpg        # Tu foto de perfil
└── README.md       # Este archivo
```
