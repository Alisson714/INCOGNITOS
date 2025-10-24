# 🏗️ C2: Subsistemas → Gestión de Usuarios, Libros, Préstamos

## 📊 Diagrama de Subsistemas

```mermaid
graph TB
    subgraph "🏛️ Biblioteca Virtual - Subsistemas"
        subgraph "👥 Subsistema de Gestión de Usuarios"
            U1[🎮 User Controller]
            U2[⚙️ User Service]
            U3[💾 User Repository]
            U4[📋 User Model]
        end

        subgraph "📚 Subsistema de Gestión de Libros"
            B1[🎮 Book Controller]
            B2[⚙️ Book Service]
            B3[💾 Book Repository]
            B4[📋 Book Model]
        end

        subgraph "🔄 Subsistema de Gestión de Préstamos"
            L1[🎮 Loan Controller]
            L2[⚙️ Loan Service]
            L3[💾 Loan Repository]
            L4[📋 Loan Model]
        end

        subgraph "🔐 Subsistema de Autenticación"
            A1[🎮 Auth Controller]
            A2[⚙️ Auth Service]
            A3[🔑 JWT Token Manager]
        end

        subgraph "📈 Subsistema de Reportes"
            R1[🎮 Reports Controller]
            R2[⚙️ Reports Service]
            R3[📊 Analytics Engine]
        end
    end

    subgraph "🔧 Infraestructura Compartida"
        DB[(🐘 PostgreSQL Database)]
        LOG[📝 Logging System<br/>Serilog + App Insights]
        CACHE[🚀 Cache Layer<br/>Redis/In-Memory]
    end

    U1 --> U2 --> U3 --> U4
    B1 --> B2 --> B3 --> B4
    L1 --> L2 --> L3 --> L4
    A1 --> A2 --> A3
    R1 --> R2 --> R3

    U3 --> DB
    B3 --> DB
    L3 --> DB
    R2 --> DB

    U2 --> LOG
    B2 --> LOG
    L2 --> LOG
    A2 --> LOG
    R2 --> LOG

    U2 --> CACHE
    B2 --> CACHE
    L2 --> CACHE

    style U1 fill:#e3f2fd
    style B1 fill:#f3e5f5
    style L1 fill:#e8f5e8
    style A1 fill:#fff3e0
    style R1 fill:#fce4ec
```

## 📋 Descripción de los Subsistemas C2

### 1. 👥 Subsistema de Gestión de Usuarios
**🎯 Responsabilidades:**
- 📝 Registro y autenticación de usuarios
- 👤 Gestión de perfiles de usuario
- 🛡️ Control de roles y permisos
- 📊 Historial de actividades

**🧩 Componentes:**
- **🎮 User Controller**: Maneja las solicitudes HTTP relacionadas con usuarios
- **⚙️ User Service**: Contiene la lógica de negocio para operaciones de usuario
- **💾 User Repository**: Abstrae el acceso a datos de usuarios
- **📋 User Model**: Representa la estructura de datos del usuario

### 2. 📚 Subsistema de Gestión de Libros
**🎯 Responsabilidades:**
- 📖 Catálogo de libros y metadatos
- 🔍 Búsqueda y filtrado de libros
- 📦 Gestión de inventario
- 🏷️ Categorización y etiquetado

**🧩 Componentes:**
- **🎮 Book Controller**: Endpoints para operaciones con libros
- **⚙️ Book Service**: Lógica de negocio para gestión de libros
- **💾 Book Repository**: Acceso a datos de libros
- **📋 Book Model**: Modelo de datos del libro

### 3. 🔄 Subsistema de Gestión de Préstamos
**🎯 Responsabilidades:**
- ➕ Creación y gestión de préstamos
- 📅 Control de fechas de vencimiento
- 💰 Cálculo de multas y penalizaciones
- 📈 Seguimiento de estado de préstamos

**🧩 Componentes:**
- **🎮 Loan Controller**: APIs para operaciones de préstamo
- **⚙️ Loan Service**: Reglas de negocio para préstamos
- **💾 Loan Repository**: Persistencia de datos de préstamos
- **📋 Loan Model**: Estructura de datos del préstamo

### 4. 🔐 Subsistema de Autenticación
**🎯 Responsabilidades:**
- 🔑 Generación y validación de tokens JWT
- ⏰ Gestión de sesiones
- 🚪 Control de acceso basado en roles

### 5. 📈 Subsistema de Reportes
**🎯 Responsabilidades:**
- 📊 Generación de reportes de uso
- 📈 Estadísticas de préstamos
- 📉 Análisis de tendencias

## 🔗 Interacciones entre Subsistemas

- 👥 Los subsistemas de Usuarios, Libros y Préstamos comparten acceso a la base de datos
- 🔐 El subsistema de Autenticación es utilizado por todos los demás subsistemas
- 📈 El subsistema de Reportes consume datos de todos los demás subsistemas
- 📝 Todos los subsistemas utilizan el sistema de logging compartido
- 🚀 La capa de cache es compartida para mejorar el rendimiento