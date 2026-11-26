# Renting_Property

## Property Reservation Desktop Application (V2)

<sub>Under Development | Started: February 2, 2025</sub>

A property rental management system designed to simplify property management, streamline reservations, process payments securely, and provide financial transparency through a centralized platform.

## Problems Solved

The system addresses common challenges in traditional property rental operations through the following solutions:

| Problem | Solution |
|---|---|
| Manual Account Management | Provides secure user registration, authentication, and account management. |
| Inefficient Property Management | Centralizes property listings, allowing owners to create, update, and manage their properties. |
| Complicated Reservation Processes | Simplifies property reservations and cancellations according to defined policies. |
| Limited Pricing Flexibility | Enables property owners to create and manage discounts to improve occupancy and increase revenue. |
| Difficulty Finding Suitable Properties | Provides advanced search and filtering based on location, availability, and price range. |
| Unreliable Payment Processing | Integrates Stripe for secure and reliable payment processing. |
| Unauthorized System Access | Implements Role-Based Access Control (RBAC) to enforce permissions for Admins, Property Owners, and Users. |
| Lack of Financial Transparency | Provides payment history for users and financial reports for property owners. |
| Poor System Maintainability | Uses layered architecture and RESTful APIs to improve maintainability, extensibility, and scalability. |

## Overall Objective

The system aims to transform traditional property rental operations into a centralized digital platform that simplifies property management, streamlines reservations, facilitates payment processing, and provides financial transparency while maintaining security and maintainability.

## Application Features

- **User Account Management:** Allows users to securely register, authenticate, update, and delete their accounts.
- **Property Management:** Enables users to browse detailed property listings, while property owners can create, update, and remove their properties.
- **Booking & Cancellation:** Provides a reservation process that allows users to book properties for specific durations and cancel bookings according to defined policies.
- **Discount Management:** Empowers property owners to create, update, and cancel discounts to support flexible pricing strategies and increase occupancy.
- **Advanced Property Search:** Helps users find suitable properties using filters such as location, availability, and price range.
- **Secure Payment Integration:** Integrates the Stripe API to handle booking payments securely and reliably.
- **Role-Based Access Control (RBAC):** Defines permissions for different user roles (Admin, Property Owner, and User).
- **Financial Tracking & Reporting:** Allows users to view payment history, while property owners can monitor income summaries and transaction details.

## Architecture

The system follows a RESTful API architecture, separating the presentation layer, business logic, and data access layer.

This separation of concerns improves maintainability, supports future extensibility, and provides a structured foundation for application development.

## Technologies & Tools

| Category | Technology / Package | Version |
|---|---|---|
| Language | C# | 8.0.0 |
| Backend | .NET | 8.0 |
| Backend | RESTful API | — |
| DB      | Microsoft SQL server | - |
| Frontend | Windows Forms (WinForms) | — |
| Package | FileSignatures | 5.1.1 |
| Package | Stripe.net | 47.3.0 |
| Package | Swashbuckle.AspNetCore | 6.6.2 |
| Package | System.IdentityModel.Tokens.Jwt | 8.14.0 |
| Package | DotNetEnv | 3.1.1 |
| Package | Microsoft.Extensions.Configuration.Binder | 9.0.7 |
| Package | Newtonsoft.Json | 13.0.3 |
| Package | System.Net.Http | 4.3.4 |     





![image](https://github.com/AhmedSA19980/Renting_Property/blob/main/docs/main.png)
![image](https://github.com/AhmedSA19980/Renting_Property/blob/main/docs/Screenshot%20(340).png)

to explore more visit [docs](https://github.com/AhmedSA19980/Renting_Property/tree/main/docs)


## How to Run the Application

Follow these steps to configure and run the Property Rental Management System locally.

### 1. Clone the Repository

Clone the project to your local machine:

```bash
git clone https://github.com/AhmedSA19980/Renting_Property.git
```

Open the solution using Visual Studio.

### 2. Install and Configure SQL Server

Make sure you have **Microsoft SQL Server** installed and running on your machine.

1. Open the [PR_DataAccessLayer](https://github.com/AhmedSA19980/Renting_Property/tree/main/PR_DataAccessLayer) project.
2. Navigate to the `DataSettings` class and set ur connection value Address.

3. Locate the environment variable argument used for the SQL Server connection string.
4. Configure the environment variable with your SQL Server connection string.
5.
```bash
  static string  connectionString = Environment.GetEnvironmentVariable("databaseConnectionString");
```
Make sure your database connection is configured correctly before proceeding.

### 3. Configure the Web API

Navigate to the Property API project and open its `appsettings.json` file.

Update the configuration with your environment-specific values:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "Jwt": {
    "Key": "YOUR_SECRET_JWT_KEY",
    "Issuer": "https://localhost:7042/api",
    "Audience": "https://localhost:7042/api/Data/data",
    "AccessTokenExpirationMinutes": 15,
    "RefreshTokenExpirationDays": 7
  },
  "Stripe": {
    "SecretKey": "YOUR_STRIPE_SECRET_KEY",
    "PublishableKey": "YOUR_STRIPE_PUBLISHABLE_KEY",
    "WebhookSecret": "YOUR_STRIPE_WEBHOOK_SECRET"
  }
}
```

**Configuration notes:**

- **ConnectionStrings:** Set your SQL Server connection string.
- **Jwt:Key:** Generate a strong, secure signing key. Never use the example value in production.
- **Jwt:Issuer & Audience:** Ensure these values match the JWT validation settings in your API.
- **Stripe:** Configure your Stripe API credentials. You can obtain them from your [Stripe Dashboard](https://dashboard.stripe.com/apikeys).
- **Blob Storage:** If the application uses the Blob Storage API, configure its required settings in the corresponding `appsettings.json` file as well.

**Important:** Do not commit your actual connection strings, JWT signing keys, or Stripe credentials to GitHub. Use environment variables or user secrets for sensitive configuration.

### 4. Run the Backend API

1. Open the Property API project in Visual Studio.
2. Set it as the startup project.
3. Make sure the configured connection string is valid.
4. Run the API using Visual Studio or the following command:

```bash
dotnet run
```

Wait until the API starts successfully.

By default, the API Swagger interface is available at:

```text
https://localhost:7042/swagger
```

If your API uses a different port, update the URL accordingly.

### 5. Run the Windows Forms Application

1. Open the `PropertyRenting` project.
2. Set it as the startup project.
3. Ensure the API base URL configured in the WinForms application matches the running API address.
4. Run the application.

### 6. Verify the Application

Once both projects are running:

- The Web API should be accessible through Swagger.
- The WinForms application should successfully communicate with the API.
- Database operations should work correctly.
- Authentication and payment functionality should work with valid JWT and Stripe configurations.

**You are now ready to use the Property Rental Management System!**