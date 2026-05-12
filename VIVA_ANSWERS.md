# Viva Questions and Answers - Node.js Dependency Caching

### 1. What is the purpose of this workflow?
The purpose of this workflow is to automate the CI process (installing dependencies and running tests) while optimizing build speed by caching the `node_modules` (npm cache). This ensures that subsequent runs do not have to download all dependencies from scratch.

### 2. Which trigger is used and why?
The triggers used are `push` and `pull_request`.
- `push`: To ensure the code remains functional after every commit to the main branches.
- `pull_request`: To verify that new changes proposed in a pull request don't break existing functionality before they are merged.

### 3. Which runner is used in this scenario?
The `ubuntu-latest` runner is used. It is a GitHub-hosted Linux runner that provides a clean, standardized environment for execution.

### 4. What are the key steps in the workflow?
1. **Checkout code**: Uses `actions/checkout@v4` to pull the source code.
2. **Setup Node.js**: Uses `actions/setup-node@v4` with `cache: npm` to set up the environment and enable caching.
3. **Install dependencies**: Runs `npm ci` for a clean, deterministic installation based on `package-lock.json`.
4. **Run tests**: Executes `npm test` to verify code integrity.

### 5. What common error can occur in this scenario?
A common error is the missing `package-lock.json` file. The `npm ci` command requires this file to exist to ensure consistent installations; without it, the workflow will fail. Another common issue is expecting the cache to work on the very first run, whereas it only populates after the first successful execution.
