## Triggers

The workflow is triggered on pushes to "dev" and "main" branches
It's also triggered for all pull requests
By using the same triggers as for the backend, we ensure consistency in our CI process for the entire application.


## Build Job

Uses Node.js 20.x
Installs dependencies with npm
Builds the application
Runs E2E tests with Cypress
Runs component tests
Retrieves the application version from package.json
Downloads the built artifact
This job handles the entire build and test process for our frontend, ensuring that each change produces a functional application, properly tested both at the component level and in terms of overall user experience.


## Docker Job

Downloads the artifact built in the Maven job
Uses Docker Build to build the Docker image
Connects to Docker Hub
Builds and pushes the Docker image (only for dev and main branches)
By using a similar process to the backend for creating and pushing the Docker image, we maintain consistency in our containerization approach, thus facilitating the deployment of the complete application.


## Release Job (only for main branch)

Similar to the backend, but adapted for a Node.js application
This job automates the release process for our frontend, similar to the backend but adapted to the specificities of Node.js, thus ensuring consistent version management for the entire application.
