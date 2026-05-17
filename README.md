# 🍽️ RestaurantApp

A full-stack restaurant management application built with **ASP.NET Core MVC**. Customers can browse the menu, add items to their cart, and place orders. Administrators have a dedicated panel to manage products, categories, and view detailed sales reports.

---

## 📸 Features

### 👤 Customer Side
- 🔐 **Authentication** — Registration, login, and logout via ASP.NET Core Identity
- 🛒 **Shopping Cart** — Session-based cart for adding/removing menu items
- 📦 **Order Placement** — Place orders that are recorded as sales with detailed line items
- 🍕 **Menu Browsing** — View available products filtered by category
- 📋 **Order History** — View past orders by date

### 🛠️ Admin Panel (`/Admin`)
- 📦 **Product Management** — Create, update (availability), and delete menu products (with image upload)
- 🏷️ **Category Management** — Organize products under categories
- 📊 **Sales Reports** — View daily, weekly, and monthly sales with Excel export support
- 🔒 **Role-Based Access** — Admin area is restricted to users with the `Admin` role

---

## 🏗️ Architecture

The project follows **N-Tier / Layered Architecture** principles and consists of the following projects:

```
RestaurantApp/
├── RestaurantApp.Common       # Entities and shared models
├── RestaurantApp.Data         # DbContext, EF Core Migrations
├── RestaurantApp.Services     # Repository pattern & service interfaces/implementations
├── RestaurantApp.Web          # ASP.NET Core MVC UI (Controllers, Views, Areas)
└── RestaurantApp.slnx         # Solution file
```

### Layer Details

| Layer | Responsibility |
|---|---|
| **Common** | `Product`, `Category`, `Sale`, `SaleProducts`, `ApplicationUser` entities; `SeedData` for initial data |
| **Data** | `ApplicationDbContext` (Identity-based), Fluent API configurations, EF Core Migrations |
| **Services** | Repository interfaces (`IProductRepository`, `ICategoryRepository`, `ISaleRepository`) and their concrete implementations |
| **Web** | MVC Controllers, Razor Views, static files, `Areas/Admin` for the admin panel, ViewModels |

---

## 🛠️ Technologies Used

| Technology | Version / Details |
|---|---|
| **.NET** | 8.0 |
| **ASP.NET Core MVC** | .NET 8 |
| **Entity Framework Core** | 8.0 (Code-First, Migrations) |
| **ASP.NET Core Identity** | Role-based user management & authentication |
| **SQL Server** | Database (LocalDB / SQL Server) |
| **EPPlus** | Excel report generation (NonCommercial license) |
| **Bootstrap** | Frontend UI framework |
| **Bootstrap Icons** | Icon set |
| **Razor Views** | Server-side HTML rendering |
| **ASP.NET Core Session** | Session-based shopping cart |

---

## 🤖 AI-Assisted Development

**AI tools were used to assist with the frontend (UI) development** of this project. The creation of Razor Views, CSS design, and the admin dashboard UI were accelerated through AI-assisted code generation, **significantly speeding up the development process**.

> The backend architecture, database design, repository pattern, service layer, and business logic were entirely designed and coded by the developer.

---

## ⚙️ Setup & Running

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) (LocalDB or full version)
- Visual Studio 2022+ or VS Code

### Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/GorkemKutbay/RestaurantApp.git
   cd RestaurantApp
   ```

2. **Configure the connection string:**

   Edit `RestaurantApp.Web/appsettings.json` to match your environment:
   ```json
   "ConnectionStrings": {
     "Default": "Server=.;Database=RestaurantApp;Trusted_Connection=True;TrustServerCertificate=Yes;"
   }
   ```

3. **Apply migrations and create the database:**
   ```bash
   dotnet ef database update --project RestaurantApp.Data --startup-project RestaurantApp.Web
   ```

4. **Run the application:**
   ```bash
   dotnet run --project RestaurantApp.Web
   ```

5. Navigate to `https://localhost:5001` or `http://localhost:5000` in your browser.

