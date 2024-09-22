

# Architecture
The SnackHub Authentication uses AWS Cognito Identity provider as Users Pool, with that, as well used AWS lambdas to manage the authentication steps Sign and SignUp, for that we have a function lambda for each one.
Through an Infrastructure Gateway, our application consumes the lambdas and returns a token product to the user to access the API endpoints. 

![{177C8761-7926-47D7-AE26-00355BFF89B5}](https://i.giphy.com/media/v1.Y2lkPTc5MGI3NjExenY3emlxM3YwNXVwYThnaTV6emNzeDNqa3hwd3k3b3BxbnRoMDE4eiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/dwqnONn5DMe2rbZEj8/giphy.gif)

To access API endpoints, you need to Authorize with a token that should be acquired from /SignIn endpoint for the user already registered. 
If your user is not registered yet, use /SingUp

When the user is registered, the data is saved on AWS Cognito Provider and a copy in you application Database to correct and easy management of the user through the application works.  

## **User workflow**

1. User register with your data
2. User request a SignIn, and receive a authentication token
3. User uses the token to access the API endpoints. 

![{177C8761-7926-47D7-AE26-00355BFF89B5}](https://github.com/user-attachments/assets/7d7e623a-6340-4f47-b0d7-0fa33e99b68f)

## **How to sign in without identification?**
Just use CPF value empty on /SignIn endpoint

![{85D302D2-04E7-4538-85E4-1A9B4AC79215}](https://github.com/user-attachments/assets/6bf78eb0-c43e-4237-80cd-a3ef4360af17)
