# Estrategia de Testing - MarketPlace Pro

## Filosofía de Testing

### Principios Fundamentales
1. **Test Early, Test Often**: Escribir tests durante el desarrollo, no después
2. **Test Pyramid**: Más unit tests, menos E2E tests
3. **Fast Feedback**: Tests deben ejecutarse rápidamente
4. **Reliable Tests**: Evitar tests flaky o intermitentes
5. **Meaningful Coverage**: Calidad sobre cantidad

### Pirámide de Testing
```
         /\
        /E2E\        5% - Flujos críticos completos
       /----\
      / Integ \      25% - Integración entre componentes
     /--------\
    /   Unit   \     70% - Lógica de negocio aislada
   /____________\
```

## Tipos de Tests

### Unit Tests
**Objetivo**: Probar funciones y componentes de forma aislada

**Qué testear**:
- Funciones puras
- Servicios de negocio
- Utilidades y helpers
- Componentes React sin dependencias
- Validadores y transformadores

**Herramientas**:
- Jest
- React Testing Library
- Mock de dependencias

**Ejemplo**:
```typescript
describe('PriceCalculator', () => {
  it('should apply discount correctly', () => {
    const result = calculatePrice(100, { discount: 10 });
    expect(result).toBe(90);
  });
  
  it('should apply tax after discount', () => {
    const result = calculatePrice(100, { discount: 10, tax: 15 });
    expect(result).toBe(103.5); // (100 - 10) * 1.15
  });
});
```

### Integration Tests
**Objetivo**: Verificar interacciones entre múltiples componentes

**Qué testear**:
- API endpoints con base de datos
- Flujos de autenticación
- Servicios con dependencias reales
- Componentes React con contexto/redux

**Herramientas**:
- Supertest para APIs
- TestContainers para DB
- MSW para mock de APIs externas

**Ejemplo**:
```typescript
describe('POST /api/orders', () => {
  it('should create order and update inventory', async () => {
    const response = await request(app)
      .post('/api/orders')
      .set('Authorization', `Bearer ${token}`)
      .send({
        items: [{ productId: '123', quantity: 2 }]
      });
      
    expect(response.status).toBe(201);
    expect(response.body.orderId).toBeDefined();
    
    // Verificar que el inventario se actualizó
    const product = await productRepo.findById('123');
    expect(product.stock).toBe(8); // Era 10, compró 2
  });
});
```

### End-to-End Tests
**Objetivo**: Validar flujos completos desde la perspectiva del usuario

**Qué testear**:
- Happy paths críticos
- Flujo de compra completo
- Registro y login
- Gestión de productos (vendedor)

**Herramientas**:
- Playwright
- Cypress (alternativa)

**Ejemplo**:
```typescript
test('complete purchase flow', async ({ page }) => {
  // Login
  await page.goto('/login');
  await page.fill('[name="email"]', 'test@example.com');
  await page.fill('[name="password"]', 'password123');
  await page.click('button[type="submit"]');
  
  // Buscar producto
  await page.fill('[placeholder="Search products"]', 'laptop');
  await page.press('[placeholder="Search products"]', 'Enter');
  
  // Agregar al carrito
  await page.click('text=Add to Cart', { nth: 0 });
  
  // Checkout
  await page.click('text=Checkout');
  await page.fill('[name="cardNumber"]', '4242424242424242');
  await page.click('text=Place Order');
  
  // Verificar confirmación
  await expect(page.locator('text=Order Confirmed')).toBeVisible();
});
```

## Cobertura de Código

### Objetivos por Tipo
```yaml
unit_tests:
  statements: 80%
  branches: 75%
  functions: 80%
  lines: 80%

integration_tests:
  critical_paths: 100%
  api_endpoints: 90%
  
e2e_tests:
  user_journeys: 100%  # Solo flujos críticos
```

### Exclusiones de Cobertura
- Archivos de configuración
- Migraciones de base de datos
- Scripts de desarrollo
- Archivos de tipos/interfaces
- Código generado automáticamente

## Estrategias de Mocking

### Dependencias Externas
```typescript
// Mock de Stripe
jest.mock('stripe', () => ({
  Stripe: jest.fn(() => ({
    charges: {
      create: jest.fn().mockResolvedValue({ id: 'ch_123' })
    }
  }))
}));

// Mock de AWS S3
jest.mock('aws-sdk', () => ({
  S3: jest.fn(() => ({
    upload: jest.fn().mockReturnValue({
      promise: jest.fn().mockResolvedValue({ Location: 'https://s3.url' })
    })
  }))
}));
```

