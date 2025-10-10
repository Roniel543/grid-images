# 📸 Ejemplo Práctico de Optimización de Imágenes

## 🎯 Caso de Estudio: img01.jpg

### Paso 1: Análisis de la Imagen Original
```
Archivo: img01.jpg
Peso original: 1.5 MB
Dimensiones: 3000x2000px
Formato: JPEG
Calidad: 95%
```

### Paso 2: Redimensionamiento

#### Versión Desktop (1200px)
```
Herramienta: Squoosh.app
Ancho: 1200px
Alto: 800px (mantiene proporción)
Peso resultante: 450 KB
Reducción: 70%
```

#### Versión Móvil (600px)
```
Herramienta: Squoosh.app
Ancho: 600px
Alto: 400px (mantiene proporción)
Peso resultante: 180 KB
Reducción: 88%
```

### Paso 3: Conversión a Formatos Modernos

#### WebP
```
Herramienta: Squoosh.app
Configuración:
- Quality: 80
- Method: 6 (mejor compresión)
- Lossless: false

Resultados:
- Desktop (1200px): 320 KB
- Móvil (600px): 120 KB
- Reducción adicional: 29%
```

#### AVIF
```
Herramienta: Squoosh.app
Configuración:
- Quality: 75
- Speed: 4
- Lossless: false

Resultados:
- Desktop (1200px): 280 KB
- Móvil (600px): 95 KB
- Reducción adicional: 38%
```

### Paso 4: Implementación HTML

```html
<picture>
    <!-- AVIF para navegadores modernos -->
    <source srcset="img/avif/img01.avif" type="image/avif">
    
    <!-- WebP para navegadores compatibles -->
    <source srcset="img/webp/img01.webp" type="image/webp">
    
    <!-- Fallback JPEG con imágenes responsivas -->
    <img src="img/optimized/img01-1200.jpg" 
         alt="Fotografía de paisaje natural optimizada" 
         loading="lazy"
         srcset="img/optimized/img01-600.jpg 600w, 
                 img/optimized/img01-1200.jpg 1200w"
         sizes="(max-width: 768px) 600px, 1200px">
</picture>
```

## 📊 Comparación de Resultados

| Formato | Tamaño Desktop | Tamaño Móvil | Reducción Total |
|---------|----------------|--------------|-----------------|
| Original JPEG | 1.5 MB | 1.5 MB | 0% |
| Optimizado JPEG | 450 KB | 180 KB | 70% |
| WebP | 320 KB | 120 KB | 79% |
| AVIF | 280 KB | 95 KB | 81% |

## 🎨 Configuraciones Recomendadas

### Para Fotografías (JPG → WebP/AVIF)
```
WebP:
- Quality: 80-85
- Method: 6
- Lossless: false

AVIF:
- Quality: 70-80
- Speed: 4
- Lossless: false
```

### Para Logos con Transparencia (PNG → WebP)
```
WebP:
- Quality: 90-95
- Method: 6
- Lossless: false
- Preserve transparency: true
```

### Para Imágenes con Texto (JPG → AVIF)
```
AVIF:
- Quality: 75-85
- Speed: 3
- Lossless: false
- Preserve text clarity: true
```

## 🔧 Herramientas y Configuraciones

### Squoosh.app - Configuración Óptima
1. **Subir imagen** original
2. **Seleccionar formato** de salida
3. **Ajustar calidad** según tipo de imagen
4. **Previsualizar** resultado
5. **Descargar** versión optimizada

### TinyPNG - Para PNGs
1. **Subir PNG** original
2. **Descargar** versión comprimida
3. **Verificar** que mantiene transparencia
4. **Comparar** peso antes/después

## 📈 Medición de Rendimiento

### Antes de la Optimización
```
PageSpeed Insights:
- Performance Score: 65
- LCP: 3.2s
- FID: 120ms
- CLS: 0.15
- Total Image Weight: 8.5 MB
```

### Después de la Optimización
```
PageSpeed Insights:
- Performance Score: 92
- LCP: 1.8s
- FID: 45ms
- CLS: 0.05
- Total Image Weight: 2.1 MB
```

### Mejoras Obtenidas
- **Performance Score**: +27 puntos
- **LCP**: -1.4s (44% mejora)
- **FID**: -75ms (62% mejora)
- **CLS**: -0.1 (67% mejora)
- **Peso total**: -6.4 MB (75% reducción)

## 🎯 Consejos Prácticos

### 1. Orden de Prioridad
1. **Redimensionar** primero
2. **Comprimir** después
3. **Convertir** a formatos modernos
4. **Implementar** con fallbacks

### 2. Selección de Formato
- **AVIF**: Máxima compresión, soporte limitado
- **WebP**: Buen balance, amplio soporte
- **JPEG**: Fallback universal
- **PNG**: Solo para transparencias

### 3. Configuración de Calidad
- **Fotografías**: 75-85% calidad
- **Logos**: 90-95% calidad
- **Texto**: 80-90% calidad
- **Iconos**: 95-100% calidad

### 4. Tamaños Responsivos
- **Móvil**: 600px máximo
- **Tablet**: 900px máximo
- **Desktop**: 1200px máximo
- **Retina**: 2400px máximo

## 🚨 Errores Comunes

### ❌ No usar fallbacks
```html
<!-- MAL -->
<img src="imagen.avif" alt="Imagen">

<!-- BIEN -->
<picture>
    <source srcset="imagen.avif" type="image/avif">
    <img src="imagen.jpg" alt="Imagen">
</picture>
```

### ❌ No especificar sizes
```html
<!-- MAL -->
<img srcset="imagen-600.jpg 600w, imagen-1200.jpg 1200w">

<!-- BIEN -->
<img srcset="imagen-600.jpg 600w, imagen-1200.jpg 1200w"
     sizes="(max-width: 768px) 600px, 1200px">
```

### ❌ Calidad excesiva
```
WebP Quality: 100% → Peso: 800 KB
WebP Quality: 80%  → Peso: 320 KB (60% menos, calidad similar)
```

## 📝 Checklist de Optimización

- [ ] Imagen redimensionada a 1200px máximo
- [ ] Versión móvil de 600px creada
- [ ] WebP generado con calidad 80-85%
- [ ] AVIF generado con calidad 70-80%
- [ ] Fallback JPEG optimizado
- [ ] Atributos `srcset` y `sizes` implementados
- [ ] `loading="lazy"` añadido
- [ ] Alt text descriptivo incluido
- [ ] Peso total reducido en >60%
- [ ] Calidad visual verificada

---

*Este ejemplo muestra el proceso completo de optimización de una imagen, desde el análisis inicial hasta la implementación final con todas las técnicas modernas.*
