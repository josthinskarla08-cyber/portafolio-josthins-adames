# Portafolio Profesional - Josthins Adames

Portafolio web profesional, estático y responsive para presentar el perfil académico, técnico y laboral de Josthins Adames. Está construido con HTML, CSS y JavaScript puro, sin dependencias ni proceso de compilación.

## Vista local

Abre el archivo `index.html` directamente en el navegador.

También puedes probarlo con un servidor local:

```bash
npx serve .
```

## Estructura

```text
.
├── assets/
│   ├── frias-racing-app-mockup.jpg
│   ├── frias-racing-process.jpg
│   └── ja-monogram.svg
├── cv/
│   └── Josthins_Adames_CV.pdf
├── .gitignore
├── .nojekyll
├── index.html
├── netlify.toml
├── README.md
├── robots.txt
├── script.js
├── styles.css
└── vercel.json
```

## Características

- Página principal en `index.html`.
- Diseño responsive para celular, tablet y PC.
- SEO básico con metadatos Open Graph y Twitter Card.
- Imágenes optimizadas en formato JPG.
- CV descargable en PDF.
- Formulario de contacto mediante correo.
- Configuración lista para Vercel, Netlify y GitHub Pages.

## Comandos exactos para subir a GitHub

Reemplaza `TU_USUARIO` y `portafolio-josthins-adames` si usarás otro nombre de repositorio.

```bash
cd "C:\Users\user\OneDrive\Desktop\Apps\JOSTHINS ADAMES - PERFIL PROFESIONAL\02_PROYECTOS\Portafolio Profesional - Josthins Adames\01_Codigo_Web"
git init
git branch -M main
git add .
git commit -m "Publicar portafolio profesional"
git remote add origin https://github.com/TU_USUARIO/portafolio-josthins-adames.git
git push -u origin main
```

Si el repositorio ya existe localmente y solo quieres subir cambios:

```bash
git add .
git commit -m "Actualizar portafolio profesional"
git push
```

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub.
2. Sube el proyecto con los comandos anteriores.
3. Entra al repositorio en GitHub.
4. Abre `Settings`.
5. Entra en `Pages`.
6. En `Source`, selecciona `Deploy from a branch`.
7. En `Branch`, selecciona `main` y carpeta `/root`.
8. Guarda los cambios.
9. Espera a que GitHub genere la URL pública.

## Publicar en Vercel

1. Entra en [vercel.com](https://vercel.com/).
2. Inicia sesión con GitHub.
3. Haz clic en `Add New...` y luego `Project`.
4. Importa el repositorio del portafolio.
5. En `Framework Preset`, selecciona `Other`.
6. Deja `Build Command` vacío.
7. Usa `.` como directorio de salida si Vercel lo solicita.
8. Haz clic en `Deploy`.
9. Copia la URL pública final para usarla en LinkedIn y en tu CV.

## Publicar en Netlify

1. Entra en [netlify.com](https://www.netlify.com/).
2. Inicia sesión con GitHub.
3. Haz clic en `Add new site` y luego `Import an existing project`.
4. Selecciona GitHub y el repositorio del portafolio.
5. Deja `Build command` vacío.
6. En `Publish directory`, escribe `.`.
7. Haz clic en `Deploy site`.
8. Copia la URL pública final para compartirla.

## Enlaces configurados

- Perfil GitHub: <https://github.com/josthinskarla08-cyber>
- Proyecto Frias Racing Industry: <https://github.com/josthinskarla08-cyber/frias-racing-industry>
- Correo: `josthinskarla08@gmail.com`
- WhatsApp: <https://wa.me/18293662113>

## Nota para publicación final

Cuando tengas la URL definitiva del sitio, puedes agregarla como `og:url` en `index.html` para mejorar la vista previa al compartir el enlace en redes profesionales.
