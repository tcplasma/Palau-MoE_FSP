# Docker Application User Guide

This folder contains a complete Docker application, including frontend, backend, Nginx proxy, and MongoDB database.

## File Descriptions

- `mern-frontend-image.tar`: Docker image for the frontend application
- `mern-backend-image.tar`: Docker image for the backend API
- `nginx-custom-image.tar`: Docker image for the Nginx proxy
- `mongodb-custom-image.tar`: Docker image for the MongoDB database
- `docker-compose.yml`: Configuration file to launch all services

## Steps to Use

1. Ensure that Docker and Docker Compose are installed on your system.

2. Load all the tar files in the folders into Docker:

   ```bash
   docker load -i mern-frontend-image.tar
   docker load -i mern-backend-image.tar
   docker load -i nginx-custom-image.tar
   docker load -i mongodb-custom-image.tar
   ```

3. Set environment variables (if required):

   ```bash
   export DOMAIN_NAME=localhost  # Replace with your actual domain name if needed
   ```

4. Start the application:

   ```bash
   docker-compose up -d
   ```

5. Access the application:
   Open your browser and navigate to http://localhost or http://your-domain-name.

## Notes

- MongoDB data is stored in a Docker volume. Be cautious not to delete the volume unintentionally.
- To stop the application, use `docker-compose down`.
- To view logs, use `docker-compose logs -f`.
