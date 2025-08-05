# Arquitectura del Sistema - MarketPlace Pro

## Vista General

### Arquitectura de Alto Nivel
```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend (React)                         │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │  Customer   │  │    Vendor    │  │       Admin Panel      │ │
│  │     SPA     │  │  Dashboard   │  │         SPA            │ │
│  └─────────────┘  └──────────────┘  └────────────────────────┘ │
└─────────────────────────────┬───────────────────────────────────┘
                              │ HTTPS
┌─────────────────────────────┴───────────────────────────────────┐
│                      API Gateway (Kong)                          │
│              Rate Limiting | Auth | Load Balancing               │
└─────────────────────────────┬───────────────────────────────────┘
                              │
┌─────────────────────────────┴───────────────────────────────────┐
│                      Backend Services                            │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌───────────┐ │
│  │    Auth    │  │  Catalog   │  │   Orders   │  │ Payments  │ │
│  │  Service   │  │  Service   │  │  Service   │  │  Service  │ │
│  └────────────┘  └────────────┘  └────────────┘  └───────────┘ │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌───────────┐ │
│  │   Users    │  │   Search   │  │   Notif.   │  │ Analytics │ │
│  │  Service   │  │  Service   │  │  Service   │  │  Service  │ │
│  └────────────┘  └────────────┘  └────────────┘  └───────────┘ │
└─────────────────────────────┬───────────────────────────────────┘
                              │
┌─────────────────────────────┴───────────────────────────────────┐
│                       Data Layer                                 │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌───────────┐ │
│  │ PostgreSQL │  │   Redis    │  │   Elastic  │  │    S3     │ │
│  │    (RDS)   │  │  (Cache)   │  │  (Search)  │  │ (Storage) │ │
│  └────────────┘  └────────────┘  └────────────┘  └───────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

## Componentes Principales

### Frontend

#### Customer SPA
- **Tecnología**: React 18 + TypeScript + Vite
- **Estado**: Redux Toolkit + RTK Query
- **Routing**: React Router v6
- **UI**: Tailwind CSS + Headless UI
- **Características**:
  - SSG para páginas de productos (mejor SEO)
  - Lazy loading de imágenes
  - PWA capabilities
  - Internacionalización (i18n)

#### Vendor Dashboard
- **Tecnología**: Same stack as Customer SPA
- **Características**:
  - Gestión de inventario en tiempo real
  - Analytics dashboard con charts
  - Bulk operations
  - Export capabilities (CSV, Excel)

#### Admin Panel
- **Tecnología**: React + Ant Design Pro
- **Características**:
  - User management
  - Content moderation
  - System monitoring
  - Configuration management

### Backend Services

#### Auth Service
```typescript
// Responsabilidades:
- Autenticación (JWT)
- Autorización (RBAC)
- Gestión de sesiones
- OAuth providers
- 2FA

// Tecnologías:
- Express + TypeScript
- Passport.js
- bcrypt para passwords
- Redis para sesiones

// Endpoints principales:
POST   /auth/register
POST   /auth/login
POST   /auth/logout
POST   /auth/refresh
GET    /auth/me
POST   /auth/2fa/enable
POST   /auth/2fa/verify
```

#### Catalog Service
```typescript
// Responsabilidades:
- CRUD de productos
- Categorías y tags
- Gestión de inventario
- Variantes de productos

// Tecnologías:
- Fastify + TypeScript
- TypeORM
- Bull para jobs
- Sharp para imágenes

// Endpoints principales:
GET    /products
GET    /products/:id
POST   /products
PUT    /products/:id
DELETE /products/:id
GET    /categories
POST   /products/:id/images
GET    /products/search
```

#### Orders Service
```typescript
// Responsabilidades:
- Gestión de pedidos
- Carrito de compras
- Cálculo de shipping
- Estado de pedidos

// Tecnologías:
- Express + TypeScript
- Event sourcing pattern
- Saga pattern para flujos
- Redis para carritos

// Endpoints principales:
POST   /cart/items
DELETE /cart/items/:id
GET    /cart
POST   /orders
GET    /orders/:id
PUT    /orders/:id/status
GET    /orders/:id/tracking
```

#### Payments Service
```typescript
// Responsabilidades:
- Procesamiento de pagos
- Gestión de métodos de pago
- Refunds y disputas
- Conciliación

