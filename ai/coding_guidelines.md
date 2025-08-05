# Guías de Código - MarketPlace Pro

## Principios Generales

### Clean Code
- **DRY** (Don't Repeat Yourself): Reutilizar código, no duplicar lógica
- **KISS** (Keep It Simple): Soluciones simples sobre complejas
- **YAGNI** (You Aren't Gonna Need It): No implementar features especulativas
- **SOLID**: Aplicar los 5 principios en diseño de clases

### Nombramiento
```typescript
// Clases: PascalCase
class ProductService {}

// Interfaces: PascalCase con prefijo 'I'
interface IProductRepository {}

// Funciones/Métodos: camelCase, verbos descriptivos
function calculateDiscount() {}
async function fetchUserOrders() {}

// Variables: camelCase, nombres descriptivos
const userEmail = 'user@example.com';
const isAuthenticated = true;

// Constantes: UPPER_SNAKE_CASE
const MAX_RETRY_ATTEMPTS = 3;
const API_BASE_URL = '/api/v1';

// Archivos TypeScript: kebab-case
// product-service.ts, user.repository.ts

// Componentes React: PascalCase
// ProductCard.tsx, ShoppingCart.tsx
```

## TypeScript

### Configuración Estricta
```typescript
// tsconfig.json debe incluir:
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true
  }
}
```

### Tipos e Interfaces
```typescript
// Preferir interfaces para objetos
interface User {
  id: string;
  email: string;
  role: UserRole;
}

// Types para uniones y tipos utilitarios
type UserRole = 'buyer' | 'vendor' | 'admin';
type ApiResponse<T> = SuccessResponse<T> | ErrorResponse;

// Evitar 'any', usar 'unknown' si es necesario
function processData(data: unknown): void {
  if (isValidData(data)) {
    // procesar
  }
}

// Generics descriptivos
function paginate<TItem>(
  items: TItem[], 
  page: number, 
  limit: number
): PaginatedResult<TItem> {}
```

### Manejo de Null/Undefined
```typescript
// Usar optional chaining
const city = user?.address?.city ?? 'Unknown';

// Nullish coalescing para defaults
const port = process.env.PORT ?? 3000;

// Type guards explícitos
function isValidProduct(product: unknown): product is Product {
  return product !== null 
    && typeof product === 'object'
    && 'id' in product
    && 'price' in product;
}
```

## React

### Componentes Funcionales
```typescript
// Siempre componentes funcionales con hooks
interface ProductCardProps {
  product: Product;
  onAddToCart: (productId: string) => void;
}

export const ProductCard: React.FC<ProductCardProps> = ({ 
  product, 
  onAddToCart 
}) => {
  const { t } = useTranslation();
  
  return (
    <div className="product-card">
      {/* contenido */}
    </div>
  );
};
```

### Hooks Personalizados
```typescript
// Prefijo 'use' obligatorio
function useProductSearch(initialQuery = '') {
  const [query, setQuery] = useState(initialQuery);
  const [results, setResults] = useState<Product[]>([]);
  const [loading, setLoading] = useState(false);
  
  useEffect(() => {
    // lógica de búsqueda
  }, [query]);
  
  return { query, setQuery, results, loading };
}
```

### Estado y Props
```typescript
// Evitar prop drilling excesivo, usar Context o estado global
const CartContext = createContext<CartContextType | null>(null);

// Memorización cuando sea necesario
const ExpensiveComponent = memo(({ data }: Props) => {
  const processedData = useMemo(
    () => expensiveCalculation(data),
    [data]
  );
  
  return <div>{processedData}</div>;
});
```

## Node.js/Express

### Estructura de Carpetas
```
src/
├── controllers/      # Controladores de rutas
├── services/        # Lógica de negocio
├── repositories/    # Acceso a datos
├── models/          # Modelos de TypeORM
├── middlewares/     # Middlewares de Express
├── utils/           # Utilidades compartidas
├── validators/      # Esquemas de validación
├── types/           # TypeScript types/interfaces
└── config/          # Configuración
```

### Controladores
```typescript
// Thin controllers, fat services
export class ProductController {
  constructor(private productService: ProductService) {}
  
  async getProducts(req: Request, res: Response): Promise<void> {
    try {
      const { page = 1, limit = 20 } = req.query;
      const result = await this.productService.findAll(+page, +limit);
      res.json(result);
    } catch (error) {
      this.handleError(error, res);
    }
  }
}
```

### Servicios
```typescript
// Lógica de negocio en servicios
export class ProductService {
  constructor(
    private productRepo: IProductRepository,
    private cacheService: ICacheService
  ) {}
  
  async findAll(page: number, limit: number): Promise<PaginatedProducts> {
    const cacheKey = `products:${page}:${limit}`;
    const cached = await this.cacheService.get(cacheKey);
    
    if (cached) return cached;
    
    const products = await this.productRepo.paginate(page, limit);
    await this.cacheService.set(cacheKey, products, 300); // 5 min
    
    return products;
  }
}
```

### Manejo de Errores
```typescript
// Clases de error personalizadas
export class ApiError extends Error {
  constructor(
    public statusCode: number,
    message: string,
    public code?: string
  ) {
    super(message);
  }
}

export class NotFoundError extends ApiError {
  constructor(resource: string) {
    super(404, `${resource} not found`, 'RESOURCE_NOT_FOUND');
  }
}

// Middleware de manejo de errores global
export const errorHandler: ErrorRequestHandler = (err, req, res, next) => {
  if (err instanceof ApiError) {
    res.status(err.statusCode).json({
      error: {
        code: err.code,
        message: err.message
      }
    });
    return;
  }
  
  // Error no manejado
  logger.error('Unhandled error:', err);
  res.status(500).json({
    error: {
      code: 'INTERNAL_ERROR',
      message: 'An unexpected error occurred'
    }
  });
};
```

## Base de Datos

### TypeORM Entities
```typescript
@Entity('products')
export class Product {
  @PrimaryGeneratedColumn('uuid')
  id: string;
  
  @Column({ length: 200 })
  @Index()
  name: string;
  
  @Column('decimal', { precision: 10, scale: 2 })
  price: number;
  
  @ManyToOne(() => User, user => user.products)
  @JoinColumn({ name: 'vendor_id' })
  vendor: User;
  
  @CreateDateColumn({ name: 'created_at' })
  createdAt: Date;
  
  @UpdateDateColumn({ name: 'updated_at' })
  updatedAt: Date;
}
```

### Consultas
```typescript
// Usar query builder para queries complejas
const products = await this.productRepository
  .createQueryBuilder('product')
  .leftJoinAndSelect('product.vendor', 'vendor')
  .where('product.price BETWEEN :minPrice AND :maxPrice', { 
    minPrice: 10, 
    maxPrice: 100 
  })
  .andWhere('product.active = :active', { active: true })
  .orderBy('product.createdAt', 'DESC')
  .skip((page - 1) * limit)
  .take(limit)
  .getMany();

// Transacciones para operaciones múltiples
await this.dataSource.transaction(async manager => {
  await manager.save(order);
  await manager.decrement(Product, { id: productId }, 'stock', quantity);
  await manager.save(payment);
});
```

## Testing

### Estructura de Tests
```typescript
// Archivo: product.service.spec.ts
describe('ProductService', () => {
  let service: ProductService;
  let mockRepo: jest.Mocked<IProductRepository>;
  
  beforeEach(() => {
    mockRepo = createMockRepository();
    service = new ProductService(mockRepo);
  });
  
  describe('findAll', () => {
    it('should return paginated products', async () => {
      // Arrange
      const mockProducts = createMockProducts(5);
      mockRepo.paginate.mockResolvedValue(mockProducts);
      
      // Act
      const result = await service.findAll(1, 10);
      
      // Assert
      expect(result).toEqual(mockProducts);
      expect(mockRepo.paginate).toHaveBeenCalledWith(1, 10);
    });
    
    it('should handle repository errors', async () => {
      // Arrange
      mockRepo.paginate.mockRejectedValue(new Error('DB Error'));
      
      // Act & Assert
      await expect(service.findAll(1, 10))
        .rejects.toThrow('DB Error');
    });
  });
});
```

### React Testing
```typescript
// Usar React Testing Library
describe('ProductCard', () => {
  const mockProduct: Product = {
    id: '123',
    name: 'Test Product',
    price: 99.99,
    imageUrl: 'test.jpg'
  };
  
  it('should display product information', () => {
    render(<ProductCard product={mockProduct} onAddToCart={jest.fn()} />);
    
    expect(screen.getByText('Test Product')).toBeInTheDocument();
    expect(screen.getByText('$99.99')).toBeInTheDocument();
  });
  
  it('should call onAddToCart when button clicked', async () => {
    const mockHandler = jest.fn();
    render(<ProductCard product={mockProduct} onAddToCart={mockHandler} />);
    
    await userEvent.click(screen.getByRole('button', { name: /add to cart/i }));
    
    expect(mockHandler).toHaveBeenCalledWith('123');
  });
});
```

## Git y Control de Versiones

### Commits
```bash
# Formato: <type>(<scope>): <subject>
# Types: feat, fix, docs, style, refactor, test, chore

feat(auth): add two-factor authentication
fix(cart): resolve race condition in checkout process
refactor(products): extract search logic to service
test(orders): add integration tests for order creation
docs(api): update swagger documentation for v2 endpoints
```

### Branch Naming
```bash
# Formato: <type>/<ticket>-<descripción>
feature/MP-123-add-wishlist
bugfix/MP-456-fix-payment-timeout
hotfix/MP-789-critical-security-patch
release/v1.2.0
```

## Comentarios y Documentación

### JSDoc para Funciones Públicas
```typescript
/**
 * Calcula el precio final con descuentos e impuestos
 * @param basePrice - Precio base del producto
 * @param discountPercent - Porcentaje de descuento (0-100)
 * @param taxRate - Tasa de impuesto (0-1)
 * @returns Precio final redondeado a 2 decimales
 * @throws {InvalidPriceError} Si el precio base es negativo
 * @example
 * calculateFinalPrice(100, 10, 0.15) // returns 103.50
 */
export function calculateFinalPrice(
  basePrice: number,
  discountPercent: number,
  taxRate: number
): number {
  if (basePrice < 0) {
    throw new InvalidPriceError('Base price cannot be negative');
  }
  
  const discounted = basePrice * (1 - discountPercent / 100);
  const withTax = discounted * (1 + taxRate);
  
  return Math.round(withTax * 100) / 100;
}
```

### README por Servicio
```markdown
# Product Service

## Overview
Microservicio responsable del catálogo de productos.

## Setup
\`\`\`bash
npm install
npm run dev
\`\`\`

## Environment Variables
- `DATABASE_URL`: PostgreSQL connection string
- `REDIS_URL`: Redis connection string
- `S3_BUCKET`: Bucket para imágenes de productos

## API Endpoints
- `GET /products`: Lista paginada de productos
- `GET /products/:id`: Detalle de producto
- `POST /products`: Crear producto (vendor only)
- `PUT /products/:id`: Actualizar producto
- `DELETE /products/:id`: Eliminar producto

## Testing
\`\`\`bash
npm test          # Unit tests
npm run test:e2e  # Integration tests
\`\`\`
```

## Seguridad

### Validación de Input
```typescript
// Usar Joi o Zod para validación
const createProductSchema = z.object({
  name: z.string().min(3).max(200),
  description: z.string().max(2000),
  price: z.number().positive().max(999999.99),
  categoryId: z.string().uuid(),
  images: z.array(z.string().url()).max(10)
});

// En el controlador
const validatedData = createProductSchema.parse(req.body);
```

### Sanitización
```typescript
// Sanitizar HTML en contenido user-generated
import DOMPurify from 'isomorphic-dompurify';

const sanitizedDescription = DOMPurify.sanitize(
  userInput, 
  { ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'p', 'br'] }
);
```

### Secretos y Variables de Entorno
```typescript
// Nunca hardcodear secretos
// Usar dotenv y validar en startup
const requiredEnvVars = [
  'DATABASE_URL',
  'JWT_SECRET',
  'STRIPE_SECRET_KEY'
];

requiredEnvVars.forEach(varName => {
  if (!process.env[varName]) {
    throw new Error(`Missing required environment variable: ${varName}`);
  }
});
```