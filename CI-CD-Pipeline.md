# CI/CD Pipeline via GitHub Actions

## About

Runs on pushes/pull requests to the `main` branch

## High-level Steps

### Backend

- Set up the GH Actions runner to handle cross-platform (arm64/amd64) Docker images

- Set up AWS credentials on the runner & assume an IAM Role

- Log in to AWS ECR via IAM Role

- Build and test the Spring Boot REST API via Maven

- Build and push a Docker image of the app to the ECR repo

### Frontend

- Set up AWS credentials on the runner & assume an IAM Role

- Build the React app after setting up dependencies

- Push the React build to S3

- Start a CloudFront invalidation to refresh the cache

## Resources

Below are resources I used to create the workflow.

### Configuring an AWS Role for GitHub Actions

- [GitHub Docs](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)

- [YouTube Video](https://www.youtube.com/watch?v=aOoRaVuh8Lc)

### Logging in to ECR

- [ECR Login GitHub Action](https://github.com/aws-actions/amazon-ecr-login)