# CI/CD Pipeline via GitHub Actions

## About

Runs on pushes/pull requests to the `main` branch

## High-level Steps

### Backend

- Set up the GH Actions runner to handle cross-platform (arm64/amd64) Docker images

- Set up AWS credentials on the runner & assume an IAM Role

- Log in to AWS ECR via IAM Role

- Build and run tests on the Spring Boot REST API via Maven

- Build and push a Docker image of the app to the ECR repo

### Frontend

- Set up AWS credentials on the runner & assume an IAM Role

- Build the React app after setting up dependencies

- Push the React build to S3

- Start a CloudFront invalidation to refresh the cache

## Tech Details

### IAM Role

There is an IAM role named `github-actions-role` in my AWS account with the proper permissions to interact with S3, CloudFront, ECR, etc.

The role is configured (via trust policy) to allow GitHub Actions (in this repo) to assume that role. GitHub is configured as an Identity Provider in IAM, allowing for it to be trusted as a web identity.

> Q: Why not use an IAM User?

> A: Using an IAM role allows for us to avoid managing AWS access keys as secrets in the repo. New short-lived credentials are received for each job, making the pipeline more secure.

### Cross-platform Images

We need the backend job to support cross-platform images because the destination EC2 instance is a t2.small, which uses arm64 architecture. Development machines may be using amd64, so the Docker image should support both for portability.

## Resources

Below are resources I used to create the workflow.

### Configuring an AWS Role for GitHub Actions

- [GitHub Docs](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)

- [YouTube Video](https://www.youtube.com/watch?v=aOoRaVuh8Lc)

### Logging in to ECR

- [ECR Login GitHub Action](https://github.com/aws-actions/amazon-ecr-login)