# 📋 Employee Document Management System

A complete system for managing employees and their documentation with secure document storage in the Azure Cloud.

> ** ASP.NET Core 8 + React + PostgreSQL + Azure Storage

---

## 🎯 Description of the Project

**Employee Document Management System** is a comprehensive application intended for small and medium-sized enterprises for:

- 👥 Management of employees and their data
- 📄 Organization and storage of business documents
- 🔐 Secure authentication and access control (Role-based access)
- 📊 User activity monitoring
- 🏢 Management of departments and locations
- 📧 Email notifications via SendGrid

The system is divided into **backend (ASP.NET Core)** and **frontend (React + TypeScript)** with a clear separation of responsibilities.

---

## 🏗️ Architecture

### Backend (ASP.NET Core 8)
```
EDM/
├── Features/ # Feature-based organization
│ ├── Auth/ # Authentication and authorization
│ ├── Users/ # User management
│ ├── Employees/ # Management of employees
│ ├── Documents/ # Document management
│ ├── Departments/ # Management of departments
│ └── UserSessions/ # Tracking sessions
├── Infrastructure/ # Database, configuration
│ ├── ApplicationDbContext.cs # EF Core context
│ ├── User.cs, Role.cs # Identity models
│ └── EmailSendLogic/ # Email services
├── Extensions/ # Helper extensions
└── Migrations/ # EF Core migrations
```

### Frontend (React + TypeScript)
```
front-edm/
├── heart/
│ ├── app/ # Redux store configuration
│ ├── features/ # Feature slices (Redux Toolkit)
│ │ ├── login/ # Authentication
│ │ ├── employees/ # Management of employees
│ │ ├── document/ # Document management
│ │ ├── department/ # Management of departments
│ │ ├── activity/ # Activity tracking
│ │ └── dashboard/ # Main pages
│ ├── utils/ # Utility functions
│ └── main.tsx # Entry point
```

---

## 🚀 Technologies

### Backend
| Technology | Version | Description |
|---|---|---|
| **ASP.NET Core** | 8.0 | Web framework |
| **Entity Framework Core** | 8.0.10 | ORM |
| **PostgreSQL** | 8.0.8 | Database |
| **Marten** | 7.30.1 | Document database over PostgreSQL |
| **Carter** | 8.2.1 | Minimal APIs |
| **Wolverine** | 3.0.1 | Message bus and event handling |
| **Azure Storage Blobs** | 12.22.2 | Cloud storage |
| **SendGrid** | 9.29.3 | Email service |
| **ASP.NET Identity** | 8.0.10 | Authentication |

### Frontend
| Technology | Version | Description |
|---|---|---|
| **React** | 18.2.0 | UI framework |
| **TypeScript** | 5.3.3 | Typed JavaScript |
| **Vite** | 5.0.11 | Build tool |
| **Redux Toolkit** | 2.3.0 | State management |
| **Redux Saga** | 1.3.0 | Side effects management |
| **React Router** | 6.27.0 | Client-side routing |
| **Material-UI (MUI)** | 6.1.5 | UI Components |
| **Azure Storage Blob** | 12.25.0 | Cloud storage client |

---

## 📋 Main Functionalities

### 🔐 Authentication and Authorization
- Login/Logout with email
- ASP.NET Identity integration
- Role-based access control (Admin, HR, Employee)
- Session monitoring with automatic cleaning
- JWT-like cookie authentication

### 👥 Management of Employees
- Creation of new employees
- Editing of employee data (name, surname, email, phone number)
- Deleting employees
- Assignment of departments and work locations
- Assignment of roles (Admin, HR, Employee)

### 📄 Document Management
- Upload documents to Azure Blob Storage
- Secure SAS tokens for document access
- Download and view documents
- Deleting documents
- Tracking who uploaded the document and when

### 🏢 Management of Departments
- Overview of all departments
- Management (CRUD operations)
- Assignment of employees to departments

### 👤 User Management
- Registration of new users
- Setting passwords
- Profile editing
- Delete user
- Email verification

### 📊 Activity Tracking
- Automatic tracking of login/logout
- Records of access to resources
- Clearing old sessions (by default older than 7 days)

### 📧 Email Notifications
- SendGrid integration
- Sending email notifications upon registration
- Password reset via email

---

## 🔧 Installation and Setup

