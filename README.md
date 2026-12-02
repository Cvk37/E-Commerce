# E-Commerce – Mock Store

A full-stack mock e-commerce application built with **React** and **Spring Boot**. It features a React storefront backed by a Spring Boot REST API, with JWT-based authentication and product management.

**Status:** Work in Progress 🚧

Browsing, deals, cart management, user registration, login, and profile functionality are implemented. Checkout, order management, and Google sign-in are still in development.

---

## Features

### Implemented

- **Product Browsing** – Browse products by category.
- **Product Details** – View individual product details with an image gallery.
- **Deals & Discounts** – Time-limited deals with discount percentages.
- **Deal Expiration** – Scheduled background job automatically removes expired deals.
- **Shopping Cart** – Add products, update quantities, and calculate deal-aware totals.
- **User Registration** – Register accounts with client-side validation and password strength rules.
- **JWT Authentication** – Secure login using JSON Web Tokens.
- **Protected Routes** – Profile page accessible only to authenticated users.
- **Password Encryption** – Passwords are encoded before being stored in the database.

### In Progress

- [ ] **Google Sign-In** – Frontend integration is ready; backend authentication endpoint is pending.
- [ ] **Checkout & Orders** – Implement checkout functionality and order history.
- [ ] **Persistent Cart** – Cart currently uses React state and is cleared when the page is refreshed.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, React Router 6, Axios, Material UI, React-Bootstrap |
| Authentication (Frontend) | jwt-decode, @react-oauth/google |
| Notifications | react-toastify |
| Backend | Java, Spring Boot, Spring Security |
| Authentication (Backend) | JWT (jjwt), Spring Security |
| Data Access | Spring Data JPA, Hibernate |
| Database | MySQL / PostgreSQL *(update based on your configuration)* |
| Build Tool | Maven |
| Other | Lombok, JavaScript, TypeScript |

---

## Project Structure

```text
E-Commerce/
│
├── frontend/                         # React application
│   └── src/
│       ├── components/
│       │   ├── Nav
│       │   ├── HomePage
│       │   ├── products
│       │   ├── productListing
│       │   ├── cart
│       │   ├── Login
│       │   ├── Register
│       │   ├── UserProfile
│       │   ├── DealList
│       │   └── searchBar
│       │
│       ├── context/
│       │   ├── CartContext
│       │   ├── DealsContext
│       │   └── AuthenticationContext
│       │
│       ├── utils/
│       │   └── authUtils
│       │
│       └── css/
│
├── products/                          # Spring Boot application
│   └── src/main/java/com/vk/products/
│       ├── controller/                # REST API controllers
│       ├── service/                   # Business logic
│       ├── repository/                # Spring Data JPA repositories
│       ├── entity/                    # Database entities
│       │   ├── Product
│       │   ├── Category
│       │   ├── Image
│       │   ├── Deal
│       │   └── User
│       │
│       ├── security/                  # Security configuration
│       │   └── SecurityConfig
│       │
│       ├── filters/                   # JWT authentication and CORS filters
│       ├── jwt/                       # JWT creation and validation
│       └── other/
│           └── ExpiredDealCleaner     # Scheduled deal cleanup
│
└── images/                            # Sample product images
```

---

## API Endpoints

The backend exposes the following REST API endpoints.

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| GET | `/categories` | Public | Retrieve all product categories |
| GET | `/categories/{categoryId}` | Public | Retrieve products belonging to a category |
| GET | `/products/{productName}` | Public | Retrieve product details |
| GET | `/product/{productName}` | Public | Retrieve images for a product |
| GET | `/deals` | Public | Retrieve currently active deals |
| POST | `/deals/create` | Under refinement | Create a new deal |
| POST | `/register` | Public | Register a new user |
| POST | `/login` | Public | Authenticate a user and return a JWT |
| GET | `/profile` | JWT Required | Retrieve the authenticated user's profile |
| GET | `/user/{username}` | JWT Required | Retrieve user information |

**Note:** Authorization rules for `/deals/create` and `/user/{username}` are being tightened as part of the security roadmap.

---

## Data Model

The application currently uses the following database tables:

- `categories`
- `products`
- `product_images`
- `deals`
- `users`

### Entity Relationships

- A **Category** can contain multiple products.
- A **Product** belongs to one category.
- A **Product** can have multiple images.
- A **Deal** references a product and contains a discount percentage and expiration time.
- A **User** stores registered account information, including an encoded password.

---

## Running Locally

### Prerequisites

Make sure the following tools are installed:

- Java *(specify your project version)*
- Maven *(or use the included Maven wrapper)*
- Node.js 18+
- npm
- A running database instance (MySQL or PostgreSQL, depending on your configuration)

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd E-Commerce
```

### 2. Backend Setup

Create an `application.properties` file inside:

```text
products/src/main/resources/application.properties
```

Configure your database connection and JPA settings:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce
spring.datasource.username=your_username
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

*Adjust the datasource URL and driver configuration if you use PostgreSQL instead.*

Configure the JWT secret (Base64-encoded, at least 256 bits) and token expiration in the JWT configuration class. Keep all credentials and secrets out of version control.

Start the Spring Boot application:

```bash
cd products
./mvnw spring-boot:run
```

On Windows, use:

```bash
mvnw.cmd spring-boot:run
```

The backend API will be available at:

```text
http://localhost:8080
```

### 3. Frontend Setup

Open a separate terminal:

```bash
cd frontend
npm install
npm start
```

The React application will be available at:

```text
http://localhost:3000
```

The frontend expects the backend API to be running at:

```text
http://localhost:8080
```

---

## Roadmap

- [ ] Commit `pom.xml` and provide example configuration files so the project builds from a fresh clone.
- [ ] Move sensitive credentials and API URLs into environment variables.
- [ ] Implement the Google Sign-In endpoint in the backend.
- [ ] Restrict deal creation to authorized users.
- [ ] Return a DTO from user lookup endpoints instead of exposing the full entity.
- [ ] Implement checkout functionality.
- [ ] Implement order creation and order history.
- [ ] Persist shopping cart data across sessions.
- [ ] Add backend tests using JUnit.
- [ ] Add frontend tests using Jest and React Testing Library.
- [ ] Add a database seed script.
- [ ] Set up CI using GitHub Actions.
- [ ] Deploy the frontend using AWS S3 and CloudFront.
- [ ] Deploy the backend to a managed hosting platform.

---

## Security Considerations

- Passwords are encoded before being stored in the database.
- Authentication is handled using stateless JWT tokens.
- Protected endpoints require valid JWT authentication.
- Database credentials and JWT secrets are kept out of version control.
- Authorization rules for sensitive endpoints are being improved.

---

## Future Improvements

The next development phase will focus on completing the purchase workflow, improving authentication, adding automated tests, and preparing the application for deployment.

The long-term goal is to turn this mock store into a more complete e-commerce application with persistent user data and order management.
