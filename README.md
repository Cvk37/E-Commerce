E-Commerce (Mock Store)

A full-stack mock e-commerce application: a React storefront backed by a Spring Boot REST API with JWT authentication.

Status: work in progress. Browsing, deals, cart, registration, login, and profile work. Checkout/orders and Google sign-in are not finished yet (see Roadmap).

Features

Working

Browse products by category, with a product detail page and image gallery
Time-limited deals with discount percentages; a scheduled job removes expired deals
Shopping cart with quantity changes and deal-aware totals
User registration with client-side validation (password strength rules)
Login with JWT; protected profile page
Passwords are encoded before being stored

In progress

Google sign-in (frontend is wired up; the backend endpoint is not implemented yet)
Checkout and order history
Persistent cart (currently held in React state and cleared on refresh)
Tech Stack
Layer	Technologies
Frontend	React 18, React Router 6, Axios, Material UI, React-Bootstrap, react-toastify, jwt-decode, @react-oauth/google (Create React App; JavaScript with some TypeScript)
Backend	Java, Spring Boot, Spring Security (stateless JWT via jjwt), Spring Data JPA, Lombok, Maven wrapper
Database	[fill in: e.g. MySQL / PostgreSQL]
Project Structure
E-Commerce/
├── frontend/                  # React app
│   └── src/
│       ├── components/        # Nav, HomePage, products, productListing, cart, Login, Register, UserProfile, DealList, searchBar
│       ├── context/           # CartContext, DealsContext, AuthenticationContext
│       ├── utils/             # authUtils
│       └── css/
├── products/                  # Spring Boot API
│   └── src/main/java/com/vk/products/
│       ├── controller/        # REST endpoints
│       ├── service/           # business logic
│       ├── repository/        # Spring Data JPA repositories
│       ├── entity/            # Product, Category, Image, Deal, User
│       ├── security/          # SecurityConfig
│       ├── filters/           # JWT authentication/authorization, CORS
│       ├── jwt/               # token creation and validation
│       └── other/             # ExpiredDealCleaner (scheduled job)
└── images/                    # sample product images
API Endpoints
Method	Path	Auth	Description
GET	/categories	Public	List all categories
GET	/categories/{categoryId}	Public	Products in a category
GET	/products/{productName}	Public	Product details
GET	/product/{productName}	Public	Images for a product
GET	/deals	Public	Current (non-expired) deals
POST	/deals/create	See note	Create a deal
POST	/register	Public	Register a user
POST	/login	Public	Log in; returns a JWT
GET	/profile	JWT	Current user's profile
GET	/user/{username}	JWT	Look up a user

Note: access rules for /deals/create and /user/{username} are being tightened. See the Roadmap.

Data Model

Tables: categories, products, product_images, deals, users. A product belongs to one category and has many images; a deal references a product and has a discount and an end time.

Running Locally
Prerequisites
Java [fill in version] and Maven (or use the included mvnw wrapper)
Node.js 18+ and npm
A running database [fill in]
1. Backend
Create products/src/main/resources/application.properties with your datasource settings (URL, username, password) and JPA settings. This file is not committed because it contains credentials.
Provide a JWT secret (Base64-encoded, at least 256 bits) and token lifetime in the JWT configuration class. This is also kept out of version control.
Start the API:
bash
cd products
./mvnw spring-boot:run

The API runs on http://localhost:8080.

2. Frontend
bash
cd frontend
npm install
npm start

The app runs on http://localhost:3000 and expects the API at http://localhost:8080.

Roadmap
[ ] Commit pom.xml and add example config files so the project builds from a fresh clone
[ ] Move secrets and API URLs to environment variables
[ ] Implement the Google sign-in endpoint on the backend
[ ] Restrict deal creation to authorized users; return a DTO from user lookups instead of the full entity
[ ] Checkout and orders
[ ] Persist the cart
[ ] Add tests (JUnit for the API, Jest and React Testing Library for the frontend)
[ ] Add a database seed script
[ ] CI with GitHub Actions
[ ] Deploy (frontend on S3 + CloudFront, API on a managed host)
