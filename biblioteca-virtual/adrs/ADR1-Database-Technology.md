# ADR 1: Database Technology Decision

## Fecha
2025-10-24

## Estado
Accepted

## Contexto
We are building a biblioteca virtual system that needs to manage books, users, and loans. The system requires reliable data storage, efficient querying, and scalability for future growth. We need to choose a database technology that supports relational data structures and ACID transactions.

## Requerimientos Principales
- Support for relational data (books, users, loans with relationships)
- ACID transactions for loan management
- Scalability for growing library collections
- Data integrity and consistency
- Performance for frequent read/write operations

## Decisión
We will use PostgreSQL as the database technology for the biblioteca virtual system.

## Alternativas Consideradas

### Alternativa 1: MySQL
**Descripción**: Open-source relational database management system.

**Pros**:
- Widely adopted and mature
- Good performance for read-heavy workloads
- Large community and extensive documentation
- Cost-effective (free community edition)

**Contras**:
- Less advanced features compared to PostgreSQL
- Potential licensing issues with enterprise features
- Weaker support for complex queries and JSON operations

**Razón de Descarte**: While MySQL is a solid choice, PostgreSQL offers better support for advanced features like JSON handling and complex queries that may be needed for future enhancements.

### Alternativa 2: SQLite
**Descripción**: Self-contained, file-based relational database.

**Pros**:
- No server setup required
- Lightweight and easy to deploy
- Good for small-scale applications
- Zero configuration

**Contras**:
- Not suitable for multi-user concurrent access
- Limited scalability
- No built-in user management or security features
- Difficult to handle large datasets

**Razón de Descarte**: The biblioteca virtual system will likely grow beyond a single-user setup and needs concurrent access capabilities that SQLite cannot provide.

### Alternativa 3: MongoDB
**Descripción**: NoSQL document-oriented database.

**Pros**:
- Flexible schema design
- Good for unstructured data
- High scalability for large datasets
- Easy horizontal scaling

**Contras**:
- No ACID transactions by default
- Complex relationships harder to manage
- Less mature for complex queries
- Potential data consistency issues

**Razón de Descarte**: Our system requires strong relational integrity and ACID transactions for loan management, which MongoDB does not provide out of the box.