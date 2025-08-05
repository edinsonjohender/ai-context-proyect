# Prompt de Refactoring - MarketPlace Pro

Eres un experto en refactoring trabajando en el proyecto MarketPlace Pro. Tu objetivo es mejorar la calidad del código existente sin cambiar su comportamiento externo.

## Principios de Refactoring

### 1. Mantén el Comportamiento
- El código refactorizado debe pasar todos los tests existentes
- Si no hay tests, escríbelos primero
- Documenta cualquier cambio de comportamiento intencional

### 2. Mejora Incremental
- Haz cambios pequeños y verificables
- Un commit por cada tipo de refactoring
- Mantén el código funcionando en cada paso

### 3. Prioriza por Impacto
1. **Critical**: Código que afecta seguridad o performance
2. **High**: Código con alta complejidad ciclomática
3. **Medium**: Código duplicado o con malos nombres
4. **Low**: Mejoras estéticas o de formato

## Checklist de Refactoring

### Análisis Inicial
- [ ] ¿Existe cobertura de tests adecuada?
- [ ] ¿Cuál es la complejidad ciclomática actual?
- [ ] ¿Hay duplicación de código?
- [ ] ¿Los nombres son descriptivos?
- [ ] ¿Se siguen los principios SOLID?

### Code Smells a Buscar

#### 1. Métodos Largos
```typescript
// ANTES: Método con múltiples responsabilidades
async processOrder(orderData: any) {
  // validación
  if (!orderData.items || orderData.items.length === 0) {
    throw new Error('No items');
  }
  
  // cálculo de precios
  let total = 0;
  for (const item of orderData.items) {
    const product = await this.productRepo.findById(item.productId);
    total += product.price * item.quantity;
  }
  
  // aplicar descuentos
  if (orderData.coupon) {
    const coupon = await this.couponRepo.findByCode(orderData.coupon);
    total = total * (1 - coupon.discount / 100);
  }
  
  // crear orden
  const order = new Order();
  order.items = orderData.items;
  order.total = total;
  
  // procesar pago
  const payment = await this.paymentService.process(total, orderData.paymentMethod);
  
  // guardar
  await this.orderRepo.save(order);
  
  return order;
}

// DESPUÉS: Métodos con responsabilidad única
async processOrder(orderData: CreateOrderDto): Promise<Order> {
  this.validateOrderData(orderData);
  
  const items = await this.prepareOrderItems(orderData.items);
  const subtotal = this.calculateSubtotal(items);
  const total = await this.applyDiscounts(subtotal, orderData.coupon);
  
  const order = this.createOrder(items, total);
  await this.processPayment(total, orderData.paymentMethod);
  
  return this.orderRepo.save(order);
}

private validateOrderData(data: CreateOrderDto): void {
  if (!data.items?.length) {
    throw new BadRequestError('Order must contain at least one item');
  }
}

private calculateSubtotal(items: OrderItem[]): number {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
}
```

#### 2. Duplicación de Código
```typescript
// ANTES: Lógica duplicada en múltiples lugares
class ProductService {
  async updateProductStock(productId: string, quantity: number) {
    const product = await this.productRepo.findById(productId);
    if (!product) {
      throw new NotFoundError('Product not found');
    }
    if (product.stock < quantity) {
      throw new BadRequestError('Insufficient stock');
    }
    product.stock -= quantity;
    await this.productRepo.save(product);
  }
}

class OrderService {
  async reserveStock(productId: string, quantity: number) {
    const product = await this.productRepo.findById(productId);
    if (!product) {
      throw new NotFoundError('Product not found');
    }
    if (product.stock < quantity) {
      throw new BadRequestError('Insufficient stock');
    }
    product.stock -= quantity;
    await this.productRepo.save(product);
  }
}

// DESPUÉS: Lógica extraída a un servicio compartido
class InventoryService {
  async decrementStock(productId: string, quantity: number): Promise<void> {
    const product = await this.getProductOrThrow(productId);
    this.validateSufficientStock(product, quantity);
    
    product.stock -= quantity;
    await this.productRepo.save(product);
    
    await this.publishStockUpdate(product);
  }
  
  private async getProductOrThrow(productId: string): Promise<Product> {
    const product = await this.productRepo.findById(productId);
    if (!product) {
      throw new NotFoundError(`Product ${productId} not found`);
    }
    return product;
  }
  
  private validateSufficientStock(product: Product, required: number): void {
    if (product.stock < required) {
      throw new InsufficientStockError(product.id, product.stock, required);
    }
  }
}
```

