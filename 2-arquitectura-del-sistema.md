# Arquitectura del Sistema - NIX MP

## Índice

1. [Descripción general del producto](1-descripcion-general-del-producto.md)
2. [Arquitectura del sistema](2-arquitectura-del-sistema.md)
3. [Modelo de datos](3-modelo-de-datos.md)
4. [Especificación de la API](4-especificaciones-de-la-api.md)
5. [Historias de usuario](5-historias-de-usuario.md)
6. [Tickets de trabajo](6-tickets-de-trabajo.md)
7. [Pull requests](7-pull-requests.md)

---

## 2. Arquitectura del Sistema

### Contexto del Proyecto - NIX MP

**NIX MP** es un marketplace B2C especializado en componentes de computadora para pequeños vendedores en Perú (Lima inicialmente). El sistema está diseñado con una **arquitectura monolítica modular** que permite un desarrollo rápido del MVP mientras establece las bases para la escalabilidad futura.

### Especificaciones Técnicas Clave

**Fase Actual (MVP Piloto):**
- **Alcance**: 3 vendedores piloto, 10-20 compradores iniciales
- **Funcionalidad**: Catálogo de productos, carrito de compras, checkout (showcase), backoffice para vendedores
- **Tecnologías**: Frontend Next.js (React 18+), Backend Kotlin (Spring Boot), Base de datos MySQL RDS
- **Infraestructura**: AWS con presupuesto de $200/mes
- **Objetivo**: Validar modelo de negocio con comisión del 8% y backoffice simplificado

**Integraciones Críticas:**
- **NIUBIZ**: Pasarela de pago peruana (SDK, pagos síncronos)
- **Olva Courier**: Tracking de envíos y generación de guías
- **AWS SES**: Notificaciones por email

**Consideraciones de Escalabilidad:**
- Preparado para crecimiento de 3 a 50+ vendedores
- Arquitectura lista para añadir Redis, réplicas de lectura, microservicios
- Tests E2E con cobertura del 70%

---

## 2.1. Diagramas de Arquitectura

### Diagrama de Contexto del Sistema (C4 Model - Nivel 1)

```
┌────────────────────────────────────────────────────────────────────┐
│                    ACTORES PRINCIPALES - FASE PILOTO                │
│                                                                     │
│  ┌─────────────┐    ┌──────────────┐    ┌───────────────────────┐ │
│  │ Compradores │    │  Vendedores  │    │ Admin NIX MP          │ │
│  │ (10-20)     │    │  (3 piloto)  │    │ (Gestión plataforma)  │ │
│  └──────┬──────┘    └──────┬───────┘    └──────────┬────────────┘ │
│         │                  │                        │               │
│         │ Buscar/Comprar   │ Gestión productos     │ Configuración │
│         │ productos        │ y pedidos             │ y monitoreo   │
│         │                  │                        │               │
└─────────┼──────────────────┼────────────────────────┼───────────────┘
          │                  │                        │
          ▼                  ▼                        ▼
┌─────────────────────────────────────────────────────────────────────┐
│                                                                      │
│                     NIX MP - MARKETPLACE SYSTEM                      │
│          (Marketplace B2C de Componentes de Computadora)             │
│                                                                      │
└─────────┬──────────────────┬────────────────────────┬───────────────┘
          │                  │                        │
          ▼                  ▼                        ▼
┌──────────────────┐  ┌──────────────┐  ┌─────────────────────────┐
│ NIUBIZ           │  │ Olva Courier │  │ AWS Services            │
│ (Pasarela Pago)  │  │ (Envíos)     │  │ - SES (Email)           │
│                  │  │              │  │ - S3 (Imágenes)         │
│ - SDK            │  │ - Tracking   │  │ - CloudFront (CDN)      │
│ - Pagos síncronos│  │ - Guías      │  │ - CloudWatch (Logs)     │
│ - Guardar tarj.  │  │ - Costos     │  └─────────────────────────┘
└──────────────────┘  └──────────────┘
```

### Flujos Principales - Fase Piloto

**1. Compradores → Sistema:**
- Búsqueda de productos con filtros (categoría, precio, marca, vendedor)
- Visualización de fichas de producto con especificaciones
- Agregar productos al carrito
- Proceso de checkout (showcase en MVP, registro preparado para futuro)
- Consulta de estado de pedidos

**2. Sistema → Compradores:**
- Listado de productos con información detallada
- Comparación de precios entre vendedores (modelo Mercado Libre)
- Confirmación de pedido
- Notificaciones de estado (AWS SES)
- Tracking de envío (Olva Courier)

**3. Vendedores → Sistema:**
- Registro y gestión de productos (carga manual)
- Control de inventario/stock
- Configuración de precios con calculadora de comisión (8%)
- Gestión de pedidos y estados
- Estadísticas básicas de ventas

**4. Sistema → Vendedores:**
- Dashboard con métricas (ventas, productos activos, pedidos pendientes)
- Notificaciones de nuevos pedidos (AWS SES)
- Alertas de stock bajo
- Reportes de ventas y comisiones

**5. Sistema ↔ NIUBIZ:**
- Procesamiento de pagos con tarjeta (síncronos)
- Tokenización de tarjetas para pagos futuros (preparado)
- Validación de transacciones
- Gestión de reembolsos (futuro)

**6. Sistema ↔ Olva Courier:**
- Generación de guías de envío
- Cálculo de costos de envío (Lima/Provincia)
- Tracking en tiempo real
- Actualización de estados

**7. Sistema ↔ AWS Services:**
- Almacenamiento de imágenes (S3)
- Distribución de contenido (CloudFront)
- Envío de emails (SES)
- Monitorización y logs (CloudWatch)

---

## 2.2. Diagrama de Contenedores (C4 Model - Nivel 2)

```
┌──────────────────────────────────────────────────────────────────────┐
│                        MARKETPLACE NIX MP                             │
│                                                                       │
│  ┌─────────────────────────┐       ┌────────────────────────────┐   │
│  │ Frontend Next.js (SPA)  │       │  API Gateway (AWS)         │   │
│  │ - React 18+             │◀─────▶│  - Routing                 │   │
│  │ - Tailwind CSS          │ HTTPS │  - Rate Limiting           │   │
│  │ - SSR para SEO          │       │  - CORS                    │   │
│  │ - Responsive Design     │       └────────────┬───────────────┘   │
│  │                         │                    │                    │
│  │ Hosted: S3 + CloudFront │                    │ HTTPS/JSON         │
│  └─────────────────────────┘                    │                    │
│                                                  ▼                    │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │              Servidor API REST (Kotlin + Spring Boot)        │   │
│  │                                                              │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │   │
│  │  │ Productos    │  │ Pedidos      │  │ Usuarios/Auth    │  │   │
│  │  │ Service      │  │ Service      │  │ Service          │  │   │
│  │  └──────────────┘  └──────────────┘  └──────────────────┘  │   │
│  │                                                              │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │   │
│  │  │ Pagos        │  │ Envíos       │  │ Notificaciones   │  │   │
│  │  │ Service      │  │ Service      │  │ Service          │  │   │
│  │  └──────────────┘  └──────────────┘  └──────────────────┘  │   │
│  │                                                              │   │
│  │  Hosted: EC2 Auto-Scaling con Docker                        │   │
│  └────────┬──────────────────┬──────────────────┬──────────────┘   │
│           │                  │                  │                   │
│           ▼                  ▼                  ▼                   │
│  ┌─────────────────┐  ┌──────────────┐  ┌──────────────────┐      │
│  │ MySQL RDS       │  │ Redis        │  │ AWS S3           │      │
│  │ (ElastiCache)   │  │ (Cache)      │  │ (Imágenes)       │      │
│  │                 │  │              │  │                  │      │
│  │ - Productos     │  │ - Búsquedas  │  │ - Productos      │      │
│  │ - Usuarios      │  │ - Sesiones   │  │ - Categorías     │      │
│  │ - Pedidos       │  │ - Carrito    │  │ - Vendedores     │      │
│  │ - Inventario    │  │              │  │                  │      │
│  │                 │  │ Future       │  │ + CloudFront CDN │      │
│  │ Single-AZ       │  │              │  │                  │      │
│  └─────────────────┘  └──────────────┘  └──────────────────┘      │
│                                                                     │
└──────────────────────────────────────────────────────────────────────┘
                          │
          ┌───────────────┴───────────────┬──────────────────┐
          ▼                               ▼                  ▼
┌──────────────────┐      ┌───────────────────────┐  ┌───────────────┐
│ NIUBIZ SDK       │      │ Olva Courier API      │  │ AWS SES       │
│ (Pagos)          │      │ (Envíos)              │  │ (Emails)      │
│                  │      │                       │  │               │
│ - Tokenización   │      │ - Guías de envío      │  │ - Pedidos     │
│ - Validación     │      │ - Tracking            │  │ - Notificac.  │
│ - Transacciones  │      │ - Cálculo de costos   │  │               │
└──────────────────┘      └───────────────────────┘  └───────────────┘
```

### Componentes Principales

