# 🧩 C3: Componentes → Controladores, Servicios y Repositorios

## 🔍 Diagrama de Componentes Detallado

```mermaid
graph TB
    subgraph "🎨 Capa de Presentación"
        subgraph "🎮 Controllers"
            UC[👤 UserController<br/>API Endpoints]
            BC[📚 BookController<br/>API Endpoints]
            LC[🔄 LoanController<br/>API Endpoints]
            AC[🔐 AuthController<br/>Login/Register]
            RC[📊 ReportsController<br/>Analytics APIs]
        end

        subgraph "⚙️ Middleware"
            AUTH[🔐 Authentication<br/>Middleware]
            AUTHZ[🛡️ Authorization<br/>Middleware]
            CORS[🌐 CORS<br/>Middleware]
            LOG[📝 Logging<br/>Middleware]
        end
    end

    subgraph "🔧 Capa de Servicios"
        subgraph "💼 Business Services"
            US[👤 UserService<br/>User Business Logic]
            BS[📚 BookService<br/>Book Business Logic]
            LS[🔄 LoanService<br/>Loan Business Logic]
            AS[🔐 AuthService<br/>Authentication Logic]
            RS[📊 ReportsService<br/>Report Generation]
        end

        subgraph "🏗️ Infrastructure Services"
            EMAIL[📧 EmailService<br/>Notifications]
            CACHE[🚀 CacheService<br/>Redis/In-Memory]
            FILE[📁 FileService<br/>Document Storage]
            AUDIT[📋 AuditService<br/>Activity Logging]
        end
    end

    subgraph "💾 Capa de Repositorios"
        subgraph "🗄️ Data Repositories"
            UR[👤 UserRepository<br/>User Data Access]
            BR[📚 BookRepository<br/>Book Data Access]
            LR[🔄 LoanRepository<br/>Loan Data Access]
        end

        subgraph "🔍 Query Repositories"
            QR[❓ QueryRepository<br/>Complex Queries]
            SR[🔎 SearchRepository<br/>Search Operations]
        end
    end

    subgraph "🗃️ Capa de Datos"
        DB[(🐘 PostgreSQL<br/>Database)]
        MIGR[🔄 Entity Framework<br/>Migrations]
        SEED[🌱 DataSeeder<br/>Initial Data]
    end

    subgraph "☁️ Infraestructura Externa"
        REDIS[(🔴 Redis Cache)]
        BLOB[☁️ Azure Blob Storage<br/>Files/Documents]
        SMTP[📮 SMTP Server<br/>Email Service]
        MONITOR[📈 Application Insights<br/>Monitoring]
    end

    UC --> US --> UR --> DB
    BC --> BS --> BR --> DB
    LC --> LS --> LR --> DB
    AC --> AS
    RC --> RS --> QR --> DB

    US --> EMAIL
    US --> AUDIT
    BS --> FILE
    LS --> EMAIL
    RS --> CACHE

    CACHE --> REDIS
    FILE --> BLOB
    EMAIL --> SMTP
    LOG --> MONITOR
    AUDIT --> MONITOR

    style UC fill:#e3f2fd
    style BC fill:#f3e5f5
    style LC fill:#e8f5e8
    style AC fill:#fff3e0
    style RC fill:#fce4ec
```

## 📋 Descripción de los Componentes C3

### 1. 🎮 Capa de Controladores (Controllers)
**🎯 Controladores principales:**
- **👤 UserController**: Gestiona operaciones CRUD de usuarios, perfiles y roles
- **📚 BookController**: Maneja el catálogo de libros, búsquedas y metadatos
- **🔄 LoanController**: Controla el ciclo de vida de préstamos y devoluciones
- **🔐 AuthController**: Gestiona autenticación, registro y tokens JWT
- **📊 ReportsController**: Proporciona endpoints para reportes y estadísticas

**⚙️ Middleware:**
- **🔐 Authentication Middleware**: Valida tokens JWT en cada solicitud
- **🛡️ Authorization Middleware**: Verifica permisos basados en roles
- **🌐 CORS Middleware**: Maneja políticas de origen cruzado
- **📝 Logging Middleware**: Registra todas las solicitudes HTTP

### 2. 🔧 Capa de Servicios (Services)
**💼 Servicios de negocio:**
- **👤 UserService**: Lógica de validación de usuarios, perfiles y roles
- **📚 BookService**: Reglas de negocio para gestión de inventario y catálogo
- **🔄 LoanService**: Lógica de préstamos, fechas límite y penalizaciones
- **🔐 AuthService**: Gestión de contraseñas, tokens y sesiones
- **📊 ReportsService**: Generación de reportes y análisis de datos

**🏗️ Servicios de infraestructura:**
- **📧 EmailService**: Envío de notificaciones y recordatorios
- **🚀 CacheService**: Gestión de cache para mejorar rendimiento
- **📁 FileService**: Almacenamiento de documentos y archivos
- **📋 AuditService**: Registro de actividades para auditoría

### 3. 💾 Capa de Repositorios (Repositories)
**🗄️ Repositorios de datos:**
- **👤 UserRepository**: Operaciones de base de datos para usuarios
- **📚 BookRepository**: Acceso a datos de libros y metadatos
- **🔄 LoanRepository**: Gestión de datos de préstamos y transacciones

**🔍 Repositorios de consultas:**
- **❓ QueryRepository**: Consultas complejas y reportes personalizados
- **🔎 SearchRepository**: Funcionalidades de búsqueda avanzada

### 4. 🗃️ Capa de Datos
**💿 Componentes de persistencia:**
- **🐘 PostgreSQL Database**: Base de datos principal
- **🔄 Entity Framework Migrations**: Control de versiones de esquema
- **🌱 DataSeeder**: Población inicial de datos

### 5. ☁️ Infraestructura Externa
**🌐 Servicios externos:**
- **🔴 Redis Cache**: Cache distribuido para alto rendimiento
- **☁️ Azure Blob Storage**: Almacenamiento de archivos y documentos
- **📮 SMTP Server**: Servicio de envío de correos electrónicos
- **📈 Application Insights**: Monitoreo y observabilidad

## 🎯 Principios de Diseño Aplicados

- **🔀 Separación de Responsabilidades**: Cada componente tiene una responsabilidad única
- **💉 Inyección de Dependencias**: Los controladores dependen de interfaces, no de implementaciones concretas
- **🔄 Principio de Inversión de Dependencias**: Los módulos de alto nivel no dependen de módulos de bajo nivel
- **📖 Principio Abierto/Cerrado**: Los componentes están abiertos a extensión pero cerrados a modificación
- **🔄 Principio de Sustitución de Liskov**: Los objetos pueden ser reemplazados por subtipos sin afectar la funcionalidad