# Frontend Configuration

This section covers the Docker setup for the Task Management App.

## Dockerfile for nextjs

```dockerfile
# Use the official Node.js 20 image
FROM node:20-alpine

# Create and change to the app directory
WORKDIR /usr/src/app

# Copy the rest of the app files
COPY . .

# Make the start script executable
RUN chmod +x start.sh

# Expose the port the app runs on
EXPOSE 3000

# Default command
CMD ["sh", "start.sh"]
```

## start.sh
```bash
#!/bin/sh

# Install dependencies
npm install

# Start the application
npm run dev
```