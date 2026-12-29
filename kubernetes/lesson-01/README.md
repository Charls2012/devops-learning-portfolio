# Kubernetes Lesson 1 – Cluster Architecture and Components

## Overview
Hands-on introduction to Kubernetes architecture using a local Kind cluster.

## Technologies
- Kubernetes
- Kind
- Docker
- Linux
- kubectl
- containerd

## Cluster Setup

Created a local Kubernetes cluster using Kind with three nodes:

- lesson1-control-plane
- lesson1-worker
- lesson1-worker2

Verified that all nodes were in Ready status using:

`kubectl get nodes`

## Kubernetes Architecture

Studied the main Kubernetes components.

### Control Plane
- kube-apiserver: exposes the Kubernetes API.
- etcd: stores cluster data and configuration.
- kube-scheduler: assigns Pods to nodes.
- kube-controller-manager: manages controllers and desired state.

### Worker Node Components
- kubelet: manages Pods on each node.
- kube-proxy: handles Service networking.
- containerd: container runtime.

### Cluster Add-ons
- CoreDNS: provides DNS-based service discovery.
- kindnet: provides Pod networking in the local Kind cluster.

## Practical Exercises

### NGINX Deployment
Created an NGINX Deployment with three replicas.

Verified the Pods using:

`kubectl get pods`

### Self-Healing Test
Deleted one Pod and observed Kubernetes automatically create a replacement.

This demonstrated Kubernetes self-healing behaviour.

## Cluster Inspection

Inspected Kubernetes system components using:

- `kubectl get nodes`
- `kubectl get pods -A`
- `kubectl cluster-info`
- `kubectl config current-context`
- `kubectl config view --minify`

Also inspected control plane manifests and running containers inside the Kind control-plane node.

## Key Learning Outcomes

- Kubernetes cluster architecture.
- Control Plane and Worker Nodes.
- Kubernetes components and responsibilities.
- Desired state and self-healing.
- Local cluster creation using Kind.
- Basic cluster inspection with kubectl.
