# Precedence order for configuration

When developing a new microservice with configuration coming from multiple sources like databases, vault services, files, and environment variables, it's crucial to establish (and documenting) a clear precedence rules for configuration values. Here's a recommended precedence order from most specific to least specific:

* (1) **Command-line arguments**: the highest precedent order, override every others.
* (2) **Environment variables**: allows for easy switching between development, staging, and production environments without changing the code.
* (3) **Vault service**: specifically designed for securely storing and managing sensitive configuration data and secrets => should have higher precedence than database.
* (4) **Database**: can be used to store configuration, but better suited for storing application data.
* (5) **.env file**:
  * Used primarily for local development. In production, we should use actual environment variables.
  * Can have multiple flavor: `.env.local`, `.env.gabriel`...
  * Never commit .env files to version control systems like Git. Add them to .gitignore.
* (6) **Configuration files** (json, yaml..)
* (7) **Default hardcoded values**

## Best practices

* **Configuration Schema**: Define a clear configuration schema that outlines all required configuration values and their types. This serves as a single source of truth for your application's configuration needs.
* Implement a **centralized configuration management** system within your microservice. This system should:
  * Load configuration from all sources
  * Apply the precedence rules
  * Provide a unified interface for accessing configuration values
* **Service Discovery**: For config such as  service endpoints, connection strings.. implement a service discovery mechanism.