# Getting Started with Apollo

## Prerequisites 
In order to complete this tutorial you will need:
- A working Kubernetes Cluster
- `kubectl` with context set to your kubernetes cluster
- `curl` and `jq` installed 

## Setup
Lets Run an Apollo application, we use docker-compose to keep it simple

```bash
git clone https://github.com/logzio/apollo.git
cd apollo/examples
docker-compose up -d
```

Apollo should run at http://localhost:30001/ 

## Add Apollo User
Currently defining Apollo Users and its Permissions is supports only via its API on port 8010.

On start up Apollo comes with a default `apollo@admin` User and a `admin` Password, we will use this User to login.
 
Lets it to login and save the session `token`:
```bash
# login as default admin user
token=`curl -s -X POST http://localhost:8081/_login \
  -H 'content-type: application/json' \
  -d '{
	"username": "apollo@admin",
	"password": "admin"
}' | jq .token | xargs`
```

Now lets create our first User and make it _admin_:
```bash
# setup new user
curl -X POST http://localhost:8081/signup?_token=$token \
  -H 'content-type: application/json' \
  -d '{
	"firstName": "example_firstname",
	"lastName": "example_lastname",
	"userEmail": "example@email.com",
	"password": "example_secret"
}'

# make it admin
curl -X PUT http://localhost:8081/user?_token=$token \
  -H 'content-type: application/json' \
  -d '{
	"firstName": "example_firstname",
	"lastName": "example_lastname",
	"userEmail": "example@email.com",
	"password": "example_secret",
	"isAdmin": true
}'
```

Lets login again with our example User:

```bash
token=`curl -s -X POST http://localhost:8081/_login \
  -H 'content-type: application/json' \
  -d '{
	"username": "example@email.com",
	"password": "example_secret"
}' | jq .token | xargs`
```
 
## Add target Kubernetes Cluster
We will assume you have a working k8s cluster with `kubectl` configured.
 
First we must create an Apollo Kubernetes Service Accout:
```bash
kubectl create serviceaccount apollo
SECRET=`kubectl describe sa apollo | grep "Tokens:" | awk '{print $2}'`
SECRET_TOKEN=`kubectl describe secret $SECRET | grep "token:" | awk '{print $2}'`
```

Now, Lest's define the target Kubernetes Cluster and Namespace as an Apollo Environment:  
```bash
# setup new environment
curl -X POST http://localhost:8081/environment?_token=$token \
  -H 'content-type: application/json' \
  -d '{
	"name": "test",
	"geoRegion": "us-east-1",
	"availability": "staging",
	"kubernetesMaster": "https://example.k8s.cluster.com:443",
	"kubernetesNamespace": "staging",
	"kubernetesToken": "$SECRET_TOKEN",
	"servicePortCoefficient": 0
}'
```

## Add Service and Deployment 
Now lets configure our first Service and Deployment.
We can eider use the web UI for that (you will have to login with the user you just created) 
Hit the `Configure Service` tab and apply the following manifests:

_**ngnix-service.yaml**_
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-nginx
  labels:
    run: my-nginx
spec:
  ports:
  - port: 80
    protocol: TCP
  selector:
    run: my-nginx
```

_**ngnix-deployment.yaml**_
```yaml
apiVersion: apps/v1beta1
kind: Deployment
metadata:
  name: my-nginx
spec:
  replicas: 2
  template:
    metadata:
      labels:
        run: my-nginx
    spec:
      containers:
      - name: my-nginx
        image: logzio/sample-apollo-app:latest
        ports:
        - containerPort: 80
``` 

Or we can also utilize the API to define Services and Deployments:

```bash
# setup new service and deployment
curl -X POST http://localhost:8081/service?_token=$token \
  -H 'content-type: application/json' \
  -d '{
	"name": "my-nginx",
	"deploymentYaml": "'\''apiVersion: apps/v1beta1\nkind: Deployment\nmetadata: {name: my-nginx}\nspec:\n  replicas: 2\n  template:\n    metadata:\n      labels: {run: my-nginx}\n    spec:\n      containers:\n      - image: logzio/sample-apollo-app:latest\n        name: my-nginx\n        ports:\n        - {containerPort: 80}\n'\''",
	"serviceYaml": "'\''apiVersion: v1\nkind: Service\nmetadata:\n  labels: {run: my-nginx}\n  name: my-nginx\nspec:\n  ports:\n  - {port: 80, protocol: TCP}\n  selector: {run: my-nginx}\n'\''"
}'
```
 

## Manage Users Permission

Apollo manage permission by defining Roles that Users are assign to, And Deployment Permissions that Roles can deploy on.

Let's create a Role and assign our example User to it:
```bash
# setup deployment role
curl -X POST http://localhost:8081/deployment-group?_token=$token \
  -H 'content-type: application/json' \
  -d '{
	"name": "devs"
}'

# add user to deployment role
curl -X POST http://localhost:8081/notify-user-to-deployment-group?_token=$token \
  -H 'content-type: application/json' \
  -d '{
	"userEmail": "example@email.com",
	"deploymentGroupId": "1"
}'
```

Now, Let's create a Deployment Permission.
Permissions can be used to `ALLOW` or `DENY` deployment of Service on to an Environment.
We will add Permission to allow deployment of the _ngnix_ Service we just created on the Kubernetes cluster we defined:
```bash
# setup deployment permission
curl -X POST http://localhost:8081/deployment-permission?_token=$token \
  -H 'content-type: application/json' \
  -d '{
	"name": "All Of Staging",
	"serviceId": null,
	"environmentId": "1",
	"permissionType": "ALLOW"
}'
```

Lastly let's hook the Deployment Role with the Permission we just created:
```bash
# add permission to deployment role
curl -X POST http://localhost:8081/notify-deployment-permission-to-deployment-group?_token=$token \
  -H 'content-type: application/json' \
  -d '{
	"deploymentGroupId": 1,
	"deploymentPermissionId": 1
}'
```

Now in order to deploy our Service, we will need to notify Apollo with the a new Deployable Version of our Service.
A Deployable Version is a git commit SHA of our Service GitHub repository.
We will notify Apollo with a new Deployable Version:
```bash
curl -X POST http://localhost:8081/deployable-version?_token=$token \
  -H 'content-type: application/json' \
  -d '{
	"git_commit_sha": "df821c0ce4dbacef9c5c79ccf0d4b1a59d150568",
	"github_repository_url": "https://github.com/logzio/sample-apollo-app.git",
	"service_id": "1"
}'
```

Now you should be able to successfully deploy your Service.

## Deploying
Using the web UI, In the `New Deployment` tab 
Select the Environment and Service Version you want to deploy

