Welcome to the hng_boilerplate_python_fastapi_web wiki!
# Overview
This project uses GitHub Actions for Continuous Integration (CI) and Continuous Deployment (CD). The CI workflow is defined in `ci.yml`, and the CD workflows are defined in `cd.dev.yml`, `cd.staging.yml`, and `cd.prod.yml`. These workflows ensure that the code is tested and deployed automatically whenever changes are pushed to the respective branches.

## Continuous Deployment (CD)
**Workflow Files**: `.github/workflows/cd.dev.yml`, `.github/workflows/cd.staging.yml`, `.github/workflows/cd.prod.yml` \
The CD workflows are triggered when the CI workflow completes for the respective branches (`dev`, `staging`, `main`). They deploy the code to remote servers using SSH.

Let's take the CD Workflow Code (Example: cd.dev.yml). Note that the same process follows for staging and prod respectively.

```sh
name: Dev Branch Deployment

on:
  workflow_run:
    workflows: ["CI"]
    types:
      - completed
    branches: [dev]

jobs:
  on-success:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Use SSH Action
        uses: appleboy/ssh-action@v0.1.8
        with:
          host: ${{ secrets.HOST }}
          username: ${{ secrets.USERNAME }}
          password: ${{ secrets.PASSWORD }}
          script: |
            cd python/dev_source_code/
            git pull origin dev
            source .venv/bin/activate
            pip install -r requirements.txt

  on-failure:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'failure' }}
    steps:
      - run: echo 'The triggering workflow failed'
```

Let's dissect the `cd.dev.yml` file and examine each section in detail:

1. **Workflow Name**
```sh
name: Dev Branch Deployment
```
This line sets the name of the workflow. In this case, it is named "Dev Branch Deployment".

2. **Trigger Events**
```sh
on:
  workflow_run:
    workflows: ["CI"]
    types:
      - completed
    branches: [dev]
```
This section specifies the events that trigger the workflow. Here, the workflow is triggered when the CI workflow completes for the dev branch.

- **`workflows`**: Specifies the name of the workflow that triggers this deployment workflow.
- **`types`**: Specifies the type of event that triggers the workflow. In this case, it is triggered when the CI workflow is completed.
- **`branches`**: Specifies the branch that triggers the workflow. Here, it is the dev branch.

3. **Jobs**
The jobs section defines the tasks that will be executed when the workflow is triggered. There are two jobs defined: `on-success` and `on-failure`.

    3.1. On-Success Job
```sh
jobs:
  on-success:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Use SSH Action
        uses: appleboy/ssh-action@v0.1.8
        with:
          host: ${{ secrets.HOST }}
          username: ${{ secrets.USERNAME }}
          password: ${{ secrets.PASSWORD }}
          script: |
            cd python/dev_source_code/
            git pull origin dev
            source .venv/bin/activate
            pip install -r requirements.txt
```
- **`runs-on`**: Specifies the type of runner to use. Here, it uses `ubuntu-latest`.

- **`if`**: Conditional statement that checks if the CI workflow concluded successfully.

- **`steps`**: Defines the steps to be executed in this job.
    - **`Checkout code`**: Uses the actions/checkout@v3 action to check out the repository.
    - **`Use SSH Action`**: Uses the appleboy/ssh-action@v0.1.8 action to SSH into the remote server and deploy the code.
        - **`host`**: The hostname of the remote server, stored in the GitHub secret HOST.
        - **`username`**: The SSH username, stored in the GitHub secret USERNAME.
        - **`password`**: The SSH password, stored in the GitHub secret PASSWORD.
        - **`script`**: The script to execute on the remote server:
            - **`cd python/dev_source_code/`**: Change directory to the source code location.
            - **`git pull origin dev`**: Pull the latest code from the dev branch.
            - **`source .venv/bin/activate`**: Activate the virtual environment.
            - **`pip install -r requirements.txt`**: Install the required dependencies.

    3.2. On-Failure Job
```sh
  on-failure:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'failure' }}
    steps:
      - run: echo 'The triggering workflow failed'
```
- **`runs-on`**: Specifies the type of runner to use. Here, it uses `ubuntu-latest`.

- **`if`**: Conditional statement that checks if the CI workflow concluded with a failure.

- **`steps`**: Defines the steps to be executed in this job.

    - **`Run`**: Prints a message indicating that the triggering workflow failed.

## Summary
The `cd.dev.yml` workflow is designed to deploy the dev branch to a remote server when the CI workflow completes successfully. It uses SSH to connect to the server, pull the latest code, activate the virtual environment, and install dependencies. If the CI workflow fails, it prints a failure message.


## Walkthrough of the CI/CD Pipeline
1. **Code changes**: Developers make changes to the code and push them to the repository.
2. **CI workflow triggers**: The `ci.yml` workflow is triggered on push and pull requests to the main, staging, and dev branches.
3. **CI workflow runs**: The `ci.yml` workflow executes the tasks outlined above.
4. **CD workflow triggers**: On completion of the `ci.yml` workflow, the corresponding CD workflow (`cd.dev.yml`, `cd.staging.yml`, or `cd.prod.yml`) is triggered.
5. CD workflow runs: The CD workflow executes the tasks outlined above, deploying the code to the specified environment.
