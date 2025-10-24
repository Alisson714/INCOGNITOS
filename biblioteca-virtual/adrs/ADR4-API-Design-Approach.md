# ADR 4: API Design Approach

## Fecha
2025-10-24

## Estado
Accepted

## Contexto
The biblioteca virtual system needs well-designed APIs for managing books, users, and loans. We need to decide on RESTful API design principles, versioning strategy, and response formats to ensure consistency and maintainability.

## Requerimientos Principales
- Consistent API design across all endpoints
- Proper HTTP status codes and response formats
- API versioning strategy for future changes
- Clear documentation and discoverability
- Support for filtering, sorting, and pagination
- Error handling standardization

## Decisión
We will implement RESTful APIs with JSON responses, using ASP.NET Core Web API conventions, with URL-based versioning and OpenAPI/Swagger documentation.

## Alternativas Consideradas

### Alternativa 1: GraphQL API
**Descripción**: Query language for APIs that allows clients to request exactly the data they need.

**Pros**:
- Flexible data fetching (clients get exactly what they need)
- Single endpoint reduces over/under-fetching
- Strong typing with schema definition
- Good for complex data relationships

**Contras**:
- Steeper learning curve for developers
- Caching complexity
- Potential for expensive queries (N+1 problem)
- Less mature tooling compared to REST

**Razón de Descarte**: For a biblioteca virtual system with relatively straightforward CRUD operations, REST provides better simplicity and tooling support.

### Alternativa 2: RPC-style API
**Descripción**: Remote procedure call approach with custom endpoints.

**Pros**:
- Direct mapping to business operations
- Can be more efficient for specific use cases
- Flexible request/response formats
- Good performance for simple operations

**Contras**:
- Less standardized than REST
- Poor discoverability without documentation
- Difficult to cache HTTP-level caching
- Inconsistent patterns across different operations

**Razón de Descarte**: REST provides better standardization, caching capabilities, and ecosystem support that are important for a maintainable API.

### Alternativa 3: SOAP Web Services
**Descripción**: XML-based protocol with strict contracts.

**Pros**:
- Strong typing and contracts
- Built-in security features (WS-Security)
- Reliable messaging with acknowledgments
- Enterprise-grade tooling support

**Contras**:
- Heavyweight XML payloads
- Complex implementation and maintenance
- Poor performance for web applications
- Limited browser support without additional libraries

**Razón de Descarte**: SOAP is overly complex for a web-based biblioteca virtual system where JSON and REST provide better performance and developer experience.