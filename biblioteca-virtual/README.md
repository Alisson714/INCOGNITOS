# 📚 Biblioteca Virtual

A comprehensive web-based library management system built with ASP.NET Core MVC, designed to manage books, users, and loans efficiently.

## 🏗️ Architecture Overview

This system follows Clean Architecture principles with a layered approach:

- **Presentation Layer**: ASP.NET Core MVC web interface and RESTful APIs
- **Business Logic Layer**: Domain services and business rules
- **Data Access Layer**: Repository pattern with Entity Framework Core
- **Infrastructure Layer**: External services (Email, Cache, File Storage)

### System Diagrams

- [C1 System Diagram](diagrams/C1-System-Diagram.md) - High-level system architecture
- [C2 Subsystems Diagram](diagrams/C2-Subsystems-Diagram.md) - Subsystem breakdown
- [C3 Components Diagram](diagrams/C3-Components-Diagram.md) - Detailed component architecture

## 🛠️ Technology Stack

### Backend
- **Framework**: ASP.NET Core MVC 8.0
- **Database**: PostgreSQL
- **ORM**: Entity Framework Core
- **Authentication**: ASP.NET Core Identity + JWT
- **Logging**: Serilog + Application Insights
- **Cache**: Redis (optional)

### Deployment
- **Containerization**: Docker
- **Cloud Platform**: Azure App Service
- **CI/CD**: Azure DevOps Pipelines
- **Strategy**: Blue-Green Deployment

### External Services
- **File Storage**: Azure Blob Storage
- **Email**: SMTP Server
- **Monitoring**: Application Insights

## ✨ Features

### 👥 User Management
- User registration and authentication
- Role-based access control (Member, Librarian, Administrator)
- Profile management
- Activity tracking

### 📚 Book Management
- Comprehensive book catalog
- Advanced search and filtering
- Inventory management
- Category and tagging system

### 🔄 Loan Management
- Loan creation and tracking
- Due date management
- Fine calculation
- Return processing

### 📊 Reporting & Analytics
- Usage statistics
- Popular books analytics
- Loan history reports
- System performance metrics

### 🔐 Security Features
- JWT-based authentication
- Role-based authorization
- Secure API endpoints
- Audit logging

## 🚀 Getting Started

### Prerequisites
- .NET 8.0 SDK
- PostgreSQL 15+
- Docker (for containerized deployment)
- Azure subscription (for cloud deployment)

### Local Development Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd biblioteca-virtual
   ```

2. **Database Setup**
   ```bash
   # Create PostgreSQL database
   createdb biblioteca_virtual

   # Update connection string in appsettings.json
   ```

3. **Install Dependencies**
   ```bash
   dotnet restore
   ```

4. **Run Migrations**
   ```bash
   dotnet ef database update
   ```

5. **Run the Application**
   ```bash
   dotnet run
   ```

The application will be available at `https://localhost:5001`

### Docker Deployment

```bash
# Build the Docker image
docker build -t biblioteca-virtual .

# Run with Docker Compose
docker-compose up
```

## 📡 API Documentation

The system provides RESTful APIs for all operations. API documentation is available via Swagger UI at `/swagger` when running locally.

### Key Endpoints

- `GET /api/books` - Retrieve books
- `POST /api/books` - Add new book
- `GET /api/users` - Get users
- `POST /api/loans` - Create loan
- `GET /api/reports` - Generate reports

## 🏛️ Architecture Decision Records

All major architectural decisions are documented in the [adrs/](adrs/) directory:

- [ADR 1: Database Technology](adrs/ADR1-Database-Technology.md) - PostgreSQL selection
- [ADR 2: Framework Choice](adrs/ADR2-Framework-Choice.md) - ASP.NET Core MVC
- [ADR 3: Authentication Method](adrs/ADR3-Authentication-Method.md) - Identity + JWT
- [ADR 4: API Design Approach](adrs/ADR4-API-Design-Approach.md) - RESTful APIs
- [ADR 5: Deployment Strategy](adrs/ADR5-Deployment-Strategy.md) - Azure + Docker
- [ADR 6: Logging and Monitoring](adrs/ADR6-Logging-and-Monitoring.md) - Serilog + App Insights

## 🧪 Testing

```bash
# Run unit tests
dotnet test

# Run integration tests
dotnet test --filter Category=Integration
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

For support and questions, please open an issue in the GitHub repository or contact the development team.

## 🔄 Version History

- **v1.0.0** - Initial release with core library management features
- **v1.1.0** - Added reporting and analytics
- **v1.2.0** - Enhanced security and user management

---

Built with ❤️ using ASP.NET Core and PostgreSQL