#### 1. Frontend (Next.js + React 18+)
- **Responsabilidad**: Interfaz de usuario para compradores y backoffice para vendedores
- **Tecnología**: 
  - Next.js 13+ con App Router (SSR para SEO)
  - React 18+ con Hooks
  - Tailwind CSS para estilos
  - React Hook Form + Yup para validación
- **Hosting**: S3 + CloudFront (CDN)
- **Funcionalidades clave**:
  - Catálogo de productos con filtros
  - Ficha de producto individual
  - Carrito de compras
  - Checkout (showcase en MVP)
  - Backoffice del vendedor (dashboard, productos, pedidos)

#### 2. API Gateway (AWS)
- **Responsabilidad**: Punto de entrada único, seguridad, rate limiting
- **Funcionalidades**:
  - Enrutamiento de peticiones
  - Rate limiting (prevención de abuso)
  - CORS configuration
  - SSL/TLS termination

#### 3. Servidor API REST (Kotlin + Spring Boot)
- **Responsabilidad**: Lógica de negocio principal
- **Arquitectura**: Monolítica modular organizada por servicios
- **Módulos principales**:
  
  **a) Productos Service:**
  - CRUD de productos
  - Búsqueda y filtrado
  - Gestión de categorías
  - Variantes y tags
  
  **b) Pedidos Service:**
  - Creación de pedidos
  - Gestión de estados
  - Cálculo de comisiones (8%)
  - Historial de pedidos
  
  **c) Usuarios/Auth Service:**
  - Autenticación JWT
  - Roles (Admin, Vendedor, Comprador)
  - Sesiones
  - Registro (preparado para futuro)
  
  **d) Pagos Service:**
  - Integración NIUBIZ SDK
  - Procesamiento de pagos síncronos
  - Tokenización de tarjetas (preparado)
  - Gestión de transacciones
  
  **e) Envíos Service:**
  - Integración Olva Courier API
  - Generación de guías
  - Tracking de envíos
  - Cálculo de costos
  
  **f) Notificaciones Service:**
  - Envío de emails vía AWS SES
  - Templates de emails
  - Cola de notificaciones (futuro con SQS)

- **Hosting**: EC2 con Auto-Scaling, contenedorizado con Docker
- **Patrones**:
  - Repository pattern
  - Service layer
  - DTO (Data Transfer Objects)
  - Dependency injection (Spring)

#### 4. MySQL RDS (Base de Datos Principal)
- **Responsabilidad**: Almacenamiento transaccional
- **Configuración**:
  - MySQL 8.0
  - Instance type: db.t3.small (MVP) → db.t3.medium (futuro)
  - Single-AZ (MVP) → Multi-AZ (Fase 2)
  - Backups automáticos diarios (7 días retención)
  - Almacenamiento: 20 GB inicial, escalable
- **Datos almacenados**:
  - Usuarios (vendedores, compradores, admin)
  - Productos y categorías
  - Inventario/stock
  - Pedidos y transacciones
  - Comisiones

#### 5. Redis (ElastiCache) - Futuro Implementado
- **Responsabilidad**: Caché y optimización de rendimiento
- **Configuración**:
  - Redis 7.0
  - Instance type: cache.t3.micro (inicio)
  - Single node (MVP)
- **Uso**:
  - Caché de búsquedas de productos
  - Sesiones de usuario
  - Carrito temporal
  - Rate limiting

#### 6. AWS S3 (Almacenamiento de Objetos)
- **Responsabilidad**: Almacenamiento de imágenes y archivos estáticos
- **Buckets**:
  - `nixmp-products-images`: Fotos de productos
  - `nixmp-static-assets`: Assets del frontend
  - `nixmp-backups`: Backups y exports
- **Configuración**:
  - Versionado habilitado
  - Lifecycle policies (transición a IA después de 90 días)
  - CloudFront para CDN

#### 7. AWS CloudFront (CDN)
- **Responsabilidad**: Distribución de contenido estático
- **Configuración**:
  - Caché de imágenes de productos
  - Distribución del frontend (Next.js static)
  - SSL/TLS certificado
  - Compresión automática (Gzip, Brotli)

#### 8. AWS SES (Simple Email Service)
- **Responsabilidad**: Envío de notificaciones por email
- **Tipos de emails**:
  - Confirmación de pedido (compradores)
  - Cambios de estado de pedido
  - Notificaciones a vendedores (nuevos pedidos)
  - Alertas de stock bajo
- **Configuración**:
  - Templates HTML personalizables
  - Tracking de bounces y aperturas

---

## 2.3. Descripción de Alto Nivel y Estructura de Ficheros

### Stack Tecnológico Detallado

#### Frontend Stack
```
Next.js 13+ (React 18+)
├── React Router (navegación)
├── Tailwind CSS (estilos utility-first)
├── React Hook Form + Yup (formularios y validación)
├── Axios (HTTP client)
├── React Query (server state management)
├── Zustand o Context API (client state)
└── TypeScript (type safety)

Build Tools:
├── Next.js built-in (Webpack + SWC)
├── ESLint + Prettier (code quality)
├── Husky (git hooks)
└── Jest + Testing Library (testing)
```

#### Backend Stack
```
Kotlin 1.9+ (Spring Boot 3.x)
├── Spring Data JPA (ORM)
├── Spring Security (autenticación JWT)
├── Spring Web (REST controllers)
├── Hibernate (persistence)
├── NIUBIZ SDK (pagos)
├── Olva Courier SDK/API client (envíos)
└── AWS SDK (S3, SES)

Development Tools:
├── Gradle (build tool)
├── JUnit 5 + MockK (testing)
├── Testcontainers (integration testing)
└── Ktlint (code style)
```

#### Infraestructura y DevOps
```
AWS Cloud Platform
├── EC2 (application hosting con Docker)
├── RDS MySQL (database)
├── ElastiCache Redis (cache - futuro)
├── S3 (object storage)
├── CloudFront (CDN)
├── Route 53 (DNS)
├── Certificate Manager (SSL/TLS)
├── CloudWatch (monitoring y logs)
├── SES (email)
└── IAM (seguridad y accesos)

Infrastructure as Code:
├── Terraform (provisioning)
├── Docker + Docker Compose (containerization)
└── GitHub Actions (CI/CD)
```

---

### Estructura de Ficheros del Proyecto

