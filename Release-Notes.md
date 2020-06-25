**Commit 1fa79444fe66d6fe6b9ec3f5ad4d27bfeb7b6791**  
Upgrading k8s client, working utilizing the new Kubernetes API (apps/v1). 
This change makes new Apollo deployments work only with the new Kubernetes API.
From here on, Apollo will throw runtime exceptions when new deployments with the old Kubernetes API are attempted.
For that purpose this commit changes the Apollo topology to be distributed (master and slaves).

**Commit 75c978a1cf6f6cb0b7d6a092085fa454a840ee9f**  
Change Apollo history page to work with datatables server-side processing, so that this page will be useful when getting information on larger Apollo deployments with full history.


**Commit d4663b7bbacd118ff0f0c46d4d1cb669ea7974eb**

On this release, we give the option to deploy multiple services and
multiple environments in a single "new deployment" flow.

Some services are meant to be deployed on deployment groups.
Deployment groups are connected to a single service and a single
environment, so you can't deploy those services with other services,
or in multiple environments.

However, the rest of the services (most of them) can now be deployed together!
Of course, there has to be a common deployable version for all the
selected services, or else, what will you deploy...?

In order for this amazing feature to happen, we changed this API:

`@POST("/deployment")`
`public void addDeployment(int environmentId, int serviceId, int`
`deployableVersionId, String deploymentMessage, Req req)`

To this API:

`@POST("/deployment")`
`public void addDeployment(String environmentIdsCsv, String`
`serviceIdsCsv, int deployableVersionId, String deploymentMessage, Req`
`req)`


The new API will iterate over the environment IDs and service IDs and
will create a new Apollo deployment for each one.
The API will always return HTTP status 201, and a response object,
that will include:

1. A list of successful deployments with:
* Environment ID and service ID, or group ID (depends if the deployment was with deployment group or not).
* The successful deployment object itself.

2.  A list of unsuccessful deployments with:
* Environment ID and service ID, or group ID (depends if the deployment was with deployment group or not).
* An exception with the failure details.