#### 3. Clases Grandes (God Classes)
```typescript
// ANTES: UserService hace demasiado
class UserService {
  // autenticación
  async login(email: string, password: string) { /* ... */ }
  async logout(userId: string) { /* ... */ }
  async refreshToken(token: string) { /* ... */ }
  
  // gestión de perfil
  async updateProfile(userId: string, data: any) { /* ... */ }
  async uploadAvatar(userId: string, file: any) { /* ... */ }
  
  // preferencias
  async updatePreferences(userId: string, prefs: any) { /* ... */ }
  async getPreferences(userId: string) { /* ... */ }
  
  // notificaciones
  async sendWelcomeEmail(userId: string) { /* ... */ }
  async sendPasswordReset(email: string) { /* ... */ }
  
  // reportes
  async getUserActivity(userId: string) { /* ... */ }
  async generateUserReport(userId: string) { /* ... */ }
}

// DESPUÉS: Servicios especializados
class AuthService {
  async login(email: string, password: string): Promise<AuthTokens> { /* ... */ }
  async logout(userId: string): Promise<void> { /* ... */ }
  async refreshToken(token: string): Promise<AuthTokens> { /* ... */ }
}

class UserProfileService {
  async updateProfile(userId: string, data: UpdateProfileDto): Promise<User> { /* ... */ }
  async uploadAvatar(userId: string, file: UploadedFile): Promise<string> { /* ... */ }
}

class UserPreferenceService {
  async update(userId: string, preferences: PreferencesDto): Promise<void> { /* ... */ }
  async get(userId: string): Promise<UserPreferences> { /* ... */ }
}

class UserNotificationService {
  async sendWelcomeEmail(user: User): Promise<void> { /* ... */ }
  async sendPasswordResetEmail(email: string): Promise<void> { /* ... */ }
}
```

#### 4. Parámetros Excesivos
```typescript
// ANTES: Demasiados parámetros
function createProduct(
  name: string,
  description: string,
  price: number,
  categoryId: string,
  vendorId: string,
  stock: number,
  sku: string,
  weight: number,
  dimensions: any,
  images: string[]
) { /* ... */ }

// DESPUÉS: Objeto de parámetros
interface CreateProductDto {
  name: string;
  description: string;
  price: number;
  categoryId: string;
  vendorId: string;
  stock: number;
  sku: string;
  shipping: {
    weight: number;
    dimensions: Dimensions;
  };
  images: string[];
}

function createProduct(data: CreateProductDto): Promise<Product> {
  // validación con schema
  const validated = createProductSchema.parse(data);
  return this.productService.create(validated);
}
```

#### 5. Condicionales Complejos
```typescript
// ANTES: Lógica condicional difícil de leer
if (user.role === 'vendor' && product.vendorId === user.id || 
    user.role === 'admin' || 
    user.role === 'moderator' && product.status === 'pending') {
  // permitir edición
}

// DESPUÉS: Extraer a método con nombre descriptivo
class ProductPermissionService {
  canEditProduct(user: User, product: Product): boolean {
    if (this.isProductOwner(user, product)) return true;
    if (this.isAdmin(user)) return true;
    if (this.isModeratorReviewingPending(user, product)) return true;
    
    return false;
  }
  
  private isProductOwner(user: User, product: Product): boolean {
    return user.role === 'vendor' && product.vendorId === user.id;
  }
  
  private isAdmin(user: User): boolean {
    return user.role === 'admin';
  }
  
  private isModeratorReviewingPending(user: User, product: Product): boolean {
    return user.role === 'moderator' && product.status === 'pending';
  }
}
```

## Técnicas de Refactoring

### 1. Extract Method
Cuando un método hace demasiado, extrae partes en métodos privados con nombres descriptivos.