```
nixmp/
│
├── 📁 frontend/                              # Next.js Application
│   ├── 📁 public/
│   │   ├── favicon.ico
│   │   ├── logo.svg
│   │   └── robots.txt
│   │
│   ├── 📁 src/
│   │   ├── 📁 app/                           # Next.js App Router
│   │   │   ├── (marketplace)/                # Grupo de rutas público
│   │   │   │   ├── page.tsx                  # Home
│   │   │   │   ├── productos/
│   │   │   │   │   ├── page.tsx              # Listado productos
│   │   │   │   │   └── [id]/
│   │   │   │   │       └── page.tsx          # Ficha producto
│   │   │   │   ├── categorias/
│   │   │   │   │   └── [slug]/
│   │   │   │   │       └── page.tsx          # Productos por categoría
│   │   │   │   ├── carrito/
│   │   │   │   │   └── page.tsx              # Carrito
│   │   │   │   └── checkout/
│   │   │   │       └── page.tsx              # Checkout (showcase)
│   │   │   │
│   │   │   ├── (backoffice)/                 # Grupo de rutas vendedor
│   │   │   │   ├── dashboard/
│   │   │   │   │   └── page.tsx              # Dashboard vendedor
│   │   │   │   ├── productos/
│   │   │   │   │   ├── page.tsx              # Gestión productos
│   │   │   │   │   ├── nuevo/
│   │   │   │   │   │   └── page.tsx          # Crear producto
│   │   │   │   │   └── [id]/
│   │   │   │   │       └── editar/
│   │   │   │   │           └── page.tsx      # Editar producto
│   │   │   │   ├── pedidos/
│   │   │   │   │   ├── page.tsx              # Lista pedidos
│   │   │   │   │   └── [id]/
│   │   │   │   │       └── page.tsx          # Detalle pedido
│   │   │   │   └── estadisticas/
│   │   │   │       └── page.tsx              # Stats y reportes
│   │   │   │
│   │   │   ├── api/                          # API Routes (si se usan)
│   │   │   │   └── proxy/
│   │   │   │       └── [...path]/
│   │   │   │           └── route.ts
│   │   │   │
│   │   │   ├── layout.tsx                    # Root layout
│   │   │   ├── error.tsx                     # Error boundary
│   │   │   └── loading.tsx                   # Loading state
│   │   │
│   │   ├── 📁 components/                    # Componentes reutilizables
│   │   │   ├── 📁 common/
│   │   │   │   ├── Header.tsx
│   │   │   │   ├── Footer.tsx
│   │   │   │   ├── LoadingSpinner.tsx
│   │   │   │   ├── ErrorBoundary.tsx
│   │   │   │   └── Breadcrumb.tsx
│   │   │   │
│   │   │   ├── 📁 productos/
│   │   │   │   ├── ProductCard.tsx
│   │   │   │   ├── ProductList.tsx
│   │   │   │   ├── ProductFilters.tsx
│   │   │   │   ├── ProductDetails.tsx
│   │   │   │   └── ImageGallery.tsx
│   │   │   │
│   │   │   ├── 📁 carrito/
│   │   │   │   ├── CartItem.tsx
│   │   │   │   ├── CartSummary.tsx
│   │   │   │   └── CartButton.tsx
│   │   │   │
│   │   │   ├── 📁 checkout/
│   │   │   │   ├── CheckoutForm.tsx
│   │   │   │   ├── ShippingForm.tsx
│   │   │   │   ├── PaymentForm.tsx
│   │   │   │   └── OrderSummary.tsx
│   │   │   │
│   │   │   ├── 📁 backoffice/
│   │   │   │   ├── Sidebar.tsx
│   │   │   │   ├── DashboardCards.tsx
│   │   │   │   ├── SalesChart.tsx
│   │   │   │   ├── ProductForm.tsx
│   │   │   │   ├── ProductTable.tsx
│   │   │   │   ├── OrderTable.tsx
│   │   │   │   └── ComissionCalculator.tsx
│   │   │   │
│   │   │   └── 📁 ui/                        # Componentes UI básicos
│   │   │       ├── Button.tsx
│   │   │       ├── Input.tsx
│   │   │       ├── Select.tsx
│   │   │       ├── Modal.tsx
│   │   │       ├── Card.tsx
│   │   │       └── Badge.tsx
│   │   │
│   │   ├── 📁 hooks/                         # Custom hooks
│   │   │   ├── useAuth.ts
│   │   │   ├── useCart.ts
│   │   │   ├── useProducts.ts
│   │   │   ├── useOrders.ts
│   │   │   └── useDebounce.ts
│   │   │
│   │   ├── 📁 services/                      # API calls
│   │   │   ├── api.ts                        # Axios config
│   │   │   ├── authService.ts
│   │   │   ├── productService.ts
│   │   │   ├── cartService.ts
│   │   │   ├── orderService.ts
│   │   │   └── vendorService.ts
│   │   │
│   │   ├── 📁 lib/                           # Utilidades
│   │   │   ├── constants.ts
│   │   │   ├── formatters.ts                 # Formateo PEN, fechas
│   │   │   ├── validators.ts
│   │   │   └── utils.ts
│   │   │
│   │   ├── 📁 types/                         # TypeScript types
│   │   │   ├── product.ts
│   │   │   ├── order.ts
│   │   │   ├── user.ts
│   │   │   └── api.ts
│   │   │
│   │   └── 📁 styles/                        # Estilos globales
│   │       ├── globals.css
│   │       └── tailwind.css
│   │
│   ├── 📁 __tests__/                         # Tests
│   │   ├── 📁 components/
│   │   ├── 📁 pages/
│   │   └── 📁 integration/
│   │
│   ├── package.json
│   ├── next.config.js
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   ├── .eslintrc.json
│   └── README.md
│
├── 📁 backend/                               # Kotlin + Spring Boot API
│   ├── 📁 src/
│   │   ├── 📁 main/
│   │   │   ├── 📁 kotlin/com/nixmp/
│   │   │   │   ├── 📁 config/                # Configuraciones
│   │   │   │   │   ├── SecurityConfig.kt
│   │   │   │   │   ├── DatabaseConfig.kt
│   │   │   │   │   ├── RedisConfig.kt
│   │   │   │   │   ├── AwsConfig.kt
│   │   │   │   │   └── CorsConfig.kt
│   │   │   │   │
│   │   │   │   ├── 📁 controller/            # REST Controllers
│   │   │   │   │   ├── AuthController.kt
│   │   │   │   │   ├── ProductController.kt
│   │   │   │   │   ├── OrderController.kt
│   │   │   │   │   ├── CategoryController.kt
│   │   │   │   │   ├── VendorController.kt
│   │   │   │   │   └── HealthController.kt
│   │   │   │   │
│   │   │   │   ├── 📁 service/               # Lógica de negocio
│   │   │   │   │   ├── AuthService.kt
│   │   │   │   │   ├── ProductService.kt
│   │   │   │   │   ├── OrderService.kt
│   │   │   │   │   ├── CartService.kt
│   │   │   │   │   ├── PaymentService.kt
│   │   │   │   │   ├── ShippingService.kt
│   │   │   │   │   ├── NotificationService.kt
│   │   │   │   │   ├── ComissionService.kt
│   │   │   │   │   └── InventoryService.kt
│   │   │   │   │
│   │   │   │   ├── 📁 repository/            # Acceso a datos
│   │   │   │   │   ├── UserRepository.kt
│   │   │   │   │   ├── ProductRepository.kt
│   │   │   │   │   ├── OrderRepository.kt
│   │   │   │   │   ├── CategoryRepository.kt
│   │   │   │   │   └── TransactionRepository.kt
│   │   │   │   │
│   │   │   │   ├── 📁 model/                 # Entidades JPA
│   │   │   │   │   ├── User.kt
│   │   │   │   │   ├── Product.kt
│   │   │   │   │   ├── Order.kt
│   │   │   │   │   ├── OrderItem.kt
│   │   │   │   │   ├── Category.kt
│   │   │   │   │   ├── Transaction.kt
│   │   │   │   │   ├── Vendor.kt
│   │   │   │   │   └── Shipping.kt
│   │   │   │   │
│   │   │   │   ├── 📁 dto/                   # Data Transfer Objects
│   │   │   │   │   ├── request/
│   │   │   │   │   │   ├── LoginRequest.kt
│   │   │   │   │   │   ├── ProductRequest.kt
│   │   │   │   │   │   ├── OrderRequest.kt
│   │   │   │   │   │   └── CheckoutRequest.kt
│   │   │   │   │   │
│   │   │   │   │   └── response/
│   │   │   │   │       ├── AuthResponse.kt
│   │   │   │   │       ├── ProductResponse.kt
│   │   │   │   │       ├── OrderResponse.kt
│   │   │   │   │       └── ApiResponse.kt
│   │   │   │   │
│   │   │   │   ├── 📁 integration/           # Integraciones externas
│   │   │   │   │   ├── 📁 niubiz/
│   │   │   │   │   │   ├── NiubizClient.kt
│   │   │   │   │   │   ├── NiubizService.kt
│   │   │   │   │   │   └── NiubizConfig.kt
│   │   │   │   │   │
│   │   │   │   │   ├── 📁 olva/
│   │   │   │   │   │   ├── OlvaClient.kt
│   │   │   │   │   │   ├── OlvaService.kt
│   │   │   │   │   │   └── OlvaConfig.kt
│   │   │   │   │   │
│   │   │   │   │   └── 📁 aws/
│   │   │   │   │       ├── S3Service.kt
│   │   │   │   │       ├── SESService.kt
│   │   │   │   │       └── CloudWatchService.kt
│   │   │   │   │
│   │   │   │   ├── 📁 security/              # Seguridad
│   │   │   │   │   ├── JwtTokenProvider.kt
│   │   │   │   │   ├── JwtAuthenticationFilter.kt
│   │   │   │   │   └── UserDetailsServiceImpl.kt
│   │   │   │   │
│   │   │   │   ├── 📁 exception/             # Manejo de errores
│   │   │   │   │   ├── GlobalExceptionHandler.kt
│   │   │   │   │   ├── BusinessException.kt
│   │   │   │   │   ├── NotFoundException.kt
│   │   │   │   │   └── ValidationException.kt
│   │   │   │   │
│   │   │   │   ├── 📁 util/                  # Utilidades
│   │   │   │   │   ├── DateUtils.kt
│   │   │   │   │   ├── CurrencyUtils.kt
│   │   │   │   │   ├── ValidationUtils.kt
│   │   │   │   │   └── ImageUtils.kt
│   │   │   │   │
│   │   │   │   └── NixmpApplication.kt       # Main class
│   │   │   │
│   │   │   └── 📁 resources/
│   │   │       ├── application.yml
│   │   │       ├── application-dev.yml
│   │   │       ├── application-staging.yml
│   │   │       ├── application-prod.yml
│   │   │       ├── 📁 db/migration/          # Flyway migrations
│   │   │       │   ├── V1__create_users_table.sql
│   │   │       │   ├── V2__create_products_table.sql
│   │   │       │   ├── V3__create_orders_table.sql
│   │   │       │   └── V4__create_categories_table.sql
│   │   │       │
│   │   │       └── 📁 templates/             # Email templates
│   │   │           ├── order-confirmation.html
│   │   │           ├── order-status-update.html
│   │   │           └── new-order-vendor.html
│   │   │
│   │   └── 📁 test/
│   │       ├── 📁 kotlin/com/nixmp/
│   │       │   ├── 📁 unit/
│   │       │   │   ├── service/
│   │       │   │   └── util/
│   │       │   │
│   │       │   ├── 📁 integration/
│   │       │   │   ├── controller/
│   │       │   │   └── repository/
│   │       │   │
│   │       │   └── 📁 e2e/
│   │       │       └── ApiE2ETests.kt
│   │       │
│   │       └── 📁 resources/
│   │           └── application-test.yml
│   │
│   ├── build.gradle.kts
│   ├── settings.gradle.kts
│   ├── Dockerfile
│   └── README.md
│
├── 📁 infrastructure/                        # IaC y deployment
│   ├── 📁 terraform/
│   │   ├── 📁 modules/
│   │   │   ├── 📁 vpc/
│   │   │   ├── 📁 ec2/
│   │   │   ├── 📁 rds/
│   │   │   ├── 📁 s3/
│   │   │   └── 📁 cloudfront/
│   │   │
│   │   ├── 📁 environments/
│   │   │   ├── 📁 dev/
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   └── terraform.tfvars
│   │   │   │
│   │   │   ├── 📁 staging/
│   │   │   └── 📁 prod/
│   │   │
│   │   └── providers.tf
│   │
│   ├── 📁 docker/
│   │   ├── docker-compose.yml
│   │   ├── docker-compose.prod.yml
│   │   ├── Dockerfile.frontend
│   │   └── Dockerfile.backend
│   │
│   └── 📁 scripts/
│       ├── deploy.sh
│       ├── backup.sh
│       └── health-check.sh
│
├── 📁 .github/                               # CI/CD
│   ├── 📁 workflows/
│   │   ├── frontend-ci.yml
│   │   ├── backend-ci.yml
│   │   ├── deploy-staging.yml
│   │   └── deploy-production.yml
│   │
│   └── 📁 templates/
│       ├── pull_request_template.md
│       └── issue_template.md
│
├── 📁 docs/                                  # Documentación
│   ├── 📁 api/
│   │   ├── openapi.yaml
│   │   └── postman-collection.json
│   │
│   ├── 📁 architecture/
│   │   ├── system-design.md
│   │   ├── database-schema.md
│   │   └── deployment-guide.md
│   │
│   └── 📁 guides/
│       ├── setup-guide.md
│       └── vendor-manual.md
│
├── .gitignore
├── README.md
├── CHANGELOG.md
└── LICENSE
```

