# Gamepad Diagnostic Tool

> Herramienta profesional de diagnóstico para controles de videojuegos con análisis automático de salud

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Deployed on Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?logo=vercel)](https://vercel.com)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

Una aplicación web moderna y autónoma para diagnosticar y analizar el funcionamiento de controles de videojuegos. No requiere instalación, sin dependencias externas, 100% local en el navegador.

## 🚀 Demo en Vivo

**[🎮 Prueba la Herramienta Aquí](https://gamepad-diagnostic.vercel.app)** ← Click para usar ahora

> Simplemente abre el enlace, conecta tu control y presiona cualquier botón. ¡Así de fácil!

## 🌟 Características Principales

### 🔍 Sistema de Diagnóstico Automático
- **Puntuación de Salud (0-100)**: Calificación automática del estado general del control
- **Diagnóstico en Tiempo Real**: Tracking continuo del progreso de las pruebas
- **Análisis Automático**: Reporte completo generado automáticamente tras 30 segundos
- **Diagnóstico Manual**: Genera reportes cuando lo necesites con un clic
- **Recomendaciones Personalizadas**: Sugerencias específicas según los problemas detectados

### 🎮 Pruebas Exhaustivas
- ✅ **Botones y Triggers**: Prueba todos los botones con feedback visual instantáneo
- ✅ **Sticks Analógicos 2D**: Visualización interactiva con punto de posición en tiempo real
- ✅ **Detección de Drift**: Identifica movimiento involuntario de los sticks
- ✅ **Rango de Movimiento**: Verifica que los sticks alcancen su deflexión máxima
- ✅ **Verificación de Centrado**: Confirma la posición de reposo correcta
- ✅ **Análisis de Sensibilidad**: Medición precisa de magnitud y ángulos

### 🎨 Diseño Profesional
- Interfaz tipo dashboard corporativo
- Paleta de colores oscura y elegante
- Indicadores visuales claros (✓ ⚠ ✗ ⏳)
- Barras de progreso animadas
- Responsive design para todos los dispositivos

## 🚀 Inicio Rápido

### Opción 1: Usar en Línea (Recomendado)
**¡La forma más fácil!** No necesitas descargar nada:

1. **Abre el enlace**: [https://gamepad-diagnostic.vercel.app](https://gamepad-diagnostic.vercel.app)
2. **Conecta tu control** (USB o Bluetooth)
3. **Presiona cualquier botón** → ¡Listo!

### Opción 2: Descargar y Usar Localmente
1. Descarga el archivo `index.html` desde [GitHub](https://github.com/tu-usuario/gamepad-diagnostic-tool)
2. Abre el archivo en tu navegador (Chrome, Edge, Firefox)
3. Conecta tu control y presiona cualquier botón

### Opción 3: Clonar el Repositorio
```bash
# Clona el repositorio
git clone https://github.com/tu-usuario/gamepad-diagnostic-tool.git
cd gamepad-diagnostic-tool

# Abre index.html en tu navegador
# O sirve localmente con cualquier servidor HTTP
python -m http.server 8000
# Luego visita: http://localhost:8000
```

## 📖 Cómo Usar

### 1️⃣ Conectar el Control
- Conecta tu gamepad por USB o empareja por Bluetooth
- La herramienta lo detectará automáticamente
- El panel de diagnóstico aparecerá cuando presiones cualquier botón

### 2️⃣ Realizar las Pruebas
- **Botones**: Presiona cada botón al menos una vez
- **Sticks**: Mueve ambos sticks en círculos completos
- **Drift**: Suelta los sticks y déjalos en reposo 3+ segundos
- **Triggers**: Presiona gradualmente L2/R2 (LT/RT)

### 3️⃣ Obtener el Diagnóstico
**Opción A - Automático:**
- Espera 30 segundos mientras pruebas el control
- El diagnóstico se generará automáticamente

**Opción B - Manual:**
- Presiona el botón "Generar Diagnóstico" cuando quieras
- Puedes generar múltiples diagnósticos

### 4️⃣ Interpretar los Resultados

#### Puntuación de Salud
| Rango | Estado | Significado |
|-------|--------|-------------|
| 90-100 | 🟢 **EXCELENTE** | Control en perfectas condiciones |
| 70-89 | 🔵 **BUENO** | Control funcional con desgaste mínimo |
| 50-69 | 🟡 **REGULAR** | Control con problemas que requieren atención |
| 0-49 | 🔴 **DEFICIENTE** | Control requiere reparación o reemplazo |

#### Componentes Evaluados
- **Botones (30%)**: Porcentaje de botones probados y funcionales
- **Rango de Sticks (30%)**: Alcance del 90%+ en deflexión máxima
- **Ausencia de Drift (25%)**: Sin movimiento involuntario
- **Centrado (15%)**: Posición de reposo correcta

## 🎯 Casos de Uso

- 🛠️ **Compra de Control Usado**: Verifica el estado antes de comprar
- 🔧 **Mantenimiento Preventivo**: Monitorea el desgaste de tu control
- 📦 **Garantías**: Documenta problemas para reclamaciones
- 🎮 **Gaming Competitivo**: Asegura rendimiento óptimo
- 🏆 **Torneos**: Valida que los controles estén en condiciones justas

## 🔧 Tecnologías

- **HTML5**: Estructura de la aplicación
- **CSS3**: Estilos modernos con gradientes y animaciones
- **JavaScript ES6+**: Lógica de la aplicación
- **Gamepad API**: Acceso nativo a controles de juego
- **SVG**: Gráficos vectoriales para el medidor de salud
- **RequestAnimationFrame**: Renderizado a 60 FPS

## 🌐 Compatibilidad

### Navegadores Soportados
| Navegador | Versión Mínima | Estado |
|-----------|----------------|--------|
| Chrome | 21+ | ✅ Recomendado |
| Edge | 12+ | ✅ Recomendado |
| Firefox | 29+ | ✅ Soportado |
| Opera | 15+ | ✅ Soportado |
| Safari | 10.1+ | ⚠️ Soporte limitado |

### Controles Compatibles
- ✅ Xbox One / Series X|S
- ✅ PlayStation 4 / 5 (DualShock 4 / DualSense)
- ✅ Nintendo Switch Pro Controller
- ✅ Logitech F310/F710
- ✅ Controles genéricos USB/Bluetooth
- ✅ La mayoría de gamepads estándar

### Sistemas Operativos
- ✅ Windows 10/11
- ✅ macOS 10.15+
- ✅ Linux (Ubuntu, Fedora, etc.)
- ✅ Chrome OS

## 📊 Características Técnicas

### Detección de Problemas
- **Drift Detection**: Algoritmo con buffer de 180 muestras (3s @ 60fps)
- **Dead Zone Visualization**: Zona muerta del 10-20% visible
- **Range Analysis**: Detección de deflexión máxima con umbral de 0.90
- **Center Calibration**: Tolerancia de ±0.15 unidades

### Rendimiento
- 🚀 60 FPS de actualización
- 📦 Archivo único de ~50KB
- ⚡ Carga instantánea
- 💾 Sin almacenamiento de datos
- 🔒 100% privado y local

## 🌐 Deployment

Esta herramienta está desplegada y disponible públicamente en:

### Vercel (Producción)
- **URL**: [https://gamepad-diagnostic.vercel.app](https://gamepad-diagnostic.vercel.app)
- **Deployment**: Automático desde rama `main`
- **CDN**: Global con alta disponibilidad
- **HTTPS**: Habilitado por defecto
- **Actualizaciones**: Inmediatas con cada push a GitHub

### GitHub Repository
- **Código fuente**: [https://github.com/tu-usuario/gamepad-diagnostic-tool](https://github.com/tu-usuario/gamepad-diagnostic-tool)
- **Issues**: Reportes de bugs y sugerencias
- **Releases**: Versiones etiquetadas

### Hacer tu Propio Deployment

#### Deploy en Vercel (Recomendado)
1. Haz fork de este repositorio
2. Ve a [vercel.com](https://vercel.com)
3. Click en "New Project"
4. Importa tu fork desde GitHub
5. Click en "Deploy" ✨

#### Deploy en Netlify
1. Haz fork de este repositorio
2. Ve a [netlify.com](https://netlify.com)
3. Click en "New site from Git"
4. Conecta tu GitHub y selecciona el repo
5. Click en "Deploy site" ✨

#### GitHub Pages
1. Ve a Settings > Pages en tu repositorio
2. Source: Selecciona rama `main`
3. Click en "Save"
4. Tu sitio estará en: `https://tu-usuario.github.io/gamepad-diagnostic-tool/`

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para cambios importantes:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

### Ideas para Contribuir
- 🌍 Traducciones a otros idiomas
- 📱 Mejoras en responsive design
- 🎨 Temas de color adicionales
- 📊 Exportar reportes en PDF/JSON
- 🎮 Soporte para controles especializados (volantes, HOTAS)
- 📈 Gráficos históricos de rendimiento
- 🔊 Prueba de vibración/rumble

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo [LICENSE](LICENSE) para más detalles.

## 👨‍💻 Autor

**Alex**
- Desarrollado con [Claude Code](https://claude.ai/claude-code) (Sonnet 4.5)
- Fecha: Febrero 2026

## 🙏 Agradecimientos

- API de Gamepad de HTML5 por hacer esto posible
- La comunidad de desarrolladores web
- Todos los usuarios que prueben y mejoren esta herramienta

## 📞 Soporte

¿Encontraste un bug o tienes una sugerencia?
- 🐛 [Reportar un problema](https://github.com/tu-usuario/gamepad-diagnostic-tool/issues)
- 💡 [Solicitar una característica](https://github.com/tu-usuario/gamepad-diagnostic-tool/issues)

## 🔗 Enlaces Útiles

- [Gamepad API Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API)
- [HTML5 Game Controller Support](https://www.html5gamedevs.com/topic/9471-gamepad-api/)

---

<p align="center">
  Hecho con ❤️ para la comunidad gamer
</p>

<p align="center">
  ⭐ Si te resultó útil, dale una estrella al proyecto
</p>
