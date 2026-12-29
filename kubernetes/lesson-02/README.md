# Lesson 2 – Kubernetes Pods and Namespaces

## Overview
Hands-on Kubernetes exercises using a local Kind cluster.

## Technologies
- Kubernetes
- Kind
- Docker
- YAML
- kubectl
- NGINX

## Part 1: Pods and kubectl

- Created a Pod using a YAML manifest.
- Inspected Pod details using kubectl describe.
- Viewed container logs using kubectl logs.
- Entered a running container using kubectl exec.
- Practised labels and selectors.
- Created and deleted Kubernetes resources.

## Part 2: Namespaces Lab

Created two namespaces:
- dev
- prod

Created an NGINX Deployment named `web` in each namespace and exposed both using ClusterIP Services.

Verified both Services using:

`kubectl get svc -A`

Changed the default namespace to `dev` using kubectl config.

## Cross-Namespace Communication

Tested communication from a Pod in `dev` to the NGINX Service in `prod` using:

`wget -qO- http://web.prod`

Successfully received the NGINX welcome page.

## ResourceQuota

Created a ResourceQuota named `dev-quota`, limiting the namespace to five Pods.

Verified the quota:
- Pods used: 1
- Maximum Pods: 5

Deleted the `dev` namespace and verified that its resources were removed while `prod` remained active.

## Key Learning Outcomes

- Kubernetes Pods and Deployments.
- YAML manifests.
- Namespaces and resource isolation.
- Services and ClusterIP.
- Kubernetes internal DNS.
- ResourceQuota.
- Essential kubectl commands.