---

## 2.4. Infraestructura y Despliegue en AWS

### Configuración de Infraestructura AWS

#### Presupuesto Total: $200/mes

```yaml
Desglose de Costos Estimados (Producción):

Compute:
  - EC2 t3.small (2 instancias Auto-Scaling): $30-40/mes
  
Database:
  - RDS MySQL db.t3.small (Single-AZ): $40-50/mes
  
Cache (Futuro):
  - ElastiCache Redis cache.t3.micro: $15/mes
  
Storage:
  - S3 (imágenes + backups): $10-15/mes
  - CloudFront (CDN): $10-15/mes
  
Networking:
  - Route 53: $1/mes
  - Certificate Manager: $0 (gratis)
  - Data Transfer: $10-20/mes
  
Email:
  - AWS SES: $5-10/mes (1000-5000 emails)
  
Monitoring:
  - CloudWatch Logs + Metrics: $5-10/mes
  
API Gateway (opcional):
  - $5-10/mes
  
Load Balancer:
  - ALB: $20-25/mes

Total: ~$150-210/mes
```

### Arquitectura de Red (VPC)

```
NIXMP VPC (10.0.0.0/16)
│
├── Zona de Disponibilidad A (us-east-1a)
│   ├── Subnet Pública A (10.0.1.0/24)    # ALB, NAT Gateway
│   └── Subnet Privada A (10.0.3.0/24)    # EC2, RDS Primary
│
└── Zona de Disponibilidad B (us-east-1b)
    ├── Subnet Pública B (10.0.2.0/24)    # ALB (HA)
    └── Subnet Privada B (10.0.4.0/24)    # EC2 (HA), RDS Standby (futuro)
```

### Componentes de Infraestructura

#### 1. Compute Layer (EC2 con Docker)

**Producción:**
```yaml
Instance Type: t3.small (2 vCPU, 2 GB RAM)
Min Instances: 2
Max Instances: 4
Auto Scaling Target: 70% CPU
Container: Docker con backend Kotlin
Load Balancer: Application Load Balancer (ALB)
Health Checks: /api/health endpoint
```

**Staging:**
```yaml
Instance Type: t3.micro (2 vCPU, 1 GB RAM)
Min Instances: 1
Max Instances: 2
```

**Development:**
```yaml
Instance Type: t3.micro (compartido)
Min Instances: 1
Max Instances: 1
```

#### 2. Base de Datos (RDS MySQL)

**Producción:**
```yaml
Instance Class: db.t3.small
Engine: MySQL 8.0
Multi-AZ: No (MVP) → Sí (Fase 2)
Storage: 20 GB SSD (gp2), auto-scaling hasta 100 GB
Backup Retention: 7 días
Backup Window: 03:00-04:00 UTC-5 (Lima)
Maintenance Window: Domingo 04:00-05:00 UTC-5
Encryption: Sí (at rest)
Read Replica: No (MVP) → 1 (Fase 2)
```

**Staging:**
```yaml
Instance Class: db.t3.micro
Engine: MySQL 8.0
Multi-AZ: No
Storage: 10 GB SSD
Backup Retention: 3 días
```

#### 3. Cache Layer (ElastiCache Redis) - Futuro

**Producción (cuando se implemente):**
```yaml
Node Type: cache.t3.micro
Number of Nodes: 1 (Single node en MVP)
Engine: Redis 7.0
Automatic Failover: No (MVP) → Sí (Fase 2)
Backup: Diario
```

#### 4. Storage (S3)

**Buckets:**
```yaml
nixmp-products-prod:
  Purpose: Imágenes de productos
  Storage Class: Standard
  Versioning: Enabled
  Lifecycle: Transition to IA after 90 days
  Public Access: Blocked (CDN via CloudFront)
  
nixmp-backups-prod:
  Purpose: Backups de BD y exports
  Storage Class: Standard-IA
  Encryption: AES-256
  Lifecycle: Delete after 180 days
  
nixmp-logs-prod:
  Purpose: Logs de aplicación
  Storage Class: Standard
  Lifecycle: Delete after 60 days
```

#### 5. CDN (CloudFront)

```yaml
Distribution Configuration:
  Origins:
    - S3 Bucket (Frontend): nixmp-frontend-prod
    - S3 Bucket (Images): nixmp-products-prod
    - ALB (API): api.nixmp.com
  
  Behaviors:
    - /api/*: Forward to ALB (no caching)
    - /images/*: Cache for 1 year
    - /*: Cache for 1 hour (Next.js pages)
  
  SSL Certificate: AWS Certificate Manager (gratis)
  Price Class: Use Only US, Canada and Europe
  Compression: Enabled (Gzip, Brotli)
```

#### 6. Email Service (AWS SES)

```yaml
Configuration:
  Region: us-east-1
  Identity: nixmp.com (dominio verificado)
  Templates: 
    - order-confirmation
    - order-status-update
    - new-order-vendor
    - stock-alert-vendor
  
  Sending Limits:
    - Daily: 200 emails/day (inicial) → Aumenta con uso
    - Rate: 1 email/second (inicial)
  
  Bounce/Complaint Handling:
    - SNS topic para notificaciones
    - Automatic suppression list
```

### Security Groups

```yaml
ALB Security Group (nixmp-alb-sg):
  Inbound:
    - Port 80 (HTTP): 0.0.0.0/0 → Redirect to 443
    - Port 443 (HTTPS): 0.0.0.0/0
  Outbound:
    - All traffic: EC2 Security Group

EC2 Security Group (nixmp-backend-sg):
  Inbound:
    - Port 8080: ALB Security Group only
    - Port 22 (SSH): Bastion host only (emergencias)
  Outbound:
    - Port 443: 0.0.0.0/0 (NIUBIZ, Olva, AWS APIs)
    - Port 3306: RDS Security Group
    - Port 6379: Redis Security Group (futuro)

RDS Security Group (nixmp-rds-sg):
  Inbound:
    - Port 3306: EC2 Security Group only
  Outbound: None

Redis Security Group (nixmp-redis-sg) - Futuro:
  Inbound:
    - Port 6379: EC2 Security Group only
  Outbound: None
```

### Estrategia de Despliegue

#### CI/CD Pipeline con GitHub Actions

**1. Frontend Deployment Pipeline**

```yaml
# .github/workflows/frontend-deploy.yml

Trigger:
  - Push to 'develop' → Deploy to Staging
  - Push to 'main' → Deploy to Production (manual approval)

Jobs:
  1. Build & Test:
     - Checkout code
     - Setup Node.js 18.x
     - npm ci
     - npm run test
     - npm run lint
     - npm run build
     - Upload build artifacts
  
  2. Deploy to S3:
     - Download build artifacts
     - Sync to S3 bucket
     - Invalidate CloudFront cache
  
  3. Smoke Tests:
     - Health check endpoints
     - Verify critical pages load

Estimated Duration: 5-8 minutes
```

**2. Backend Deployment Pipeline**

