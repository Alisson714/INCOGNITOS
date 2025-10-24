# 📚 C1: Sistema de Biblioteca Digital

## 🏗️ Diagrama de Arquitectura General

```mermaid
graph TB
    subgraph "🏛️ Biblioteca Virtual System"
        A[🌐 Web Application<br/>ASP.NET Core MVC]
        B[🔗 API Layer<br/>RESTful APIs]
        C[🔐 Authentication<br/>ASP.NET Identity + JWT]
        D[⚙️ Business Logic Layer]
        E[💾 Data Access Layer]
        F[(🐘 PostgreSQL Database)]
    end

    subgraph "👥 External Systems"
        G[👤 Users]
        H[📖 Librarians]
        I[👨‍💼 Administrators]
    end

    G --> A
    H --> A
    I --> A
    A --> B
    B --> C
    B --> D
    D --> E
    E --> F

    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style C fill:#e8f5e8
    style D fill:#fff3e0
    style E fill:#fce4ec
    style F fill:#e3f2fd
```

## 📖 Descripción del Sistema C1

El **🏛️ Sistema de Biblioteca Digital** es una plataforma web completa que permite la gestión integral de una biblioteca virtual. El sistema proporciona funcionalidades para:

- **📚 Registro y gestión de libros**: Catálogo completo con información detallada de cada libro
- **👥 Gestión de usuarios**: Registro de miembros de la biblioteca con diferentes roles
- **🔄 Sistema de préstamos**: Control completo del ciclo de préstamo y devolución de libros
- **🖥️ Interfaz web**: Acceso intuitivo para usuarios, bibliotecarios y administradores
- **🔗 APIs RESTful**: Integración con otros sistemas y aplicaciones móviles

## 🧩 Componentes Principales

1. **🎨 Capa de Presentación**: Interfaz web responsive con ASP.NET Core MVC
2. **🔗 Capa de API**: Servicios RESTful para operaciones CRUD
3. **🔐 Capa de Autenticación**: Sistema seguro con JWT y roles de usuario
4. **⚙️ Capa de Lógica de Negocio**: Reglas de negocio y validaciones
5. **💾 Capa de Acceso a Datos**: ORM para interacción con PostgreSQL
6. **🐘 Base de Datos**: PostgreSQL para almacenamiento persistente

## ✅ Beneficios del Sistema

- **📈 Escalabilidad**: Arquitectura modular que permite crecimiento
- **🛡️ Seguridad**: Autenticación robusta y control de acceso basado en roles
- **🔧 Mantenibilidad**: Separación clara de responsabilidades
- **👤 Usabilidad**: Interfaz intuitiva para diferentes tipos de usuarios
- **🔌 Integración**: APIs abiertas para futuras extensiones