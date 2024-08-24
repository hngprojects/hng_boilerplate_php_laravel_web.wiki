This guide provides detailed instructions on how to set up a GitHub Actions pipeline that runs scheduled API tests every 15 minutes using Newman to execute Postman collections. The pipeline also parses the test results and sends them to a hosted application.

## Workflow Overview
The workflow is configured to:

- Run every 15 minutes using a cron schedule.
- Use a self-hosted runner.
- Set up Node.js and PHP environments.
- Install and run Newman to execute Postman API tests.
- Parse the test results and send them to a specified application.
- Workflow YAML Breakdown
- Workflow Name and Trigger Schedule

```
name: Scheduled API Tests

on:
  schedule:
    - cron: '*/15 * * * *'
```
- `name: Scheduled API Tests` : The name of the workflow, indicating that it's focused on running scheduled API tests.
- `on: schedule` : Specifies the trigger for the workflow.
- `cron : '*/15 * * * *' ` : Runs the workflow every 15 minutes.

```
jobs:
  run-api-tests:
    runs-on: self-hosted
```

- `jobs` : Defines a job within the workflow.
- `run-api-tests` : The name of the job responsible for running the API tests.
- `runs-on: self-hosted` : Specifies that the job will run on a self-hosted GitHub Actions runner.

```
steps:
    - name: Checkout Code
      uses: actions/checkout@v3
```

- `name: Checkout Code` : This step checks out the repository code so that subsequent steps can access it.
- uses: actions/checkout@v3` : The official GitHub Action to clone your repository.

```
    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '20'
```

- `name : Set up Node.js` : This step sets up a Node.js environment.
- `uses: actions/setup-node@v3` : The action to set up Node.js.
- `node-version: '20'` : Specifies the version of Node.js to install.

```
    - name: Install Newman
      run: npm install -g newman
```

- `name: Install Newman` : Installs Newman, the command-line tool to run Postman collections.
- `run: npm install -g newman` : Uses npm to globally install Newman.

```
    - name: Run Postman Collection
      run: newman run postman-api-tests.json -r cli,json --reporter-json-export result.json
      continue-on-error: true
```

- `name: Run Postman Collection`: Executes the Postman collection file using Newman.
- `run` : The command to run Newman and execute the specified Postman collection `postman-api-tests.json)` . `
- `-r cli,json` : Specifies CLI and JSON reporters.
- `--reporter-json-export result.json` : Exports the results to a result.json file.
- `continue-on-error` : true: Ensures the workflow continues even if this step fails, allowing the results to be processed and sent regardless of test outcomes.

```
    - name: Set up PHP
      uses: nanasess/setup-php@v4
      with:
        php-version: '8.2'
```

- `name: Set up PHP` : Sets up a PHP environment.
- `uses: nanasess/setup-php@v4` : Action to install and set up PHP.
- `php-version: '8.2'` : Specifies the version of PHP to install.

```
    - name: Send parsed result to Hosted Application
      run: |
          export APP_URL=${{ secrets.APP_URL }}
          php send-postman-api-tests-results.php
```

- `name: Send parsed result to Hosted Application` : This step is responsible for sending the parsed API test results to a hosted application.
- `run` : The shell command to:
Export the `APP_URL` environment variable from GitHub Secrets.
Execute the PHP script `send-postman-api-tests-results.php` that processes and sends the results.

-------------------------------------------------------------------------------------------------------------------------------------------------

## Secrets Management
`secrets.APP_URL` : A GitHub secret that stores the URL of your hosted application. You must configure this secret in your repository settings.
To securely pass the APP_URL environment variable, follow these steps:

- Go to your GitHub repository.
- Navigate to Settings > Secrets and variables > Actions.
- Add a new secret named APP_URL and provide the URL of your hosted application.

-------------------------------------------------------------------------------------------------------------------------------------------------

Conclusion
This GitHub Actions workflow is designed to run automated API tests every 15 minutes, using Newman to execute Postman collections. The results are parsed and sent to a hosted application using a PHP script. By setting up this workflow, you ensure continuous monitoring and testing of your API, with results available in near real-time.