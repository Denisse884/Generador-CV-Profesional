# Generador de CV Profesional

Generador de currículum vitae profesional en formato HTML con descarga a PDF integrada. Diseño moderno de dos columnas, optimizado para impresión en una sola hoja A4.

## Características Actuales

- ✅ Diseño profesional de 2 columnas
- ✅ Descarga directa a PDF con un solo clic
- ✅ Optimizado para formato A4 (una sola página)
- ✅ Diseño responsive
- ✅ Colores modernos y personalizables
- ✅ Sin dependencias externas (excepto librería de PDF)
- ✅ Fácil de personalizar

## Vista Previa

El currículum incluye secciones para:
- Información personal y contacto
- Perfil profesional
- Experiencia laboral
- Educación
- Habilidades técnicas
- Proyectos destacados
- Licencias y certificaciones

## Cómo Usar

### Opción 1: Uso Directo
1. Descarga el archivo `cv-template.html`
2. Ábrelo en tu navegador
3. Haz clic en el botón "📥 Descargar PDF"
4. ¡Listo! Tu CV se descarga automáticamente

### Opción 2: Personalizar tu CV
1. Abre `cv-template.html` con un editor de texto (VS Code, Notepad++, etc.)
2. Busca las secciones HTML y reemplaza con tu información:
   - Nombre: Busca `<h1>Denisse Garcia Brañez</h1>`
   - Título: Busca `ANALISTA EN SISTEMAS`
   - Contacto: Modifica RUT, teléfono, email, GitHub
   - Experiencia, educación, habilidades, etc.
3. Guarda el archivo
4. Ábrelo en tu navegador
5. Descarga como PDF

## Personalización de Colores

Para cambiar los colores del CV, edita estas líneas en el archivo HTML:

```css
/* Color principal (azul) */
color: #3498db;

/* Color de fondo columna izquierda (gris oscuro) */
background: #2c3e50;

/* Color de estado/éxito (verde) */
color: #27ae60;
```

Códigos de colores sugeridos:
- Azul profesional: `#3498db`
- Verde: `#27ae60`
- Rojo: `#e74c3c`
- Morado: `#9b59b6`
- Naranja: `#e67e22`

## Requisitos

- Navegador web moderno (Chrome, Firefox, Edge, Safari)
- Conexión a internet (solo para la primera descarga del PDF)

## Tecnologías Utilizadas

- **HTML5**: Estructura del documento
- **CSS3**: Estilos y diseño responsive
- **JavaScript**: Funcionalidad de descarga
- **html2pdf.js**: Librería para conversión a PDF

## Mejoras Futuras

### Versión 2.0 (Planeado)
- [ ] Múltiples plantillas de diseño
- [ ] Editor visual en línea
- [ ] Más opciones de colores predefinidas
- [ ] Sección de idiomas
- [ ] Sección de referencias
- [ ] Modo claro/oscuro

### Versión 3.0 (Ideas)
- [ ] Generador de carta de presentación
- [ ] Integración con LinkedIn para importar datos
- [ ] Versión multiidioma (Español, Inglés, Portugués)
- [ ] Plantillas por industria (IT, Diseño, Marketing, etc.)
- [ ] Selector de iconos personalizados
- [ ] Exportar a Word (.docx)

## Estructura del Proyecto

```
Generador-CV-Profesional/
├── cv-template.html    # Plantilla principal del CV
├── README.md           # Este archivo
└── ejemplos/           # (Próximamente) Ejemplos de CVs
```

## Contribuciones

Las contribuciones son bienvenidas. Si deseas mejorar este proyecto:

1. Haz fork del repositorio
2. Crea una rama para tu feature (`git checkout -b feature/nueva-caracteristica`)
3. Commit tus cambios (`git commit -m 'Agregar nueva característica'`)
4. Push a la rama (`git push origin feature/nueva-caracteristica`)
5. Abre un Pull Request

## Problemas Conocidos

- La descarga del PDF requiere conexión a internet la primera vez
- En algunos navegadores antiguos, la descarga puede no funcionar correctamente

## Licencia

Este proyecto es de código abierto y está disponible bajo la Licencia MIT.

## Autora

**Denisse Garcia Brañez**
- GitHub: [@Denisse884](https://github.com/Denisse884)
- Email: denbra.1993@gmail.com

## Agradecimientos

- Librería [html2pdf.js](https://github.com/eKoopmans/html2pdf.js) para la conversión a PDF

---

⭐ Si este proyecto te fue útil, no olvides darle una estrella en GitHub!
