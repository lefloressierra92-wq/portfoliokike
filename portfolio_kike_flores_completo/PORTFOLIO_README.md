# Portfolio Web - Kike Flores Sierra
## Productor Multiplataforma

---

## 📁 Archivos del Portfolio

### Archivos Principales
- **`portfolio_kike_flores.html`** - Versión en español (principal)
- **`portfolio_kike_flores_en.html`** - Versión en inglés

### Carpetas de Recursos
- **`portfolio_assets/processed_images/`** - Todas las imágenes optimizadas del portfolio
- **`portfolio_assets/extracted_frames/`** - Frames extraídos de los videos
- **`Uploads/`** - Material original proporcionado

---

## 🎨 Características del Diseño

### Estilo Visual
- **Paleta de colores:** Inspirada en las películas de Christopher Nolan
  - Negro principal (#0a0a0a)
  - Gris oscuro secundario (#1a1a1a)
  - Azul acento (#2c4a6b)
  - Gris claro para texto (#d4d4d4)
  - Blanco para títulos (#ffffff)

### Características Técnicas
- ✅ **Responsive:** Se adapta a todos los dispositivos (desktop, tablet, móvil)
- ✅ **Single Page:** Navegación fluida con scroll suave entre secciones
- ✅ **Navbar fijo:** Menú de navegación siempre visible en la parte superior
- ✅ **Bilingüe:** Botón de cambio de idioma (ES/EN) en la esquina superior derecha
- ✅ **Efectos visuales:** Animaciones al hacer hover, transiciones cinematográficas
- ✅ **Optimizado:** Imágenes procesadas para carga rápida

---

## 📋 Estructura del Portfolio

### 1. **Hero Section**
Pantalla de inicio con nombre completo, título y áreas de especialización

### 2. **Sobre Mí**
- Formación académica (Relaciones Internacionales y Comunicación Política)
- Experiencia de más de 7 años en producción multiplataforma

### 3. **Televisión**
Tres bloques de experiencia profesional en orden cronológico inverso:

#### ICN (2023 - 2025)
- **Rol:** Gerente de Producción
- **Galería:** 6 imágenes de programas, transmisiones especiales, realidad aumentada

#### Televicentro y Emisoras Unidas (2019 - 2022)
- **Rol:** Productor y Director de Eventos Especiales
- **Galería:** 6 imágenes de eventos masivos, programas, control room

#### LTV - El canal de La Tribuna (2018 - 2019)
- **Rol:** Productor y Director de Formatos
- **Proyecto especial:** Mini documental de caravana de migrantes
- **Galería:** 4 imágenes de noticieros y producción de campo

### 4. **Cine**
Tres proyectos cinematográficos con posters y links a trailers:

- **La Jaula (2017)** - Productor de Campo
- **Morazán (2017)** - Productor de Campo
- **Días de Luz (2018)** - Asistente de Producción

### 5. **Publicidad**
- **Roles:** Coordinador de Producción, Asistente de Dirección, Productor de Campo
- **Marcas:** Banco Atlántida, Tigo, Policía Nacional de Honduras, Econo Rent
- **Productoras:** HTW, Lobo Feroz, Mafalda Films, 4am Saatchi
- **Galería:** 6 imágenes de comerciales y detrás de cámaras

### 6. **Habilidades**
Top 5 competencias profesionales:
1. Gestión de proyectos creativos y administrativos
2. Creación y ejecución de presupuestos
3. Gestión de talentos y casting
4. Logística operativa
5. Estrategia de comunicación

### 7. **Contacto**
- 📱 **Teléfono:** +504 8814-8847
- ✉️ **Email:** lefloressierra92@gmail.com
- 💼 **LinkedIn:** [luis-flores-sierra](https://www.linkedin.com/in/luis-flores-sierra/)

---

## 🚀 Cómo Usar el Portfolio

### Abrir Localmente
1. Navega a la carpeta donde están los archivos
2. Haz doble clic en `portfolio_kike_flores.html` (español) o `portfolio_kike_flores_en.html` (inglés)
3. Se abrirá en tu navegador predeterminado

### Navegación
- **Navbar superior:** Click en cualquier sección para ir directamente
- **Scroll:** Desplázate hacia abajo para ver todo el contenido
- **Cambio de idioma:** Click en el botón "EN" (arriba a la derecha) para inglés, "ES" para español
- **Enlaces externos:** Los trailers de películas se abren en nuevas pestañas

### Interactividad
- **Hover en imágenes:** Efecto de zoom y color
- **Hover en tarjetas:** Elevación y sombras dinámicas
- **Links de contacto:** Click para llamar, enviar email o abrir LinkedIn

---

## 🌐 Publicar el Portfolio

### Opción 1: GitHub Pages (Gratis)
1. Crea un repositorio en GitHub
2. Sube los archivos HTML y la carpeta `portfolio_assets/`
3. Activa GitHub Pages en Settings → Pages
4. Tu portfolio estará disponible en: `https://tu-usuario.github.io/nombre-repo/`

### Opción 2: Netlify (Gratis)
1. Crea una cuenta en [Netlify](https://www.netlify.com/)
2. Arrastra la carpeta completa del portfolio
3. Tu sitio estará publicado en minutos con dominio gratuito
4. Opción de conectar dominio personalizado

### Opción 3: Hosting Tradicional
1. Contrata un hosting web (Hostinger, SiteGround, etc.)
2. Sube los archivos vía FTP o panel de control
3. Configura tu dominio personalizado (ej: kikeflores.com)

---

## 📝 Notas Importantes

### Rutas de Imágenes
Las imágenes están referenciadas con rutas relativas:
```html
src="portfolio_assets/processed_images/nombre_imagen.jpg"
```

**Al publicar el portfolio, asegúrate de mantener esta estructura de carpetas:**
```
portfolio_kike_flores.html
portfolio_kike_flores_en.html
portfolio_assets/
├── processed_images/
│   ├── icn_set.jpg
│   ├── balcon_tvc.jpg
│   └── ... (todas las imágenes)
└── extracted_frames/
    ├── ltv_caravana_frame.jpg
    └── ... (todos los frames)
```

### Actualizar Contenido
Para agregar o modificar contenido:
1. Abre el archivo HTML en un editor de texto (VS Code, Sublime Text, Notepad++)
2. Busca la sección que quieres modificar
3. Edita el texto o agrega nuevas imágenes siguiendo el patrón existente
4. Guarda y recarga en el navegador para ver los cambios

### Agregar Nuevas Imágenes
1. Optimiza la imagen (recomendado: 1920px ancho máximo, formato JPG)
2. Coloca la imagen en `portfolio_assets/processed_images/`
3. Agrega el código HTML siguiendo el patrón:
```html
<div class="gallery-item">
    <img src="portfolio_assets/processed_images/nueva_imagen.jpg" alt="Descripción">
</div>
```

---

## 🎯 Próximos Pasos Recomendados

1. **Revisar todo el contenido** - Verifica que toda la información sea correcta
2. **Compartir con colegas** - Obtén feedback antes de publicar
3. **Optimización SEO** - Agrega meta tags personalizados si vas a publicar online
4. **Google Analytics** - Añade código de seguimiento para monitorear visitas
5. **Redes sociales** - Comparte el link de tu portfolio en LinkedIn y Twitter/X

---

## 📧 Soporte

Si necesitas hacer modificaciones o tienes dudas sobre el portfolio, aquí tienes algunas referencias:

- **Edición de colores:** Busca `:root` en el archivo HTML (líneas 10-16)
- **Edición de textos:** Busca la sección específica por su título
- **Agregar/quitar secciones:** Cada sección está delimitada por `<section id="nombre">`

---

## ✅ Checklist de Publicación

- [ ] Revisar todos los textos en español
- [ ] Revisar todos los textos en inglés
- [ ] Verificar que todas las imágenes cargan correctamente
- [ ] Probar todos los links (trailers, email, teléfono, LinkedIn)
- [ ] Probar el botón de cambio de idioma
- [ ] Verificar responsive en móvil (Chrome DevTools)
- [ ] Comprimir la carpeta completa para respaldo
- [ ] Publicar en plataforma elegida
- [ ] Compartir el link en redes profesionales

---

**¡Tu portfolio está listo para impresionar! 🎬🎥📺**