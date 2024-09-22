The authentication on SnackHub Application occurs from two AWS lambdas in integration with AWS Cognito Identity Provider. 


To access API endpoints, you need to Authorize with a token that should be acquired from /SignIn endpoint for the user already registered. 

If your user is not registered yet, use /SingUp

**How does authentication work?**
![{177C8761-7926-47D7-AE26-00355BFF89B5}](https://github.com/user-attachments/assets/7d7e623a-6340-4f47-b0d7-0fa33e99b68f)


**How to sign in without identification?**
Just use CPF value empty on /SignIn endpoint

![{85D302D2-04E7-4538-85E4-1A9B4AC79215}](https://github.com/user-attachments/assets/6bf78eb0-c43e-4237-80cd-a3ef4360af17)
