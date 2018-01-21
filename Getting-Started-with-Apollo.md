# Getting Started with Apollo

## Prerequisites 
In order to complete this tutorial you will need:
- A working Kubernetes Cluster
- `kubectl` with context set to your kubernetes cluster
- `curl` and `jq` installed 

## Setup
Let's Run an Apollo application, we use docker-compose to keep it simple

```bash
git clone https://github.com/logzio/apollo.git
cd apollo/examples
docker-compose up -d
```

Apollo should run at http://localhost:30001/ 

## Add Apollo User
Currently defining Apollo Users and its Permissions is supported only via its API on port 8081.

On startup, Apollo ships with a default `apollo@admin` User and an `admin` Password, we will use this User to log in. (feel free to delete it when you're done)
 
First, let's log in and save the session `token`:
```bash
# login as default admin user
token=`curl -s -X POST http://localhost:8081/_login \
  -H 'content-type: application/json' \
  -d '{
	"username": "apollo@admin",
	"password": "admin"
}' | jq .token | xargs`
```

Now, let's create our first User and make it _admin_:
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

Let's log in again with our example User:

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
 
First, we must create an Apollo Kubernetes Service Account: (we will use the _default_ namespace throughout this example)
```bash
kubectl create serviceaccount apollo
SECRET=`kubectl describe sa apollo | grep "Tokens:" | awk '{print $2}'`
SECRET_TOKEN=`kubectl describe secret $SECRET | grep "token:" | awk '{print $2}'`
```

Now, Let's define the target Kubernetes Cluster and Namespace as an Apollo Environment:  
```bash
# setup new environment
curl -X POST http://localhost:8081/environment?_token=$token \
  -H 'content-type: application/json' \
  -d '{
	"name": "test",
	"geoRegion": "us-east-1",
	"availability": "staging",
	"kubernetesMaster": "http://example.k8s.cluster.com:8080",
	"kubernetesNamespace": "default",
	"kubernetesToken": "$SECRET_TOKEN",
	"servicePortCoefficient": 0
}'
```

## Add Apollo Service
Now, let's configure our first Apollo Service. We will define a nginx service that listens on node port 30100. 
We can either use the API or web UI for that. Let's use the UI - now it's the time to log into Apollo with the user you just created!
Hit the `Configure Service` tab and apply the following Service and Deployment manifests as an Apollo Service named _sample-apollo-app_:

_**ngnix-service.yaml**_
```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    role: sample-apollo-app
  name: sample-apollo-app-service
  namespace: default
spec:  
  ports:
  - nodePort: 30100
    port: 80
    protocol: TCP
    targetPort: 80
  selector:
    role: sample-apollo-app
  type: NodePort
```

_**ngnix-deployment.yaml**_
```yaml
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  labels:
    role: sample-apollo-app
  name: sample-apollo-app
spec:
  replicas: 1
  template:
    metadata:
      labels:
        role: sample-apollo-app
    spec:
      containers:
      - image: logzio/sample-apollo-app
        imagePullPolicy: Always
        name: sample-apollo-app
        ports:
        - containerPort: 80
          protocol: TCP
      restartPolicy: Always
``` 

[[https://github.com/logzio/sample-apollo-app/blob/master/img/configure_service.png|alt=configure service]]

As mentioned, we can also utilize the API to define Services and Deployments:

```bash
# setup new service and deployment
curl -X POST http://localhost:8081/service?_token=$token \
  -H 'content-type: application/json' \
  -d '{
	"name": "sample-apollo-app",
	"deploymentYaml": "...",
	"serviceYaml": "...",
        "isPartOfGroup": "false"
}'
```
 

## Manage Users Permission

Apollo manages permission by defining Roles that Users are assign to, And Deployment Permissions that Roles can deploy on.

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
	"name": "Nginx allow",
	"serviceId": "1",
	"environmentId": "1",
	"permissionType": "ALLOW"
}'
```

Lastly, let's hook the Deployment Role with the Permission we just created:
```bash
# add permission to deployment role
curl -X POST http://localhost:8081/notify-deployment-permission-to-deployment-group?_token=$token \
  -H 'content-type: application/json' \
  -d '{
	"deploymentGroupId": 1,
	"deploymentPermissionId": 1
}'
```

Now in order to deploy our Service, we will need to notify Apollo with the new Deployable Version of our Service.
A Deployable Version is a git commit SHA of our Service GitHub repository.
We will notify Apollo with a new Deployable Version:
```bash
curl -X POST http://localhost:8081/deployable-version?_token=$token \
  -H 'content-type: application/json' \
  -d '{
	"gitCommitSha": "df821c0ce4dbacef9c5c79ccf0d4b1a59d150568",
	"githubRepositoryUrl": "https://github.com/logzio/sample-apollo-app",
	"serviceId": "1"
}'
```

Now you should be able to successfully deploy your Service.

## Deploying
Using the web UI, In the `New Deployment` tab 
Select the Environment and Service Version you want to deploy, And should see your service get scheduled. 

[[https://github.com/logzio/sample-apollo-app/blob/master/img/new_depolyment_1.png|alt=new depolyment]]

[[https://github.com/logzio/sample-apollo-app/blob/master/img/new_depolyment_2.png|alt=new depolyment]]

[[https://github.com/logzio/sample-apollo-app/blob/master/img/new_depolyment_3.png|alt=new depolyment]]
