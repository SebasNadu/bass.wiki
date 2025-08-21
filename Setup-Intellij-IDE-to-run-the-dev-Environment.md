# Environment Configuration Documentation

This document explains how our application manages **development (dev)** and **production (prod)** environments, why we use different setups, and how to configure and run the application in IntelliJ.

https://github.com/user-attachments/assets/ea1cb748-9bf4-47fa-9080-eeffe7d3610d

---

## 1. Purpose of Dev and Prod Environments

- **Development (`dev`)**
  - Fast feedback loop for developers.
  - Uses an **in-memory H2 database** to simplify setup and reset state quickly.
  - Uses `spring.jpa.hibernate.ddl-auto=create-drop` to automatically create tables.
  - Includes a **CommandRunner script** to populate initial sample data (e.g., members, meals, tags).
  - Liquibase is **disabled** to avoid conflicts with automatic schema creation.

- **Production (`prod`)**
  - Uses a **real PostgreSQL database** hosted on AWS.
  - Database schema is managed via **Liquibase migrations** for version control, rollback, and consistency across environments.
  - Spring Boot reads the environment variable `SPRING_PROFILES_ACTIVE=prod` to activate production-specific configuration.
  - Uses `spring.jpa.hibernate.ddl-auto=none` to prevent Hibernate from automatically altering the schema.

---

## 2. Differences in Database Configuration

| Feature | Dev (H2) | Prod (PostgreSQL) |
|---------|-----------|-----------------|
| Database Type | In-memory H2 | PostgreSQL (AWS RDS) |
| Schema Generation | `create-drop` | `none` (Liquibase handles migrations) |
| Sample Data | CommandRunner script inserts seed data | Manual or CI/CD migrations populate data |
| Liquibase | Disabled (`spring.liquibase.enabled=false`) | Enabled to apply migrations (`.sql` or `.xml` changesets) |
| Speed | Fast, resets on restart | Persistent, durable |

---

## 3. How to Set the Active Environment

Spring Boot determines the active profile based on the environment variable:

```bash
SPRING_PROFILES_ACTIVE=dev      # For local development
SPRING_PROFILES_ACTIVE=prod     # For production
```

### 3.1 Using IntelliJ

To run with a specific environment in IntelliJ:
1. Open Run → Edit Configurations…
2. Select your Spring Boot run configuration (e.g., bootRun).
3. In Environment Variables, set:
```bash
SPRING_PROFILES_ACTIVE=dev
```
4. Apply and run.

Tip: This ensures Spring Boot dynamically loads application-dev.properties or application-prod.properties depending on the selected profile.

## 4. Running the Application Locally

### 4.1 Development

#### Using Gradle
```bash
SPRING_PROFILES_ACTIVE=dev ./gradlew bootRun
`````

- Uses H2 database.
- Sample data is loaded automatically by CommandRunner.
- No Liquibase migrations are applied.

### 4.2 Production (or staging)

#### Using Gradle
```bash
SPRING_PROFILES_ACTIVE=prod ./gradlew bootRun
```

- Connects to PostgreSQL database.
- Applies pending Liquibase migrations.
- No automatic schema creation by Hibernate.

⸻

## 5. Using Docker Compose

The .env file defines environment variables for the container:

```bash
SPRING_PROFILES_ACTIVE=prod
DB_USERNAME=postgres
DB_PASSWORD=secret
DB_NAME=bass_prod
```

docker-compose.yml uses it:

```text
services:
  bass:
    build:
      context: .
      dockerfile: prod.dockerfile
    env_file:
      - .env
    ports:
      - "80:8080"
    depends_on:
      - db
```

- The container reads SPRING_PROFILES_ACTIVE at runtime.
- Spring Boot selects the correct profile automatically.
- .env can be different for dev vs prod to match database and configuration requirements.

⸻

## 6. Summary
- Dev environment: Fast, uses H2, auto-created schema, sample data for testing, Liquibase disabled.
- Prod environment: Persistent PostgreSQL, managed by Liquibase migrations, environment variables define configuration.
- Profiles are selected dynamically via SPRING_PROFILES_ACTIVE either in the terminal, .env, or IntelliJ run configuration.
- This setup ensures clean separation between environments, consistent schema management, and fast developer feedback loops.
