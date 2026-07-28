point's to so far dispaly here for better understanding of project Demostretion purpose. 

. this all appliction Deployment it run's on Kubernetes 
. it's use Minikube for reguirding application view 



deploy 3 tier application on kubernetes (K8s)

    > forntend . react
    > backend  . js
    > database . mongoDB

. create each more docker container 

    > forntend . react   - Docker-image then  create Pod 
    > backend  . js      - Docker-image then  create Pod
    > database . mongoDB - Docker-image then  create Pod
        
Note: always Pods are run onto Docker image base container's 

. create Deployment for each Docker pods inside run's (Container"s)

    > forntend . react   - Docker-image then  create Pod  >> Create Delpoyment 
    > backend  . js      - Docker-image then  create Pod  >> Create Delpoyment
    > database . mongoDB - Docker-image then  create Pod  >> Create Delpoyment


. create Service's for each pod's 

    > forntend . react   - Docker-image then  create Pod  >> Create Delpoyment >>> Create Service 
    > backend  . js      - Docker-image then  create Pod  >> Create Delpoyment >>> Create Service
    > database . mongoDB - Docker-image then  create Pod  >> Create Delpoyment >>> Create Service

. add ingress for each sevice it able to communicate and shear Data connectivity 

    > forntend . react   .. ADD ingress
    > backend  . js      .. ADD ingress
    > database . mongoDB .. ADD ingress










