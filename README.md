# Mini-project Kubernetes — PayMyBuddy (Manifests)

## Deploy
kubectl apply -f manifests/

## Check
kubectl -n paymybuddy get pods,svc

## Access (Minikube)
minikube service -n paymybuddy paymybuddy --url