### Prerequisite
- **.NET 8 SDK** ([Download](https://dotnet.microsoft.com/download/dotnet/8.0))
- **Node.js 18+** ([Download](https://nodejs.org/))
- **PostgreSQL 13+** ([Download](https://www.postgresql.org/download/))
- **Visual Studio Code** or **Visual Studio 2022+**
- **Azure Storage Account** (for documents)
- **SendGrid Account** (for emails) - *Optional*

### Backend Setup

1. **Clone Project:** 
```bash 
git clone <repo-url> 
cd employee-document-management-system 
```

2. **Navigate to the EDM folder:** 
```bash 
cd EmployeeDocumentManagement/EDM 
```

3. **Set connection strings** in `appsettings.Development.json`: 
```json 
{ 
"ConnectionStrings": { 
"Database": "Host=localhost;Database=EmployeeManagementDB;Username=postgres;Password=your_password", 
"EmployeeManagementDB": "Host=localhost;Database=EmployeeManagementDB;Username=postgres;Password=your_password", 
"AccessKey": "DefaultEndpointsProtocol=https;AccountName=your_account;AccountKey=your_key;EndpointSuffix=core.windows.net" 
}, 
"SendGrid": { 
"ApiKey": "your_sendgrid_api_key" 
} 
} 
```

4. **Install dependencies:** 
```bash 
dotnet restore 
```

5. **Apply migrations to the base:** 
```bash 
dotnet ef database update 
```

6. **Start the backend:** 
```bash 
dotnet run 
``` 
The backend will be available at `https://localhost:5001`

### Frontend Setup

1. **Navigate to front-edm folder:** 
```bash 
cd ../../../front-edm 
```

2. **Install dependencies:** 
```bash 
npm install 
```

3. **Start the development server:** 
```bash 
npm run dev 
``` 
The frontend will be available at `http://localhost:5173`

4. **Build for production:** 
```bash 
npm run build 
```

---

## 🔌 API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|------|
| POST | `/login` | Login |
| GET | `/logout` | Exit |
| GET | `/check-auth` | Authentication Check |
| GET | `/secured' | Test endpoint (admin+hr) |

### Employees
| Method | Endpoint | Description |
|--------|----------|------|
| POST | `/employee/create` | Creating an employee |
| GET | `/employees` | Overview of all employees |
| PUT | `/employee/edit/:id' | Editing an employee |
| DELETE | `/employee/delete/:id' | Deleting an employee |

### Documents
| Method | Endpoint | Description |
|--------|----------|------|
| POST | `/document/upload` | Upload documents |
| GET | `/documents` | Review of documents |
| GET | `/document/download/:id' | Download document |
| DELETE | `/document/delete/:id' | Deleting a document |
| GET | `/document/sas-token/:id` | SAS Token Generation |

### Users
| Method | Endpoint | Description |
|--------|----------|------|
| POST | `/register` | Registration |
| PUT | `/user/edit/:id' | Editing |
| POST | `/user/set-password/:id` | Password setting |
| DELETE | `/user/delete/:id' | Delete |

### Departments
| Method | Endpoint | Description |
|--------|----------|------|
| GET | `/departments` | Overview of all departments |

---

## 🔑 Environments and Configuration

### appsettings.json
```json
{ 
"Logging": { 
"LogLevel": { 
"Default": "Information", 
"Microsoft.AspNetCore": "Warning" 
} 
}, 
"AllowedHosts": "*"
}
```

### appsettings.Development.json
```json
{ 
"ConnectionStrings": { 
"Database": "Host=localhost;Database=EmployeeManagementDB;Username=postgres;Password=your_password", 
"EmployeeManagementDB": "Host=localhost;Database=EmployeeManagementDB;Username=postgres;Password=your_password", 
"AccessKey": "Azure_Storage_Connection_String" 
}, 
"SendGrid": { 
"ApiKey": "your_sendgrid_api_key" 
}, 
"Logging": { 
"LogLevel": { 
"Default": "Debug" 
} 
}
}
```

---

## 📊 Database

### Main Tables (Entity Framework + Identity)
- **Users** - Registered users
- **Roles** - Available roles (Admin, HR, Employee)
- **UserRoles** - Mapping users to roles
- **Employees** - Data on employees
- **Departments** - Departments
- **Documents** (Marten) - Documents stored as JSON
- **UserSessions** - Sessions and activities

### Seed Data
The system automatically creates test users and departments at the first startup through the ``DataSeeder'' service.

---

## 🛡️ Security

- ✅ **HTTPS/SSL** - All connections are encrypted
- ✅ **CORS** - Configured only for local frontend (http://localhost:5173)
- ✅ **Role-Based Access Control** - Different permissions per role
- ✅ **Secure Cookies** - HttpOnly, SameSite=None with Secure policy
- ✅ **Azure SAS Tokens** - Temporary tokens for document access (time limits)
- ✅ **Email Verification** - Through SendGrid
- ✅ **Password Hashing** - ASP.NET Identity uses PBKDF2

---

## 📝 Examples of Use

### 1. Registration and Login
```bash
# Registration
curl -X POST http://localhost:5001/register \ 
-H "Content-Type: application/json" \ 
-d '{"email":"user@example.com","password":"Password123!","firstName":"John","lastName":"Doe"}'

# Login
curl -X POST http://localhost:5001/login \ 
-H "Content-Type: application/json" \ 
-d '{"email":"user@example.com","password":"Password123!"}'
```

### 2. Document Upload
```bash
curl -X POST http://localhost:5001/document/upload \ 
-H "Content-Type: application/json" \ 
-d '{ 
"uploadedBy":"user@example.com", 
"blobUri":"https://storage.blob.core.windows.net/container/file.pdf" 
}'
```

### 3. Overview of Employees
```bash
curl http://localhost:5001/employees \ 
-H "Authorization: Bearer YOUR_TOKEN"
```

---

## 📦 Project structure

```
employee-document-management-system/
├── README.md
├── EmployeeDocumentManagement/
│ ├── EDM.sln
│ └── EDM/
│ ├── Program.cs # Main configuration
│ ├── appsettings.json # Configuration
│ ├── EDM.csproj
│ ├── Features/ # Business logic
│ ├── Infrastructure/ # DB and services
│ ├── Extensions/ # Helper extensions
│ └── Migrations/ # EF Core migrations
└── front-edm/ # React application 
├── package.json 
├── heart/ 
│ ├── app/ 
│ ├── features/ 
│ ├── utils/ 
│ └── main.tsx 
└── vite.config.ts
```

---

## 🔄 Development Workflow

### 1. Branch Strategy
```bash
git checkout -b feature/new-feature
git commit -m "feat: add new functionality"
git push origin feature/new-functionality
```

### 2. Code Style
- **Backend**: C# - Follows Microsoft Code Style
- **Frontend**: TypeScript/React - Prettier + ESLint

### 3. Local Development
```bash
# Terminal 1: Backend
cd EDM && dotnet run

# Terminal 2: Frontend
cd front-edm && npm run dev
```

---