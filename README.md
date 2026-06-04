# DevAPIX - Config Server

## Overview
The Configuration Server provides centralized, externalized configuration management for all microservices within the DevAPIX platform. It serves configuration properties backed by a Git repository, ensuring consistency and ease of updates across the system.

## Key Features
- **Centralized Configuration**: Stores all application properties (database URLs, API keys, server ports) in one place.
- **Dynamic Updates**: Enables microservices to fetch configuration updates without requiring a complete redeployment.
- **Git Backend**: Uses a Git repository (`config-repo`) as the authoritative source for configuration data, providing version control for configuration changes.
- **Environment Specifics**: Serves different configurations based on active profiles (e.g., `dev`, `prod`, `docker`).

## Technology Stack
- **Framework**: Spring Cloud Config Server
