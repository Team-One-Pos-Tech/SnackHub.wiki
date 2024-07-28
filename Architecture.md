# Application Architecture


![App Architecture](https://i.ibb.co/Xp1z7GV/app-arch.png)


# Database
When selecting a database for our .NET C# project, MongoDB stands out as an ideal choice due to its robust features and alignment with our project requirements. MongoDB is a NoSQL database known for its flexibility, scalability, and ease of integration with modern application architectures. The decision to use MongoDB is driven by several compelling reasons.

- Schema Flexibility: MongoDB allows for a dynamic schema, which is particularly beneficial for evolving projects where data models may change over time
- Scalability and Performance: MongoDB is designed to scale horizontally by adding more servers to handle increased load and larger datasets.
- Rich Query Language: MongoDB's query language is powerful and expressive, allowing for complex queries, indexing, and aggregation operations.



# Kubernetes Cloud Architecture

The application is designed to be deployed on a Kubernetes cluster, it is a simple architecture, but it is enough to show how it can be done. 
The architecture is composed of the following services:

- AKS - Azure Kubernetes Services

![K8s Cloud Architecture](https://i.ibb.co/wsv1sgj/Snack-Hub-K8s-Architecture.png)