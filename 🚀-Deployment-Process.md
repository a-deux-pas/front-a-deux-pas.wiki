The frontend deployment process for our application is automated using GitHub Actions and involves several stages: building the application, creating a Docker image and releasing the application.This process ensures consistent and reliable deployments across different environments.  

## CI/CD Pipeline
Our CI/CD pipeline is defined in the `.github/workflows/main.yml` file and consists of three main jobs: build, docker, and release.
See Continuous Integration page available [here](https://github.com/a-deux-pas/front-a-deux-pas/wiki/%F0%9F%92%AA-Continue-Integration). 

### Dockerfile
At the heart of the deployment process is our Dockerfile, which is responsible for creating the Docker image used in production. The Dockerfile employs a multi-stage build approach to optimize the final image. Here’s how it works:

#### Build Stage
* Base: `node:20-slim`
* Key steps:
1. Copy `package.json` files
2. Run `npm ci` for dependency installation
3. Copy source code and build the application

#### Production Stage
* Base: `nginx:alpine`
* Key features:
1. Uses a non-root user for improved security
2. Copies only the built assets from the build stage
3. Includes a custom Nginx configuration. The Nginx configuration file (`nginx.conf`) is customized to optimize performance, handle routing, and ensure security headers are properly set. This file is located in the root of the repository and is copied during the Docker build process.
4. Exposes port `1080` for web traffic

Once the Docker image is built, the pipeline moves on to the release stage, where the application is packaged and prepared for deployment.

### Deployment Trigger
After the release stage completes successfully, a deployment process is triggered. Specifically, the pipeline dispatches a new-release event to the `docker-a-deux-pas` repository. This event triggers a GitHub Actions workflow defined in `docker-a-deux-pas`, which handles the actual deployment of the application.

## Environment Configuration
The application uses different environment configurations for development and production:
* `environment.dev.ts:` Used for local development
* `environment.prod.ts:` Used for production builds

The selection of the environment file during the build process is determined by Angular’s build configurations. For instance, running a production build with `ng build --prod` will automatically use the `environment.prod.ts` file. This configuration is set `in angular.json`.

## Continuous Deployment
The deployment process is designed to be continuous:
1. Merges to the `main` branch trigger the full CI/CD pipeline
2. Successful builds on `main` automatically create a new release
3. The release triggers a deployment in the `docker-a-deux-pas` repository. 
4. The deployment process in `docker-a-deux-pas` (See `docker-a-deux-pas` wiki available [here](https://github.com/a-deux-pas/docker-a-deux-pas/wiki)) handles the actual deployment to the production environment