```yaml
# .github/workflows/backend-deploy.yml

Trigger:
  - Push to 'develop' → Deploy to Staging
  - Push to 'main' → Deploy to Production (manual approval)

Jobs:
  1. Build & Test:
     - Checkout code
     - Setup JDK 17
     - Gradle build
     - Run unit tests (70% coverage minimum)
     - Run integration tests
     - Static analysis (Ktlint)
  
  2. Docker Build:
     - Build Docker image
     - Tag with commit SHA
     - Push to ECR (Elastic Container Registry)
  
  3. Deploy to EC2:
     - SSH to EC2 instances
     - Pull new Docker image
     - Rolling update (one instance at a time)
     - Health checks after each update
     - Rollback if health checks fail
  
  4. Post-Deployment:
     - Run E2E tests
     - Monitor for 10 minutes
     - Slack notification

Estimated Duration: 10-15 minutes
```

### Estrategia Rolling Deployment

```
┌─────────────────────────────────────────────────────┐
│        Rolling Deployment - Zero Downtime            │
└─────────────────────────────────────────────────────┘

Instancias: EC2-1, EC2-2

Paso 1: Deploy EC2-1
  ├─▶ ALB redirect traffic to EC2-2 only
  ├─▶ Update EC2-1 with new Docker image
  ├─▶ Health check EC2-1
  └─▶ ALB add EC2-1 back to pool ✅

Paso 2: Deploy EC2-2
  ├─▶ ALB redirect traffic to EC2-1 only
  ├─▶ Update EC2-2 with new Docker image
  ├─▶ Health check EC2-2
  └─▶ ALB add EC2-2 back to pool ✅

Resultado: 0 downtime, usuarios no afectados
```

### Estrategias de Rollback

#### 1. Rollback Automático

```yaml
Triggers automáticos:
  - Health check failures (>3 consecutive)
  - Error rate > 10% durante 5 minutos
  - Response time > 5000ms durante 10 minutos
  - Database connection failures

Actions:
  - Stop deployment immediately
  - Rollback to previous Docker image
  - Restore previous version in EC2
  - Slack alert to team
  - Log incident in CloudWatch
```

#### 2. Rollback Manual

```bash
# Script de rollback rápido
./infrastructure/scripts/rollback.sh production v1.2.3

# Pasos internos:
# 1. Identifica versión anterior
# 2. Pull Docker image anterior desde ECR
# 3. Rolling update a versión anterior
# 4. Health checks
# 5. Confirmación

Tiempo estimado: 3-5 minutos
```

### Configuración de Entornos

#### Development

```yaml
Purpose: Desarrollo local y testing individual
Infrastructure:
  - EC2: t3.micro (1 instancia compartida) o local
  - RDS: db.t3.micro (compartida) o MySQL local
  - Redis: Local con Docker
  - S3: Bucket compartido dev
  
Deployment:
  - Trigger: Push a feature branches
  - Strategy: Direct deployment
  - Rollback: Manual only
  - Retention: 3 días logs

Access:
  - Developers: Full access
  - Database: Accessible desde VPN
```

#### Staging

```yaml
Purpose: Testing de integración y UAT con vendedores
Infrastructure:
  - EC2: t3.micro (1-2 instancias)
  - RDS: db.t3.micro (Single-AZ, 3-day backup)
  - Redis: cache.t3.micro (1 nodo)
  - S3: Bucket dedicado staging
  
Deployment:
  - Trigger: Push to 'develop' branch
  - Strategy: Rolling updates
  - Rollback: Automatic on failure
  - Retention: 7 días logs, 3 días backups

Access:
  - QA Team: Web + SSH via bastion
  - Developers: SSH via bastion
  - Vendedores piloto: Web only
  - NIUBIZ: Sandbox
  - Olva Courier: Test API
```

#### Production

```yaml
Purpose: Entorno live para usuarios reales
Infrastructure:
  - EC2: t3.small (2-4 instancias con ASG)
  - RDS: db.t3.small (Single-AZ MVP → Multi-AZ Fase 2)
  - Redis: cache.t3.micro (futuro)
  - S3: Múltiples buckets con versionado
  - CloudFront: CDN global
  - ALB: Load balancer con SSL
  
Deployment:
  - Trigger: Push to 'main' + manual approval
  - Strategy: Rolling deployment
  - Rollback: Automatic + manual override
  - Retention: 30 días logs, 7 días backups

Access:
  - Limited SSH (emergency only via bastion)
  - Database: Private subnet only
  - NIUBIZ: Production API
  - Olva Courier: Production API

Monitoring:
  - CloudWatch dashboards
  - Alertas 24/7
  - Health checks cada 30 segundos
```

---

## 2.5. Seguridad

### Arquitectura de Seguridad Multi-Capa

```
┌───────────────────────────────────────────────────┐
│              CAPA DE PERÍMETRO                    │
├───────────────────────────────────────────────────┤
│ CloudFront → WAF → ALB → SSL/TLS → Route 53      │
└───────────────────────────────────────────────────┘
                    ↓
┌───────────────────────────────────────────────────┐
│            CAPA DE APLICACIÓN                     │
├───────────────────────────────────────────────────┤
│ Rate Limiting → CORS → JWT Auth → Input Validation│
└───────────────────────────────────────────────────┘
                    ↓
┌───────────────────────────────────────────────────┐
│              CAPA DE DATOS                        │
├───────────────────────────────────────────────────┤
│ Encryption at Rest → Encryption in Transit → RBAC │
└───────────────────────────────────────────────────┘
                    ↓
┌───────────────────────────────────────────────────┐
│            CAPA DE AUDITORÍA                      │
├───────────────────────────────────────────────────┤
│ CloudWatch Logs → Audit Trail → Compliance        │
└───────────────────────────────────────────────────┘
```

### 1. Autenticación y Autorización

#### Sistema de Autenticación JWT

```kotlin
// Kotlin - Spring Security Config

@Configuration
@EnableWebSecurity
class SecurityConfig {
    
    @Bean
    fun filterChain(http: HttpSecurity): SecurityFilterChain {
        http
            .csrf().disable()
            .sessionManagement()
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            .and()
            .authorizeHttpRequests()
                // Endpoints públicos
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/products/**").permitAll()
                .requestMatchers("/api/categories/**").permitAll()
                
                // Autenticación
                .requestMatchers("/api/auth/**").permitAll()
                
                // Endpoints de vendedor
                .requestMatchers("/api/vendor/**")
                    .hasAnyRole("VENDOR", "ADMIN")
                
                // Endpoints de admin
                .requestMatchers("/api/admin/**")
                    .hasRole("ADMIN")
                
                // Todo lo demás requiere autenticación
                .anyRequest().authenticated()
            .and()
            .addFilterBefore(
                jwtAuthenticationFilter,
                UsernamePasswordAuthenticationFilter::class.java
            )
        
        return http.build()
    }
}
```

#### Roles y Permisos (RBAC)

```yaml
Roles del Sistema:

1. ADMIN (Tú - Administrador NIX MP):
   Permissions:
     - users.manage
     - vendors.approve
     - vendors.suspend
     - products.moderate
     - orders.view_all
     - system.config
     - analytics.view_all
     - comissions.manage

2. VENDOR (Vendedores piloto):
   Permissions:
     - products.create (propios)
     - products.update (propios)
     - products.delete (propios)
     - inventory.manage (propio)
     - orders.view (propios)
     - orders.update_status (propios)
     - statistics.view (propias)
     - profile.manage (propio)

3. BUYER (Compradores) - Futuro:
   Permissions:
     - products.view
     - cart.manage
     - orders.create
     - orders.view (propios)
     - profile.manage (propio)
     - reviews.create (futuro)

4. GUEST (Invitado - MVP):
   Permissions:
     - products.view
     - cart.manage (temporal)
     - checkout.showcase
```

### 2. Cifrado

#### Encryption at Rest

```yaml
RDS MySQL:
  - Engine: MySQL 8.0 with encryption enabled
  - KMS Key: AWS managed key
  - Backup encryption: Enabled
  - Performance Insights: Encrypted

S3 Buckets:
  - Default encryption: AES-256 (SSE-S3)
  - Products images: Server-side encryption
  - Backups: Server-side encryption with KMS
  - Bucket policies: Enforce SSL/TLS

EBS Volumes (EC2):
  - All volumes encrypted
  - Default encryption enabled
  - Snapshot encryption: Automatic
```

#### Encryption in Transit

```yaml
SSL/TLS Configuration:
  - TLS 1.2 minimum (TLS 1.3 preferred)
  - Strong cipher suites only
  - Certificate: AWS Certificate Manager (gratuito)
  - HSTS headers enforced
  - Perfect Forward Secrecy (PFS)

API Communications:
  - All API calls require HTTPS
  - Certificate validation enforced
  - No plain HTTP allowed (redirect to HTTPS)

Database Connections:
  - SSL certificates for MySQL connections
  - Redis connections encrypted (cuando se implemente)
```

### 3. Protección de Datos Sensibles

#### Datos Bancarios (NIUBIZ)