### Base de Datos en Tests
```typescript
// Para unit tests: Mock completo
const mockUserRepo = {
  findById: jest.fn(),
  save: jest.fn(),
  delete: jest.fn()
};

// Para integration tests: Base de datos real
beforeAll(async () => {
  await testDb.migrate.latest();
});

beforeEach(async () => {
  await testDb.seed.run();
});

afterAll(async () => {
  await testDb.destroy();
});
```

## Test Data Management

### Factories
```typescript
// factories/user.factory.ts
export const createUser = (overrides?: Partial<User>): User => ({
  id: faker.datatype.uuid(),
  email: faker.internet.email(),
  name: faker.name.fullName(),
  role: 'buyer',
  createdAt: new Date(),
  ...overrides
});

// factories/product.factory.ts
export const createProduct = (overrides?: Partial<Product>): Product => ({
  id: faker.datatype.uuid(),
  name: faker.commerce.productName(),
  price: parseFloat(faker.commerce.price()),
  stock: faker.datatype.number({ min: 0, max: 100 }),
  ...overrides
});
```

### Fixtures
```typescript
// fixtures/orders.json
{
  "pendingOrder": {
    "id": "order-123",
    "status": "pending",
    "items": [
      { "productId": "prod-456", "quantity": 2, "price": 50.00 }
    ],
    "total": 100.00
  },
  "completedOrder": {
    "id": "order-789",
    "status": "completed",
    "items": [
      { "productId": "prod-012", "quantity": 1, "price": 150.00 }
    ],
    "total": 150.00
  }
}
```

## Continuous Integration

### Pipeline de Tests
```yaml
# .github/workflows/test.yml
test:
  runs-on: ubuntu-latest
  steps:
    - name: Checkout
      uses: actions/checkout@v3
      
    - name: Setup Node
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        
    - name: Install dependencies
      run: npm ci
      
    - name: Lint
      run: npm run lint
      
    - name: Type check
      run: npm run type-check
      
    - name: Unit tests
      run: npm run test:unit
      
    - name: Integration tests
      run: npm run test:integration
      env:
        DATABASE_URL: postgresql://test:test@localhost:5432/test
        
    - name: E2E tests
      run: npm run test:e2e
      if: github.event_name == 'pull_request'
      
    - name: Upload coverage
      uses: codecov/codecov-action@v3
```

### Ejecución Local
```bash
# Todos los tests
npm test

# Solo unit tests
npm run test:unit

# Solo integration tests
npm run test:integration

# Solo E2E tests
npm run test:e2e

# Tests en modo watch
npm run test:watch

# Con coverage
npm run test:coverage
```

## Performance Testing

### Load Testing
```javascript
// k6/checkout-load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 100 }, // Ramp up
    { duration: '5m', target: 100 }, // Stay at 100 users
    { duration: '2m', target: 0 },   // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'], // 95% of requests under 500ms
    http_req_failed: ['rate<0.1'],    // Error rate under 10%
  },
};

export default function() {
  const payload = JSON.stringify({
    items: [{ productId: '123', quantity: 1 }]
  });
  
  const params = {
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${__ENV.API_TOKEN}`,
    },
  };
  
  const res = http.post('https://api.example.com/checkout', payload, params);
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });
  
  sleep(1);
}
```

## Criterios de Aceptación

### Definition of Done para Features
- [ ] Código implementado según estándares
- [ ] Unit tests con cobertura > 80%
- [ ] Integration tests para paths críticos
- [ ] Code review aprobado
- [ ] Sin errores de linting o tipos
- [ ] Documentación actualizada
- [ ] Performance tests pasando (si aplica)
- [ ] E2E tests actualizados (si aplica)

### Criterios de Testing por Componente

#### APIs
- Casos exitosos (200, 201)
- Validación de inputs (400)
- Autenticación/Autorización (401, 403)
- Recursos no encontrados (404)
- Errores del servidor (500)
- Rate limiting
- Paginación

#### Frontend Components
- Renderizado correcto
- Interacciones de usuario
- Estados de loading/error
- Responsive design
- Accesibilidad (a11y)
- Integración con API

#### Servicios de Negocio
- Happy path
- Edge cases
- Manejo de errores
- Validaciones
- Transacciones
- Concurrencia

## Monitoreo y Alertas

### Métricas de Calidad
- Test flakiness rate: < 1%
- Tiempo de ejecución de tests: < 10 min
- Cobertura trend: No debe bajar
- Tests fallidos en main: 0 tolerancia

### Reportes
- Coverage report en cada PR
- Test results en CI/CD
- Dashboard de tendencias semanales
- Análisis de tests lentos mensual