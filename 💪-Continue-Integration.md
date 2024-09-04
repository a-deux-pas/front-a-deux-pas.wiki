Our CI/CD pipeline is defined in the `.github/workflows/main.yml` file and consists of three main jobs:
1. Build: Compiles the code, runs tests, and packages the application.
2. Docker: Builds and pushes the Docker image.
3. Release: Creates a GitHub release and triggers the deployment process.

## Triggers
The workflow is triggered on pushes to "dev" and "main" branches for all pull requests. By using the same triggers as for the backend, we ensure consistency in our CI process for the entire application.

## Build Job
This job handles the entire build and test process for our frontend, ensuring that each change produces a functional application, properly tested both at the component level and in terms of overall user experience.
* Uses Node.js 20.x
* Installs dependencies with npm
* Builds the application
* Runs E2E tests with Cypress
* Runs component tests
* Retrieves the application version from package.json
* Downloads the built artifact

## Docker Job
* Downloads the artifact built in the Maven job
* Uses Docker Build to build the Docker image
* Connects to Docker Hub
* Builds and pushes the Docker image (only for dev and main branches)
By using a similar process to the backend for creating and pushing the Docker image, we maintain consistency in our containerization approach, thus facilitating the deployment of the complete application.

## Release Job (only for main branch)
This job automates the release process for our frontend, similar to the backend but adapted to the specificities of Node.js, thus ensuring consistent version management for the entire application.