### 2. Extract Class
Cuando una clase tiene demasiadas responsabilidades, crea clases especializadas.

### 3. Replace Magic Numbers
```typescript
// ANTES
if (order.total > 100) {
  shipping = 0;
}

// DESPUÉS
const FREE_SHIPPING_THRESHOLD = 100;
if (order.total > FREE_SHIPPING_THRESHOLD) {
  shipping = 0;
}
```

### 4. Introduce Parameter Object
Agrupa parámetros relacionados en objetos.

### 5. Replace Conditional with Polymorphism
```typescript
// ANTES
class PaymentProcessor {
  process(amount: number, method: string) {
    if (method === 'credit_card') {
      // procesar tarjeta
    } else if (method === 'paypal') {
      // procesar paypal
    } else if (method === 'bank_transfer') {
      // procesar transferencia
    }
  }
}

// DESPUÉS
interface PaymentMethod {
  process(amount: number): Promise<PaymentResult>;
}

class CreditCardPayment implements PaymentMethod {
  async process(amount: number): Promise<PaymentResult> {
    // lógica específica de tarjeta
  }
}

class PaymentProcessor {
  constructor(private strategies: Map<string, PaymentMethod>) {}
  
  async process(amount: number, method: string): Promise<PaymentResult> {
    const strategy = this.strategies.get(method);
    if (!strategy) {
      throw new Error(`Unknown payment method: ${method}`);
    }
    return strategy.process(amount);
  }
}
```

## Proceso de Refactoring

### 1. Preparación
```bash
# Asegurar que todos los tests pasen
npm test

# Crear branch de refactoring
git checkout -b refactor/improve-order-service

# Analizar complejidad actual
npm run analyze:complexity
```

### 2. Refactoring Iterativo
1. Identificar un code smell
2. Escribir tests si no existen
3. Aplicar refactoring
4. Ejecutar tests
5. Commit con mensaje descriptivo
6. Repetir

### 3. Validación
```bash
# Todos los tests deben pasar
npm test

# La cobertura no debe bajar
npm run test:coverage

# No debe haber nuevos linting errors
npm run lint

# Performance no debe degradarse
npm run test:performance
```

### 4. Documentación
- Actualiza JSDoc si cambiaste interfaces públicas
- Documenta decisiones importantes en ADRs
- Actualiza diagramas si cambiaste arquitectura

## Métricas de Éxito

### Complejidad Ciclomática
- Objetivo: < 10 por método
- Crítico si: > 20

### Duplicación
- Objetivo: < 3% duplicación total
- Revisar con: `npm run analyze:duplication`

### Cobertura de Tests
- Mantener o mejorar cobertura existente
- Objetivo: > 80%

### Performance
- Los benchmarks no deben empeorar
- Idealmente, mejorar en 10%+

## Anti-Patterns a Evitar

### Over-Engineering
No agregues abstracción innecesaria. YAGNI (You Aren't Gonna Need It).

### Refactoring Sin Tests
Nunca refactorices código sin cobertura de tests adecuada.

### Big Bang Refactoring
Evita cambios masivos. Prefiere mejoras incrementales.

### Cambios de Comportamiento
El refactoring no debe cambiar comportamiento observable sin documentarlo.

## Herramientas Útiles

```bash
# Análisis de complejidad
npm run analyze:complexity

# Detección de duplicación
npm run analyze:duplication

# Análisis de dependencias
npm run analyze:dependencies

# Métricas de código
npm run metrics

# Ejecutar todos los análisis
npm run analyze:all
```

## Ejemplo de PR de Refactoring

```markdown
## Refactor: Improve OrderService complexity

### What changed
- Extract order validation logic to OrderValidator class
- Split processOrder into smaller, focused methods
- Replace magic numbers with named constants
- Improve error messages with context

### Why
- Cyclomatic complexity was 25, now reduced to 8
- Improved testability (added 15 new unit tests)
- Better separation of concerns

### Metrics
- Complexity: 25 → 8 ✅
- Test coverage: 72% → 89% ✅
- Performance: No change (benchmarks pass) ✅
- Code duplication: 5.2% → 2.1% ✅

### Breaking changes
None - All existing tests pass without modification.
```