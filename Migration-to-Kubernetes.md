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
- View contexts and clusters associated available for kubectl to interact with
```
kubectl config view

apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: REDACTED
    server: https://api.app.jeremysandor.com
  name: app.jeremysandor.com
- cluster:
    certificate-authority: /Users/jeremysandor/.minikube/ca.crt
    server: https://192.167.99.102:8443
  name: minikube
contexts:
- context:
    cluster: app.jeremysandor.com
    user: app.jeremysandor.com
  name: app.jeremysandor.com
- context:
    cluster: minikube
    user: minikube
  name: minikube
current-context: app.jeremysandor.com
kind: Config
preferences: {}
users:
- name: app.jeremysandor.com
  user:
    client-certificate-data: REDACTED
    client-key-data: REDACTED
    password: REDACTED
    username: admin
- name: app.jeremysandor.com-basic-auth
  user:
    password: REDACTED
    username: admin
- name: minikube
  user:
    client-certificate: /Users/jeremysandor/.minikube/client.crt
    client-key: /Users/jeremysandor/.minikube/client.key
```

- Change kubectl contexts
```
kubectl config use-context app.jeremysandor.com
kubectl config use-context minikube
```

- list pods 
```
kubectl get pods

NAME                        READY     STATUS    RESTARTS   AGE
nginx-8647cffc9-8r6ls       1/1       Running   0          10d
nginx-8647cffc9-jbqf6       1/1       Running   0          10d
nginx-8647cffc9-wblvx       1/1       Running   0          10d
postgres-578bcbb4db-677tl   0/1       Pending   0          10d
ui-7cf87d6554-l5wts         1/1       Running   0          3h
ui-7cf87d6554-tnnqg         1/1       Running   0          3h
web-7f5fd95446-5ll2c        1/1       Running   0          2d
web-7f5fd95446-mb8m7        1/1       Running   0          2d
```

- describe pods
```
kubectl describe pods web-7f5fd95446-5ll2c
```

- list deployments
```
kubectl get deployments

NAME       DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
nginx      3         3         3            3           10d
postgres   1         1         1            0           10d
ui         2         2         2            2           3h
web        2         2         2            2           2d
```

- describe deployments
```
kubectl describe deployments nginx

Name:                   nginx
Namespace:              default
CreationTimestamp:      Tue, 17 Apr 2018 17:34:54 -0700
Labels:                 io.kompose.service=nginx
Annotations:            deployment.kubernetes.io/revision=1
                        kompose.cmd=kompose convert
                        kompose.version=1.11.0 ()
                        kubectl.kubernetes.io/last-applied-configuration={"apiVersion":"extensions/v1beta1","kind":"Deployment","metadata":{"annotations":{"kompose.cmd":"kompose convert","kompose.version":"1.11.0 ()"},"creat...
Selector:               io.kompose.service=nginx
Replicas:               3 desired | 3 updated | 3 total | 3 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  1 max unavailable, 1 max surge
Pod Template:
  Labels:  io.kompose.service=nginx
  Containers:
   nginx:
    Image:        jeremysandor/slackchamp_nginx:latest
    Port:         80/TCP
    Host Port:    0/TCP
    Environment:  <none>
    Mounts:       <none>
  Volumes:        <none>
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Available      True    MinimumReplicasAvailable
OldReplicaSets:  <none>
NewReplicaSet:   nginx-8647cffc9 (3/3 replicas created)
Events:          <none>

```

- list services
```
kubectl get services
```

- create or update deployment or service
```
kubectl apply -f ui-deployment.yaml
```

- expose a deployment (AWS)
```
kubectl expose deployment hello-world --type=LoadBalancer --name=my-service
```
- expose a deployment (minikube)
```
kubectl expose deployment nginx --target-port=80 --type=LoadBalancer
minikube service nginx --url
```

- 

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


