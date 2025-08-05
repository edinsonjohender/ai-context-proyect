# Restricciones y Limitaciones del Proyecto

## Restricciones Técnicas

### Versiones y Compatibilidad
- **Node.js**: >= 18.0.0 (LTS) - Requerido para características ES2022
- **npm**: >= 9.0.0
- **React**: 18.x - No actualizar a versiones alpha/beta
- **TypeScript**: 5.x - Modo strict habilitado
- **PostgreSQL**: >= 14 - Requerido para funciones JSON mejoradas
- **Redis**: >= 7.0 - Para pub/sub y streams

### Navegadores Soportados
- Chrome/Edge: Últimas 2 versiones
- Firefox: Últimas 2 versiones  
- Safari: >= 14
- Mobile: iOS Safari >= 14, Chrome Android >= 100

### Limitaciones de Infraestructura
- **AWS Region**: us-east-1 (principal), us-west-2 (DR)
- **Máximo tamaño de request**: 10MB (configurable para uploads)
- **Timeout de API**: 30 segundos
- **Límite de memoria por Lambda**: 3GB
- **Tamaño máximo de imagen**: 5MB
- **Formatos de imagen permitidos**: JPEG, PNG, WebP

## Dependencias Externas

### Servicios Críticos
1. **Stripe**
   - Versión API: 2023-10-16
   - Webhook timeout: 20 segundos
   - Modo test en desarrollo
   - Limitación: No disponible en ciertos países

2. **AWS Services**
   - S3: Almacenamiento de imágenes
   - SES: Emails transaccionales (límite 50k/día)
   - CloudFront: CDN (cache 24h para imágenes)
   - RDS: Base de datos (t3.medium mínimo)

3. **SendGrid** (backup para emails)
   - Plan: Pro (100k emails/mes)
   - Rate limit: 1000 emails/minuto

4. **Cloudflare**
   - Plan: Pro
   - DDoS protection habilitado
   - Rate limiting: 100 req/min por IP

### Integraciones de Terceros
- **Google OAuth**: Client ID fijo, no rotar sin coordinación
- **Facebook Login**: App en modo producción
- **Google Analytics**: GA4 solamente
- **Sentry**: Plan Team, 100k eventos/mes

## Restricciones de Seguridad

### Autenticación y Autorización
- Contraseñas: Mínimo 8 caracteres, 1 mayúscula, 1 número
- Sesiones: Expiración en 7 días de inactividad
- 2FA: Obligatorio para vendedores y admins
- API Keys: Rotación cada 90 días

### Manejo de Datos
- PII encriptado en base de datos (AES-256)
- Logs: No incluir datos sensibles
- Backups: Encriptados, retención 30 días
- GDPR: Right to deletion en 30 días

### Cumplimiento
- PCI DSS: No almacenar datos de tarjetas
- OWASP Top 10: Auditoría trimestral
- Penetration testing: Anual
- ISO 27001: En proceso de certificación

## Restricciones de Negocio

### Límites Operacionales
- Vendedores por cuenta: 1 (multi-tienda en roadmap)
- Productos por vendedor: 10,000 máximo
- Imágenes por producto: 10 máximo
- Categorías anidadas: 3 niveles máximo
- Items en carrito: 50 máximo

### Restricciones Financieras
- Comisión mínima: 5%
- Comisión máxima: 10%
- Monto mínimo de compra: $10 USD
- Monto máximo por transacción: $10,000 USD
- Payout mínimo a vendedores: $50 USD

### Restricciones Geográficas
- Países soportados: USA, México, Colombia, Chile (fase 1)
- Monedas: USD, MXN, COP, CLP
- Idiomas: Español, Inglés, Portugués
- Zonas horarias: Todas las americanas

## Limitaciones de Desarrollo

### Estándares de Código
- Coverage mínimo: 80% para merge a main
- Complejidad ciclomática: Máximo 10
- Tamaño de función: Máximo 50 líneas
- Archivo TypeScript: Máximo 300 líneas
- Build time: Máximo 5 minutos

### Proceso de Deployment
- Ventanas de mantenimiento: Domingos 2-4 AM EST
- Rollback automático: Si error rate > 5%
- Canary deployment: 10% inicial
- Feature flags: Obligatorio para features grandes

### Gestión de Branches
- Protección en main y develop
- PRs requieren 2 aprobaciones
- No force push permitido
- Squash merge solamente

## Limitaciones de Performance

### Frontend
- Bundle size: < 500KB (gzipped)
- Lighthouse score: > 90
- First Contentful Paint: < 1.5s
- Time to Interactive: < 3s
- Cumulative Layout Shift: < 0.1

### Backend
- Response time p50: < 100ms
- Response time p99: < 500ms
- Throughput: 1000 RPS por instancia
- Error rate: < 0.1%
- CPU usage: < 70% sostenido

### Base de Datos
- Conexiones concurrentes: 100 max
- Query timeout: 30 segundos
- Índices: Máximo 10 por tabla
- Tamaño de tabla: Particionamiento si > 10GB

## Deuda Técnica Conocida

### A Resolver en Q1 2025
1. Migrar de Express a Fastify (performance)
2. Implementar GraphQL para queries complejas
3. Separar servicio de notificaciones
4. Actualizar a React 19 cuando sea estable

### A Resolver en Q2 2025
1. Migrar a Kubernetes (de ECS)
2. Implementar event sourcing completo
3. Cache distribuido con Redis Cluster
4. Microservicios para analytics

## Excepciones y Workarounds

### Temporales (Eliminar antes de v2.0)
- Rate limiting deshabilitado para IPs de oficina
- Validación de email relajada para testing
- Compresión de imágenes cliente-side (mover a Lambda)
- Cache invalidation manual para productos

### Permanentes
- IE11 no soportado (decisión de negocio)
- WebSockets no disponibles en plan básico
- Uploads directos a S3 (no a través de API)
- Búsqueda limitada a 1000 resultados