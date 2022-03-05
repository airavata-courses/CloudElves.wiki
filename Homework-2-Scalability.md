# Running Jmeter script

jmeter -t script-path -n

this will create jmeter.log in the same directory where you run the script

# creating report
before running the below command, create an empty output folder

jmeter -g log file -o Path to output folder

# Kubernetes deployment

## Pre requisites

1) Minikube or kubenetes cluster - To install minikube [check here](https://minikube.sigs.k8s.io/docs/start/)

2) kubectl - to install kubectl [check here](https://kubernetes.io/docs/tasks/tools/)

3) helm - to install helm [check here](https://helm.sh/docs/intro/install/)

## Deployment

Once you have the above dependencies installed correctly we can set up **Elves Forecast** with following steps

1) clone CloudElves repository and checkout deployments branch
```
git clone https://github.com/airavata-courses/CloudElves.git
cd CloudElves
git checkout deployments
cd deployments
```
2) run the deployments script (make sure you are running the command from within CloudElves repo directory where all config files exist)
```
sh deployments.sh
```
3) If you want to delete all the deployments, you can do so by running the cleanup script
```
sh cleanup.sh
```

It may take few minutes for all the services to come up. We can check the status by using below command:
```
kubectl get all -n elves
```
![successful deployment](https://github.com/airavata-courses/CloudElves/blob/deployments/images/all-microservices-deployed.png)

_Note: The above deployment will install postgres database, rabbitmq and all the microservices part of **elves forecast** within kubernetes cluster. It will also create a namespace called 'elves' in which all the deployments take place. cleanup script ensures all the created resources are deleted promptly_
# Test cases:

1) 10 users requesting data.

2) 20 users requesting data.

Requests fail after certain downloads and a couple of plots.
There could be a possibility of reasons - 

a) When the entire application is running, each container has a restricted memory size. While giving multiple requests, it is possible that the when the files are being downloaded, the container memory is filled up quickly. As soon as the container memory is full, the container crashes, since it cannot hold more downloaded data. This causes some requests to fail.

b) At some point in time, sometimes the requests have restrictions itself, the SDK that we are using (NexradAWS), may not allow so many concurrent multiple requests. This could also be a possibility of the downloads failing itself rather than the container memory issue.

Our plan is to solve this problem by using a queueing service, where all the requests are streamlined and processed one after the other. For the container memory, there is a possibility where we can delete the old data that has not been looked up for a while.

# Architectural changes

Modified high level architectural diagram is as follows:
![successful deployment](https://github.com/airavata-courses/CloudElves/blob/deployments/images/new_arch.jpg)

# References

creating reports - https://jmeter.apache.org/usermanual/generating-dashboard.html
https://itnext.io/basic-postgres-database-in-kubernetes-23c7834d91ef