```kotlin
// NO almacenamos datos de tarjetas directamente
// Usamos tokenización de NIUBIZ

data class PaymentRequest(
    val amount: BigDecimal,
    val orderId: Long,
    val niubizToken: String  // Token de NIUBIZ, no el número de tarjeta
)

// Para guardar tarjetas (futuro):
data class SavedCard(
    val id: Long,
    val userId: Long,
    val niubizCardToken: String,  // Token de NIUBIZ
    val lastFourDigits: String,    // Solo últimos 4 dígitos
    val cardBrand: String,          // Visa, Mastercard
    val expiryMonth: Int,
    val expiryYear: Int,
    val isDefault: Boolean
)

// NUNCA almacenar:
// - Número completo de tarjeta
// - CVV
// - PIN
```

#### Información Personal

```kotlin
// Hash de passwords con BCrypt
@Service
class AuthService(
    private val passwordEncoder: BCryptPasswordEncoder
) {
    
    fun registerUser(request: RegisterRequest): User {
        val hashedPassword = passwordEncoder.encode(request.password)
        
        return User(
            email = request.email.lowercase(),
            passwordHash = hashedPassword,  // Nunca plain text
            // ... otros campos
        )
    }
}

// Validación de email y teléfono
data class User(
    val email: String,      // Validado con regex
    val phone: String?,     // Opcional, validado
    val dni: String?,       // Encriptado o hasheado (futuro)
    val address: String?    // Guardado solo si necesario
)
```

### 4. Protección contra Amenazas

#### Rate Limiting

```kotlin
// Configuración en API Gateway o Backend

@Configuration
class RateLimitConfig {
    
    @Bean
    fun rateLimiter(): RateLimiter {
        return RateLimiterConfig {
            // Endpoints públicos
            endpoint("/api/products") {
                limit = 100  // requests per minute per IP
            }
            
            endpoint("/api/auth/login") {
                limit = 5    // intentos de login por minuto per IP
                lockoutDuration = 15.minutes
            }
            
            endpoint("/api/auth/register") {
                limit = 3    // registros por hora per IP
            }
            
            // Endpoints de vendedor
            endpoint("/api/vendor/**") {
                limit = 200  // requests per minute per user
            }
        }
    }
}
```

#### Input Validation

```kotlin
// Validación exhaustiva en backend

data class ProductRequest(
    @field:NotBlank(message = "El nombre es obligatorio")
    @field:Size(max = 200, message = "Nombre muy largo")
    val name: String,
    
    @field:NotBlank
    @field:Size(max = 5000, message = "Descripción muy larga")
    val description: String,
    
    @field:Positive(message = "El precio debe ser positivo")
    @field:DecimalMin("0.01")
    @field:DecimalMax("99999.99")
    val price: BigDecimal,
    
    @field:Min(0, message = "Stock no puede ser negativo")
    val stock: Int,
    
    @field:NotNull
    val categoryId: Long
) {
    init {
        // Sanitización adicional
        require(!name.contains("<script>", ignoreCase = true)) {
            "Nombre contiene contenido no permitido"
        }
        require(!description.contains("<script>", ignoreCase = true)) {
            "Descripción contiene contenido no permitido"
        }
    }
}
```

#### SQL Injection Prevention

```kotlin
// Uso de JPA/Hibernate previene SQL injection

@Repository
interface ProductRepository : JpaRepository<Product, Long> {
    
    // Query methods seguros (JPA genera SQL)
    fun findByNameContainingIgnoreCase(name: String): List<Product>
    
    fun findByCategoryId(categoryId: Long): List<Product>
    
    // @Query con parámetros nombrados (seguro)
    @Query("SELECT p FROM Product p WHERE p.vendor.id = :vendorId AND p.active = true")
    fun findActiveProductsByVendor(@Param("vendorId") vendorId: Long): List<Product>
    
    // NUNCA hacer esto (vulnerable a SQL injection):
    // @Query(value = "SELECT * FROM products WHERE name = '$name'", nativeQuery = true)
}
```

#### XSS Prevention

```typescript
// Frontend - Sanitización con DOMPurify

import DOMPurify from 'dompurify';

export function sanitizeHTML(dirty: string): string {
    return DOMPurify.sanitize(dirty, {
        ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'p', 'br'],
        ALLOWED_ATTR: []
    });
}

// Uso en componentes
function ProductDescription({ description }: { description: string }) {
    const clean = sanitizeHTML(description);
    
    return (
        <div 
            className="product-description"
            dangerouslySetInnerHTML={{ __html: clean }}
        />
    );
}
```

### 5. CORS Configuration

```kotlin
@Configuration
class CorsConfig {
    
    @Bean
    fun corsConfigurationSource(): CorsConfigurationSource {
        val configuration = CorsConfiguration()
        
        // Dominios permitidos
        configuration.allowedOrigins = listOf(
            "https://nixmp.com",
            "https://www.nixmp.com",
            "https://staging.nixmp.com"
        )
        
        // Métodos HTTP permitidos
        configuration.allowedMethods = listOf(
            "GET", "POST", "PUT", "DELETE", "PATCH", "OPTIONS"
        )
        
        // Headers permitidos
        configuration.allowedHeaders = listOf(
            "Authorization",
            "Content-Type",
            "X-Requested-With"
        )
        
        // Permitir credenciales (cookies, auth)
        configuration.allowCredentials = true
        
        // Tiempo de cache para preflight
        configuration.maxAge = 3600L
        
        val source = UrlBasedCorsConfigurationSource()
        source.registerCorsConfiguration("/api/**", configuration)
        
        return source
    }
}
```

### 6. Monitorización y Auditoría

#### Logs de Seguridad

```kotlin
@Service
class SecurityAuditService(
    private val logger: Logger
) {
    
    fun logAuthenticationAttempt(
        email: String,
        success: Boolean,
        ip: String
    ) {
        val logEntry = SecurityLog(
            timestamp = Instant.now(),
            eventType = "AUTHENTICATION_ATTEMPT",
            email = email,
            success = success,
            ipAddress = ip,
            userAgent = getCurrentUserAgent()
        )
        
        if (!success) {
            logger.warn("Failed login attempt: $logEntry")
            // Enviar alerta si hay múltiples intentos fallidos
        } else {
            logger.info("Successful login: $email from $ip")
        }
        
        saveToCloudWatch(logEntry)
    }
    
    fun logSuspiciousActivity(
        userId: Long?,
        activity: String,
        details: Map<String, Any>
    ) {
        logger.warn(
            "Suspicious activity detected: $activity for user $userId",
            details
        )
        
        // Alertar al admin
        notifyAdmin("Suspicious Activity", details)
    }
}
```

#### CloudWatch Alerts

```yaml
Security Alerts Configuration:

Critical Alerts:
  - Multiple failed login attempts:
      Condition: >5 failed logins from same IP in 5 minutes
      Action: Block IP temporarily + Slack alert
  
  - SQL injection attempt:
      Condition: Suspicious patterns in logs
      Action: Block request + Email alert
  
  - Unusual access patterns:
      Condition: Access from new country/IP for user
      Action: Email verification required
  
  - Data breach attempt:
      Condition: Mass data download
      Action: Block immediately + SMS alert

Warning Alerts:
  - Rate limit exceeded:
      Condition: User hits rate limit
      Action: Log + temporary slow-down
  
  - Invalid JWT token:
      Condition: Repeated invalid tokens
      Action: Log + monitor
```

### 7. Compliance y Normativas (Futuro)

```yaml
GDPR-like Considerations (Perú):

Data Protection:
  - Consentimiento explícito para marketing
  - Política de privacidad clara
  - Derecho al olvido (futuro)
  - Portabilidad de datos (futuro)
  - Notificación de brechas de seguridad

SUNAT (Facturación Electrónica) - Futuro Fase 2:
  - Integración con SUNAT
  - Emisión de facturas y boletas electrónicas
  - Libros electrónicos
  - Almacenamiento de comprobantes

PCI-DSS Compliance:
  - NO almacenar datos de tarjetas
  - Usar tokenización de NIUBIZ
  - Logs de todas las transacciones
  - Auditoría regular de seguridad
```

---

## 2.6. Sistema de Testing

### Estrategia de Testing - 70% Cobertura

```
             PIRÁMIDE DE TESTING NIX MP
                             
                    🔺 E2E Tests (20%)
                   /                  \
              ┌─────────────────────────┐
              │ Critical User Flows    │
              │ Cypress                │
              │ Cross-browser          │
              └─────────────────────────┘
                 /                  \
            ┌─────────────────────────────┐
            │  Integration Tests (30%)   │
            │  API Endpoints             │
            │  Database Integration      │
            │  External APIs (NIUBIZ/Olva)│
            └─────────────────────────────┘
           /                              \
      ┌─────────────────────────────────────┐
      │        Unit Tests (50%)             │
      │   React Components                  │
      │   Kotlin Services                   │
      │   Utilities                         │
      └─────────────────────────────────────┘
```

### 1. Tests End-to-End (E2E) con Cypress

#### Configuración Cypress