> **Note:** On first run, `SeedData` automatically creates the default **Admin** and **User** roles and an initial admin account. Check `RestaurantApp.Common/Models/SeedData.cs` for the default credentials.

---

## 📁 Project Structure (Detailed)

```
RestaurantApp.Common/
└── Models/
    ├── ApplicationUser.cs      # Identity-based user entity
    ├── Category.cs             # Category entity
    ├── Product.cs              # Menu item entity (Name, Price, ImageUrl, IsAvailable)
    ├── Sale.cs                 # Order/sale header entity
    ├── SaleProducts.cs         # Order line items (composite key: SaleId + ProductId)
    └── SeedData.cs             # Seed roles & admin user on startup

RestaurantApp.Data/
├── ApplicationDbContext.cs     # EF Core DbContext (IdentityDbContext<ApplicationUser>)
└── Migrations/                 # EF Core migration files

RestaurantApp.Services/
├── Interfaces/
│   ├── IProductRepository.cs   # Product CRUD interface
│   ├── ICategoryRepository.cs  # Category CRUD interface
│   └── ISaleRepository.cs      # Sales query interface (daily/weekly/monthly)
└── Repositories/
    ├── ProductRepository.cs    # Product repository implementation
    ├── CategoryRepository.cs   # Category repository implementation
    └── SaleRepository.cs       # Sale repository implementation

RestaurantApp.Web/
├── Areas/Admin/
│   ├── Controllers/
│   │   ├── AdminController.cs  # Product & category management (CRUD)
│   │   └── ReportController.cs # Sales reports + Excel export
│   └── Views/
│       ├── Admin/
│       │   ├── Index.cshtml        # Admin dashboard (product listing)
│       │   ├── CreateProduct.cshtml # Add new product form
│       │   └── DeleteProduct.cshtml # Delete confirmation
│       └── Report/
│           └── Report.cshtml       # Sales report view
├── Controllers/
│   ├── HomeController.cs       # Menu listing, cart, order placement
│   └── AccountController.cs   # Register, login, logout
├── Views/
│   ├── Home/                   # Customer-facing menu & cart views
│   ├── Account/                # Login & register pages
│   └── Shared/                 # Layouts & partial views
├── Models/                     # ViewModels
│   ├── HomeViewModel.cs
│   ├── LoginViewModel.cs
│   ├── RegisterViewModel.cs
│   ├── ReportViewModel.cs
│   ├── EditOrderModel.cs
│   └── EditOrderProductModel.cs
└── wwwroot/                    # Static files (CSS, JS, images)
```

---

## 📊 Database Relationships

```mermaid
erDiagram
    ApplicationUser ||--o{ SaleProducts : "places"
    Sale ||--o{ SaleProducts : "contains"
    Product ||--o{ SaleProducts : "included in"
    Category ||--o{ Product : "has many"

    ApplicationUser {
        string Id PK
        string UserName
        string Email
        string PasswordHash
    }

    Category {
        int Id PK
        string Name
    }

    Product {
        int Id PK
        string Name
        decimal Price
        string Description
        string ImageUrl
        bool IsAvailable
        int CategoryId FK
    }

    Sale {
        int Id PK
        datetime SaleDate
        decimal TotalPrice
    }

    SaleProducts {
        int SaleId FK
        int ProductId FK
        string UserId FK
        int Quantity
        decimal ProductPrice
        decimal ProductTotalPrice
    }
```

---

## 🔒 Security

- User passwords are hashed and stored securely by **ASP.NET Core Identity**
- Admin area is protected with the **`[Authorize(Roles = "Admin")]`** attribute
- Role-based authorization policies (`RequireAdminRole`, `RequireUserRole`) are defined at the application level
- Cookie-based authentication with `HttpOnly` and `IsEssential` flags
- CSRF protection (AntiForgeryToken) is active on all form submissions
- Session management for shopping cart with a 30-minute idle timeout

---

## 📝 License

This project was created for educational and personal development purposes.

---

## 📬 Contact

Feel free to open an issue on GitHub for questions or suggestions.
