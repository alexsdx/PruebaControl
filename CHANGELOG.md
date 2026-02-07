# Changelog

Todos los cambios notables en este proyecto serán documentados en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/),
y este proyecto adhiere a [Semantic Versioning](https://semver.org/lang/es/).

## [2.0.0] - 2026-02-07

### ⭐ Agregado
- **Sistema de Diagnóstico Automático**
  - Panel de diagnóstico en tiempo real
  - Puntuación de salud del control (0-100)
  - Tracking automático de botones presionados
  - Monitoreo de rango máximo de sticks
  - Detección automática de drift
  - Verificación de centrado
- **Generación de Reportes**
  - Diagnóstico manual mediante botón
  - Diagnóstico automático tras 30 segundos
  - Reporte visual con puntuación circular (SVG)
  - Lista de problemas categorizada
  - Recomendaciones personalizadas
  - Resumen estadístico de pruebas
- **Indicadores Visuales Dinámicos**
  - 4 barras de progreso para categorías principales
  - Iconos de estado (✓ ⚠ ✗ ⏳)
  - Cuenta regresiva para diagnóstico automático
- **Documentación Completa**
  - README.md profesional para GitHub
  - Archivo LICENSE (MIT)
  - CONTRIBUTING.md con guías de contribución
  - CHANGELOG.md para tracking de versiones
  - .gitignore para el repositorio

### 🎨 Cambiado
- **Rediseño Visual Completo**
  - Eliminado esquema de colores morado
  - Nuevo diseño profesional tipo dashboard
  - Paleta de colores corporativa (gris oscuro + azul)
  - Tipografía mejorada con fuentes del sistema
  - Mejor espaciado y jerarquía visual
  - Sombras y efectos más sutiles
- **Mejoras de UI/UX**
  - Títulos sin emojis (más profesional)
  - Cards con mejor definición
  - Transiciones más suaves
  - Estados hover mejorados

### 🐛 Corregido
- Problema de visualización 2D de sticks donde el punto verde no se movía
  - Causa: HTML se regeneraba en cada frame eliminando actualizaciones
  - Solución: Posiciones CSS aplicadas directamente en HTML generado
  - Resultado: Visualización fluida a 60 FPS

### 📚 Documentado
- Actualización completa de CLAUDE.md con todas las nuevas características
- Sistema de puntuación detallado
- Guías de interpretación de resultados
- Proceso de desarrollo completo documentado

## [1.0.0] - 2026-02-07

### ⭐ Agregado - Versión Inicial
- **Detección de Control**
  - Detección automática de gamepads conectados
  - Información del dispositivo (ID, botones, ejes)
  - Indicador de estado de conexión
- **Prueba de Botones**
  - Grid de todos los botones
  - Feedback visual al presionar
  - Valores analógicos de presión
  - Soporte para Xbox, PlayStation, Nintendo
- **Visualización de Sticks**
  - Círculos 2D interactivos
  - Punto de posición en tiempo real
  - Centro y zona muerta visibles
  - Actualización a 60 FPS
- **Análisis de Sensibilidad**
  - Posición X/Y precisa
  - Magnitud (distancia desde centro)
  - Ángulo en grados
  - Verificación de rango máximo
  - Estado de centrado
- **Detección de Drift**
  - Monitoreo de 3 segundos
  - Alertas automáticas
  - Advertencias visuales
- **Barras de Ejes**
  - Visualización horizontal
  - Valores numéricos
  - Porcentajes de desplazamiento
- **Diseño Responsivo**
  - Soporte multi-dispositivo
  - Gradientes y animaciones
  - Efectos visuales modernos

### 🔧 Técnico
- Uso de Gamepad API de HTML5
- RequestAnimationFrame para renderizado
- Cálculos matemáticos (magnitud, ángulos)
- Buffer circular para detección de drift
- Archivo único autónomo (sin dependencias)

---

## Formato de Versionado

- **MAJOR**: Cambios incompatibles en la API
- **MINOR**: Nueva funcionalidad compatible hacia atrás
- **PATCH**: Correcciones de bugs compatibles hacia atrás

## Tipos de Cambios

- `⭐ Agregado`: Nueva funcionalidad
- `🎨 Cambiado`: Cambios en funcionalidad existente
- `❌ Deprecado`: Funcionalidad que será removida
- `🗑️ Removido`: Funcionalidad removida
- `🐛 Corregido`: Corrección de bugs
- `🔒 Seguridad`: Correcciones de vulnerabilidades
- `📚 Documentado`: Cambios en documentación
- `🔧 Técnico`: Cambios técnicos internos
