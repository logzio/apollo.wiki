## /deployment

Deployment is representing a pending, running, canceled or finished deployment.  
It is basically a trio of environment, service and deployable version together with the user who started the deployment and its current status.  
  
In order for apollo to be 100% stateless, the status field is a state machine that is being changed from the kubernetes monitor thread.  
When POSTing to /deployment, there are some checks in place.
1. Checking if the user have permissions for this deployment
2. Checking that there is not simultaneous deployment request running, that is still not in the DB
3. Checking that there is no running deployment for the same service in the same environment
After all checks are passed, the deployment is saved in the DB with status "PENDING".  
  
Kubernetes monitor thread will pick up the deployment, and based on the current status will keep update it in the DB until reaching its final state. (Either "DONE" or "CANCELED").  

DELETE to this endpoint will return the deployment to its previous state (where the initial deployment request is getting from kubernetes).  
  
GET to /deployment/{id}/logs will get the current logs of this deployment