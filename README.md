# 🚀 CV Jeremy Pedraza - Sitio Web Estático

## 📋 Tabla de Contenidos

- [Descripción](#descripción)
- [Características](#características)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Instalación Rápida](#instalación-rápida)
- [Configuración NGINX](#configuración-nginx)
- [Personalización](#personalización)
- [Despliegue en Producción](#despliegue-en-producción)

---

## 📝 Descripción

Sitio web profesional de CV/Portafolio desarrollado con HTML5, CSS3 y JavaScript vanilla.
Diseñado con la plantilla **Fasto** y optimizado para SEO y rendimiento.

**Tecnologías:**

- HTML5 semántico
- CSS3 (Plantilla Fasto + Custom styles)
- JavaScript ES6+ (Vanilla)
- Font Awesome 6.x
- NGINX

---

## ✨ Características

### Diseño y UX

- ✅ Diseño responsive (mobile-first)
- ✅ Animaciones suaves al hacer scroll
- ✅ Efectos parallax en hero section
- ✅ Navegación sticky con indicador activo
- ✅ Botón scroll-to-top animado
- ✅ Loading screen inicial

### Funcionalidades

- ✅ Smooth scrolling entre secciones
- ✅ Observador de intersección (Intersection Observer)
- ✅ Animaciones escalonadas en tarjetas
- ✅ Hover effects en skills y botones
- ✅ Easter egg (Konami Code) 🎮
- ✅ Console logs personalizados

### Optimización

- ✅ Lazy loading de recursos
- ✅ Compresión GZIP
- ✅ Cache de archivos estáticos (30 días)
- ✅ Minificación lista para producción
- ✅ SEO optimizado

---

## 📁 Estructura del Proyecto

```
jeremy-cv/
├── index.html              # Página principal
├── js/
│   └── main.js            # JavaScript con animaciones
├── styles/                 # Carpeta Fasto (copiar manualmente)
│   ├── main.css           # CSS principal con FontAwesome
│   ├── css/
│   ├── icons/
│   ├── webfonts/
│   └── other/
├── nginx-jeremy-cv.conf   # Configuración NGINX
├── deploy.sh              # Script de despliegue automático
└── README.md              # Este archivo
```

---

## 🚀 Instalación Rápida

### Método 1: Script Automático (Linux/Git Bash)

```bash
# 1. Descargar archivos en una carpeta temporal
cd /tmp

# 2. Ejecutar script de despliegue
chmod +x deploy.sh
./deploy.sh

# 3. Copiar carpeta styles manualmente
cp -r /c/laragon/www/bid_frontend/src/styles /c/laragon/www/jeremy-cv/
```

### Método 2: Manual (Windows/Laragon)

```bash
# 1. Crear directorio del proyecto
mkdir -p /c/laragon/www/jeremy-cv/js

# 2. Copiar archivos
cp index.html /c/laragon/www/jeremy-cv/
cp main.js /c/laragon/www/jeremy-cv/js/

# 3. Copiar carpeta styles (IMPORTANTE)
cp -r /c/laragon/www/bid_frontend/src/styles /c/laragon/www/jeremy-cv/

# 4. Verificar estructura
ls -la /c/laragon/www/jeremy-cv/
```

---

## ⚙️ Configuración NGINX

### Opción A: Linux/Ubuntu

```bash
# 1. Copiar configuración
sudo cp nginx-jeremy-cv.conf /etc/nginx/sites-available/jeremy-cv

# 2. Crear enlace simbólico
sudo ln -s /etc/nginx/sites-available/jeremy-cv /etc/nginx/sites-enabled/

# 3. Editar server_name si es necesario
sudo nano /etc/nginx/sites-available/jeremy-cv

# 4. Verificar configuración
sudo nginx -t

# 5. Recargar NGINX
sudo systemctl reload nginx
```

### Opción B: Windows/Laragon

1. **Crear archivo de configuración:**

   - Ubicación: `C:\laragon\etc\nginx\sites-enabled\jeremy-cv.conf`

2. **Pegar esta configuración:**

```nginx
server {
    listen 80;
    server_name cv.jeremy.local jeremy-cv.test;

    root C:/laragon/www/jeremy-cv;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~* \.(css|js|jpg|jpeg|png|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    gzip on;
    gzip_types text/plain text/css text/xml application/javascript;
}
```

3. **Reiniciar Laragon:**

   - Menu Laragon → Stop All → Start All

4. **Agregar al archivo hosts:**
   - Archivo: `C:\Windows\System32\drivers\etc\hosts`
   - Agregar línea: `127.0.0.1    cv.jeremy.local`

---

## 🎨 Personalización

### Colores (CSS Variables)

Edita las variables en `index.html` (sección `<style>`):

```css
:root {
  --primary-color: #1a5490; /* Azul principal */
  --secondary-color: #2c3e50; /* Gris oscuro */
  --accent-color: #3498db; /* Azul claro */
  --text-color: #333; /* Texto principal */
  --light-bg: #f8f9fa; /* Fondo claro */
}
```

### Contenido

Todos los textos están en `index.html`. Busca y edita:

- **Hero Section:** `<section class="hero">`
- **Perfil:** `<section id="perfil">`
- **Experiencia:** `<section id="experiencia">`
- **Habilidades:** `<section id="habilidades">`
- **Educación:** `<section id="educacion">`

### Animaciones

Ajusta las animaciones en `js/main.js`:

```javascript
// Cambiar velocidad de scroll
window.scrollTo({
  top: offsetTop,
  behavior: "smooth",
  duration: 800, // Agregar esta línea
});

// Ajustar threshold del Intersection Observer
const observerOptions = {
  threshold: 0.1, // Cambiar este valor (0.0 - 1.0)
  rootMargin: "0px 0px -50px 0px",
};
```

---

## 📱 Responsive Breakpoints

El sitio se adapta automáticamente a diferentes tamaños de pantalla:

- **Desktop:** > 1200px
- **Tablet:** 768px - 1199px
- **Mobile:** < 768px

Para ajustar, edita los media queries en `index.html`:

```css
@media (max-width: 768px) {
  /* Estilos mobile */
}

@media (min-width: 769px) and (max-width: 1199px) {
  /* Estilos tablet */
}
```

---

## 🌐 Despliegue en Producción

### Preparación

1. **Minificar archivos:**

```bash
# HTML
html-minifier --collapse-whitespace --remove-comments index.html -o index.min.html

# JavaScript
uglifyjs js/main.js -o js/main.min.js -c -m

# CSS (si tienes archivos adicionales)
cleancss -o styles/custom.min.css styles/custom.css
```

2. **Optimizar imágenes:**

```bash
# Instalar imagemin
npm install -g imagemin-cli

# Optimizar
imagemin images/* --out-dir=images/optimized
```

### Hosting Options

#### 1. **Netlify** (Recomendado - Gratis)

```bash
# Instalar Netlify CLI
npm install -g netlify-cli

# Inicializar
netlify init

# Deploy
netlify deploy --prod
```

#### 2. **Vercel** (Gratis)

```bash
# Instalar Vercel CLI
npm install -g vercel

# Deploy
vercel --prod
```

#### 3. **GitHub Pages** (Gratis)

```bash
# 1. Crear repositorio en GitHub
# 2. Push del código
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/usuario/jeremy-cv.git
git push -u origin main

# 3. Habilitar GitHub Pages en Settings del repositorio
```

#### 4. **VPS/Servidor Propio**

```bash
# 1. Subir archivos via SFTP/SCP
scp -r jeremy-cv/* user@server:/var/www/jeremy-cv/

# 2. Configurar NGINX (usar nginx-jeremy-cv.conf)

# 3. Configurar SSL con Let's Encrypt
sudo certbot --nginx -d cv.tudominio.com
```

---

## 🔧 Comandos Útiles

### NGINX

```bash
# Verificar configuración
sudo nginx -t

# Recargar configuración
sudo systemctl reload nginx

# Reiniciar NGINX
sudo systemctl restart nginx

# Ver logs en tiempo real
sudo tail -f /var/log/nginx/jeremy-cv-access.log
sudo tail -f /var/log/nginx/jeremy-cv-error.log

# Ver estado
sudo systemctl status nginx
```

### Testing Local

```bash
# Servidor HTTP simple (Python)
python3 -m http.server 8000

# Servidor HTTP simple (Node.js)
npx http-server -p 8000

# Luego abrir: http://localhost:8000
```

---

## 🐛 Troubleshooting

### Problema: "403 Forbidden"

**Solución:**

```bash
# Verificar permisos
ls -la /c/laragon/www/jeremy-cv/

# Ajustar permisos (Linux)
sudo chmod -R 755 /var/www/jeremy-cv/
sudo chown -R www-data:www-data /var/www/jeremy-cv/
```

### Problema: "404 Not Found"

**Solución:**

- Verifica que `index.html` existe
- Verifica la directiva `root` en NGINX
- Reinicia NGINX

### Problema: CSS/JS no cargan

**Solución:**

- Verifica rutas en `index.html`
- Verifica que la carpeta `styles` existe
- Limpia caché del navegador (Ctrl + F5)
- Verifica permisos de archivos

### Problema: Animaciones no funcionan

**Solución:**

- Abre consola del navegador (F12)
- Verifica errores JavaScript
- Asegúrate que `js/main.js` se carga correctamente

---

## 📊 Performance

### Métricas Objetivo

- **First Contentful Paint:** < 1.5s
- **Largest Contentful Paint:** < 2.5s
- **Time to Interactive:** < 3.5s
- **Total Blocking Time:** < 200ms
- **Cumulative Layout Shift:** < 0.1

### Optimizaciones Implementadas

✅ Lazy loading de recursos  
✅ Cache de navegador (30 días para estáticos)  
✅ Compresión GZIP  
✅ Minificación CSS/JS  
✅ Preload de recursos críticos  
✅ Defer de scripts no críticos

---

## 📈 SEO

### Optimizaciones SEO Implementadas

- ✅ Meta tags correctos
- ✅ Open Graph tags
- ✅ Estructura semántica HTML5
- ✅ Títulos jerárquicos (H1 → H6)
- ✅ Alt text en imágenes
- ✅ URLs amigables
- ✅ Schema.org markup (opcional)

### Agregar Schema.org (Opcional)

Agregar antes de `</head>`:

```html
<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Person",
    "name": "Jeremy Iván Pedraza Hernández",
    "jobTitle": "Líder Técnico en Desarrollo de Software",
    "url": "https://cv.jeremy.com",
    "email": "jeremyivanpedraza@gmail.com",
    "address": {
      "@type": "PostalAddress",
      "addressLocality": "Girón",
      "addressRegion": "Santander",
      "addressCountry": "CO"
    }
  }
</script>
```

---

## 📞 Soporte

**Autor:** Jeremy Iván Pedraza Hernández  
**Email:** jeremyivanpedraza@gmail.com  
**LinkedIn:** [linkedin.com/in/jeremy-iván-pedraza-hernández](https://www.linkedin.com/in/jeremy-iván-pedraza-hernández)

---

## 📄 Licencia

Este proyecto es de uso personal. Todos los derechos reservados © 2026 Jeremy Pedraza.

---

## 🎯 Roadmap / Futuras Mejoras

- [ ] Modo oscuro/claro toggle
- [ ] Versión en inglés
- [ ] Blog integrado
- [ ] Galería de proyectos
- [ ] Formulario de contacto
- [ ] Integración con CMS (opcional)
- [ ] PWA (Progressive Web App)
- [ ] Animaciones con GSAP
- [ ] Partículas animadas en background

---
