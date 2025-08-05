# AI Context Project - Sistema de Memoria Externa para Herramientas AI

## 🎯 Propósito

Este repositorio contiene una estructura estandarizada de archivos diseñada para actuar como "memoria externa" para herramientas de desarrollo asistido por IA como Claude Code, GitHub Copilot, y otras. Permite mantener contexto coherente entre sesiones de trabajo, asegurando que las herramientas AI comprendan la arquitectura, estándares y decisiones del proyecto.

## 🚀 ¿Por qué usar AI Context?

### Problemas que resuelve:
- **Pérdida de contexto**: Las herramientas AI olvidan el contexto entre sesiones
- **Inconsistencia**: Diferentes respuestas para el mismo problema en distintas sesiones
- **Repetición**: Tener que explicar la arquitectura y reglas del proyecto cada vez
- **Desalineación**: El código generado no sigue los estándares del equipo

### Beneficios:
- ✅ Respuestas consistentes y alineadas con tu proyecto
- ✅ Código generado que sigue tus convenciones
- ✅ Tests que siguen tu estrategia definida
- ✅ Documentación coherente con tu estilo
- ✅ Decisiones arquitectónicas respetadas

## 📁 Estructura

```
ai/
├── manifest.yml                # Define prioridades de lectura para la AI
├── purpose.md                  # Visión y objetivos del proyecto
├── glossary.yml                # Términos del dominio y definiciones
├── requirements.yml            # Requisitos funcionales y no funcionales
├── constraints.md              # Limitaciones técnicas y de negocio
├── coding_guidelines.md        # Estándares de código y convenciones
├── test_strategy.md            # Estrategia y criterios de testing
├── architecture.md             # Arquitectura y decisiones técnicas
├── decisions/
│   └── ADR-0001-template.md    # Plantilla para decisiones arquitectónicas
├── tasks/
│   └── backlog.yml             # Estado actual de tareas y prioridades
├── sessions/
│   └── YYYY-MM-DD.md           # Registro de sesiones de desarrollo
├── prompts/
│   ├── system.md               # Prompt base para la AI
│   └── refactoring.md          # Prompt especializado para refactoring
└── tools/
    └── tools.yml               # Herramientas y configuraciones del proyecto
```

## 🛠️ Cómo Usar

### 1. Clonar y Personalizar

```bash
# Clonar el repositorio
git clone https://github.com/edinsonjohender/ai-context-proyect.git
cd ai-context-proyect

# Copiar la estructura ai/ a tu proyecto
cp -r ai/ /ruta/a/tu/proyecto/

# Personalizar los archivos para tu proyecto
# Edita cada archivo reemplazando el contenido de ejemplo
```

### 2. Configurar tu Herramienta AI

#### Para Claude Code:
```bash
# En la raíz de tu proyecto
claude-code --context-dir ./ai
```

#### Para GitHub Copilot:
Los archivos serán detectados automáticamente si están en el repositorio.

#### Para otras herramientas:
Consulta la documentación específica sobre cómo proporcionar contexto.

### 3. Mantener Actualizado

Es crucial mantener estos archivos actualizados:

- **Después de cada sprint**: Actualiza `tasks/backlog.yml`
- **Al tomar decisiones arquitectónicas**: Crea un nuevo ADR
- **Al cambiar dependencias**: Actualiza `constraints.md`
- **Al definir nuevos estándares**: Actualiza `coding_guidelines.md`

## 📝 Archivos Clave

### manifest.yml
Define qué archivos debe leer la AI primero. Personaliza las prioridades según tu proyecto.

### purpose.md
Explica el "por qué" de tu proyecto. Incluye:
- Visión y objetivos
- Usuarios objetivo
- Métricas de éxito
- Alcance del proyecto

### architecture.md
Documenta las decisiones técnicas importantes:
- Diagramas de arquitectura
- Patrones utilizados
- Estructura de microservicios
- Flujos de datos

### coding_guidelines.md
Define cómo debe escribirse el código:
- Convenciones de nombres
- Estructura de archivos
- Patrones a seguir
- Ejemplos de código

## 🔧 Ejemplo de Uso

### Caso 1: Generar un nuevo componente

```markdown
Usuario: "Necesito crear un componente de tabla paginada para productos"

AI (con contexto): *Genera un componente siguiendo:*
- Las convenciones de nombres definidas en coding_guidelines.md
- Los patrones de React establecidos
- El sistema de diseño documentado
- Con tests según test_strategy.md
```

### Caso 2: Resolver un bug

```markdown
Usuario: "El sistema de pagos está fallando con algunos montos"

AI (con contexto): *Analiza basándose en:*
- La arquitectura de pagos en architecture.md
- Las limitaciones conocidas en constraints.md
- Bugs similares en tasks/backlog.yml
- Las decisiones previas en decisions/
```

## 🤝 Contribuir

### ¿Encontraste una mejora?

1. Fork el repositorio
2. Crea una rama: `git checkout -b mejora/nueva-funcionalidad`
3. Commit: `git commit -m 'feat: agregar nueva sección X'`
4. Push: `git push origin mejora/nueva-funcionalidad`
5. Abre un Pull Request

### Ideas para contribuir:

- [ ] Plantillas adicionales para diferentes tipos de proyectos
- [ ] Integración con más herramientas AI
- [ ] Scripts de automatización para mantener archivos actualizados
- [ ] Ejemplos para diferentes lenguajes/frameworks
- [ ] Herramienta CLI para gestionar el contexto

## 📋 Mejores Prácticas

1. **Sé específico**: Usa ejemplos reales de tu proyecto, no genéricos
2. **Mantén actualizado**: Revisa los archivos al menos cada sprint
3. **Documenta decisiones**: Usa ADRs para decisiones importantes
4. **Incluye anti-patterns**: Documenta qué NO hacer
5. **Versionado**: Considera versionar cambios significativos en el contexto

## 🎓 Recursos Adicionales

- [Architectural Decision Records](https://adr.github.io/)
- [Claude Code Documentation](https://docs.anthropic.com/claude-code)
- [GitHub Copilot Best Practices](https://docs.github.com/copilot)
- [Conventional Commits](https://www.conventionalcommits.org/)

## 📄 Licencia

Este proyecto está bajo la licencia MIT. Ver archivo [LICENSE](LICENSE) para más detalles.

## 🙏 Agradecimientos

- Inspirado en las mejores prácticas de documentación de proyectos open source
- Basado en experiencias reales trabajando con herramientas AI
- Agradecimientos a la comunidad por sus sugerencias y feedback

---

**¿Preguntas?** Abre un [issue](https://github.com/edinsonjohender/ai-context-proyect/issues)

**¿Te ha sido útil?** ⭐ Dale una estrella al repositorio