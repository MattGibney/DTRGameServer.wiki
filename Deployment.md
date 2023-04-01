Deployment is fully automated via Github Action. There are two environments, Beta and Production.

## Trigger a deployment

Deployments are triggered when a github release is published. If the release is marked as a pre-release, it is deployed to the beta infrastructure. If it’s a full release, it goes to production.
