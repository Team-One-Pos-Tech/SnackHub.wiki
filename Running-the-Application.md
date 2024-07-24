## Running the Application

This application is a webapi, based on `dotnet core`, to make it easy to execute it, it makes use of `docker/docker compose`.
So, `please, make sure you have docker and docker compose installed at your environment`.

### Using Docker Compose
<details>
  <summary>Click me</summary>
  For a simpler setup, `navigate to the folder /deploy at solutions root folder in your terminal and execute`:
  
  ```sh
  docker compose up -d
  ```
  This command will automatically build and start all the necessary services, including the `SnackHub api` and `MongoDB`, based on the configuration in the `docker-compose.yml` file.
  The api will expose two main endpoint, they are:

  - A http endpoint, that can be access by: http://localhost:5000

  In order to make it simpler to test, it exposes swagger as a way to interact with the api, it can be accessed at:
  - http://localhost:5000/swagger
  
  ### Cleanning the environment after applicatoin execution - Optional

  <details>
  
  To clean up your environment after test execution, you can simply execute the following command at the `same path you had executed the docker compose up -d` command:
  
  ```shell
  docker compose down --rmi all --remove-orphans --volumes
  ```
  
  </details>
</details>

### Using Kubernetes
<details>
  <summary>Click me</summary>
    Ensure your Kubernetes cluster is running. 
    Navigate to the folder ./deploy at solutions root folder in your terminal and execute:

    PowerShell -ExecutionPolicy Bypass -File .\deploy_kubernetes.ps1
</details>

## Application folder Structure
<details>