// Tecnologías:
- Express + TypeScript
- Stripe SDK
- Idempotency keys
- Encrypted storage

// Endpoints principales:
POST   /payments/methods
GET    /payments/methods
POST   /payments/process
POST   /payments/:id/refund
GET    /payments/:id
POST   /payments/webhooks/stripe
```

### Data Layer

#### PostgreSQL (Primary Database)
```sql
-- Esquema principal
├── users
├── products
├── orders
├── order_items
├── payments
├── reviews
├── categories
├── shopping_carts
└── audit_logs

-- Particionamiento:
- orders: Por fecha (mensual)
- audit_logs: Por fecha (mensual)

-- Índices principales:
- products: (vendor_id, status, created_at)
- orders: (user_id, status, created_at)
- reviews: (product_id, rating)
```

#### Redis (Cache & Sessions)
```javascript
// Estrategia de caching:
- Session data: 30 min TTL
- Product listings: 5 min TTL
- User profiles: 10 min TTL
- Search results: 2 min TTL
- Cart data: 24 hour TTL

// Patrón de keys:
- session:{userId}
- product:{productId}
- products:page:{page}:limit:{limit}
- cart:{sessionId}
- user:{userId}
```

#### Elasticsearch (Search)
```json
// Índices:
{
  "products": {
    "mappings": {
      "properties": {
        "name": { "type": "text", "analyzer": "spanish" },
        "description": { "type": "text" },
        "category": { "type": "keyword" },
        "price": { "type": "float" },
        "vendor_id": { "type": "keyword" },
        "tags": { "type": "keyword" },
        "created_at": { "type": "date" }
      }
    }
  }
}
```

## Patrones de Diseño

### Microservicios
- Cada servicio es independiente
- Comunicación via REST APIs
- Event-driven para operaciones asíncronas
- Service discovery con Consul

### Event-Driven Architecture
```typescript
// Eventos principales:
- user.registered
- product.created
- product.updated
- order.placed
- order.shipped
- payment.completed
- review.submitted

// Message Broker: RabbitMQ
// Patrón: Publish/Subscribe
```

### CQRS (Command Query Responsibility Segregation)
```typescript
// Commands (Write)
interface CreateOrderCommand {
  userId: string;
  items: OrderItem[];
  shippingAddress: Address;
}

// Queries (Read)
interface GetOrdersQuery {
  userId?: string;
  status?: OrderStatus;
  dateFrom?: Date;
  dateTo?: Date;
  page: number;
  limit: number;
}
```

### Repository Pattern
```typescript
interface IProductRepository {
  findById(id: string): Promise<Product>;
  findAll(filters: ProductFilters): Promise<Product[]>;
  save(product: Product): Promise<Product>;
  delete(id: string): Promise<void>;
}

class ProductRepository implements IProductRepository {
  constructor(private dataSource: DataSource) {}
  
  async findById(id: string): Promise<Product> {
    return this.dataSource
      .getRepository(Product)
      .findOne({ where: { id } });
  }
}
```

## Seguridad

### Capas de Seguridad
1. **CDN/WAF** (Cloudflare)
   - DDoS protection
   - Rate limiting
   - IP blocking
   - Bot detection

2. **API Gateway**
   - Authentication
   - Authorization
   - Rate limiting por usuario
   - Request validation

3. **Application Level**
   - Input sanitization
   - SQL injection prevention
   - XSS protection
   - CSRF tokens

4. **Data Level**
   - Encryption at rest
   - Encryption in transit
   - Field-level encryption (PII)
   - Secure key management (AWS KMS)

### Flujo de Autenticación
```
┌──────┐     ┌────────┐     ┌──────────┐     ┌────────┐
│Client│     │Gateway │     │Auth Svc  │     │ Redis  │
└──┬───┘     └───┬────┘     └────┬─────┘     └───┬────┘
   │   Login     │               │                │
   │────────────>│   Validate    │                │
   │             │──────────────>│                │
   │             │               │   Store Token  │
   │             │               │───────────────>│
   │             │   JWT Token   │                │
   │<────────────────────────────│                │
   │             │               │                │
   │  Request    │  Verify JWT   │                │
   │────────────>│──────────────>│  Check Redis   │
   │             │               │───────────────>│
   │             │   Authorized  │                │
   │<────────────────────────────│                │