```javascript
// cypress.config.js

const { defineConfig } = require('cypress')

module.exports = defineConfig({
    e2e: {
        baseUrl: 'http://localhost:3000',
        supportFile: 'cypress/support/e2e.js',
        specPattern: 'cypress/e2e/**/*.cy.{js,ts}',
        viewportWidth: 1280,
        viewportHeight: 720,
        
        // Multi-browser
        browsers: ['chrome', 'firefox', 'edge'],
        
        // Mobile viewports
        mobileViewports: [
            { width: 375, height: 667, name: 'iPhone SE' },
            { width: 414, height: 896, name: 'iPhone 11' },
            { width: 360, height: 640, name: 'Android' }
        ],
        
        env: {
            API_URL: 'http://localhost:8080/api',
            VENDOR_EMAIL: 'vendor@test.com',
            VENDOR_PASSWORD: 'TestPass123!'
        }
    }
})
```

#### Tests E2E Críticos

```javascript
// cypress/e2e/user-journey/buyer-flow.cy.js

describe('NIX MP - Flujo Completo de Comprador', () => {
    
    beforeEach(() => {
        cy.visit('/')
        cy.intercept('GET', '/api/products**').as('getProducts')
    })

    it('Usuario busca, agrega al carrito y procede al checkout', () => {
        // 1. Búsqueda de producto
        cy.get('[data-testid="search-input"]')
            .type('GPU RTX 4090')
        cy.get('[data-testid="search-button"]').click()
        
        cy.wait('@getProducts')
        cy.get('[data-testid="product-card"]')
            .should('have.length.at.least', 1)
        
        // 2. Ver detalle del producto
        cy.get('[data-testid="product-card"]').first().click()
        cy.url().should('include', '/productos/')
        cy.get('[data-testid="product-name"]').should('be.visible')
        cy.get('[data-testid="product-price"]').should('contain', 'S/')
        
        // 3. Agregar al carrito
        cy.get('[data-testid="add-to-cart"]').click()
        cy.get('[data-testid="cart-count"]').should('contain', '1')
        
        // 4. Ver carrito
        cy.get('[data-testid="cart-button"]').click()
        cy.url().should('include', '/carrito')
        cy.get('[data-testid="cart-item"]').should('have.length', 1)
        
        // 5. Proceder al checkout (showcase)
        cy.get('[data-testid="checkout-button"]').click()
        cy.url().should('include', '/checkout')
        
        // 6. Llenar formulario de checkout
        cy.get('[data-testid="checkout-name"]')
            .type('Juan Pérez')
        cy.get('[data-testid="checkout-email"]')
            .type('juan@ejemplo.com')
        cy.get('[data-testid="checkout-phone"]')
            .type('987654321')
        
        // 7. Información de envío
        cy.get('[data-testid="checkout-address"]')
            .type('Av. Principal 123')
        cy.get('[data-testid="checkout-district"]')
            .select('Miraflores')
        
        // 8. Confirmación (showcase - no pago real)
        cy.get('[data-testid="confirm-order-showcase"]').click()
        cy.get('[data-testid="success-message"]')
            .should('contain', 'Pedido registrado')
    })
    
    it('Usuario filtra productos por categoría y precio', () => {
        cy.visit('/productos')
        
        // Filtrar por categoría
        cy.get('[data-testid="filter-category"]')
            .select('GPUs / Tarjetas Gráficas')
        cy.wait('@getProducts')
        
        // Filtrar por precio
        cy.get('[data-testid="filter-price-min"]').type('500')
        cy.get('[data-testid="filter-price-max"]').type('2000')
        cy.get('[data-testid="apply-filters"]').click()
        
        // Verificar resultados
        cy.get('[data-testid="product-card"]').each(($card) => {
            cy.wrap($card)
                .find('[data-testid="product-price"]')
                .invoke('text')
                .then((priceText) => {
                    const price = parseFloat(
                        priceText.replace('S/', '').replace(',', '')
                    )
                    expect(price).to.be.within(500, 2000)
                })
        })
    })
})
```

```javascript
// cypress/e2e/vendor/vendor-flow.cy.js

describe('NIX MP - Flujo de Vendedor', () => {
    
    beforeEach(() => {
        // Login como vendedor
        cy.visit('/login')
        cy.get('[data-testid="login-email"]')
            .type(Cypress.env('VENDOR_EMAIL'))
        cy.get('[data-testid="login-password"]')
            .type(Cypress.env('VENDOR_PASSWORD'))
        cy.get('[data-testid="login-submit"]').click()
        
        cy.url().should('include', '/dashboard')
    })

    it('Vendedor crea un nuevo producto', () => {
        // Ir a crear producto
        cy.get('[data-testid="productos-menu"]').click()
        cy.get('[data-testid="nuevo-producto-button"]').click()
        
        // Llenar formulario
        cy.get('[data-testid="product-name"]')
            .type('NVIDIA RTX 4090 Founders Edition')
        
        cy.get('[data-testid="product-description"]')
            .type('Tarjeta gráfica de última generación')
        
        cy.get('[data-testid="product-category"]')
            .select('GPUs / Tarjetas Gráficas')
        
        cy.get('[data-testid="product-price"]')
            .type('5499.00')
        
        // Verificar calculadora de comisión
        cy.get('[data-testid="comission-amount"]')
            .should('contain', 'S/ 439.92')  // 8% de 5499
        cy.get('[data-testid="vendor-receives"]')
            .should('contain', 'S/ 5,059.08')
        
        cy.get('[data-testid="product-stock"]')
            .type('10')
        
        // Subir imágenes (mock)
        cy.get('[data-testid="product-images"]')
            .attachFile('gpu-rtx4090.jpg')
        
        // Guardar producto
        cy.get('[data-testid="save-product"]').click()
        
        // Verificar success
        cy.get('[data-testid="success-notification"]')
            .should('contain', 'Producto creado exitosamente')
        
        cy.url().should('include', '/dashboard/productos')
    })
    
    it('Vendedor actualiza estado de un pedido', () => {
        // Ir a pedidos
        cy.get('[data-testid="pedidos-menu"]').click()
        cy.url().should('include', '/dashboard/pedidos')
        
        // Seleccionar primer pedido pendiente
        cy.get('[data-testid="order-row"]').first().click()
        
        // Ver detalle
        cy.get('[data-testid="order-detail"]').should('be.visible')
        
        // Cambiar estado
        cy.get('[data-testid="order-status"]')
            .select('En preparación')
        cy.get('[data-testid="update-status"]').click()
        
        // Verificar cambio
        cy.get('[data-testid="success-notification"]')
            .should('contain', 'Estado actualizado')
    })
    
    it('Vendedor ve estadísticas de ventas', () => {
        cy.visit('/dashboard/estadisticas')
        
        // Verificar métricas
        cy.get('[data-testid="ventas-mes"]').should('be.visible')
        cy.get('[data-testid="productos-activos"]').should('be.visible')
        cy.get('[data-testid="pedidos-pendientes"]').should('be.visible')
        
        // Verificar gráfico
        cy.get('[data-testid="sales-chart"]').should('be.visible')
    })
})
```

### 2. Tests de Integración (Backend)

```kotlin
// src/test/kotlin/com/nixmp/integration/ProductControllerTest.kt

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureTestDatabase
@Testcontainers
class ProductControllerTest {
    
    @Autowired
    private lateinit var restTemplate: TestRestTemplate
    
    @Autowired
    private lateinit var productRepository: ProductRepository
    
    @Container
    private val mysqlContainer = MySQLContainer<Nothing>("mysql:8.0")
    
    @BeforeEach
    fun setup() {
        productRepository.deleteAll()
    }
    
    @Test
    fun `should create product with valid data`() {
        // Arrange
        val vendorToken = getVendorAuthToken()
        val productRequest = ProductRequest(
            name = "GPU RTX 4090",
            description = "High-end graphics card",
            categoryId = 1L,
            price = BigDecimal("5499.00"),
            stock = 10
        )
        
        val headers = HttpHeaders()
        headers.setBearerAuth(vendorToken)
        
        // Act
        val response = restTemplate.exchange(
            "/api/vendor/products",
            HttpMethod.POST,
            HttpEntity(productRequest, headers),
            ProductResponse::class.java
        )
        
        // Assert
        assertThat(response.statusCode).isEqualTo(HttpStatus.CREATED)
        assertThat(response.body).isNotNull
        assertThat(response.body?.name).isEqualTo("GPU RTX 4090")
        assertThat(response.body?.price).isEqualTo(BigDecimal("5499.00"))
        
        // Verify in database
        val savedProduct = productRepository.findById(response.body!!.id)
        assertThat(savedProduct).isPresent
    }
    
    @Test
    fun `should return products filtered by category`() {
        // Arrange
        createTestProducts()
        
        // Act
        val response = restTemplate.getForEntity(
            "/api/products?categoryId=1",
            ProductListResponse::class.java
        )
        
        // Assert
        assertThat(response.statusCode).isEqualTo(HttpStatus.OK)
        assertThat(response.body?.products).isNotEmpty
        assertThat(response.body?.products).allMatch { it.categoryId == 1L }
    }
    
    @Test
    fun `should calculate comission correctly`() {
        // Arrange
        val price = BigDecimal("1000.00")
        val comissionRate = BigDecimal("0.08")  // 8%
        
        // Act
        val response = restTemplate.getForEntity(
            "/api/vendor/calculate-comission?price=$price",
            ComissionResponse::class.java
        )
        
        // Assert
        assertThat(response.statusCode).isEqualTo(HttpStatus.OK)
        assertThat(response.body?.comission).isEqualTo(BigDecimal("80.00"))
        assertThat(response.body?.vendorReceives).isEqualTo(BigDecimal("920.00"))
    }
}
```

