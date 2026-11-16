# ABC Retailer Cloud Application

A cloud-native retail web application built on **Microsoft Azure**. Customers browse products, add them to a cart and check out; administrators manage products, customers and orders. The **ASP.NET Core MVC** frontend runs on **Azure App Service** and talks to a **serverless Azure Functions API**, which stores data across **Azure Table Storage, Blob Storage, Queue Storage and Azure Files**. User accounts and shopping carts are kept in **Azure SQL Database**.

> Built by **Moegammad Yaaseen Alexander** for Cloud Development B (BCIS, Emeris). Final result: **83% (Distinction)**.

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Azure Services Used](#azure-services-used)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Azure Functions](#azure-functions)
- [How an Order Flows Through the System](#how-an-order-flows-through-the-system)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Features

### Customers
- Register an account and sign in (a matching customer profile is created in Table Storage automatically).
- Browse the product catalogue with images, prices and stock levels.
- Add products to a **persistent shopping cart** (stored in Azure SQL, so it survives sign-out), update quantities and remove items.
- Check out the cart, which places an order for each item and reduces stock.
- View their own order history on a **My Orders** page.
- Upload **proof of payment** documents.

### Administrators
- **Admin dashboard** with an overview of the store.
- Create, edit and delete **products**, including uploading product images.
- Manage **customers**.
- Manage **orders** and update their status (`Submitted`, `Processing`, `Completed`, `Cancelled`).

### Security
- **Cookie authentication** with `Admin` and `Customer` roles enforced through `[Authorize(Roles = ...)]` on controllers and actions.
- Auth cookie is `HttpOnly`, `Secure` and `SameSite=Strict`, with a 60-minute sliding expiry; session cookie has a 30-minute idle timeout.
- HTTPS redirection and HSTS in production.

---

## Architecture

```mermaid
flowchart LR
    U[Browser] --> MVC["ABCRetailers<br/>ASP.NET Core MVC<br/>(Azure App Service)"]
    MVC -- "Users, Cart" --> SQL[(Azure SQL Database)]
    MVC -- "HTTP / JSON<br/>typed API client" --> FN["ABCRetailers.Functions<br/>Azure Functions (isolated worker)"]
    FN --> T[(Table Storage<br/>Customer, Product, Order)]
    FN --> B[(Blob Storage<br/>product-images, payment-proofs)]
    FN --> F[(Azure Files<br/>contracts/payments)]
    FN --> Q[[Queue Storage<br/>order-notifications, stock-updates]]
    Q -- "Queue triggers" --> FN
    B -- "Blob trigger" --> FN
```

The MVC app never talks to Azure Storage directly. All product, customer, order and upload operations go through the Functions API using a typed client (`IFunctionsApi` / `FunctionsApiClient`). Storage logic sits in one serverless backend that scales on its own.

---

## Azure Services Used

| Service | What it stores or does |
|---|---|
| **Azure App Service** | Hosts the MVC web application |
| **Azure Functions** (isolated worker, v4) | Serverless REST API plus event-driven triggers |
| **Azure Table Storage** | `Customer`, `Product` and `Order` entities (NoSQL) |
| **Azure Blob Storage** | `product-images` (product photos) and `payment-proofs` (uploaded documents) |
| **Azure Queue Storage** | `order-notifications` and `stock-updates` messages, published on every new order |
| **Azure Files** | `contracts` file share, `payments` folder: a second copy of each proof-of-payment upload |
| **Azure SQL Database** | `Users` (accounts and roles) and `Cart` (persistent shopping carts) |

---

## Tech Stack

| Area | Technology |
|---|---|
| Language | C# |
| Frontend | ASP.NET Core MVC (.NET 9), Razor Views, Bootstrap |
| Serverless API | Azure Functions v4, .NET 8 isolated worker, HTTP / Queue / Blob triggers |
| Storage SDKs | `Azure.Data.Tables`, `Azure.Storage.Blobs`, `Azure.Storage.Queues`, `Azure.Storage.Files.Shares` |
| Relational data | Azure SQL Database, Entity Framework Core 9 |
| Auth | ASP.NET Core cookie authentication, role-based authorisation |
| Deployment | Azure App Service (Web Deploy), Azure Functions (Zip Deploy) |

---

## Project Structure

```
ABC-Retailer-Cloud-Application/
├── ABCRetailers/                    # MVC web app (Azure App Service)
│   ├── Controllers/                 # Home, Login, Product, Customer, Order, Cart, Upload
│   ├── Data/AuthDbContext.cs        # EF Core context for Users and Cart (Azure SQL)
│   ├── Models/                      # Domain models and view models
│   ├── Services/                    # IFunctionsApi + FunctionsApiClient (typed HTTP client)
│   ├── Views/                       # Razor views (admin and customer dashboards, cart, orders…)
│   └── ABCRetailers.sln
└── ABCRetailers.Functions/          # Serverless API (Azure Functions)
    ├── Entities/TableEntities.cs    # Table Storage entities
    ├── Functions/                   # Customers, Products, Orders, Uploads, Queue and Blob functions
    ├── Helpers/                     # JSON responses, mapping, multipart form parsing
    ├── Models/ApiModels.cs          # API request and response models
    └── host.json
```

---

## Azure Functions

### HTTP-triggered API (base path `/api`)

| Function | Method | Route | Description |
|---|---|---|---|
| `Products_List` | GET | `/api/products` | List products |
| `Products_Get` | GET | `/api/products/{id}` | Get one product |
| `Products_Create` | POST | `/api/products` | Create a product (multipart form; image saved to Blob Storage) |
| `Products_Update` | PUT | `/api/products/{id}` | Update a product |
| `Products_Delete` | DELETE | `/api/products/{id}` | Delete a product |
| `Customers_List` | GET | `/api/customers` | List customers |
| `Customers_Get` | GET | `/api/customers/{id}` | Get one customer |
| `Customers_Create` | POST | `/api/customers` | Create a customer |
| `Customers_Update` | PUT | `/api/customers/{id}` | Update a customer |
| `Customers_Delete` | DELETE | `/api/customers/{id}` | Delete a customer |
| `Orders_List` | GET | `/api/orders` | List all orders |
| `Orders_ByCustomer` | GET | `/api/orders/by-customer/{customerId}` | List one customer's orders |
| `Orders_Get` | GET | `/api/orders/{id}` | Get one order |
| `Orders_Create` | POST | `/api/orders` | Place an order (validates stock, reduces stock, sends queue messages) |
| `Orders_UpdateStatus` | PATCH / PUT / POST | `/api/orders/{id}/status` | Update an order's status |
| `Orders_Delete` | DELETE | `/api/orders/{id}` | Delete an order |
| `Uploads_ProofOfPayment` | POST | `/api/uploads/proof-of-payment` | Save a proof of payment to Blob Storage **and** Azure Files |

### Event-driven functions

| Function | Trigger | Description |
|---|---|---|
| `OrderNotifications_Processor` | Queue: `order-notifications` | Processes each `OrderCreated` message (customer, product, quantity, total) |
| `StockUpdates_Processor` | Queue: `stock-updates` | Processes each `StockUpdated` message (previous and new stock level) |
| `OnProductImageUploaded` | Blob: `product-images/{name}` | Runs whenever a product image is uploaded |

---

## How an Order Flows Through the System

1. A signed-in customer adds products to their cart. Cart rows are saved in **Azure SQL** against their username.
2. On **Checkout**, the MVC app finds the customer's record in Table Storage, then calls `POST /api/orders` once for each cart item.
3. `Orders_Create` checks that the product and customer exist and that there is **enough stock**, and rejects the order if there isn't.
4. The order is saved to the `Order` table with a snapshot of the unit price, and the product's stock is reduced.
5. Two messages are published: `OrderCreated` to **`order-notifications`** and `StockUpdated` to **`stock-updates`**.
6. The queue-triggered functions pick up both messages and process them in the background.
7. The cart is cleared and the customer sees an order confirmation. Admins can then move the order through `Processing` → `Completed`.

---

## Getting Started

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download) (MVC app) and [.NET 8 SDK](https://dotnet.microsoft.com/download) (Functions)
- [Azure Functions Core Tools v4](https://learn.microsoft.com/azure/azure-functions/functions-run-local)
- [Azurite](https://learn.microsoft.com/azure/storage/common/storage-use-azurite) (local Azure Storage emulator) **or** a real Azure Storage account
- SQL Server (LocalDB, Docker or Azure SQL) for the `Users` and `Cart` tables
- Visual Studio 2022 with the **Azure development** workload (optional, but makes running both projects easy)

### 1. Clone the repository

```bash
git clone https://github.com/Moe-Alex/ABC-Retailer-Cloud-Application.git
cd ABC-Retailer-Cloud-Application
```

### 2. Create the SQL tables

The `Users` and `Cart` tables map to existing tables, so create them first:

```sql
CREATE TABLE Users (
    Id           INT IDENTITY(1,1) PRIMARY KEY,
    Username     NVARCHAR(100) NOT NULL UNIQUE,
    PasswordHash NVARCHAR(256) NOT NULL,
    Role         NVARCHAR(20)  NOT NULL DEFAULT 'Customer'
);

CREATE TABLE Cart (
    Id               INT IDENTITY(1,1) PRIMARY KEY,
    CustomerUsername NVARCHAR(100) NOT NULL,
    ProductId        NVARCHAR(100) NOT NULL,
    Quantity         INT           NOT NULL
);
```

### 3. Run the Functions API

Start Azurite, then create `ABCRetailers.Functions/local.settings.json` (already git-ignored):

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated",
    "STORAGE_CONNECTION": "UseDevelopmentStorage=true",
    "TABLE_CUSTOMER": "Customer",
    "TABLE_PRODUCT": "Product",
    "TABLE_ORDER": "Order",
    "BLOB_PRODUCT_IMAGES": "product-images",
    "BLOB_PAYMENT_PROOFS": "payment-proofs",
    "QUEUE_ORDER_NOTIFICATIONS": "order-notifications",
    "QUEUE_STOCK_UPDATES": "stock-updates",
    "FILESHARE_CONTRACTS": "contracts",
    "FILESHARE_DIR_PAYMENTS": "payments"
  }
}
```

```bash
cd ABCRetailers.Functions
func start --port 7104
```

Tables, containers, queues and the file share are created automatically the first time they are used.

> Azurite does not emulate Azure Files. To test proof-of-payment uploads locally, set `STORAGE_CONNECTION` to a real Azure Storage account connection string.

### 4. Run the MVC app

Set the configuration with user secrets (see [Configuration](#configuration)), then:

```bash
cd ABCRetailers
dotnet run --launch-profile https
```

Open **https://localhost:7135**, register an account, and sign in.

---

## Configuration

Keep connection strings out of source control. Use **user secrets** locally and **App Service / Function App application settings** in Azure.

### MVC app (`ABCRetailers`)

| Key | Description |
|---|---|
| `ConnectionStrings:AuthDatabase` | SQL Server / Azure SQL connection string for the `Users` and `Cart` tables |
| `FunctionApi:BaseUrl` | Base URL of the Functions app, e.g. `http://localhost:7104` locally or `https://<your-function-app>.azurewebsites.net` in Azure (the app adds `/api/` automatically) |

```bash
cd ABCRetailers
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:AuthDatabase" "Server=(localdb)\\MSSQLLocalDB;Database=ABCRetailersAuth;Trusted_Connection=True;TrustServerCertificate=True"
dotnet user-secrets set "FunctionApi:BaseUrl" "http://localhost:7104"
```

### Functions app (`ABCRetailers.Functions`)

| Setting | Default | Description |
|---|---|---|
| `STORAGE_CONNECTION` | — | Azure Storage connection string (required) |
| `TABLE_CUSTOMER` / `TABLE_PRODUCT` / `TABLE_ORDER` | `Customer` / `Product` / `Order` | Table names |
| `BLOB_PRODUCT_IMAGES` | `product-images` | Container for product images |
| `BLOB_PAYMENT_PROOFS` | `payment-proofs` | Container for proof-of-payment uploads |
| `QUEUE_ORDER_NOTIFICATIONS` | `order-notifications` | Queue for new-order messages |
| `QUEUE_STOCK_UPDATES` | `stock-updates` | Queue for stock-change messages |
| `FILESHARE_CONTRACTS` / `FILESHARE_DIR_PAYMENTS` | `contracts` / `payments` | Azure Files share and folder for payment documents |

---

## Deployment

Both projects were deployed to Azure in the **South Africa North** region:

1. **Storage account:** create one storage account. The tables, containers, queues and file share are created by the Functions on first use.
2. **Function App:** publish `ABCRetailers.Functions` (Zip Deploy from Visual Studio, or `func azure functionapp publish <app-name>`), then add the settings above under **Configuration → Application settings**.
3. **Azure SQL Database:** create the server and database, run the SQL script above, and allow access from Azure services.
4. **App Service:** publish `ABCRetailers` (Web Deploy), then set `ConnectionStrings:AuthDatabase` and `FunctionApi:BaseUrl` in the App Service configuration.

Live app: (Link)

---

## Future Improvements

- Hash passwords with ASP.NET Core Identity's password hasher (or PBKDF2/bcrypt) instead of storing them as entered.
- Only allow the `Customer` role on public registration, and create admin accounts separately.
- Protect the Function endpoints with function keys or Microsoft Entra ID instead of anonymous access.
- Use ETag concurrency checks when reducing stock, so two orders can't oversell the same product.
- Extend the queue processors to send order confirmation emails and feed a reporting database.
- Add unit tests for the Functions and a GitHub Actions pipeline that builds and deploys both projects.

---

## Author

**Moegammad Yaaseen Alexander**
BCIS in Application Development, Emeris (formerly IIE MSA)
[LinkedIn](http://www.linkedin.com/in/moegammad-yaaseen-alexander) · [GitHub](https://github.com/Moe-Alex)
