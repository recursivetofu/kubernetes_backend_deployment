<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="150" />

# Deploy Backend with Kubernetes

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-eks4)

**Author:** shinee  

---

## Deploy Backend with Kubernetes

![Image](http://learn.nextwork.org/encouraged_purple_mysterious_cardamom/uploads/aws-compute-eks4_6cfb382f2)

---

## Introducing Today's Project!

In this project, I will deploy the backend of an application with Kubernetes. This project will start from scratch (i.e. launching an EC2 instance) all the way till having a live backend deployed.

### Tools and concepts

I used Kubernetes, ECR, kubectl, Docker, GitHub and eksctl to deploy the backend of an application.

Key concepts include using and applying manifest files, building Docker container images, pushing them into a container registery, in this case AWS ECR.

### Project reflection

This project took me approximately 2 hours.

The most challenging part was understanding the overall architecture, apaplying what is learnt from my CKAD exam theoretical knowledge into practice eg: creating the manifest files. 

My favourite part was seeing how Kubernetes can be used on AWS and verifying the deployment via the AWS EKS console and via CLI as well.

---

## Project Set Up

### Kubernetes cluster

To set up today's project, I launched a Kubernetes cluster. The cluster's role in this deployment is to be the control center for using Kubernetes and orchestrating all the containers that will be running the application we want to deploy.

### Backend code

I retrieved backend code by git cloning the repository so I have a local copy of the code in our EC2.
Pulling code is essential to this deployment because I need to access it to build a container image of our application so that Kubernetes will deploy it.

### Container image

Once I cloned the backend code, I built a container image because Kubernetes needs our application to be packaged as an image to deploy.

Without an image, it would be difficult for Kubernetes to deploy the applicaton consistently across a cluster.

I also pushed the container image to a container registry, which is storage space for container images in the cloud. ECR facilitates scaling for my deployment because Kubernetes can easily use whichever image is tagged 'latest' for each container it creates in the cluster.

---

## Manifest files

Kubernetes manifests are the instructions on how I would like Kubernetes to deploy, expose and run my containerised application. Manifests are helpful because it allows Kubernetes to repeat a deployment using the same instructions.

A Deployment manifest manages the creation/ setting up of a deployment resource that is responsible for creating containers/ rolling out updates across our EKS cluster. The container image URL in my Deployment manifest tells Kubernetes where my image is.

A Service resource exposes a deployed application to traffic.

My Service manifest sets up a NodePort that exposes my backend aplciation at port 8080 within the EKS Cluster.

![Image](http://learn.nextwork.org/encouraged_purple_mysterious_cardamom/uploads/aws-compute-eks4_b01876554)

---

## Backend Deployment!

To deploy my backend application, I applied the manifest file that was created. Applying the manifest flies means giving Kubernetes templates for creating the Deployment and Services resources to deploy and expose the application respectively.

### kubectl

kubectl is the command line tool for managing resources inside the cluster. I need this tool to deploy the application by creating the Deployment and Service resources.

I can't use eksctl for the job because that is for creating and managing the EKS cluster. While kubectl is for creating and managing resources inside the cluster.

![Image](http://learn.nextwork.org/encouraged_purple_mysterious_cardamom/uploads/aws-compute-eks4_6cfb382f2)

---

## Verifying Deployment

My extension for this project is to use the EKS console to verify our deployment. I had to set up IAM access policies because I don't have access to see my cluster's nodes by default

I set up access by running 'createiamidentitymapping' command in the terminal.

Once I gained access into my cluster's nodes, I discovered pods running inside each node. Pods are the smallest deployable unit and represent bundles fo containers.

Containers in a pod share the same network space and storage so they can communicate and share data more efficiently.

The EKS console shows you the events for each pod, where I could see a container image getting pulled and used to create a new container running the backend application.

This validated that the deployment was a success and the backend is deployed.

![Image](http://learn.nextwork.org/encouraged_purple_mysterious_cardamom/uploads/aws-compute-eks4_3b391f873)

---

---
