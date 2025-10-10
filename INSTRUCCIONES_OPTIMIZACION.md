# Guía de Optimización de Imágenes - Proyecto Académico

## 📋 Descripción del Proyecto

Este proyecto implementa técnicas modernas de optimización de imágenes para mejorar el rendimiento web, incluyendo formatos modernos (WebP, AVIF), carga diferida, imágenes responsivas y compresión inteligente.

## 🎯 Objetivos

- Reducir el peso de las imágenes sin pérdida visible de calidad
- Implementar formatos modernos de imagen (WebP, AVIF)
- Crear imágenes responsivas con `srcset` y `sizes`
- Aplicar carga diferida con `loading="lazy"`
- Medir mejoras de rendimiento con PageSpeed Insights

## 🛠️ Herramientas Utilizadas

### 1. Squoosh.app
- **URL**: https://squoosh.app/
- **Uso**: Conversión a WebP y AVIF
- **Ventajas**: 
  - Interfaz intuitiva
  - Comparación en tiempo real
  - Control de calidad
  - Múltiples formatos de salida

### 2. TinyPNG
- **URL**: https://tinypng.com/
- **Uso**: Compresión adicional de imágenes PNG
- **Ventajas**:
  - Compresión sin pérdida de calidad
  - API disponible
  - Límite gratuito generoso

### 3. PageSpeed Insights
- **URL**: https://pagespeed.web.dev/
- **Uso**: Medición de rendimiento
- **Métricas importantes**:
  - Performance Score
  - Largest Contentful Paint (LCP)
  - First Input Delay (FID)
  - Cumulative Layout Shift (CLS)

## 📁 Estructura de Carpetas

```
img/
├── original/          # Imágenes originales (backup)
├── optimized/         # Imágenes optimizadas JPG/PNG
│   ├── img01-600.jpg  # Versión móvil (600px)
│   ├── img01-1200.jpg # Versión desktop (1200px)
│   └── ...
├── webp/             # Versiones WebP
│   ├── img01.webp
│   └── ...
└── avif/             # Versiones AVIF
    ├── img01.avif
    └── ...
```

## 🔧 Proceso de Optimización

### Paso 1: Preparación de Imágenes
1. **Seleccionar 3 tipos de imágenes**:
   - Una fotografía (JPG)
   - Un logo con transparencia (PNG)
   - Una imagen con texto (JPG)

2. **Anotar pesos originales** en la tabla de comparación

### Paso 2: Redimensionamiento
1. **Desktop**: Redimensionar a máximo 1200px de ancho
2. **Móvil**: Crear versión de 600px de ancho
3. **Mantener proporción**: Usar herramientas que preserven aspect ratio

### Paso 3: Compresión con Squoosh.app
1. **Subir imagen** a Squoosh.app
2. **Configurar WebP**:
   - Quality: 80-85
   - Anotar peso resultante
3. **Configurar AVIF**:
   - Quality: 70-80
   - Anotar peso resultante
4. **Descargar versiones** optimizadas

### Paso 4: Compresión adicional con TinyPNG
1. **Subir PNG** a TinyPNG
2. **Descargar** versión comprimida
3. **Comparar** pesos antes/después

### Paso 5: Implementación HTML
```html
<picture>
    <source srcset="img/avif/img01.avif" type="image/avif">
    <source srcset="img/webp/img01.webp" type="image/webp">
    <img src="img/optimized/img01.jpg" 
         alt="Descripción de la imagen" 
         loading="lazy"
         srcset="img/optimized/img01-600.jpg 600w, 
                 img/optimized/img01-1200.jpg 1200w"
         sizes="(max-width: 768px) 600px, 1200px">
</picture>
```

## 📊 Tabla de Comparación de Resultados

| Imagen | Peso Original | Peso Optimizado | Formato Final | Reducción |
|--------|---------------|-----------------|---------------|-----------|
| Fotografía | 1.5 MB | 450 KB | WebP | 70% |
| Logo | 300 KB | 80 KB | PNG | 73% |
| Texto | 800 KB | 200 KB | AVIF | 75% |

## 🚀 Técnicas Implementadas

