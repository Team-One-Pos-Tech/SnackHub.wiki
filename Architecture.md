# Application
In software development, maintaining a robust and adaptable codebase is paramount to ensuring long-term success and ease of maintenance. Clean Architecture, introduced by Robert C. Martin (Uncle Bob), provides a comprehensive framework for achieving this goal. <br>

There is some methodologies and practices applied with this approach.

- Clean code
- Scream architecture
- SOLID principles
- Notification Validators
- TDD - Test Drive Development

![App Architecture](https://i.ibb.co/Xp1z7GV/app-arch.png)


# Database
When selecting a database for our .NET C# project, MongoDB stands out as an ideal choice due to its robust features and alignment with our project requirements. MongoDB is a NoSQL database known for its flexibility, scalability, and ease of integration with modern application architectures. The decision to use MongoDB is driven by several compelling reasons.

- Schema Flexibility: MongoDB allows for a dynamic schema, which is particularly beneficial for evolving projects where data models may change over time
- Scalability and Performance: MongoDB is designed to scale horizontally by adding more servers to handle increased load and larger datasets.
- Rich Query Language: MongoDB's query language is powerful and expressive, allowing for complex queries, indexing, and aggregation operations.

We understand that the database system is just a means to persist data, and it is not the main focus of a system.

# Kubernetes Cloud
Kubernetes has become the de facto standard for container orchestration, providing a powerful platform for automating deployment, scaling, and management of containerized applications. 

The application is designed to be deployed on a Kubernetes cluster, it is a simple architecture, but it is enough to show how it can be done. 
The architecture is composed of the following resources:
- Pod
- ReplicaSet
- Deployment
- StatefulSet
- Service
- ConfigMap
- PersistentVolume
- PersistentVolumeClaim 
- HorizontalPodAutoscaler
- Volume

![K8s Cloud Architecture](https://i.ibb.co/wsv1sgj/Snack-Hub-K8s-Architecture.png)