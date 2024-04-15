For the unit and end-to-end (e2e) testing, we've opted for Cypress due to its advantages:

- **Clear Syntax**: Cypress offers a clear and concise syntax for writing unit tests, enhancing readability.
- **End-to-End Focus**: Cypress is tailored for end-to-end testing, simulating real user interactions effectively.
- **Built-in Functionality**: Cypress provides essential features like DOM manipulation and network stubbing, reducing reliance on external libraries.
- **Interactive Test Runner**: Its interactive test runner offers real-time feedback, aiding in debugging.
- **Seamless Integration**: Cypress seamlessly integrates with Angular and other modern frameworks, offering a comprehensive testing solution.
- **Unified Testing Approach**: Using Cypress for both unit and end-to-end testing ensures consistency and unity across different testing phases.

Cypress requires a configuration file `cypress.ts` and a `cypress` folder containing fixtures for testing at the project's root directory.
We have decided to centralize tests in the `shared` folder for improved organization and maintainability.

To run the tests:
- Open Cypress with `npx cypress open` in the terminal.
- Execute component tests with `npx cypress run --component`.
- Run end-to-end tests with `npx cypress run`.

For more info about Cypress, see the documentation, [here](https://docs.cypress.io/guides/overview/why-cypress)