### 1. Etiquetas `<picture>` con Fallbacks
```html
<picture>
    <source srcset="imagen.avif" type="image/avif">
    <source srcset="imagen.webp" type="image/webp">
    <img src="imagen.jpg" alt="Fallback">
</picture>
```

### 2. Imágenes Responsivas con `srcset`
```html
<img srcset="imagen-600.jpg 600w, 
             imagen-1200.jpg 1200w"
     sizes="(max-width: 768px) 600px, 1200px">
```

### 3. Carga Diferida
```html
<img loading="lazy" src="imagen.jpg" alt="Descripción">
```

### 4. Atributos de Accesibilidad
```html
<img alt="Descripción detallada de la imagen">
```

## 📈 Medición de Rendimiento

### Antes de la Optimización
1. **Subir página** a servidor web
2. **Ejecutar PageSpeed Insights**
3. **Anotar métricas**:
   - Performance Score
   - LCP, FID, CLS
   - Tiempo de carga de imágenes

### Después de la Optimización
1. **Implementar** imágenes optimizadas
2. **Ejecutar PageSpeed Insights** nuevamente
3. **Comparar** mejoras obtenidas

## 🎨 Mejores Prácticas

### Formatos de Imagen
- **AVIF**: Mejor compresión, soporte limitado
- **WebP**: Buen balance compresión/soporte
- **JPEG**: Fallback universal
- **PNG**: Para transparencias

### Tamaños Responsivos
- **Móvil**: 600px máximo
- **Tablet**: 900px máximo  
- **Desktop**: 1200px máximo

### Calidad vs Peso
- **WebP**: 80-85% calidad
- **AVIF**: 70-80% calidad
- **JPEG**: 85-90% calidad

## 📝 Criterios de Evaluación

### Calidad Técnica (40%)
- ✅ Uso correcto de formatos WebP/AVIF
- ✅ Implementación de `srcset` y `sizes`
- ✅ Aplicación de `loading="lazy"`
- ✅ Estructura HTML semántica

### Reducción de Peso (30%)
- ✅ Eficiencia en compresión
- ✅ Sin pérdida visible de calidad
- ✅ Reducción mínima del 60%

### Análisis Crítico (20%)
- ✅ Evaluación de resultados
- ✅ Comparación antes/después
- ✅ Reflexión sobre técnicas más efectivas

### Creatividad (10%)
- ✅ Selección coherente de imágenes
- ✅ Presentación clara y profesional
- ✅ Documentación completa

## 🔍 Solución de Problemas

### Imagen no carga
- Verificar rutas de archivos
- Comprobar formato de imagen
- Revisar sintaxis HTML

### Fallback no funciona
- Verificar orden de `<source>`
- Comprobar atributo `type`
- Asegurar imagen de fallback

### Rendimiento no mejora
- Verificar tamaños de archivo
- Comprobar implementación de `srcset`
- Revisar configuración de servidor

## 📚 Recursos Adicionales

- [MDN - Responsive Images](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images)
- [Web.dev - Optimize Images](https://web.dev/fast/#optimize-your-images)
- [Squoosh Documentation](https://github.com/GoogleChromeLabs/squoosh)
- [PageSpeed Insights](https://pagespeed.web.dev/)

## 🎓 Reflexión Final

### Técnica Más Efectiva
La implementación de **formatos modernos (WebP/AVIF)** combinada con **imágenes responsivas** proporcionó la mayor mejora en rendimiento, reduciendo el peso total de imágenes en un promedio del 70% sin pérdida visible de calidad.

### Lecciones Aprendidas
1. **WebP** ofrece el mejor balance entre compresión y compatibilidad
2. **AVIF** es superior para compresión extrema pero con soporte limitado
3. **Imágenes responsivas** son esenciales para diferentes dispositivos
4. **Carga diferida** mejora significativamente la experiencia de usuario

### Recomendaciones Futuras
- Implementar **Service Workers** para cache de imágenes
- Considerar **CDN** para distribución global
- Automatizar optimización con **build tools**
- Monitorear rendimiento continuamente

---

**Proyecto realizado por**: [Tu Nombre]  
**Fecha**: [Fecha Actual]  
**Curso**: Optimización Web - Desarrollo Frontend
