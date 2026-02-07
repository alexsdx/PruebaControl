# 🎮 Herramienta de Prueba de Control de Videojuegos

## 📋 Descripción del Proyecto

Este proyecto contiene una herramienta de diagnóstico web interactiva diseñada para probar y analizar el funcionamiento de controles de videojuegos conectados por USB o Bluetooth en Windows.

## 🎯 Objetivo

Proporcionar una interfaz visual completa para:
- Verificar la conectividad del control
- Probar todos los botones del gamepad
- Analizar la sensibilidad y precisión de los sticks analógicos
- Detectar problemas como drift (movimiento involuntario)
- Evaluar el rango completo de movimiento
- Verificar la calibración y zona muerta (dead zone)

## 🌐 Deployment y Acceso

### Herramienta en Producción
- **URL Pública**: [https://gamepad-diagnostic.vercel.app](https://gamepad-diagnostic.vercel.app)
- **Plataforma**: Vercel
- **Estado**: En producción y disponible 24/7
- **Deployment**: Automático desde GitHub (rama `main`)
- **CDN**: Global para acceso rápido desde cualquier ubicación
- **SSL/HTTPS**: Habilitado automáticamente

### Repositorio
- **GitHub**: [https://github.com/tu-usuario/gamepad-diagnostic-tool](https://github.com/tu-usuario/gamepad-diagnostic-tool)
- **Rama principal**: `main`
- **CI/CD**: Deploy automático con cada push

### Acceso Público
Cualquier persona puede usar la herramienta simplemente abriendo el enlace en su navegador. No requiere:
- ❌ Instalación
- ❌ Registro
- ❌ Descarga de archivos
- ❌ Configuración
- ✅ Solo abrir el link y conectar el control

## 📁 Archivos del Proyecto

### `index.html` (antes `test_gamepad.html`)
Archivo HTML único y autónomo que contiene:
- Interfaz de usuario completa con diseño responsive
- Visualizador 2D interactivo de sticks analógicos
- Sistema de detección y análisis en tiempo real
- Estilos CSS integrados con efectos visuales
- Lógica JavaScript para la API de Gamepad

## ✨ Funcionalidades Implementadas

### 1. **Sistema de Diagnóstico Automático** ⭐ NUEVO
- **Panel de Diagnóstico en Tiempo Real**: Tracking continuo del progreso de pruebas
- **Puntuación de Salud (0-100)**: Calificación automática del estado del control
- **4 Categorías de Evaluación**:
  - Botones probados (contador en tiempo real)
  - Rango completo de sticks analógicos
  - Detección de drift
  - Verificación de centrado
- **Diagnóstico Manual**: Botón para generar reporte cuando quieras
- **Diagnóstico Automático**: Se genera automáticamente después de 30 segundos
- **Reporte Detallado** que incluye:
  - Círculo visual con puntuación de salud
  - Estado general (Excelente/Bueno/Regular/Deficiente)
  - Lista completa de problemas encontrados
  - Recomendaciones personalizadas
  - Resumen estadístico de las pruebas
- **Indicadores Visuales Dinámicos**: ✓ (éxito), ⚠ (advertencia), ✗ (error), ⏳ (pendiente)
- **Barras de Progreso**: Visualización del avance en cada categoría

### 2. **Detección Automática de Control**
- Detecta automáticamente cuando se conecta un gamepad
- Muestra información del dispositivo (ID, número de botones, número de ejes)
- Indicador visual de estado (conectado/desconectado)
- Soporte para múltiples controles simultáneos

### 3. **Prueba de Botones**
- Visualización en cuadrícula de todos los botones
- Indicadores visuales que se iluminan en verde al presionar
- Valores de presión analógicos (0.00 a 1.00)
- Nombres descriptivos para controles comunes:
  - Xbox (A, B, X, Y, LB, RB, LT, RT)
  - PlayStation (Cruz, Círculo, Cuadrado, Triángulo, L1, R1, L2, R2)
  - Botones especiales (Start, Select, Home, L3, R3)
  - D-Pad en 4 direcciones

### 4. **Visualización 2D de Sticks Analógicos**
- **Dos círculos interactivos** (stick izquierdo y derecho)
- **Punto verde móvil** que indica la posición exacta en tiempo real
- **Centro marcado** para referencia visual
- **Zona muerta visible** (círculo punteado amarillo)
- Actualización en tiempo real a 60fps

### 5. **Análisis Detallado de Sensibilidad**
Para cada stick analógico:
- **Posición X**: Valor horizontal (-1.000 a +1.000)
- **Posición Y**: Valor vertical (-1.000 a +1.000)
- **Magnitud**: Distancia desde el centro (0.000 a 1.000+)
- **Ángulo**: Dirección en grados (0° a 360°)
- **Verificación de Rango Máximo**: Indica si alcanza los bordes
- **Estado de Centrado**: Verifica si está correctamente centrado

### 6. **Detección de Drift**
- Monitoreo continuo durante 3 segundos (180 frames a 60fps)
- **Alerta automática** si detecta movimiento involuntario
- Umbral de detección: 0.15 unidades
- Advertencia visual en color amarillo
- Integrado con el sistema de diagnóstico

### 7. **Visualización de Barras de Ejes**
- Barras de progreso horizontales para cada eje
- Valores numéricos precisos
- Porcentaje de desplazamiento (0% a 100%)
- Nombres descriptivos de cada eje

## 🛠️ Tecnologías Utilizadas

- **HTML5**: Estructura de la aplicación
- **CSS3**: Diseño visual con efectos modernos
  - Gradientes
  - Backdrop filters (efecto de vidrio esmerilado)
  - Animaciones y transiciones
  - Grid y Flexbox para layout responsive
- **JavaScript (ES6+)**: Lógica de la aplicación
  - Gamepad API de HTML5
  - RequestAnimationFrame para renderizado
  - Event listeners para conexión/desconexión
  - Cálculos matemáticos (magnitud, ángulos)

## 🔧 Proceso de Desarrollo

### Fase 1: Diagnóstico Inicial
1. Análisis del sistema con PowerShell
2. Detección de dispositivos HID (Human Interface Device)
3. Identificación de 3 dispositivos de juego (1 OK, 2 Unknown)

### Fase 2: Creación de Herramienta Básica
1. Interfaz HTML básica
2. Detección de gamepad con Gamepad API
3. Visualización de botones
4. Barras de ejes analógicos

### Fase 3: Mejoras Solicitadas
1. **Implementación de visualización 2D de sticks**
2. **Sistema de análisis de sensibilidad**
3. **Detección automática de drift**
4. **Estadísticas en tiempo real**

### Fase 4: Corrección de Bugs
**Problema encontrado**: El punto verde no se movía en la visualización 2D
- **Causa**: El HTML se regeneraba completamente en cada frame, eliminando las actualizaciones de posición
- **Solución**: Aplicar las posiciones CSS directamente en el HTML generado
- **Resultado**: Visualización fluida en tiempo real a 60fps

### Fase 5: Rediseño Profesional
1. **Eliminación del esquema de colores morado**
2. **Implementación de paleta corporativa** (gris oscuro, azul profesional)
3. **Mejora de tipografía y espaciado**
4. **Optimización de elementos visuales** para mayor claridad
5. **Diseño tipo dashboard empresarial**

### Fase 6: Sistema de Diagnóstico Automático ⭐
1. **Implementación de tracking en tiempo real**:
   - Sistema de registro de botones presionados
   - Tracking de rango máximo de sticks
   - Monitoreo de drift
   - Verificación de centrado
2. **Panel de diagnóstico dinámico**:
   - 4 categorías con barras de progreso
   - Indicadores de estado visuales
   - Cuenta regresiva para diagnóstico automático
3. **Sistema de puntuación** (0-100):
   - Algoritmo de calificación ponderado
   - 30% Botones, 30% Rango, 25% Drift, 15% Centrado
4. **Generación de reportes**:
   - Diagnóstico manual mediante botón
   - Diagnóstico automático tras 30 segundos
   - Reporte visual con SVG circular
   - Lista de problemas categorizada
   - Recomendaciones personalizadas

### Fase 7: Deployment y Publicación 🌐
1. **Preparación para GitHub**:
   - Renombrado de `test_gamepad.html` a `index.html`
   - Creación de documentación completa (README.md, CONTRIBUTING.md, etc.)
   - Configuración de .gitignore
   - Licencia MIT
2. **Publicación en GitHub**:
   - Repositorio público creado
   - Código fuente versionado
   - Sistema de issues para bugs y sugerencias
3. **Deployment en Vercel**:
   - Integración con repositorio de GitHub
   - Deploy automático desde rama `main`
   - CDN global para acceso rápido mundial
   - HTTPS habilitado automáticamente
   - URL pública: https://gamepad-diagnostic.vercel.app
4. **Acceso público**:
   - Herramienta disponible 24/7
   - Sin necesidad de instalación
   - Compatible con cualquier navegador moderno
   - Privacidad garantizada (100% procesamiento local)

## 📖 Cómo Usar la Herramienta

### Opción 1: Usar en Línea (Recomendado)
1. Abrir https://gamepad-diagnostic.vercel.app en el navegador
2. Conectar el control por USB o Bluetooth
3. Presionar cualquier botón del control para activar la detección
4. Realizar las pruebas siguiendo las instrucciones en pantalla

### Opción 2: Usar Localmente
1. Descargar `index.html` desde GitHub
2. Abrir el archivo en cualquier navegador moderno
3. Conectar el control y presionar cualquier botón
4. Realizar las pruebas siguiendo las instrucciones

### Pruebas Recomendadas

#### ✅ Prueba de Botones
- Presionar cada botón individualmente
- Verificar que se ilumine en verde
- Revisar que el valor llegue a 1.00

#### ✅ Prueba de Centro
- Soltar ambos sticks completamente
- Verificar que los puntos verdes estén en el centro
- Los valores X e Y deben estar cerca de 0.000

#### ✅ Prueba de Rango Completo
- Mover cada stick en círculos completos
- El punto verde debe alcanzar los bordes del círculo
- La magnitud debe llegar a 0.95 o superior
- Debe marcar "✓ Alcanza el borde"

#### ✅ Prueba de Precisión
- Mover los sticks lentamente en cada dirección
- Verificar cambios suaves en los valores
- Probar movimientos diagonales

#### ✅ Prueba de Drift
- Dejar los sticks en reposo durante 3+ segundos
- NO debe aparecer advertencia amarilla
- Los valores deben permanecer estables cerca de 0.000

#### ✅ Generar Diagnóstico ⭐ NUEVO
- **Opción 1**: Esperar 30 segundos para diagnóstico automático
- **Opción 2**: Presionar botón "Generar Diagnóstico" en cualquier momento
- Revisar la puntuación de salud (0-100)
- Leer los problemas detectados
- Seguir las recomendaciones proporcionadas

## 🎨 Características de Diseño

### Interfaz Visual
- **Tema**: Diseño profesional tipo dashboard
- **Paleta de colores**: Gris oscuro (#0f172a) con acentos azules corporativos
- **Efectos sutiles**: Sombras y gradientes suaves
- **Feedback visual inmediato**: Colores y animaciones
- **Responsive**: Adapta a diferentes tamaños de pantalla
- **Tipografía profesional**: Fuentes del sistema nativas

### Código de Colores
- 🟢 **Verde (#10b981)**: Conectado, funcionando correctamente, pruebas exitosas
- 🔴 **Rojo (#ef4444)**: Desconectado, error crítico
- 🟡 **Amarillo (#f59e0b)**: Advertencia (drift detectado, rango incompleto)
- 🔵 **Azul (#3b82f6)**: Información, progreso normal
- ⚪ **Gris (#64748b)**: Neutro, pendiente de prueba

## 📊 Interpretación de Resultados

### Valores Normales

| Parámetro | En Reposo | Al Máximo |
|-----------|-----------|-----------|
| Posición X/Y | ≈ 0.000 | ±1.000 |
| Magnitud | < 0.100 | ≥ 0.950 |
| Botones | 0.00 | 1.00 |

### Indicadores de Problemas

⚠️ **Drift detectado**
- El stick se mueve solo
- Valores fluctúan cuando está en reposo
- Aparece advertencia amarilla

⚠️ **No alcanza el máximo**
- Magnitud < 0.95 al mover completamente
- Puede indicar desgaste mecánico

⚠️ **Descentrado**
- Valores > 0.100 en reposo
- Puede necesitar calibración

⚠️ **Botón no responde**
- No se ilumina al presionar
- Valor permanece en 0.00

### Puntuación de Salud del Control ⭐ NUEVO

| Puntuación | Estado | Color | Significado |
|------------|--------|-------|-------------|
| 90-100 | EXCELENTE | 🟢 Verde | Control en perfectas condiciones |
| 70-89 | BUENO | 🔵 Azul | Control funcional con desgaste mínimo |
| 50-69 | REGULAR | 🟡 Amarillo | Control con problemas notables |
| 0-49 | DEFICIENTE | 🔴 Rojo | Control requiere reparación o reemplazo |

**Cálculo de Puntuación:**
- **30 puntos**: Botones probados (% de botones funcionando)
- **30 puntos**: Rango de sticks (alcance del 90%+ en ambos)
- **25 puntos**: Ausencia de drift
- **15 puntos**: Centrado correcto de sticks

## 🔍 Detalles Técnicos

### API de Gamepad
```javascript
navigator.getGamepads() // Obtiene array de gamepads conectados
gamepad.buttons[]      // Array de objetos de botones
gamepad.axes[]         // Array de valores de ejes
```

### Mapeo de Ejes
- **Eje 0**: Stick izquierdo - Horizontal
- **Eje 1**: Stick izquierdo - Vertical
- **Eje 2**: Stick derecho - Horizontal
- **Eje 3**: Stick derecho - Vertical

### Cálculos
```javascript
// Magnitud (distancia desde el centro)
magnitude = √(x² + y²)

// Ángulo en grados
angle = atan2(y, x) × (180 / π)

// Conversión de coordenadas para visualización
posX = ((x + 1) / 2) × 100%
posY = ((y + 1) / 2) × 100%
```

### Sistema de Detección de Drift
- Buffer circular de 180 muestras (3 segundos a 60fps)
- Cálculo de promedio de posición
- Umbral de detección: 0.15 unidades de magnitud

## 🌐 Compatibilidad

### Navegadores Soportados
- ✅ Google Chrome (recomendado)
- ✅ Microsoft Edge
- ✅ Firefox
- ✅ Opera
- ⚠️ Safari (soporte limitado de Gamepad API)

### Controles Compatibles
- Xbox One / Xbox Series X|S
- PlayStation 4 / PlayStation 5 (DualShock 4 / DualSense)
- Nintendo Switch Pro Controller
- Controles genéricos USB/Bluetooth
- Joysticks y gamepads estándar

### Sistemas Operativos
- ✅ Windows 10/11 (probado)
- ✅ macOS (con navegador compatible)
- ✅ Linux (con drivers apropiados)

## 📝 Notas Adicionales

### Zona Muerta (Dead Zone)
- Representada por el círculo punteado amarillo
- Típicamente 10-20% del rango total
- Área donde pequeños movimientos no registran
- Previene drift en controles de calidad

### Actualización en Tiempo Real
- Frecuencia: 60 frames por segundo
- Sistema: requestAnimationFrame
- Latencia mínima para feedback instantáneo

### Privacidad
- Todo el procesamiento es local en el navegador
- No se envían datos a servidores externos
- No requiere conexión a internet después de cargar

## 🚀 Mejoras Futuras Potenciales

### Funcionalidades
- [ ] Exportar reporte de diagnóstico en PDF/JSON
- [ ] Gráficos de historial de posición
- [ ] Prueba de vibración/rumble
- [ ] Calibración asistida
- [ ] Comparación con valores ideales
- [ ] Pruebas de latencia de entrada
- [ ] Soporte para controles especializados (volantes, HOTAS)

### Internacionalización
- [ ] Soporte multi-idioma (Español, Inglés, Portugués, etc.)
- [ ] Detección automática del idioma del navegador

### Analytics y Estadísticas (Opcionales)
- [ ] Contador de visitas
- [ ] Estadísticas de uso anónimas
- [ ] Base de datos de controles conocidos

## 👨‍💻 Desarrollado Por

**Alex**
- Desarrollado con [Claude Code](https://claude.ai/claude-code) (Sonnet 4.5)
- Fecha: Febrero 2026
- Repositorio: [GitHub](https://github.com/tu-usuario/gamepad-diagnostic-tool)

## 🌐 Enlaces

- **Demo en Vivo**: https://gamepad-diagnostic.vercel.app
- **Código Fuente**: https://github.com/tu-usuario/gamepad-diagnostic-tool
- **Issues/Bugs**: https://github.com/tu-usuario/gamepad-diagnostic-tool/issues
- **Documentación API**: [Gamepad API MDN](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API)

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

---

## 💡 Uso

**En línea**: Visita https://gamepad-diagnostic.vercel.app
**Local**: Descarga `index.html` y ábrelo en tu navegador
**Documentación completa**: Ver [README.md](README.md)
