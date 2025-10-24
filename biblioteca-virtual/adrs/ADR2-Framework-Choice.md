# ADR 2: Framework Choice for the Application

## Fecha
2025-10-24

## Estado
Accepted

## Contexto
We need to choose a framework for building the biblioteca virtual web application. The system will have a web interface for managing books, users, and loans. We need a framework that supports rapid development, maintainability, and scalability.

## Requerimientos Principales
- Support for building web applications with MVC pattern
- Good integration with PostgreSQL database
- Security features for user authentication
- RESTful API capabilities
- Scalability and performance
- Active community and long-term support

## Decisión
We will use ASP.NET Core MVC as the framework for the biblioteca virtual application.

## Alternativas Consideradas

### Alternativa 1: Node.js with Express
**Descripción**: JavaScript runtime with Express.js web framework.

**Pros**:
- Single language for frontend and backend (JavaScript)
- Large ecosystem of packages (npm)
- Good performance for I/O operations
- Active community

**Contras**:
- Callback hell potential without proper async handling
- Less mature for enterprise applications
- Type safety issues without TypeScript
- Potential security vulnerabilities if not managed properly

**Razón de Descarte**: While Node.js is popular, ASP.NET Core provides better enterprise-grade features, type safety, and integration with our chosen database technology.

### Alternativa 2: Django (Python)
**Descripción**: High-level Python web framework.

**Pros**:
- Batteries included (many features out of the box)
- Strong security features
- Excellent ORM for database operations
- Rapid development capabilities

**Contras**:
- Performance overhead compared to compiled languages
- Less suitable for high-concurrency scenarios
- Python ecosystem less mature for large-scale web applications
- Deployment complexity

**Razón de Descarte**: ASP.NET Core offers better performance and scalability for our growing biblioteca virtual system, along with stronger typing and enterprise support.

### Alternativa 3: Ruby on Rails
**Descripción**: Full-stack web framework for Ruby.

**Pros**:
- Convention over configuration approach
- Rapid prototyping and development
- Strong community and gem ecosystem
- Good for CRUD applications

**Contras**:
- Performance limitations
- Less scalable for high-traffic applications
- Ruby's ecosystem is smaller than .NET
- Deployment can be complex

**Razón de Descarte**: ASP.NET Core provides better performance, scalability, and enterprise support compared to Ruby on Rails for our biblioteca virtual requirements.