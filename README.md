# Mini-project Kubernetes — PayMyBuddy (Manifests)

## Prerequisites
- Minikube
- kubectl
- Docker image: yannick0405/paymybuddy:v8

## Start Minikube
minikube start

## Prepare hostPath storage (/data on node)
minikube ssh "sudo mkdir -p /data/mysql /data/paymybuddy && sudo chmod -R 777 /data"

## Deploy
kubectl apply -f manifests/

## Check
kubectl -n paymybuddy get pods,svc
kubectl -n paymybuddy get pvc
kubectl get pv

## Access (NodePort)
minikube service -n paymybuddy paymybuddy --url
