# ADR-0001: Plantilla para Decisiones Arquitectónicas

**Fecha**: YYYY-MM-DD  
**Estado**: [Propuesta | Aceptada | Rechazada | Deprecada | Reemplazada por ADR-XXXX]  
**Deciders**: [Lista de personas involucradas en la decisión]  
**Etiquetas**: [arquitectura, frontend, backend, seguridad, performance, etc.]

## Contexto y Problema

[Describe el contexto y el problema que necesita ser resuelto. ¿Qué motivó esta decisión? ¿Cuál es el impacto de no tomar una decisión?]

## Drivers de Decisión

* [Driver 1: ej. Necesidad de escalar horizontalmente]
* [Driver 2: ej. Reducir complejidad operacional]
* [Driver 3: ej. Mejorar tiempo de respuesta]
* [Driver 4: ej. Cumplir con requisitos de seguridad]

## Opciones Consideradas

* **Opción 1**: [Nombre descriptivo]
* **Opción 2**: [Nombre descriptivo]
* **Opción 3**: [Nombre descriptivo]

## Decisión

**Opción elegida**: "[Opción X]", porque [justificación resumida].

### Descripción Detallada

[Explicación detallada de la solución elegida, incluyendo aspectos técnicos relevantes, diagramas si es necesario, y cómo se implementará]

## Consecuencias

### Positivas

* [Consecuencia positiva 1]
* [Consecuencia positiva 2]
* [Consecuencia positiva 3]

### Negativas

* [Consecuencia negativa 1 y posible mitigación]
* [Consecuencia negativa 2 y posible mitigación]

### Neutrales

* [Cambios que no son ni positivos ni negativos]
* [Impactos que requieren adaptación pero no son problemáticos]

## Análisis de Opciones

### Opción 1: [Nombre]

**Pros:**
* [Ventaja 1]
* [Ventaja 2]

**Contras:**
* [Desventaja 1]
* [Desventaja 2]

**Costo estimado:** [Tiempo/Recursos/Dinero]
**Riesgo:** [Bajo/Medio/Alto]

### Opción 2: [Nombre]

**Pros:**
* [Ventaja 1]
* [Ventaja 2]

**Contras:**
* [Desventaja 1]
* [Desventaja 2]

**Costo estimado:** [Tiempo/Recursos/Dinero]
**Riesgo:** [Bajo/Medio/Alto]

### Opción 3: [Nombre]

**Pros:**
* [Ventaja 1]
* [Ventaja 2]

**Contras:**
* [Desventaja 1]
* [Desventaja 2]

**Costo estimado:** [Tiempo/Recursos/Dinero]
**Riesgo:** [Bajo/Medio/Alto]

## Plan de Implementación

1. **Fase 1**: [Descripción y timeline]
2. **Fase 2**: [Descripción y timeline]
3. **Fase 3**: [Descripción y timeline]

### Criterios de Éxito

* [Métrica 1 que indicará éxito]
* [Métrica 2 que indicará éxito]
* [Métrica 3 que indicará éxito]

## Referencias

* [Link a documentación relevante]
* [Link a discusión en Slack/Teams]
* [Link a issue/ticket relacionado]
* [Papers o artículos técnicos consultados]

---

## Ejemplo de Uso Real: ADR-0002-autenticacion-jwt-vs-sessions

**Fecha**: 2025-01-15  
**Estado**: Aceptada  
**Deciders**: Juan Pérez (Tech Lead), María García (Security), Carlos López (Backend)  
**Etiquetas**: seguridad, autenticación, backend

### Contexto y Problema

Necesitamos implementar un sistema de autenticación para nuestra plataforma de marketplace. El sistema debe soportar múltiples dispositivos por usuario, ser escalable horizontalmente, y mantener un balance entre seguridad y experiencia de usuario.

### Drivers de Decisión

* Escalabilidad horizontal sin estado compartido
* Soporte para aplicaciones móviles futuras
* Facilidad de implementación de refresh tokens
* Cumplimiento con estándares de seguridad OWASP

### Opciones Consideradas

* **Opción 1**: Sesiones tradicionales con Redis
* **Opción 2**: JWT con refresh tokens
* **Opción 3**: OAuth2 con provider propio

### Decisión

**Opción elegida**: "JWT con refresh tokens", porque ofrece el mejor balance entre escalabilidad, seguridad y facilidad de implementación para nuestro contexto multi-cliente.

### Descripción Detallada

Implementaremos JWT (JSON Web Tokens) con el siguiente esquema:
- Access tokens con expiración de 15 minutos
- Refresh tokens con expiración de 7 días
- Almacenamiento de refresh tokens en Redis para revocación
- Rotación de refresh tokens en cada uso

```javascript
// Estructura del JWT
{
  "sub": "user-uuid",
  "email": "user@example.com",
  "role": "buyer|vendor|admin",
  "iat": 1642444800,
  "exp": 1642445700
}
```

### Consecuencias

#### Positivas
* Stateless authentication permite escalar sin compartir estado
* Fácil integración con futuras apps móviles
* Reduce carga en base de datos

#### Negativas
* No se pueden revocar access tokens inmediatamente (mitigado con corta duración)
* Mayor complejidad en el manejo de refresh tokens

#### Neutrales
* Requiere educación del equipo en mejores prácticas JWT
* Necesidad de rotar secretos periódicamente