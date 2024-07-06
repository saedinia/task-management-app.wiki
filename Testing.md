# Testing

This section covers how to run tests for the Task Management App.

## Running Tests

1. **Symfony Backend**:
    ```bash
    docker-compose exec symfony-app ./vendor/bin/phpunit
    ```

2. **Next.js Frontend**:
    ```bash
    docker-compose exec nextjs-app npm run test
    ```

Ensure that all dependencies are installed and up-to-date before running the tests.