### 3. Tests Unitarios

#### Frontend (React)

```typescript
// src/components/products/__tests__/ProductCard.test.tsx

import { render, screen, fireEvent } from '@testing-library/react'
import { ProductCard } from '../ProductCard'

describe('ProductCard Component', () => {
    const mockProduct = {
        id: 1,
        name: 'GPU RTX 4090',
        price: 5499.00,
        image: '/images/gpu.jpg',
        stock: 10,
        vendorName: 'Tech Store'
    }
    
    it('renders product information correctly', () => {
        render(<ProductCard product={mockProduct} />)
        
        expect(screen.getByText('GPU RTX 4090')).toBeInTheDocument()
        expect(screen.getByText('S/ 5,499.00')).toBeInTheDocument()
        expect(screen.getByText('Tech Store')).toBeInTheDocument()
        expect(screen.getByText('10 unidades')).toBeInTheDocument()
    })
    
    it('calls onAddToCart when button is clicked', () => {
        const mockAddToCart = jest.fn()
        
        render(
            <ProductCard 
                product={mockProduct} 
                onAddToCart={mockAddToCart}
            />
        )
        
        const button = screen.getByText('Agregar al carrito')
        fireEvent.click(button)
        
        expect(mockAddToCart).toHaveBeenCalledWith(mockProduct.id)
    })
    
    it('shows "Agotado" badge when stock is 0', () => {
        const outOfStockProduct = { ...mockProduct, stock: 0 }
        
        render(<ProductCard product={outOfStockProduct} />)
        
        expect(screen.getByText('Agotado')).toBeInTheDocument()
        expect(screen.getByText('Agregar al carrito')).toBeDisabled()
    })
})
```

#### Backend (Kotlin)

```kotlin
// src/test/kotlin/com/nixmp/service/ComissionServiceTest.kt

class ComissionServiceTest {
    
    private lateinit var comissionService: ComissionService
    
    @BeforeEach
    fun setup() {
        comissionService = ComissionService(comissionRate = BigDecimal("0.08"))
    }
    
    @Test
    fun `should calculate comission correctly`() {
        // Arrange
        val price = BigDecimal("1000.00")
        
        // Act
        val result = comissionService.calculate(price)
        
        // Assert
        assertThat(result.comission).isEqualTo(BigDecimal("80.00"))
        assertThat(result.vendorReceives).isEqualTo(BigDecimal("920.00"))
        assertThat(result.originalPrice).isEqualTo(price)
    }
    
    @Test
    fun `should handle decimal prices correctly`() {
        val price = BigDecimal("99.99")
        
        val result = comissionService.calculate(price)
        
        // 8% de 99.99 = 7.9992 redondeado a 8.00
        assertThat(result.comission).isEqualTo(BigDecimal("8.00"))
        assertThat(result.vendorReceives).isEqualTo(BigDecimal("91.99"))
    }
    
    @Test
    fun `should throw exception for negative prices`() {
        assertThrows<IllegalArgumentException> {
            comissionService.calculate(BigDecimal("-100.00"))
        }
    }
}
```

### 4. Tests de Carga con Artillery

```yaml
# load-tests/nixmp-load-test.yml

config:
    target: 'https://nixmp.com'
    phases:
        # Warm-up
        - duration: 60
          arrivalRate: 5
          name: "Warm up"
        
        # Normal load (20 usuarios concurrentes)
        - duration: 300
          arrivalRate: 20
          name: "Normal load"
        
        # Stress test (100 usuarios)
        - duration: 120
          arrivalRate: 100
          name: "Stress test"

scenarios:
    - name: "Browse and search products"
      weight: 70
      flow:
          - get:
              url: "/"
          - think: 3
          
          - get:
              url: "/api/products"
              qs:
                  page: 1
                  limit: 20
          - think: 5
          
          - get:
              url: "/api/products/search"
              qs:
                  q: "GPU RTX"
          - think: 10
    
    - name: "Add to cart and checkout"
      weight: 20
      flow:
          - get:
              url: "/api/products/{{ $randomInt(1, 100) }}"
          - think: 5
          
          - post:
              url: "/api/cart"
              json:
                  productId: "{{ $randomInt(1, 100) }}"
                  quantity: 1
          - think: 10
          
          - get:
              url: "/api/cart"
          - think: 5
    
    - name: "Vendor manages products"
      weight: 10
      flow:
          - post:
              url: "/api/auth/login"
              json:
                  email: "vendor@test.com"
                  password: "TestPass123!"
          
          - get:
              url: "/api/vendor/products"
          - think: 10
```

### 5. CI/CD Integration

```yaml
# .github/workflows/test-suite.yml

name: Test Suite

on:
    pull_request:
        branches: [ develop, main ]
    push:
        branches: [ develop, main ]

jobs:
    frontend-tests:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v3
            
            - name: Setup Node.js
              uses: actions/setup-node@v3
              with:
                  node-version: '18'
            
            - name: Install dependencies
              run: cd frontend && npm ci
            
            - name: Run unit tests
              run: cd frontend && npm run test -- --coverage
            
            - name: Upload coverage
              uses: codecov/codecov-action@v3
              with:
                  file: frontend/coverage/lcov.info
    
    backend-tests:
        runs-on: ubuntu-latest
        services:
            mysql:
                image: mysql:8.0
                env:
                    MYSQL_ROOT_PASSWORD: password
                    MYSQL_DATABASE: nixmp_test
        
        steps:
            - uses: actions/checkout@v3
            
            - name: Setup JDK 17
              uses: actions/setup-java@v3
              with:
                  java-version: '17'
            
            - name: Run unit tests
              run: cd backend && ./gradlew test
            
            - name: Run integration tests
              run: cd backend && ./gradlew integrationTest
            
            - name: Check coverage (70% minimum)
              run: cd backend && ./gradlew jacocoTestCoverageVerification
    
    e2e-tests:
        runs-on: ubuntu-latest
        needs: [frontend-tests, backend-tests]
        if: github.event_name == 'push'
        
        steps:
            - uses: actions/checkout@v3
            
            - name: Setup Node.js
              uses: actions/setup-node@v3
              with:
                  node-version: '18'
            
            - name: Start application
              run: docker-compose up -d
            
            - name: Wait for app
              run: npx wait-on http://localhost:3000
            
            - name: Run Cypress E2E
              uses: cypress-io/github-action@v5
              with:
                  working-directory: frontend
                  browser: chrome
```

---

## 2.7. Monitorización y Observabilidad

### CloudWatch Dashboards

```yaml
Application Dashboard:
    Metrics:
        - Response Time (p50, p95, p99)
        - Request Rate (requests/minute)
        - Error Rate (4xx, 5xx)
        - Database Connection Pool
        - API Endpoint Performance
        - Cache Hit Ratio (cuando Redis esté activo)

Business Dashboard:
    Metrics:
        - Productos más vistos
        - Abandono de carrito
        - Conversión (visitantes → compradores)
        - Performance de vendedores
        - Ventas por categoría
        - Ticket promedio

Infrastructure Dashboard:
    Metrics:
        - EC2 CPU/Memory utilization
        - RDS CPU/Connections/Query performance
        - S3 storage usage
        - CloudFront cache statistics
        - Network throughput
```

### Alertas Configuradas

```yaml
Critical Alerts (Slack + Email):
    - Application Down: Health check failures >3
    - Database Unavailable: Connection failures >90%
    - High Error Rate: 5xx >10% for 5 minutes
    - Disk Space: >90% usage

Warning Alerts (Slack):
    - High CPU: >80% for 15 minutes
    - Slow Queries: >2s for 10 minutes
    - High Memory: >85% for 20 minutes

Info Alerts (Email diario):
    - Deployment completed
    - Backup status
    - Usage statistics
```

---

## Resumen Ejecutivo

Este documento de arquitectura define un sistema **monolítico modular** para NIX MP que:

1. ✅ **Cumple con el presupuesto**: $200/mes en AWS
2. ✅ **Soporta el MVP**: 3 vendedores, 10-20 compradores
3. ✅ **Escalabilidad preparada**: Redis, réplicas, microservicios en futuro
4. ✅ **Integraciones críticas**: NIUBIZ, Olva Courier, AWS SES
5. ✅ **Seguridad robusta**: JWT, cifrado, rate limiting
6. ✅ **Testing completo**: 70% cobertura, E2E prioritario
7. ✅ **CI/CD automatizado**: GitHub Actions con rolling deployment

**Próximos pasos:**
1. Crear modelo de datos detallado (sección 3)
2. Especificar API REST endpoints (sección 4)
3. Definir historias de usuario (sección 5)
4. Crear tickets de trabajo (sección 6)

---

**Última actualización**: Diciembre 2025
**Versión**: 1.0 - MVP Piloto
