# Guía de Contribución

¡Gracias por tu interés en contribuir al Gamepad Diagnostic Tool! 🎮

## Cómo Contribuir

### Reportar Bugs 🐛

Si encuentras un bug, por favor abre un [issue](https://github.com/tu-usuario/gamepad-diagnostic-tool/issues) con:

- **Título descriptivo**: Resume el problema en pocas palabras
- **Descripción detallada**: Explica qué esperabas vs qué ocurrió
- **Pasos para reproducir**: Lista los pasos exactos para recrear el bug
- **Información del sistema**:
  - Navegador y versión
  - Sistema operativo
  - Modelo de control usado
  - Screenshot si es relevante

### Sugerir Mejoras 💡

Las sugerencias de nuevas características son bienvenidas. Abre un issue con:

- **Título claro**: Describe la característica en pocas palabras
- **Motivación**: Explica por qué sería útil
- **Descripción**: Detalla cómo debería funcionar
- **Alternativas**: Menciona otras formas de resolver el problema

### Pull Requests 🔧

#### Proceso

1. **Fork** el repositorio
2. **Crea una rama** desde `main`:
   ```bash
   git checkout -b feature/nombre-descriptivo
   ```
3. **Haz tus cambios** siguiendo las guías de estilo
4. **Prueba** tus cambios exhaustivamente
5. **Commit** con mensajes descriptivos:
   ```bash
   git commit -m "feat: agregar soporte para controles HOTAS"
   ```
6. **Push** a tu fork:
   ```bash
   git push origin feature/nombre-descriptivo
   ```
7. **Abre un Pull Request** con descripción detallada

#### Guías de Estilo

**JavaScript:**
- Usa `const` y `let`, no `var`
- Indentación de 4 espacios
- Nombres descriptivos en camelCase
- Comenta código complejo
- Evita funciones muy largas (max ~50 líneas)

**CSS:**
- Indentación de 4 espacios
- Nombres de clase en kebab-case
- Agrupa propiedades relacionadas
- Usa variables CSS para colores cuando sea posible
- Comenta secciones principales

**HTML:**
- Indentación de 4 espacios
- Usa atributos semánticos
- Mantén la estructura organizada

#### Checklist para Pull Requests

- [ ] El código sigue las guías de estilo del proyecto
- [ ] Los cambios han sido probados en múltiples navegadores
- [ ] Los cambios han sido probados con diferentes controles
- [ ] La funcionalidad existente no se rompe
- [ ] Los comentarios explican código complejo
- [ ] El commit tiene un mensaje descriptivo
- [ ] La PR tiene una descripción clara de los cambios

## Áreas de Contribución

### Alta Prioridad 🔥
- Traducciones a otros idiomas
- Mejoras de accesibilidad
- Corrección de bugs críticos
- Soporte para más tipos de controles

### Prioridad Media 📊
- Optimizaciones de rendimiento
- Mejoras de UI/UX
- Exportar reportes (PDF, JSON)
- Modo oscuro/claro toggleable

### Ideas Futuras 💭
- Prueba de vibración/rumble
- Gráficos históricos
- Comparación entre controles
- Base de datos de controles conocidos
- Tests de latencia

## Código de Conducta

Este proyecto adhiere al [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/).

### Nuestros Estándares

**Comportamiento positivo:**
- Ser respetuoso con diferentes opiniones
- Aceptar críticas constructivas
- Enfocarse en lo mejor para la comunidad
- Mostrar empatía hacia otros miembros

**Comportamiento inaceptable:**
- Lenguaje ofensivo o imágenes inapropiadas
- Trolling, insultos o ataques personales
- Acoso público o privado
- Publicar información privada sin permiso

## Preguntas

¿Tienes preguntas sobre cómo contribuir? Abre un issue con la etiqueta "question" o contáctanos directamente.

## Licencia

Al contribuir, aceptas que tus contribuciones serán licenciadas bajo la Licencia MIT del proyecto.

---

¡Gracias por ayudar a mejorar el Gamepad Diagnostic Tool! 🙏
