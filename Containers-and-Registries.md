# Containers and Registries – Further Learning Resources  

## Azure Container Registry  
- [Azure Container Registry overview](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-intro)  
- [Azure Container Registry SKUs](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-skus)  
- [Authentication with Azure Container Registry](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-authentication)  
- [ACR roles and permissions](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-roles)  

---

## Push and Manage Container Images in ACR  
- [Quickstart: Build and push image to ACR](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-get-started-azure-cli)  
- [ACR Tasks overview](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tasks-overview)  
- [Build, push, and run container images in ACR](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tutorial-quick-task)  
- [Publish to Azure Container Registry with Azure Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/ecosystems/containers/publish-to-acr) 

### Demo Commands


```bash
# Create a new container registry
az acr create --resource-group <RESOURCE_GROUP_NAME> \
--name acrdemo$RANDOM --sku Standard


# Create a simple Dockerfile
echo "FROM mcr.microsoft.com/helloworld" > Dockerfile


# Build and push the image to ACR
az acr build --image sample/hello-world:v1 \
--registry <ACR_NAME> --file Dockerfile .


# Verify repositories and tags
az acr repository list -n <ACR_NAME> -o table
az acr repository show-tags -n <ACR_NAME> --repository sample/hello-world -o table


# Run the image directly from ACR
az acr run --registry <ACR_NAME> \
--cmd '$Registry/sample/hello-world:v1' /dev/null
``` 

---

## AKS and ACI as Deployment Targets  
- [Azure Kubernetes Service (AKS) overview](https://learn.microsoft.com/en-us/azure/aks/intro-kubernetes)  
- [Azure Container Instances (ACI) overview](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-overview)  
- [Deploy to AKS with Azure Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/ecosystems/kubernetes/deploy)  
- [ACI in Azure Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/ecosystems/containers/push-image)  

---

## Deploy Containers to AKS from ACR  
- [Integrate AKS with ACR](https://learn.microsoft.com/en-us/azure/aks/cluster-container-registry-integration)  
- [Deploy applications with kubectl and manifests](https://learn.microsoft.com/en-us/azure/aks/kubernetes-walkthrough)  
- [Kubernetes deployment strategies](https://learn.microsoft.com/en-us/azure/devops/pipelines/ecosystems/kubernetes/canary-demo)  
- [AKS CI/CD with Azure Pipelines](https://learn.microsoft.com/en-us/azure/architecture/guide/aks/aks-cicd-azure-pipelines)  

### Demo Commands


```bash
# Create AKS cluster with managed identity
AKS_NAME=aksdemo$RANDOM
az aks create --resource-group <RESOURCE_GROUP_NAME> \
--name $AKS_NAME --node-count 1 \
--enable-managed-identity \
--generate-ssh-keys


# Attach ACR so AKS can pull images securely
az aks update -n $AKS_NAME -g <RESOURCE_GROUP_NAME> --attach-acr <ACR_NAME>


# Get AKS credentials
az aks get-credentials -n $AKS_NAME -g <RESOURCE_GROUP_NAME>


# Capture the login server (e.g., acr12345.azurecr.io)
acrserver=$(az acr show -n $ACR_NAME --query loginServer -o tsv)


# helloapp.yaml (Deployment + Service)
cat > helloapp.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: helloapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: helloapp
  template:
    metadata:
      labels:
        app: helloapp
    spec:
      containers:
      - name: helloapp
        image: ${acrserver}/sample/hello-world:v1
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: helloapp-svc
spec:
  type: LoadBalancer
  selector:
    app: helloapp
  ports:
  - port: 80
    targetPort: 80
EOF


# Apply the manifest and watch for external IP
kubectl apply -f helloapp.yaml
kubectl get svc helloapp-svc --watch


# (Optional) Build a new version and roll out update
az acr build --image sample/hello-world:v2 \
--registry <ACR_NAME> --file Dockerfile .


kubectl set image deployment/helloapp \
helloapp=${acrserver}/sample/hello-world:v2
kubectl rollout status deployment/helloapp
