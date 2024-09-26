## Architecture Introduction
SnackHub Authentication leverages AWS Cognito Identity Provider for user management, utilizing a User Pool to store user data. AWS Lambda functions handle the key authentication flows: SignUp and SignIn. For each operation, a separate Lambda function is used to ensure modularity and scalability.

The application's Infrastructure Gateway interacts with these Lambdas to authenticate users. Upon successful authentication, a token is generated and returned to the user, allowing them to access protected API endpoints.

![{177C8761-7926-47D7-AE26-00355BFF89B5}](https://i.giphy.com/media/v1.Y2lkPTc5MGI3NjExenY3emlxM3YwNXVwYThnaTV6emNzeDNqa3hwd3k3b3BxbnRoMDE4eiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/dwqnONn5DMe2rbZEj8/giphy.gif)

## API Access Flow
To access protected API endpoints, the user must provide a token, which is obtained via the /SignIn endpoint after successful authentication.

If the user is not yet registered, they must first use the `/SignUp` endpoint.

Once a user is successfully registered, their data is saved in AWS Cognito and replicated in the application's internal database to facilitate user management and enhance operational efficiency.

## User Workflow
1. The user registers with their data via the `SignUp` endpoint.
1. The user requests authentication through the `SignIn` endpoint, receiving an authentication token.
1. The user provides the token to access API endpoints.

![{177C8761-7926-47D7-AE26-00355BFF89B5}](https://github.com/user-attachments/assets/7d7e623a-6340-4f47-b0d7-0fa33e99b68f)

## How to Sign In Without Identification
To sign in without an identification document, submit an empty CPF value in the request body when calling the /SignIn endpoint.

![{85D302D2-04E7-4538-85E4-1A9B4AC79215}](https://github.com/user-attachments/assets/6bf78eb0-c43e-4237-80cd-a3ef4360af17)

## Resources
[Sign In Lambda](https://github.com/Team-One-Pos-Tech/SnackHub.Lambda.Auth)

[Sign Up Lambda](https://github.com/Team-One-Pos-Tech/SnackHub.Lambda.SignUp)