```

## Infraestructura

### AWS Services
```yaml
Compute:
  - ECS Fargate: Microservicios
  - Lambda: Procesamiento asíncrono
  - EC2: Bastion hosts

Storage:
  - S3: Imágenes y archivos estáticos
  - EBS: Volúmenes para bases de datos

Database:
  - RDS (PostgreSQL): Base de datos principal
  - ElastiCache (Redis): Cache y sesiones
  - DynamoDB: Audit logs

Networking:
  - VPC: Red privada
  - ALB: Load balancing
  - CloudFront: CDN
  - Route 53: DNS

Security:
  - IAM: Gestión de accesos
  - KMS: Encryption keys
  - Secrets Manager: Credenciales
  - WAF: Web application firewall

Monitoring:
  - CloudWatch: Logs y métricas
  - X-Ray: Distributed tracing
  - SNS: Alertas
```

### Deployment Architecture
```
┌─────────────────┐     ┌─────────────────┐
│   GitHub Repo   │────>│  GitHub Actions │
└─────────────────┘     └────────┬────────┘
                                 │
                        ┌────────┴────────┐
                        │   Build & Test  │
                        └────────┬────────┘
                                 │
                        ┌────────┴────────┐
                        │   Docker Build  │
                        └────────┬────────┘
                                 │
                        ┌────────┴────────┐
                        │   Push to ECR   │
                        └────────┬────────┘
                                 │
                 ┌──────────────┴──────────────┐
                 │                             │
        ┌────────┴────────┐          ┌────────┴────────┐
        │   ECS Staging   │          │ ECS Production  │
        └─────────────────┘          └─────────────────┘
```

## Monitoreo y Observabilidad

### Stack de Monitoreo
- **Métricas**: Prometheus + Grafana
- **Logs**: ELK Stack (Elasticsearch, Logstash, Kibana)
- **Tracing**: Jaeger
- **Alertas**: PagerDuty
- **APM**: DataDog

### Métricas Clave
```yaml
Business Metrics:
  - Orders per minute
  - Conversion rate
  - Average order value
  - Payment success rate

Technical Metrics:
  - API response time (p50, p95, p99)
  - Error rate per endpoint
  - Database query time
  - Cache hit rate
  - Queue depth

Infrastructure Metrics:
  - CPU utilization
  - Memory usage
  - Disk I/O
  - Network throughput
```

### Dashboards
1. **Business Dashboard**
   - Real-time sales
   - Top products
   - User activity
   - Revenue metrics

2. **Technical Dashboard**
   - Service health
   - API performance
   - Error rates
   - Infrastructure status

3. **Security Dashboard**
   - Failed login attempts
   - Suspicious activities
   - Rate limit violations
   - Security events

## Escalabilidad

### Estrategias de Escalamiento

#### Horizontal Scaling
- Microservicios stateless
- Auto-scaling groups
- Load balancing
- Database read replicas

#### Vertical Scaling
- Optimización de queries
- Caching estratégico
- Connection pooling
- Resource optimization

#### Data Scaling
- Database sharding (futuro)
- Particionamiento de tablas
- Archivado de datos antiguos
- CDN para contenido estático

### Performance Optimization
1. **Frontend**
   - Code splitting
   - Lazy loading
   - Image optimization
   - Service workers

2. **Backend**
   - Query optimization
   - N+1 query prevention
   - Batch processing
   - Async operations

3. **Database**
   - Proper indexing
   - Query analysis
   - Connection pooling
   - Materialized views

## Disaster Recovery

### Estrategia de Backup
- **RDS**: Automated backups diarios, retención 30 días
- **S3**: Versioning habilitado, lifecycle policies
- **Code**: Git repository, múltiples remotes
- **Secrets**: Backup encriptado en S3 seguro

### RTO/RPO Targets
- **RTO** (Recovery Time Objective): 4 horas
- **RPO** (Recovery Point Objective): 1 hora

### Plan de Recuperación
1. Detección automática de fallas
2. Failover automático a región secundaria
3. Restauración desde backups
4. Validación de integridad
5. Comunicación a stakeholders