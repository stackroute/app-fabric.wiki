# App Fabric
App Fabric is a platform for deployment of microservices. The aim of this project is to make the deployment, monitoring and maintenance of applications simple, so that the developer can focus on developing the functionality of his overall application. As the name suggests, AppFabric provides a fabric which connect the microservices together.

Specifically, AppFabric targets problems in:

1. Continuous Deployment and configuration of Microservices:
  1. User selects his repository and branch, identifies and configures microservices and their dependencies, configures webhooks and Domain name, deploys.
  1. When new commits are pushed to the repository for this branch, AppFabric re-deploys the application.
  1. AppFabric can also load the configuration of microservices from a pipeline script in the repository.
1. Connecting user microservices together, by providing features like
  1. Service Discovery
  1. Load Balancing
  1. Provisioning of Messaging Channels and databases
1. Maintenance
  1. By providing auto/manual scaling capabilities
  1. By providing easy sharding configuration
