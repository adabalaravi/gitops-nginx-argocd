# GitOps Repo - NGINX on EKS with Argo CD

This repository contains a real-world GitOps structure to deploy NGINX to multiple EKS clusters using Argo CD.

## Structure
- `apps/nginx/base` : base Kubernetes manifests (Deployment/Service/Ingress)
- `apps/nginx/overlays/*` : environment overlays using Kustomize (dev/stage/prod)
- `appsets/nginx-appset.yaml` : ApplicationSet to deploy to multiple clusters

## Quick Apply (single cluster)
Point Argo CD Application to `apps/nginx/overlays/dev`.

## Multi-cluster
Update cluster names in `appsets/nginx-appset.yaml` and set the repo URL.
"# gitops-nginx-argocd" 
