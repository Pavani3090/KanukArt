# KanukArt 🎨

**KanukArt** is a full-stack art and gifting marketplace that connects customers with artists. Customers can explore artwork, manage a wishlist and shopping cart, place orders, and track purchases. Artists can publish and manage their artwork and handle incoming orders, while administrators can oversee users, artwork approvals, and orders.

## Features

### Customer
- Browse the shop, artwork gallery, and artwork categories.
- View individual artwork details.
- Register, sign in, and manage a profile.
- Add artwork to a wishlist and shopping cart.
- Place orders and view order history and order details.

### Artist
- Access an artist dashboard and view artist statistics.
- Add, edit, and manage artwork.
- View artist orders and update order-item status.

### Administrator
- Access an admin dashboard with platform statistics.
- Review and manage artwork, including approval status.
- Manage customer and artist accounts.
- View and manage orders.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, React Router, Axios |
| UI | Bootstrap 5, Tailwind CSS 4, React Icons, React Toastify |
| Backend | Java 21, Spring Boot 3.5.4, Spring Web, Spring Security |
| Persistence | Spring Data JPA, Hibernate, MySQL |
| Validation | Spring Boot Validation |
| Build tools | npm, Maven |

## Project Structure

```text
KanukArt/
├── .github/
│   └── workflows/          # CI workflow
├── backend/
│   ├── src/main/java/com/giftarts/
│   │   ├── config/          # Security and data initialization
│   │   ├── controller/      # REST API controllers
│   │   ├── dto/             # Request and response objects
│   │   ├── entity/          # JPA entities and role enum
│   │   ├── repository/      # Data repositories
│   │   └── service/         # Business logic
│   └── src/main/resources/  # Spring configuration
└── frontend/
    ├── public/
    └── src/
        ├── components/      # Shared layout and route components
        ├── context/         # Authentication context
        ├── pages/           # Customer, artist, admin and public pages
        ├── routes/          # Application routes
        └── services/        # API clients and services
```

## Getting Started

### Prerequisites

Install the following before running the project:

- Java Development Kit (JDK) 21
- Node.js and npm
- MySQL Server
- Git

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd KanukArt
```

### 2. Configure the database and backend

Create a MySQL database for the project, for example:

```sql
CREATE DATABASE kanukart;
```

The backend uses Spring Boot and reads its production database settings from the environment variables `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` through `application-prod.properties`.

For local development, configure the active `local` Spring profile. Create `backend/src/main/resources/application-local.properties` (this file should remain untracked) with your local database settings, for example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/kanukart
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Do not commit database credentials or other secrets.

Start the backend from the `backend` directory:

```bash
cd backend
./mvnw spring-boot:run
```

On Windows Command Prompt, use:

```bat
mvnw.cmd spring-boot:run
```

The backend starts on Spring Boot's default port `8080`, unless configured otherwise.

### 3. Configure and run the frontend

Open a second terminal and move to the frontend directory:

```bash
cd frontend
npm install
```

Create a `.env` file in `frontend/` and set the backend API base URL:

```env
VITE_API_URL=http://localhost:8080
```

Run the Vite development server:

```bash
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`).

## API Overview

The backend exposes REST endpoints under `/api`.

| Area | Base path | Example operations present in the code |
|---|---|---|
| Authentication | `/api/auth` | Register, login |
| Artwork | `/api/artworks` | Create, list, view, update, delete, retrieve pending/approved artwork, update status |
| Orders | `/api/orders` | Create orders, retrieve customer/artist orders and order items, update order and item status |
| Artists | `/api/artists` | Retrieve artist statistics |
| Administration | `/api/admin` | Retrieve admin statistics |
| Users | `/api/users` | List users and artists, update profile/status, delete user |

## User Roles

The application defines three roles:

- `CUSTOMER` — explores artwork and places orders.
- `ARTIST` — publishes artwork and manages artist orders.
- `ADMIN` — manages platform users, artwork, and orders.

## Available Frontend Routes

| Route | Purpose |
|---|---|
| `/` | Home |
| `/shop` | Shop |
| `/artworks` | Artwork gallery |
| `/artwork/:id` | Artwork details |
| `/categories` | Categories |
| `/about` | About page |
| `/contact` | Contact page |
| `/login`, `/register` | Authentication |
| `/dashboard` | Customer dashboard |
| `/artist-dashboard` | Artist dashboard |
| `/add-artwork`, `/my-artworks`, `/edit-artwork/:id` | Artist artwork management |
| `/wishlist`, `/cart`, `/orders`, `/order/:id`, `/profile` | Customer account features |
| `/artist-orders` | Artist order management |
| `/admin-dashboard`, `/admin/orders`, `/admin/artworks`, `/admin/users` | Admin features |

## Available Scripts

From the `frontend` directory:

```bash
npm run dev       # Start development server
npm run build     # Create production build
npm run preview   # Preview production build
npm run lint      # Run ESLint
```

From the `backend` directory:

```bash
./mvnw spring-boot:run   # Run the Spring Boot application
./mvnw test             # Run backend tests
./mvnw clean package    # Build the backend JAR
```

On Windows, replace `./mvnw` with `mvnw.cmd`.

## Security and Configuration Notes

- Passwords are encoded using BCrypt.
- The backend's CORS configuration reads the allowed frontend origin from `FRONTEND_URL`; local development falls back to `http://localhost:5173`.
- The production database configuration expects `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` environment variables.
- The current source includes a development admin account initializer. Change its seeded password and review the initializer before deploying to a public production environment.
- Review and tighten backend authorization rules before production deployment. The current `SecurityConfig` permits all request paths at the Spring Security layer, so role checks in the UI should not be treated as a substitute for server-side authorization.

## CI

A GitHub Actions workflow is included at `.github/workflows/ci.yml`.

## Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Commit your changes with a clear message.
4. Push the branch and open a pull request.

## License

No license file is included in the supplied project. Add a license before distributing or reusing the project publicly.

---

Built with ❤️ for art lovers and creators.
