Project 4

# Deploying Custos on Jetstream 

* Spawn four instances on Jetstream 1 of medium size
* Install Rancher on one of the instances . 



***
To install Rancher please refer to our peer team Terra's writeup : https://github.com/airavata-courses/terra/wiki/Installing-Rancher---Step--1

Only difference is that it is Jetstream 1 , so you would need to generate the ssh password yourself using 
* sudo passwd "username"

Replace your username in the above command.



* Make a k8s cluster : Again refer to https://github.com/airavata-courses/terra/wiki/Step-2:-Setting-up-Kubernetes-cluster-using-Rancher

While adding the nodes to the cluster, choose the **calico network**

***


Now that your Rancher and cluster are done, login to the master node .

* Create Namespaces : Custos, Keycloak, Vault

* Install helm:
               **https://helm.sh/docs/intro/install/**


> git clone https://github.com/airavata-courses/DSDummies.git

> git checkout project-4

On all the nodes , 
sudo mkdir /bitnami
sudo mkdir /bitnami/mysql
sudo mkdir /bitnami/postgresql
sudo mkdir /hashicorp
sudo mkdir /hashicorp/consul
sudo mkdir /hashicorp/consul/data

chmod 777 -R /hashicorp

Make sure you change the permissions for all directories for hashicorp/consul/data


## Deploy cert-manager 
> kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.8.0/cert-manager.yaml

check 
> **kubectl get all -n cert-manager**

All the pods should be in running phase. If not , there would be an error so check the kubectl logs to debug the issue. 

It should look like this : 
![After cert-manager installation](https://github.com/airavata-courses/DSDummies/blob/project-4/CUSTOS/custos_deploy/cert-manager/After%20installing%20cert_manager.jpeg)
### Create ClusterIssuer

> kubectl apply -f issuer.yaml


## Deploy keycloak 


