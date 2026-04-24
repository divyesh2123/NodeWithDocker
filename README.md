# Node.js API with Docker

A simple Node.js API project containerized with Docker for deployment to AWS ECR.

## Prerequisites

- Docker installed
- AWS CLI installed and configured
- An AWS ECR repository created

## Local Development

1. Install dependencies:
   ```bash
   npm install
   ```

2. Run the application:
   ```bash
   npm start
   ```

The API will be available at http://localhost:3000

## Building and Pushing to AWS ECR

1. Build the Docker image:
   ```bash
   docker build -t node-api .
   ```

2. Authenticate Docker to your ECR registry:
   ```bash
   aws ecr get-login-password --region <your-region> | docker login --username AWS --password-stdin <your-account-id>.dkr.ecr.<your-region>.amazonaws.com
   ```

3. Tag the image:
   ```bash
   docker tag node-api:latest <your-account-id>.dkr.ecr.<your-region>.amazonaws.com/node-api:latest
   ```

4. Push the image:
   ```bash
   docker push <your-account-id>.dkr.ecr.<your-region>.amazonaws.com/node-api:latest
   ```

Replace `<your-account-id>`, `<your-region>` with your actual AWS account ID and region.