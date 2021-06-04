<link rel="stylesheet" type="text/css" href="auto-number-title.css" />

# Create development VPC manually<br>
## Creating a custom mode network griffin-dev-vpc  

```
gcloud compute networks create griffin-dev-vpc \
     --subnet-mode=custom
```

Creating a custom mode network griffin-dev-mgmt
```
gcloud compute networks subnets create griffin-dev-mgmt \
     --network=griffin-dev-vpc \
     --range=192.168.32.0/20 \
     --region=us-east1
```

    * Creating a custom mode network griffin-dev-mgmt
```
gcloud compute networks subnets create griffin-dev-mgmt \
     --network=griffin-dev-vpc \
     --range=192.168.32.0/20 \
     --region=us-east1
```
2. Create production VPC using Deployment Manager
3. Create bastion host
4. Create and configure Cloud SQL Instance
5. Create Kubernetes cluster
6. Prepare the Kubernetes cluster
7. Create a WordPress deployment
8. Enable monitoring
9. Provide access for an additional engineer