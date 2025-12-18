# Descripción General del Producto - NIX MP

## Índice

1. [Prompts Utilizados](#prompts-utilizados)
2. [Visión Estratégica](#visión-estratégica)
3. [Público Objetivo](#público-objetivo)
4. [Modelo de Negocio](#modelo-de-negocio)
5. [Funcionalidades Clave del MVP](#funcionalidades-clave-del-mvp)
6. [Gestión de Productos e Inventario](#gestión-de-productos-e-inventario)
7. [Tecnología y Arquitectura](#tecnología-y-arquitectura)
8. [Roadmap y Escalabilidad](#roadmap-y-escalabilidad)
9. [Equipo Necesario](#equipo-necesario)
10. [Fases de Realización](#fases-de-realización)

---

## Prompts Utilizados

### **Prompt 1: Descripción inicial del proyecto**

```
Rol: Product Owner (PO) especializado en marketplaces B2C y comercio electrónico de tecnología

Objetivo: 
Crear una descripción detallada para un proyecto nuevo de marketplace especializado en componentes de computadora para pequeños vendedores.

Especificaciones iniciales:
- Marketplace B2C para componentes de computadora (GPUs, RAM, periféricos, cases, etc.)
- Enfocado en pequeños vendedores y emprendedores del sector tecnológico
- Comisiones más bajas que Mercado Libre o Amazon (8% promedio)
- Backoffice para vendedores (gestión de tienda y productos)
- Frontend con catálogo de productos
- Fase piloto: 2-3 vendedores para validar el modelo
- Operación inicial: Perú - Lima, con envíos a provincia
- Integración con pasarela de pago NIUBIZ
- Integración con Olva Courier para tracking de envíos

Contexto de negocio:
- Cliente principal ya identificado que requiere este marketplace
- Tiendas físicas que quieren vender online sin conocimientos técnicos
- Alternativa a plataformas grandes que no se adaptan a sus necesidades específicas
- Comisiones transparentes y BO simplificado

Antes de empezar, como Product Owner, pregúntame qué más necesitas saber para definir el proyecto.
```

### **Prompt 2: Refinamiento con preguntas clave**

```
Como Product Owner especializado en marketplaces:

Mejora y detalla la definición del proyecto NIX MP con la siguiente información:

VISIÓN ESTRATÉGICA:
- Propósito: Plataforma digital que brinde servicio de venta a baja comisión para emprendedores y pequeños negocios que ya tienen su propia lista de clientes
- Ventaja competitiva: BO simplificado, comisiones transparentes (8% vs. estructuras complejas de ML/Amazon), interfaz intuitiva para gestión de productos
- Nicho específico: Cliente principal ya identificado + red de negociantes asociados que buscan plataforma adaptada a sus necesidades

PÚBLICO OBJETIVO:
- Vendedores: Tiendas físicas sin capacidad técnica para gestionar WordPress/tiendas propias, revendedores y distribuidores pequeños (futuro)
- Compradores: 75% gamers y usuarios domésticos, 25% empresas
- Geografía: Perú - Lima (inicial), envíos a provincia vía Olva Courier

MODELO DE NEGOCIO:
- Comisión: 8% por venta (en evaluación inicial)
- Futuro: Suscripciones premium con reportes avanzados, asistente IA para optimización de márgenes
- Pasarela de pago: NIUBIZ
- Un solo plan inicial, planes avanzados en futuro

FUNCIONALIDADES MVP:
- Backoffice: Gestión de productos (alta/edición/baja), inventario/stock, precios/descuentos, estadísticas básicas de ventas, gestión de pedidos
- Frontend: Listado con filtros, ficha de producto, carrito de compras, checkout/pago (o showcase si no da tiempo en piloto)
- Categorías: GPUs, RAM, CPUs, Motherboards, Storage, Periféricos, Cases, Monitores, Auriculares, Cables tipo C, Memorias USB
- Modelo centralizado: Como Mercado Libre (múltiples vendedores por producto), no tiendas individuales

GESTIÓN:
- Inventario: Manual vía BO o importación desde Excel
- No validación de productos (demo cerrada con clientes serios), cláusula de uso y suspensión de cuentas por infracción
- Envíos: Integración API Olva Courier para tracking

TECNOLOGÍA:
- Frontend: React Router + Tailwind CSS + SEO (alternativa: Nuxt3 + Tailwind, pero menos recomendado para SEO)
- Backend: Kotlin + MySQL
- Moneda: PEN (Soles peruanos)
- Idioma: Español (inicial)
- Plataformas: Web responsive + Mobile

ARQUITECTURA: Monolítica

ROADMAP:
- Fase 1 (Piloto): 2-3 vendedores, registro de productos, visualización, showcase (compras reales si hay tiempo)
- Fase 2: Sistema de pagos completo, múltiples vendedores, reviews/valoraciones, mensajería pre-definida (evitar bypass de comisiones)
- Futuro: Expansión a ropa y artículos de limpieza

Genera una descripción completa del proyecto incluyendo:
- Visión estratégica (fase actual y futura)
- Público objetivo detallado
- Modelo de negocio y monetización
- Funcionalidades del MVP vs fases posteriores
- Tecnología y arquitectura recomendada
- Roadmap de desarrollo

Antes de empezar, valida si necesitas más detalles.
```

### **Prompt 3: Definición del equipo y fases**

```
En base al proyecto NIX MP (marketplace de componentes de computadora para pequeños vendedores en Perú) ya definido:

1. Enumera todos los perfiles profesionales necesarios para construir el equipo de desarrollo, considerando:
   - Desarrollo fullstack (React + Kotlin + MySQL)
   - Integración con NIUBIZ (pasarela de pago)
   - Integración con Olva Courier (envíos)
   - Backoffice para vendedores
   - Frontend con catálogo y checkout
   - Futuras funcionalidades: reportes avanzados, asistente IA

2. Define las fases de realización del proyecto:
   - Descubrimiento y Planificación
   - Diseño UX/UI
   - Desarrollo del MVP (Piloto con 2-3 vendedores)
   - Pruebas y Validación
   - Lanzamiento y Monitorización
   
   Para cada fase, especifica tareas clave y perfiles involucrados.

3. Crea el prompt adecuado para solicitar a herramientas de diseño (Figma, Builder.io, etc.) las maquetas de las páginas principales:
   - Página principal/home del marketplace
   - Listado de productos con filtros
   - Ficha de producto individual
   - Carrito de compras y checkout
   - Backoffice del vendedor (dashboard)
   - Backoffice - Gestión de productos
```

---

## Visión Estratégica

### Fase Actual (Piloto - 2-3 Vendedores)

El proyecto **NIX MP** tiene como objetivo inicial desarrollar un **marketplace piloto especializado en componentes de computadora para 2-3 vendedores seleccionados**, estableciendo las bases tecnológicas y funcionales que posteriormente se escalarán hacia un marketplace completo multi-vendedor.

**Propósito Principal:**
Ofrecer una plataforma digital que brinde un servicio de venta a baja comisión para emprendedores y pequeños negocios que ya tienen su propia lista de clientes, facilitándoles el proceso de compra online de manera simple y transparente.

**Necesidad que Cubre:**
- **Gestión simplificada**: BO intuitivo que no requiere conocimientos técnicos avanzados
- **Transparencia en comisiones**: Sistema claro de comisiones (8%) donde el vendedor sabe exactamente cuánto recibirá de retorno
- **Alternativa a plataformas complejas**: Evitar procesos engorrosos de venta de Mercado Libre o Amazon que confunden al usuario
- **Plataforma especializada**: Cliente principal ya identificado que requiere una solución adaptada a sus necesidades específicas

### Visión Futura (Escalabilidad)

La visión a largo plazo es consolidar **NIX MP** como el marketplace de referencia para pequeños vendedores de tecnología en Perú, expandiéndose posteriormente a otras categorías de productos (ropa, artículos de limpieza) y ofreciendo servicios premium como:
- Reportes de ventas avanzados
- Asistente IA para optimización de márgenes y recomendaciones
- Detección de errores de stock, problemas con clientes, análisis de métricas

### Ventaja Competitiva

1. **Comisiones significativamente más bajas**: 8% vs. 11-17% de Mercado Libre/Amazon
2. **Backoffice ultra-simplificado**: Diseñado para vendedores sin conocimientos técnicos
3. **Transparencia total**: Cálculo claro del retorno de ganancia desde el primer momento
4. **Especialización en nicho**: Enfocado en necesidades específicas de pequeños vendedores de tecnología
5. **Red de confianza**: Cliente principal + red de negociantes asociados que validan la plataforma

### ¿Por qué Componentes de Computadora?

- **Cliente ancla identificado**: Ya existe un cliente principal que requiere este marketplace
- **Red de negociantes**: El cliente trabaja con otros vendedores que ven más viable una plataforma de nicho
- **Mercado consolidado**: Gamers, empresas y usuarios domésticos con demanda constante
- **Oportunidad de validación**: Permite probar el modelo antes de expandir a otras categorías

---

## Público Objetivo

### Fase Actual (Piloto)

#### Vendedores (2-3 iniciales)
- **Perfil principal**: Tiendas físicas que quieren vender online sin capacidad técnica para gestionar WordPress o plataformas similares
- **Características**:
  - No tienen conocimientos técnicos para crear/mantener tienda propia
  - Ya cuentan con lista de clientes establecida
  - Buscan alternativa económica a Mercado Libre/Amazon
  - Necesitan solución plug-and-play
- **Cliente ancla**: Negocio principal ya identificado que validará el modelo

#### Compradores
- **75% Gamers y usuarios domésticos**: Personas que arman PCs, actualizan componentes, buscan periféricos gaming
- **25% Empresas**: PyMEs que necesitan equipamiento tecnológico para sus operaciones
- **Geografía**: Lima (prioritario), con opción de envío a provincia vía Olva Courier

### Visión Futura (Escalabilidad)

#### Vendedores
- Revendedores individuales de tecnología
- Distribuidores pequeños que buscan canal de venta directo
- Tiendas especializadas en gaming, hardware, accesorios
- Vendedores de categorías expandidas (ropa, artículos de limpieza)

#### Compradores
- Expansión a nivel nacional (todas las provincias del Perú)
- Segmento empresarial más desarrollado (B2B)
- Comunidad gaming consolidada con programa de fidelización

---

## Modelo de Negocio

### Fase Actual (Piloto)

**Enfoque de validación:**
- **Comisión por venta**: 8% sobre el precio final del producto
- **Objetivo inicial**: Solventar costos operativos y validar el modelo con vendedores reales
- **Periodo de evaluación**: Analizar resultados del piloto antes de definir estructura definitiva

### Estructura de Comisiones

| Concepto | Porcentaje | Comparación |
|----------|-----------|-------------|
| **NIX MP** | **8%** | Base competitiva |
| Mercado Libre | 11-17% | +3-9% más caro |
| Amazon | 13-15% | +5-7% más caro |

**Ventaja para el vendedor:**
- Por cada venta de S/1,000:
  - **NIX MP**: Comisión S/80 → Vendedor recibe **S/920**
  - Mercado Libre: Comisión ~S/140 → Vendedor recibe S/860
  - **Ahorro: S/60 por cada S/1,000 vendidos**

### Visión Futura (Escalabilidad)

**Modelo de Monetización Dual:**

1. **Comisión por venta** (8% base)
   - Plan único inicial: Todas las funcionalidades básicas incluidas
   - Sin costos de suscripción base

2. **Planes Premium (Futuro)**:
   - **Plan Básico** (Gratuito): Funcionalidades del piloto
   - **Plan Avanzado** (Suscripción mensual):
     - Reportes de ventas detallados y personalizables
     - Análisis de métricas avanzadas
     - Asistente IA con recomendaciones para mejorar márgenes
     - Detección automática de errores de stock
     - Análisis de problemas con clientes
     - Alertas y notificaciones inteligentes

### Pasarela de Pago

- **Proveedor**: NIUBIZ (pasarela peruana integrada)
- **Métodos aceptados**: Tarjetas de crédito/débito, transferencias
- **Flujo**: Plataforma procesa los pagos y transfiere a vendedores (menos comisión)

---

## Funcionalidades Clave del MVP

### Fase Actual (Piloto - 2-3 Vendedores)

### 🏪 Backoffice del Vendedor

#### Dashboard Principal
- Vista general de la tienda del vendedor
- Métricas básicas: Ventas del día/semana/mes, productos activos, pedidos pendientes
- Acceso rápido a funciones principales

#### Gestión de Productos
- **Alta de productos**: Formulario simplificado con campos esenciales
  - Nombre del producto
  - Descripción detallada
  - Categoría (dropdown con categorías predefinidas)
  - Precio en PEN (Soles)
  - Stock disponible
  - Imágenes del producto (múltiples fotos, drag & drop)
  - Especificaciones técnicas
- **Edición de productos**: Modificar cualquier campo de productos existentes
- **Baja de productos**: Desactivar productos sin eliminarlos (mantener historial)
- **Importación masiva**: Opción de cargar productos desde Excel/CSV

#### Gestión de Inventario/Stock
- **Control de stock en tiempo real**
- **Alertas de stock bajo** (configurable por producto)
- **Actualización manual o automática** tras cada venta
- **Historial de cambios de inventario**

#### Configuración de Precios y Descuentos
- **Precio base** del producto
- **Precio con descuento** (opcional)
- **Calculadora de ganancia**: Muestra automáticamente cuánto recibirá el vendedor después de la comisión del 8%
  - Ejemplo: Precio S/500 → Comisión S/40 → **Recibirá S/460**
- **Descuentos por temporada** (futuro)

#### Estadísticas de Ventas (Básicas)
- **Ventas totales** (día/semana/mes)
- **Productos más vendidos**
- **Gráficos simples** de evolución de ventas
- **Resumen de comisiones** pagadas

#### Gestión de Pedidos
- **Lista de pedidos** con estados:
  - Pendiente de confirmación
  - Confirmado
  - En preparación
  - Enviado
  - Entregado
  - Cancelado
- **Detalle de cada pedido**: Productos, cliente, dirección de envío, estado de pago
- **Actualización de estado** del pedido
- **Integración con Olva Courier**: Generar guía de envío y tracking

### 🛒 Frontend (Catálogo para Compradores)

#### Página Principal/Home
- **Hero section** destacando ofertas o productos populares
- **Categorías principales** con iconografía clara
- **Productos destacados/recomendados**
- **Buscador** prominente en header
- **Diseño responsive** (mobile-first)

#### Listado de Productos con Filtros
- **Barra de búsqueda** con autocompletado
- **Filtros laterales** (desktop) / **modal** (mobile):
  - Por categoría (GPUs, RAM, CPUs, etc.)
  - Por rango de precio
  - Por marca
  - Por disponibilidad (en stock)
  - Por vendedor
- **Ordenamiento**: Menor precio, mayor precio, más vendidos, más recientes
- **Vista de productos**: Grid cards con:
  - Imagen principal del producto
  - Nombre del producto
  - Precio destacado
  - Vendedor
  - Stock disponible
  - Botón "Ver detalle" / "Agregar al carrito"

#### Ficha de Producto Individual
- **Galería de imágenes** del producto (zoom, navegación)
- **Información detallada**:
  - Nombre y descripción completa
  - Precio (con cálculo de descuento si aplica)
  - Stock disponible
  - Vendedor (nombre de la tienda)
  - Especificaciones técnicas
  - Categoría
- **Selector de cantidad**
- **Botón "Agregar al carrito"** prominente
- **Botón "Comprar ahora"** (shortcut al checkout)
- **Productos relacionados** (misma categoría)
- **Sección "Más productos de este vendedor"**

#### Carrito de Compras
- **Lista de productos** agregados con:
  - Imagen, nombre, precio unitario
  - Selector de cantidad (actualización en tiempo real)
  - Precio total por producto
  - Botón eliminar
- **Resumen de compra**:
  - Subtotal
  - Costo de envío (si aplica)
  - **Total a pagar**
- **Botón "Continuar comprando"**
- **Botón "Proceder al checkout"** destacado

#### Proceso de Checkout/Pago
**Nota**: Para el piloto, si no hay tiempo, esta funcionalidad puede ser un **showcase** (simulación) para demostrar el flujo.

- **Paso 1: Datos del comprador**
  - Nombre completo
  - Email
  - Teléfono
  - DNI
- **Paso 2: Dirección de envío**
  - Dirección completa
  - Distrito/Provincia
  - Referencia
  - Selección de método de envío (Olva Courier)
- **Paso 3: Método de pago**
  - Integración con NIUBIZ
  - Selección de tarjeta de crédito/débito
  - Formulario de pago seguro
- **Paso 4: Confirmación**
  - Resumen de la orden
  - Botón "Confirmar compra"
  - Pantalla de éxito con número de orden
  - Envío de email de confirmación

### 📦 Categorías de Productos (MVP)

| Categoría | Subcategorías/Ejemplos |
|-----------|------------------------|
| **GPUs / Tarjetas Gráficas** | NVIDIA, AMD, diferentes modelos |
| **RAM / Memoria** | DDR4, DDR5, diferentes capacidades |
| **CPUs / Procesadores** | Intel, AMD |
| **Motherboards / Placas Base** | Intel, AMD compatibles |
| **Storage / Almacenamiento** | SSD, HDD, NVMe |
| **Periféricos** | Teclados, mouses gaming/estándar |
| **Cases / Gabinetes** | ATX, Micro ATX, Mini ITX |
| **Monitores** | Gaming, trabajo, diferentes tamaños |
| **Auriculares** | Gaming, estudio, Bluetooth |
| **Cables tipo C** | Carga, transferencia de datos |
| **Memorias USB** | Diferentes capacidades |

### 🌐 Localización

- **Idioma**: Español (Perú)
- **Moneda**: PEN (Soles peruanos) - S/
- **Formato de números**: 1,234.56
- **Zona horaria**: UTC-5 (Lima)

### 📱 Diseño Responsive

- **Mobile-first approach**: Prioridad a la experiencia móvil
- **Breakpoints**:
  - Mobile: 320px - 767px
  - Tablet: 768px - 1023px
  - Desktop: 1024px+
- **Navegación**: Hamburger menu en mobile, horizontal en desktop
- **Táctil optimizado**: Botones y áreas de toque amplias en mobile

### Modelo de Tienda Centralizada

- **Inspiración**: Mercado Libre
- **Funcionamiento**: Para cada producto, múltiples vendedores pueden ofrecer el mismo ítem con sus propios precios
- **Vista del comprador**: Compara precios entre diferentes vendedores para el mismo producto
- **No hay tiendas individuales personalizables**: Todos los vendedores operan bajo la marca NIX MP

---

## Gestión de Productos e Inventario

### Carga y Gestión de Inventario

**Métodos disponibles:**

1. **Manual vía Backoffice**:
   - Formulario intuitivo para agregar productos uno por uno
   - Ideal para vendedores con catálogo pequeño o nuevos productos

2. **Importación masiva desde Excel**:
   - Template predefinido con columnas estándar
   - Validación automática de datos al importar
   - Reporte de errores antes de confirmar carga
   - Ideal para vendedores con catálogo grande

**Gestión de Stock:**
- Actualización automática tras cada venta
- Alertas cuando el stock llega a nivel mínimo configurable
- Opción de desactivar automáticamente productos sin stock
- Historial de movimientos de inventario

### Validación de Productos

**Fase Piloto:**
- **No se requiere validación previa** de productos (demo cerrada con clientes serios y de confianza)
- **Cláusula de uso**: Términos y condiciones claros sobre qué se puede/no se puede vender
- **Suspensión de cuentas**: Mecanismo para eliminar/suspender cuentas que infrinjan normas de uso

**Futuro:**
- **Asistente IA de validación**: Detecta automáticamente productos/publicaciones sospechosas
- **Revisión humana**: Verificación manual solo de casos detectados por IA (no de todos)
- **Proceso híbrido**: IA + humano para eficiencia y precisión

### Gestión de Envíos

**Proveedor de logística**: Olva Courier

**Funcionalidades:**
- **Integración API de Olva Courier** para:
  - Generar guías de envío automáticamente desde el BO del vendedor
  - Tracking en tiempo real del estado del pedido
  - Notificaciones automáticas al comprador sobre estado del envío
- **Cálculo de costo de envío**: Según destino (Lima / Provincia)
- **Responsabilidad**: Cada vendedor gestiona sus propios envíos
- **Información al comprador**: Tiempo estimado de entrega, estado actual, código de tracking

---

## Tecnología y Arquitectura

### Stack Tecnológico Recomendado

#### Frontend
- **Framework**: **React 18+** con React Router
  - ✅ Mejor para SEO que Nuxt3
  - ✅ Ecosistema maduro y amplia comunidad
  - ✅ Excelente rendimiento con optimizaciones adecuadas
- **Estilos**: **Tailwind CSS**
  - Desarrollo rápido con utility-first
  - Consistencia de diseño
  - Responsive design simplificado
- **SEO**: 
  - Server-Side Rendering (SSR) con Next.js (recomendado)
  - O React Helmet para meta tags
  - Sitemap.xml y robots.txt
- **Estado**: Context API + React Query (para llamadas API)
- **Formularios**: React Hook Form + Yup (validación)

#### Backend
- **Lenguaje**: **Kotlin** (Spring Boot)
  - ✅ Robusto para APIs REST
  - ✅ Tipado estático (menos errores)
  - ✅ Excelente para escalabilidad futura
  - ✅ Interoperabilidad con Java
- **Base de datos**: **MySQL 8.0+**
  - BD relacional perfecta para e-commerce
  - Transacciones ACID (crítico para pagos)
  - Amplia documentación y soporte
- **ORM**: Spring Data JPA / Hibernate
- **API**: RESTful API (JSON)
  - Endpoints para CRUD de productos, pedidos, usuarios
  - Autenticación JWT

#### Integraciones Externas
- **Pasarela de pago**: NIUBIZ API
- **Envíos**: Olva Courier API
- **Email**: SendGrid o AWS SES (notificaciones)

#### Infraestructura
- **Hosting**: AWS / Google Cloud / DigitalOcean
- **Storage de imágenes**: AWS S3 / Cloudinary
- **CDN**: CloudFlare (para assets estáticos)
- **Base de datos**: RDS (MySQL gestionado)

### Arquitectura

**Tipo**: **Monolítica** (para MVP)

**Justificación**:
- ✅ Más rápida de desarrollar para MVP
- ✅ Menos complejidad operacional inicial
- ✅ Menor costo de infraestructura
- ✅ Suficiente para 2-3 vendedores piloto
- ✅ Puede evolucionar a microservicios en el futuro

**Estructura del Backend**:

```
/backend
  /controllers    # Endpoints REST
  /services       # Lógica de negocio
  /repositories   # Acceso a BD
  /models         # Entidades / DTOs
  /config         # Configuraciones
  /integrations   # NIUBIZ, Olva Courier
  /utils          # Utilidades comunes
```

**Estructura del Frontend**:

```
/frontend
  /public
  /src
    /components   # Componentes reutilizables
    /pages        # Vistas principales
    /hooks        # Custom hooks
    /services     # Llamadas a API
    /utils        # Helpers
    /context      # Estado global
    /assets       # Imágenes, iconos
```

### Seguridad

- **Autenticación**: JWT tokens (vendedores y compradores)
- **Autorización**: Role-based access control (RBAC)
- **Encriptación**: HTTPS en producción
- **Passwords**: Bcrypt para hashing
- **Validación**: Input validation en frontend y backend
- **CORS**: Configurado apropiadamente
- **Rate limiting**: Prevención de abuso de API

### Escalabilidad Futura

La arquitectura monolítica puede evolucionar a:
- **Separación frontend/backend** (ya está)
- **Microservicios por dominio**:
  - Servicio de Productos
  - Servicio de Pedidos
  - Servicio de Pagos
  - Servicio de Usuarios
  - Servicio de Notificaciones
- **Bases de datos separadas** por servicio
- **Message queues** (RabbitMQ, Kafka) para eventos
- **Kubernetes** para orquestación

---

## Roadmap y Escalabilidad

### Fase 1: MVP Piloto (2-3 Vendedores) - 3-4 meses

**Objetivo**: Validar el modelo de negocio con vendedores reales

**Funcionalidades imprescindibles:**
- ✅ Backoffice completo del vendedor:
  - Registro y gestión de productos
  - Control de inventario/stock
  - Configuración de precios con calculadora de comisión
  - Gestión básica de pedidos
  - Estadísticas simples de ventas
- ✅ Frontend de catálogo:
  - Listado de productos con filtros
  - Ficha individual de producto
  - Carrito de compras
  - Checkout/pago (o showcase si no da tiempo)
- ✅ Integración NIUBIZ (básica)
- ✅ Integración Olva Courier (básica - tracking)
- ✅ 2-3 vendedores activos con productos reales
- ✅ Diseño responsive (mobile + desktop)

**Resultado esperado:**
- Plataforma funcional con compras reales (o simuladas)
- Feedback de vendedores sobre usabilidad del BO
- Métricas iniciales: conversión, tickets promedio, productos más vendidos

### Fase 2: Funcionalidades de Venta Completas - 2-3 meses

**Objetivo**: Sistema de ventas robusto y escalable

**Funcionalidades:**
- ✅ Sistema de pagos completo con NIUBIZ
  - Múltiples métodos de pago
  - Gestión de reembolsos y devoluciones
  - Conciliación bancaria automatizada
- ✅ Reviews y valoraciones:
  - Compradores califican productos y vendedores
  - Sistema de reputación
- ✅ Sistema de mensajería pre-definida:
  - Templates de mensajes entre comprador-vendedor
  - Prevención de bypass de comisiones (no contacto directo)
  - Notificaciones automáticas por email/SMS
- ✅ Área privada de compradores:
  - Historial de compras
  - Tracking de pedidos
  - Gestión de direcciones
  - Wishlist
- ✅ Mejoras en BO del vendedor:
  - Reportes de ventas más detallados
  - Gestión avanzada de descuentos y promociones
  - Bulk editing de productos

### Fase 3: Expansión Multi-Vendedor - 2-3 meses

**Objetivo**: Escalar a decenas de vendedores

**Funcionalidades:**
- ✅ Onboarding automatizado de nuevos vendedores
- ✅ Comparador de precios avanzado (múltiples vendedores del mismo producto)
- ✅ Sistema de reputación de vendedores
- ✅ Panel de administración para NIX MP:
  - Gestión de vendedores (aprobación, suspensión)
  - Monitorización de transacciones
  - Resolución de disputas
  - Analytics y BI
- ✅ Optimizaciones de rendimiento:
  - Caching
  - CDN
  - Lazy loading avanzado
- ✅ Marketing tools:
  - Cupones de descuento
  - Campañas promocionales
  - Email marketing integrado

### Fase 4: Funcionalidades Premium e IA - 3-4 meses

**Objetivo**: Diferenciación competitiva y monetización adicional

**Funcionalidades:**
- ✅ **Plan Premium para vendedores**:
  - Reportes de ventas avanzados y personalizables
  - Análisis de métricas profundas (conversión, abandono de carrito, etc.)
  - Dashboard analytics con gráficos interactivos
- ✅ **Asistente IA**:
  - Recomendaciones para mejorar márgenes
  - Análisis de tendencias de mercado
  - Detección de errores de stock automática
  - Identificación de problemas con clientes (reviews negativas, devoluciones)
  - Sugerencias de precios competitivos
  - Detección automática de productos/vendedores sospechosos
- ✅ **Optimización de conversión**:
  - A/B testing de listados de productos
  - Recomendaciones de productos con ML
  - Búsqueda inteligente con IA
- ✅ **Validación automatizada**:
  - IA revisa publicaciones nuevas
  - Escalado a humano solo para casos sospechosos

### Fase 5: Expansión de Categorías - 2-3 meses

**Objetivo**: Diversificación del marketplace

**Nuevas categorías:**
- ✅ Ropa y accesorios
- ✅ Artículos de limpieza
- ✅ Otros productos según demanda del mercado

**Adaptaciones necesarias:**
- Sistema de categorías más robusto
- Filtros específicos por categoría (ej: tallas para ropa)
- Gestión de variantes de productos (color, talla, etc.)
- Nuevos vendedores de otros nichos

### Expansión Futura (Año 2+)

- **Expansión geográfica**: Otras ciudades/regiones del Perú, países vecinos
- **App móvil nativa**: iOS + Android
- **Programa de afiliados**: Vendedores refieren a otros vendedores
- **B2B marketplace**: Ventas al por mayor entre negocios
- **Financiamiento**: Préstamos para vendedores, pagos en cuotas para compradores
- **Logística propia**: Centro de fulfillment (almacenaje y envío por NIX MP)

---

## Equipo Necesario

### Área Técnica y Desarrollo

**1. Arquitecto de Software / Tech Lead**
- Diseña la arquitectura del sistema (monolítica para MVP)
- Define stack tecnológico (React, Kotlin, MySQL)
- Asegura escalabilidad, seguridad y rendimiento
- Supervisa calidad del código y mejores prácticas
- **Cantidad**: 1

**2. Desarrollador Backend (Kotlin + Spring Boot)**
- Implementa API RESTful para productos, pedidos, usuarios
- Integración con NIUBIZ (pasarela de pago)
- Integración con Olva Courier (envíos y tracking)
- Lógica de negocio: comisiones, stock, pedidos
- Base de datos MySQL (diseño de esquemas, queries optimizadas)
- **Cantidad**: 2 (1 senior + 1 mid)

**3. Desarrollador Frontend (React + Tailwind CSS)**
- Implementa UI/UX del catálogo (listado, fichas, carrito, checkout)
- Backoffice del vendedor (dashboard, gestión de productos)
- Integración con API backend
- Optimización SEO (Next.js SSR)
- Responsive design (mobile-first)
- **Cantidad**: 2 (1 senior + 1 mid)

**4. Desarrollador Full Stack (opcional en equipo pequeño)**
- Cubre frontend y backend
- Ideal para prototipado rápido del MVP
- Puede reemplazar a 1 backend + 1 frontend si el equipo es reducido
- **Cantidad**: 1-2 (alternativa a tener especializados)

**5. Ingeniero DevOps**
- Configura infraestructura en AWS/GCP/DigitalOcean
- CI/CD con GitHub Actions o GitLab CI
- Monitorización y logging (CloudWatch, Datadog)
- Gestión de base de datos (RDS, backups)
- Configuración de CDN (CloudFlare)
- **Cantidad**: 1 (puede ser part-time al inicio)

**6. QA - Quality Assurance / Tester**
- Pruebas funcionales de BO y catálogo
- Pruebas de integración (NIUBIZ, Olva Courier)
- Pruebas de rendimiento y carga
- Pruebas de seguridad (input validation, SQL injection)
- Pruebas en múltiples dispositivos/navegadores
- Reporte y seguimiento de bugs
- **Cantidad**: 1-2

### Área de Diseño y Experiencia de Usuario

**7. Diseñador UX/UI**
- Wireframes y prototipos de todas las páginas
- Diseño visual del marketplace (identidad de marca)
- Diseño del backoffice del vendedor (usabilidad crítica)
- Sistema de diseño consistente (colores, tipografías, componentes)
- Pruebas de usabilidad con vendedores piloto
- **Cantidad**: 1

**8. Diseñador Gráfico (opcional)**
- Diseño de logo de NIX MP
- Iconografía para categorías de productos
- Banners promocionales
- Material de marketing
- **Cantidad**: 1 (puede ser freelance)

### Área de Producto y Negocio

**9. Product Owner (PO / PDO)**
- Define requisitos funcionales del MVP y fases posteriores
- Prioriza backlog de desarrollo
- Valida funcionalidades con vendedores piloto
- Asegura alineación con objetivos de negocio
- Gestiona roadmap del producto
- **Cantidad**: 1

**10. Project Manager / Scrum Master**
- Coordina equipo de desarrollo
- Gestiona sprints (metodología ágil)
- Seguimiento de tiempos y entregables
- Comunicación entre áreas (tech, diseño, negocio)
- Gestión de riesgos
- **Cantidad**: 1

**11. Especialista en Marketing Digital**
- Estrategia de lanzamiento del marketplace
- SEO y SEM para atraer compradores
- Campañas en redes sociales
- Email marketing para vendedores y compradores
- Análisis de métricas de marketing
- **Cantidad**: 1 (puede incorporarse en Fase 2)

### Área Legal y Financiera

**12. Asesor Legal / Compliance**
- Términos y condiciones del marketplace
- Políticas de privacidad (protección de datos)
- Contratos con vendedores
- Normativa de comercio electrónico en Perú
- Resolución de disputas entre vendedores y compradores
- **Cantidad**: 1 (puede ser externo/consultor)

**13. Especialista en Finanzas / Controller**
- Gestión de comisiones (8% por venta)
- Conciliación bancaria con NIUBIZ
- Facturación a vendedores
- Control de ingresos y egresos
- Modelos financieros para evaluar planes premium
- **Cantidad**: 1 (puede incorporarse en Fase 2)

### Área de Atención y Soporte

**14. Responsable de Atención al Cliente**
- Soporte a compradores (dudas sobre productos, pedidos, envíos)
- Soporte a vendedores (uso del BO, resolución de problemas)
- Gestión de incidencias y tickets
- Chat en vivo o email de soporte
- Base de conocimientos (FAQs, tutoriales)
- **Cantidad**: 1-2 (escalar según volumen)

### Perfiles Adicionales (Fases Avanzadas)

**15. Analista de Datos / BI Specialist**
- Análisis de comportamiento de compradores
- Métricas de vendedores (conversión, ticket promedio)
- Dashboards ejecutivos para toma de decisiones
- Análisis de abandono de carrito
- **Cantidad**: 1 (Fase 3-4)

**16. Especialista en IA / Machine Learning (Fase 4)**
- Desarrollo del asistente IA para vendedores
- Recomendaciones de productos para compradores
- Detección de fraude y productos sospechosos
- Optimización de precios con ML
- **Cantidad**: 1 (Fase 4)

**17. Community Manager**
- Gestión de redes sociales de NIX MP
- Engagement con comunidad de vendedores y compradores
- Contenido sobre productos tecnológicos
- Gestión de reputación online
- **Cantidad**: 1 (Fase 2-3)

### Resumen de Equipo Mínimo para MVP (Fase 1)

| Rol | Cantidad | Tipo |
|-----|----------|------|
| Arquitecto/Tech Lead | 1 | Full-time |
| Backend Developer | 2 | Full-time |
| Frontend Developer | 2 | Full-time |
| DevOps Engineer | 1 | Part-time |
| QA/Tester | 1 | Full-time |
| UX/UI Designer | 1 | Full-time |
| Product Owner | 1 | Full-time |
| Project Manager | 1 | Full-time |
| **TOTAL** | **10** | **~9 FTE** |

---

## Fases de Realización

### **Fase 1: Descubrimiento y Planificación** (3-4 semanas)

**Objetivo**: Alinear visión, objetivos y requisitos del proyecto

**Tareas clave:**
- Validación del concepto con cliente ancla
- Análisis de competencia (Mercado Libre, Amazon, marketplaces locales)
- Definición funcional detallada del MVP
- Documentación de requisitos (historias de usuario)
- Selección y validación del stack tecnológico (React, Kotlin, MySQL)
- Diseño de arquitectura monolítica escalable
- Investigación de integraciones (NIUBIZ, Olva Courier)
- Definición de métricas de éxito para el piloto
- Planificación de sprints (metodología ágil)
- Estimación de tiempos y presupuesto
- Creación de roadmap detallado

**Perfiles involucrados:**
- Product Owner (lead)
- Project Manager
- Arquitecto de Software / Tech Lead
- UX/UI Designer (investigación de usuarios)
- Asesor Legal (términos y condiciones)

**Entregables:**
- Documento de requisitos funcionales
- Historias de usuario priorizadas
- Arquitectura técnica documentada
- Roadmap del proyecto
- Plan de sprints (backlog)

---

### **Fase 2: Diseño UX/UI** (4-6 semanas)

**Objetivo**: Crear una experiencia de usuario clara, intuitiva y atractiva

**Tareas clave:**
- **Investigación de usuarios**:
  - Entrevistas con vendedores piloto (pain points, necesidades)
  - Análisis de competencia (flows de Mercado Libre, Amazon)
- **Arquitectura de información**:
  - Mapa de sitio (páginas del catálogo + BO)
  - Flujos de usuario (comprador y vendedor)
- **Wireframes de baja fidelidad**:
  - Catálogo: Home, listado, ficha de producto, carrito, checkout
  - BO: Dashboard, gestión de productos, pedidos, estadísticas
- **Prototipos interactivos**:
  - Prototipo clickeable en Figma
  - Validación con vendedores y compradores (usability testing)
- **Diseño visual (UI)**:
  - Sistema de diseño (colores, tipografías, espaciados)
  - Componentes reutilizables (botones, cards, formularios)
  - Diseño de todas las páginas principales
  - Iconografía para categorías de productos
  - Diseño responsive (mobile, tablet, desktop)
- **Diseño de marca**:
  - Logo de NIX MP
  - Paleta de colores
  - Guía de estilo

**Perfiles involucrados:**
- UX/UI Designer (lead)
- Product Owner (validación)
- Diseñador Gráfico (logo, iconos)
- QA (usability testing)
- Vendedores piloto (feedback)

**Entregables:**
- Wireframes completos
- Prototipos interactivos (Figma)
- Diseño visual final de todas las páginas
- Sistema de diseño documentado
- Assets para desarrollo (iconos, imágenes, logo)

---

### **Fase 3: Desarrollo del MVP** (10-12 semanas)

**Objetivo**: Construir la versión mínima viable del marketplace

**Tareas clave:**

#### **Sprint 1-2: Setup y Backend Base** (3 semanas)
- Configuración de repositorios (Git)
- Setup de entorno de desarrollo
- Configuración CI/CD básica
- Creación de base de datos MySQL (esquema inicial)
- API REST base con Spring Boot:
  - Autenticación y autorización (JWT)
  - CRUD de usuarios (vendedores, compradores)
  - CRUD de productos
  - CRUD de categorías
- Tests unitarios backend

#### **Sprint 3-4: Backend Avanzado** (3 semanas)
- Lógica de carrito de compras
- Lógica de pedidos y estados
- Sistema de comisiones (8%)
- Gestión de stock (actualización automática)
- Integración con NIUBIZ (pasarela de pago)
- Integración con Olva Courier (tracking básico)
- Subida y gestión de imágenes (AWS S3 / Cloudinary)
- Tests de integración

#### **Sprint 5-6: Frontend Catálogo** (3 semanas)
- Setup de React + Tailwind CSS
- Página principal (home)
- Listado de productos con filtros
- Ficha de producto individual
- Carrito de compras
- Proceso de checkout
- Integración con API backend
- Responsive design

#### **Sprint 7-8: Frontend Backoffice** (3 semanas)
- Dashboard del vendedor
- Gestión de productos (alta, edición, baja)
- Importación masiva desde Excel
- Gestión de inventario/stock
- Configuración de precios (con calculadora de comisión)
- Gestión de pedidos
- Estadísticas básicas de ventas
- Integración con API backend

**Perfiles involucrados:**
- Backend Developers (2) - lead en sprints 1-4
- Frontend Developers (2) - lead en sprints 5-8
- Arquitecto/Tech Lead (supervisión)
- DevOps Engineer (infraestructura, CI/CD)
- QA (testing continuo)
- Product Owner (validación de features)
- Project Manager (coordinación)

**Entregables:**
- Backend completo (API REST funcional)
- Frontend catálogo completo
- Frontend backoffice completo
- Integraciones NIUBIZ y Olva Courier operativas
- MVP funcional en entorno de staging

---

### **Fase 4: Pruebas y Validación** (3-4 semanas)

**Objetivo**: Asegurar la calidad, estabilidad y funcionalidad del MVP

**Tareas clave:**
- **Pruebas funcionales**:
  - Flujo completo de compra (end-to-end)
  - Todas las funciones del BO del vendedor
  - Integración NIUBIZ (pagos reales en sandbox)
  - Integración Olva Courier (tracking)
- **Pruebas de usabilidad**:
  - Sesiones con vendedores piloto usando el BO
  - Sesiones con compradores usando el catálogo
  - Recogida de feedback y ajustes
- **Pruebas de rendimiento**:
  - Carga de página (optimización)
  - Tiempo de respuesta de API
  - Pruebas de carga (simular múltiples usuarios concurrentes)
- **Pruebas de seguridad**:
  - Validación de inputs (prevención SQL injection, XSS)
  - Pruebas de autenticación y autorización
  - Revisión de seguridad de pasarela de pago
- **Pruebas en múltiples dispositivos**:
  - Navegadores (Chrome, Firefox, Safari, Edge)
  - Dispositivos móviles (iOS, Android)
  - Tablets
- **Corrección de bugs**:
  - Priorización y resolución de errores encontrados
  - Regresión testing
- **Pruebas de aceptación**:
  - Validación final con Product Owner
  - Validación con cliente ancla

**Perfiles involucrados:**
- QA (lead)
- Vendedores piloto (usability testing)
- Backend y Frontend Developers (corrección de bugs)
- Tech Lead (revisión de seguridad)
- Product Owner (validación de aceptación)
- DevOps (preparación de entorno de producción)

**Entregables:**
- Reporte de bugs encontrados y resueltos
- Métricas de rendimiento
- Feedback documentado de usuarios
- MVP validado y aprobado para producción

---

### **Fase 5: Lanzamiento y Monitorización** (2-3 semanas + ongoing)

**Objetivo**: Publicar el producto y recoger feedback real

**Tareas clave:**

#### **Pre-lanzamiento**:
- Configuración de entorno de producción
- Migración de base de datos a producción
- Configuración de dominio y SSL (HTTPS)
- Setup de monitorización (CloudWatch, Datadog)
- Setup de analytics (Google Analytics, Mixpanel)
- Configuración de notificaciones de errores (Sentry)
- Carga inicial de productos por vendedores piloto
- Pruebas finales en producción

#### **Lanzamiento**:
- Despliegue a producción
- Anuncio a vendedores piloto
- Campaña de lanzamiento (email, redes sociales)
- Apertura del marketplace a compradores

#### **Post-lanzamiento**:
- **Monitorización continua**:
  - Uptime y disponibilidad del sistema
  - Errores en logs (servidor y frontend)
  - Rendimiento de API y base de datos
- **Soporte a usuarios**:
  - Atención a vendedores (dudas sobre BO)
  - Atención a compradores (problemas con pedidos)
  - Resolución rápida de incidencias
- **Recogida de feedback**:
  - Encuestas a vendedores y compradores
  - Análisis de usabilidad (qué funciones se usan más/menos)
- **Análisis de métricas**:
  - Número de productos publicados
  - Número de pedidos realizados
  - Tasa de conversión
  - Ticket promedio
  - Abandono de carrito
  - Tiempo en sitio
- **Mejoras iterativas**:
  - Priorización de bugs reportados
  - Quick wins (mejoras pequeñas de alto impacto)
  - Planificación de Fase 2

**Perfiles involucrados:**
- DevOps (lead en despliegue)
- Responsable de Atención al Cliente
- Product Owner (análisis de métricas)
- Project Manager (coordinación)
- Marketing Digital (campaña de lanzamiento)
- Desarrolladores (soporte técnico y hotfixes)
- QA (testing de producción)

**Entregables:**
- Marketplace en producción y operativo
- Dashboard de monitorización configurado
- Reporte de métricas inicial (primer mes)
- Feedback documentado de usuarios
- Backlog priorizado para Fase 2
- Lecciones aprendidas del MVP

---

## Prompt para Herramientas de Diseño (Figma / Builder.io)

### Contexto del Proyecto:

**Proyecto:** NIX MP - Marketplace de componentes de computadora para pequeños vendedores  
**Ubicación:** Lima, Perú  
**Enfoque:** Mobile-first, diseño limpio y profesional  
**Stack Técnico:** React 18+ + Tailwind CSS, responsive design  

### Prompt Principal para Figma / Builder.io:

```
Crea las maquetas para un marketplace B2C de componentes de computadora llamado "NIX MP" con las siguientes especificaciones:

**CONTEXTO DEL PROYECTO:**
- Marketplace especializado en componentes de computadora para pequeños vendedores
- Modelo similar a Mercado Libre (múltiples vendedores por producto)
- Enfoque mobile-first con diseño moderno y profesional
- Target: 75% gamers/usuarios domésticos, 25% empresas
- Vendedores: Tiendas físicas sin conocimientos técnicos que quieren vender online
- Ubicación: Lima, Perú (idioma español, moneda PEN - Soles)
- Comisión: 8% por venta (transparencia total)

**PÁGINAS A MAQUETAS (6 páginas principales):**

1. **PÁGINA PRINCIPAL / HOME DEL MARKETPLACE**
   - Header con:
     * Logo "NIX MP" (diseño gaming/tech)
     * Buscador prominente con autocompletado
     * Carrito de compras (icono + contador)
     * Login/Registro
   - Hero section con:
     * Banner promocional (ofertas destacadas)
     * Mensaje de valor: "Comisiones más bajas, vendedores locales"
   - Categorías principales con iconografía:
     * GPUs / Tarjetas Gráficas
     * RAM / Memoria
     * CPUs / Procesadores
     * Motherboards
     * Storage (SSD/HDD)
     * Periféricos (teclados, mouses)
     * Cases / Gabinetes
     * Monitores
     * Auriculares
     * Accesorios (cables USB-C, memorias USB)
   - Productos destacados / Más vendidos (grid de cards)
   - Sección "Vendedores destacados" con mini-perfiles
   - Footer con:
     * Enlaces legales (Términos, Privacidad)
     * Contacto
     * Redes sociales

2. **PÁGINA DE LISTADO DE PRODUCTOS CON FILTROS**
   - Header consistente con navegación
   - Breadcrumb (Inicio > Categoría > Subcategoría)
   - Barra lateral de filtros (desktop) / Modal (mobile):
     * Por categoría (checkboxes)
     * Por rango de precio (slider: S/0 - S/10,000)
     * Por marca (checkboxes con buscador)
     * Por disponibilidad (en stock / agotado)
     * Por vendedor (dropdown o checkboxes)
     * Botón "Aplicar filtros" / "Limpiar filtros"
   - Sección principal de resultados:
     * Contador de resultados: "Mostrando 48 de 156 productos"
     * Selector de ordenamiento:
       - Más relevantes
       - Menor precio
       - Mayor precio
       - Más vendidos
       - Más recientes
     * Grid de productos (cards):
       - Imagen del producto (hover con segunda imagen)
       - Nombre del producto
       - Precio en PEN: S/XXX
       - Stock disponible (ej: "5 unidades")
       - Vendedor (nombre de tienda)
       - Rating de vendedor (estrellas)
       - Botón "Ver detalle"
     * Paginación (números + anterior/siguiente)
   - Estados especiales:
     * Sin resultados (mensaje + sugerencias)
     * Loading state (skeletons)

3. **PÁGINA DE DETALLE DEL PRODUCTO**
   - Header + breadcrumb (Inicio > Categoría > Producto)
   - Layout de 2 columnas (desktop) / Stack (mobile):
   
   **Columna izquierda: Imágenes**
   - Galería de imágenes del producto:
     * Imagen principal grande (zoom on hover)
     * Thumbnails navegables (4-6 imágenes)
   
   **Columna derecha: Información**
   - Nombre del producto (destacado)
   - Precio en PEN: **S/XXX** (grande y prominente)
   - Stock disponible: "X unidades disponibles"
   - Información del vendedor:
     * Nombre de la tienda
     * Rating (estrellas + número de ventas)
     * Botón "Ver más productos de este vendedor"
   - Selector de cantidad (- / número / +)
   - Botones de acción:
     * "Agregar al carrito" (primario, destacado)
     * "Comprar ahora" (secundario)
   - Descripción del producto:
     * Descripción general (párrafo)
     * Especificaciones técnicas (tabla o lista):
       - Marca
       - Modelo
       - Características específicas (según categoría)
   - Sección "Otros vendedores de este producto":
     * Lista de vendedores alternativos con sus precios
     * Permite comparar (como Mercado Libre)
   - Sección "Productos relacionados" (carrusel)
   - Sección "Más productos de este vendedor" (carrusel)

4. **PÁGINA DE CARRITO DE COMPRAS**
   - Header + breadcrumb (Inicio > Carrito)
   - Título: "Mi Carrito de Compras"
   - Layout de 2 columnas (desktop) / Stack (mobile):
   
   **Columna izquierda: Productos en el carrito**
   - Lista de productos (cards horizontales):
     * Imagen del producto (pequeña)
     * Nombre del producto
     * Vendedor
     * Precio unitario: S/XXX
     * Selector de cantidad (- / número / +)
     * Subtotal: S/XXX
     * Botón eliminar (icono de basura)
   - Actualizaciones en tiempo real al cambiar cantidad
   - Botón "Seguir comprando"
   
   **Columna derecha: Resumen de compra**
   - Card destacado con:
     * Subtotal: S/XXX
     * Costo de envío: S/XX (o "Gratis" si aplica)
     * **Total a pagar: S/XXX** (grande y destacado)
     * Botón "Proceder al checkout" (grande, primario)
   - Métodos de pago aceptados (iconos: Visa, Mastercard, etc.)
   
   - Estados especiales:
     * Carrito vacío (mensaje + "Explorar productos")

5. **PÁGINA DE CHECKOUT / PROCESO DE COMPRA**
   - Header simplificado (logo + indicador de seguridad: "Compra segura")
   - Indicador de progreso: "Paso 1 de 3" / "Paso 2 de 3" / "Paso 3 de 3"
   
   **Paso 1: Datos del comprador**
   - Formulario:
     * Nombre completo (requerido)
     * Email (requerido)
     * Teléfono (requerido)
     * DNI (requerido)
   - Checkbox: "Guardar mis datos para futuras compras"
   - Botón "Continuar a dirección de envío"
   
   **Paso 2: Dirección de envío**
   - Formulario:
     * Dirección completa (requerido)
     * Distrito (dropdown con distritos de Lima)
     * Provincia (dropdown: Lima / Otras)
     * Referencia (opcional)
   - Método de envío:
     * Radio button: Olva Courier
     * Tiempo estimado: "3-5 días hábiles"
     * Costo: S/XX (o "Gratis")
   - Botón "Continuar a pago"
   
   **Paso 3: Método de pago**
   - Integración con NIUBIZ:
     * Radio buttons: Tarjeta de crédito / Tarjeta de débito
     * Formulario de pago seguro:
       - Número de tarjeta (con iconos de marca)
       - Nombre en la tarjeta
       - Fecha de vencimiento (MM/AA)
       - CVV
   - Resumen de la orden (sidebar):
     * Productos (lista resumida)
     * Subtotal
     * Envío
     * **Total: S/XXX**
   - Checkbox: "Acepto términos y condiciones"
   - Botón "Confirmar compra" (grande, destacado)
   
   **Pantalla de confirmación:**
   - Mensaje de éxito: "¡Compra exitosa!"
   - Número de orden: #123456
   - Resumen de la compra
   - Información de tracking (Olva Courier)
   - Botón "Ver mi pedido" / "Seguir comprando"

6. **BACKOFFICE DEL VENDEDOR - DASHBOARD**
   - Sidebar de navegación:
     * Logo "NIX MP - Vendedor"
     * Dashboard (inicio)
     * Productos
     * Pedidos
     * Estadísticas
     * Configuración
     * Cerrar sesión
   
   **Panel principal del Dashboard:**
   - Tarjetas de métricas (cards destacadas):
     * Ventas del día: S/XXX
     * Ventas del mes: S/XXX
     * Productos activos: XX
     * Pedidos pendientes: XX
   - Gráfico de ventas (línea de tiempo: últimos 7 días / 30 días)
   - Lista de "Últimos pedidos" (tabla resumida):
     * Número de orden
     * Producto
     * Cliente
     * Estado
     * Total
     * Acciones (ver detalle)
   - Lista de "Productos con stock bajo" (alerta):
     * Nombre del producto
     * Stock actual
     * Acción: "Reponer stock"

7. **BACKOFFICE DEL VENDEDOR - GESTIÓN DE PRODUCTOS**
   - Header de página:
     * Título: "Mis Productos"
     * Botón "Agregar nuevo producto" (destacado)
     * Botón "Importar desde Excel"
   - Filtros y búsqueda:
     * Buscador de productos
     * Filtro por categoría
     * Filtro por estado (activo / inactivo)
   - Tabla de productos:
     * Imagen (thumbnail)
     * Nombre del producto
     * Categoría
     * Precio
     * Stock
     * Estado (activo/inactivo - toggle)
     * Acciones:
       - Editar (icono lápiz)
       - Eliminar (icono basura)
   - Paginación
   
   **Modal/Página de "Agregar nuevo producto":**
   - Formulario con secciones:
   
   **1. Información básica:**
   - Nombre del producto (requerido)
   - Categoría (dropdown)
   - Descripción (textarea)
   
   **2. Imágenes:**
   - Zona de drag & drop para subir imágenes
   - Hasta 6 imágenes
   - Vista previa de imágenes cargadas
   
   **3. Precio y stock:**
   - Precio en PEN (S/XXX)
   - Calculadora de comisión:
     * "Tu precio: S/500"
     * "Comisión NIX MP (8%): S/40"
     * **"Recibirás: S/460"** (destacado en verde)
   - Stock disponible (número)
   - Alerta de stock bajo (número)
   
   **4. Especificaciones técnicas:**
   - Campos dinámicos según categoría:
     * Marca
     * Modelo
     * Características específicas (tabla o lista)
   
   - Botones:
     * "Guardar y publicar"
     * "Guardar como borrador"
     * "Cancelar"

**ESPECIFICACIONES DE DISEÑO:**

**Estilo Visual:**
- Moderno y profesional, pero accesible
- Enfoque gaming/tech sin ser demasiado agresivo
- Colores:
  - Primario: Azul tecnológico (#2563EB o similar)
  - Secundario: Naranja/amarillo para CTAs (#F59E0B)
  - Neutros: Grises modernos (#F3F4F6, #9CA3AF, #1F2937)
  - Fondo: Blanco / Gris muy claro
  - Acentos: Verde para éxito, Rojo para alertas
- Tipografía:
  - Sans-serif moderna (Inter, Roboto, Open Sans)
  - Jerarquía clara (H1, H2, body, small)
- Espaciado generoso, diseño limpio
- Bordes redondeados suaves (border-radius: 8px-12px)
- Sombras sutiles para elevación (shadow-md, shadow-lg)

**Responsive Design:**
- Mobile-first approach (prioridad móvil)
- Breakpoints:
  - Mobile: 320px - 767px
  - Tablet: 768px - 1023px
  - Desktop: 1024px+
- Navegación:
  - Mobile: Hamburger menu
  - Desktop: Horizontal navbar
- Grid layouts:
  - Mobile: 1 columna
  - Tablet: 2-3 columnas
  - Desktop: 4-5 columnas (productos)
- Botones grandes y táctiles en mobile (min 44px de altura)

**Componentes Clave:**
- **Cards de productos**:
  - Imagen con aspect ratio 1:1
  - Hover effects (sombra, scale)
  - Badge de "Agotado" si no hay stock
- **Formularios**:
  - Labels claros
  - Validación visual (borde rojo para errores)
  - Mensajes de error/éxito
  - Campos con iconos (ej: email, teléfono)
- **Botones**:
  - Primarios: Azul sólido con hover más oscuro
  - Secundarios: Outline azul con hover con fondo
  - Disabled: Gris con opacidad reducida
- **Filtros**:
  - Checkboxes y radio buttons con diseño custom
  - Sliders para rangos de precio
  - Dropdowns con búsqueda (para muchas opciones)
- **Tablas** (BO):
  - Zebra striping (filas alternadas)
  - Headers fijos (sticky)
  - Hover en filas
  - Responsive: Collapse a cards en mobile
- **Alerts y notificaciones**:
  - Toast notifications para acciones (ej: "Producto agregado al carrito")
  - Banners para avisos importantes

**UX/UI Considerations:**
- **CTAs claros y prominentes**:
  - "Agregar al carrito"
  - "Comprar ahora"
  - "Confirmar compra"
- **Calculadora de comisión** transparente en BO (diferenciador clave)
- **Estados de loading**: Skeletons, spinners
- **Estados vacíos**: Mensajes amigables + CTAs
- **Breadcrumbs** en todas las páginas (orientación)
- **Búsqueda inteligente** con autocompletado y sugerencias
- **Comparador de precios** entre vendedores (inspiración Mercado Libre)
- **Feedback visual inmediato**: Animaciones sutiles, micro-interacciones
- **Accesibilidad**:
  - Contraste suficiente (WCAG AA mínimo)
  - Alt text en imágenes
  - Navegación por teclado
  - Focus states visibles

**Elementos Específicos de NIX MP:**
- **Iconografía tech/gaming**: Componentes de PC, gaming controllers, etc.
- **Trust signals**:
  - "Compra segura" con iconos de candado
  - Logos de métodos de pago (Visa, Mastercard, NIUBIZ)
  - Rating de vendedores visible
- **Localización peruana**:
  - Moneda en Soles (S/)
  - Olva Courier como partner de envíos
  - Distritos de Lima en formularios
- **Transparencia**:
  - Calculadora de comisión muy visible en BO
  - Desglose claro de costos en checkout

Genera maquetas wireframe + diseño visual para estas 7 páginas, priorizando la experiencia mobile y la simplicidad para vendedores sin conocimientos técnicos.
```

### Especificaciones Técnicas Adicionales:

- **Framework**: React 18+ con hooks
- **Styling**: Tailwind CSS (utility-first)
- **State Management**: Context API + React Query
- **Forms**: React Hook Form + Yup validation
- **Responsive**: Mobile-first con CSS Grid y Flexbox
- **Performance**: Lazy loading de imágenes, code splitting
- **SEO**: Next.js con SSR, meta tags optimizados

### Páginas Prioritarias:

1. **Página de Listado de Productos** - Conversión inicial
2. **Ficha de Producto Individual** - Decisión de compra
3. **Backoffice - Gestión de Productos** - Usabilidad crítica para vendedores
4. **Página Principal/Home** - Primera impresión
5. **Carrito y Checkout** - Conversión final
6. **Backoffice - Dashboard** - Control de negocio

### Flujo de Usuario Principal:

**Comprador:**
Home → Búsqueda/Navegación → Listado de Productos → Ficha de Producto → Carrito → Checkout → Confirmación

**Vendedor:**
Login → Dashboard → Gestión de Productos → Agregar/Editar Producto → Ver Pedidos → Actualizar Estado

---

Este documento constituye la **base completa para el desarrollo de NIX MP**, desde la concepción del proyecto hasta las especificaciones técnicas y de diseño. Todas las fases están diseñadas para validar el modelo de negocio de manera iterativa, empezando con un piloto controlado y escalando progresivamente hacia un marketplace completo multi-vendedor con funcionalidades avanzadas impulsadas por IA.
