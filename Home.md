# Apollo - A simple, lightweight, continuous delivery solution on top of kubernetes

## What is Apollo?
In apollo, you can deploy a combination of a kubernetes deployment and service into any kubernetes cluster (or namespace), in a matter of a few seconds.  
Once you define your deployment YAML once, there is no further action required that involve kubernetes knowledge, nor kubectl.  
Any developer can just log-in to Apollo, and using his own permissions can deploy any "deployment" to any kubernetes cluster he wants.

## Main Features
* Deployment in seconds to kubernetes, without touching kubectl
* View logs, revert deployments and get back to any point in time with just 1-click
* Manage multiple kubernetes clusters and multiple namespaces in the same cluster
* Full permissions model for deployments. Each user can deploy only what he needs
* Live query on kubernetes to get the current status of the deployments. You can also view pods status, view logs from each pod, and restart each pod
* Full restful API, and Java client to automate whatever you need, or deploy automatically
* Once initially deployed, you can deploy future versions of Apollo, from Apollo

## Apollo Basic Flow
1) You define a "Service" in Apollo (Which consists of a kubernetes Deployment & Service)
2) You define an "Environment" in Apollo (Which consists of a combination of a kubernetes cluster and namespace)
3) You hook your CI to apollo, to notify each commit that is ready in your docker registry for deployment
4) Log in into Apollo, select the Environment you want to deploy to, the Service you want, and the respectable Version you need. Confirm, wait for a few, and you're done (You can view the logs of the deployment while you are at it, or revert if necessary).

## How Apollo is different?
Unlike most other solutions, Apollo can just hook into your current CI setup and just provide the CD part.  
Apollo is not meant to replace your CI, or any building process you might have. You just need to notify it of a ready artifact, and that's it.  
Apollo also gives a restricted access on top of kubernetes. Each user has fine-grained permissions, to only deploy what it need.  
Built with compliance set of mind, each deployment is documented. And you can also go back to any point in time with just a single click.  