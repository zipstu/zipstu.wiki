**High Level Issue:** docker cloud swarm managment is being discontinued. After some testing and validation, here is the plan for migration to kubernetes. Got the stack running again using the following tools. 

todo: to tear down and re-do following steps, with better notes

## kops
- kops makes it dead simple to provision a cluster on aws (or elsewhere). AWS tutorial: https://github.com/kubernetes/kops/blob/master/docs/aws.md

## kompose
- coming from docker cloud running in swarm mode, i had a docker-compose file that set up all of my services. `kompose --file docker-voting.yml convert` gave me a set of kubernetes services and deployments that referenced my docker images
- https://kubernetes.io/docs/tools/kompose/user-guide/#kompose-convert
- i probably won't use this in the future, but it was very helpful to understanding what was needed to replicate the service that i had running

## kubectl
- kubectl is the command line tool to deploy and manage kubernetes applications
- lot's of helpful commands here: https://kubernetes.io/docs/tasks/run-application/run-stateless-application-deployment/

### useful kubectl commands
View contexts and clusters associated available for kubectl to interact with
```
kubectl config view
```

Change kubectl contexts
```
kubectl config use-context app.jeremysandor.com
kubectl config use-context minikube
```

## minikube
Useful for local development
Docs: https://kubernetes.io/docs/getting-started-guides/minikube/

Start minikube
```
minkube start
```

View dashboard
```
minikube dashboard
```

Stop minikube
```
minikube stop
```

## amazon rds
- i had postgres running. decided to offload this work to amazon rds


