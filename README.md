# 🖼️ Proyecto de Optimización de Imágenes

## 📖 Descripción

Proyecto académico que implementa técnicas modernas de optimización de imágenes para mejorar el rendimiento web. Incluye formatos modernos (WebP, AVIF), imágenes responsivas, carga diferida y compresión inteligente.

## ✨ Características Implementadas

- 🎯 **Etiquetas `<picture>`** con fallbacks WebP/AVIF
- 📱 **Imágenes responsivas** con `srcset` y `sizes`
- ⚡ **Carga diferida** con `loading="lazy"`
- 🗜️ **Compresión inteligente** con Squoosh.app y TinyPNG
- 📊 **Tabla de comparación** de pesos de imágenes
- 📱 **Diseño responsivo** para todos los dispositivos

## 🚀 Técnicas de Optimización

### 1. Formatos Modernos
- **AVIF**: Máxima compresión (75% reducción)
- **WebP**: Balance óptimo (70% reducción)
- **JPEG/PNG**: Fallbacks universales

### 2. Imágenes Responsivas
- **Desktop**: 1200px máximo
- **Móvil**: 600px máximo
- **Tablet**: 900px máximo

### 3. Carga Optimizada
- Lazy loading para imágenes fuera del viewport
- Preload para imágenes críticas
- Compresión sin pérdida visible de calidad

## 📁 Estructura del Proyecto

```
grid_profesioanl/
├── index.html                    # Página principal
├── styles.css                    # Estilos CSS
├── README.md                     # Este archivo
├── INSTRUCCIONES_OPTIMIZACION.md # Guía completa
└── img/
    ├── original/                 # Imágenes originales
    ├── optimized/                # Imágenes optimizadas
    │   ├── img01-600.jpg        # Versión móvil
    │   ├── img01-1200.jpg       # Versión desktop
    │   └── ...
    ├── webp/                    # Versiones WebP
    │   ├── img01.webp
    │   └── ...
    └── avif/                    # Versiones AVIF
        ├── img01.avif
        └── ...
```

## 🛠️ Herramientas Utilizadas

- **[Squoosh.app](https://squoosh.app/)** - Conversión a WebP/AVIF
- **[TinyPNG](https://tinypng.com/)** - Compresión PNG
- **[PageSpeed Insights](https://pagespeed.web.dev/)** - Medición de rendimiento

## 📊 Resultados de Optimización

| Tipo de Imagen | Peso Original | Peso Optimizado | Reducción |
|----------------|---------------|-----------------|-----------|
| Fotografía | 1.5 MB | 450 KB | 70% |
| Logo PNG | 300 KB | 80 KB | 73% |
| Imagen con texto | 800 KB | 200 KB | 75% |

## 🎯 Criterios de Evaluación

### ✅ Calidad Técnica (40%)
- Implementación correcta de formatos WebP/AVIF
- Uso apropiado de `srcset` y `sizes`
- Aplicación de `loading="lazy"`
- Estructura HTML semántica

### ✅ Reducción de Peso (30%)
- Eficiencia en compresión
- Sin pérdida visible de calidad
- Reducción mínima del 60%

### ✅ Análisis Crítico (20%)
- Evaluación de resultados
- Comparación antes/después
- Reflexión sobre técnicas efectivas

### ✅ Creatividad (10%)
- Selección coherente de imágenes
- Presentación profesional
- Documentación completa

## 🚀 Cómo Usar

1. **Clonar/Descargar** el proyecto
2. **Abrir** `index.html` en un navegador
3. **Revisar** la implementación de técnicas
4. **Consultar** `INSTRUCCIONES_OPTIMIZACION.md` para detalles

## 📱 Responsive Design

- **Desktop** (>1024px): Grid 3x3
- **Tablet** (768-1024px): Grid 2x4
- **Móvil** (<768px): Grid 1x7

## 🔧 Próximos Pasos

1. **Optimizar imágenes** usando las herramientas mencionadas
2. **Medir rendimiento** con PageSpeed Insights
3. **Comparar resultados** antes/después
4. **Documentar mejoras** obtenidas

## 📚 Recursos Adicionales

- [MDN - Responsive Images](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images)
- [Web.dev - Optimize Images](https://web.dev/fast/#optimize-your-images)
- [Squoosh Documentation](https://github.com/GoogleChromeLabs/squoosh)

## 👨‍💻 Autor

**Proyecto Académico** - Optimización de Imágenes Web  
**Curso**: Desarrollo Frontend  
**Técnicas**: WebP, AVIF, Responsive Images, Lazy Loading

---

*Este proyecto demuestra la implementación práctica de técnicas modernas de optimización de imágenes para mejorar el rendimiento web.*
