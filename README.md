# vprofile Helm Chart

This repository contains a minimal Helm chart for deploying the VProfile application stack to Kubernetes.

## Chart structure

- Chart name: `vprofile`
- Chart directory: `helm/vprofile`
- Resource templates: deployments, services, ingress, PVC, and secrets

## Prerequisites

- Kubernetes cluster
- Helm 3.x
- AWS ALB ingress controller for the ingress resource

## Install

```bash
helm install vprofile ./helm/vprofile
```

## Upgrade

```bash
helm upgrade vprofile ./helm/vprofile
```

## Values

The chart exposes configuration in `helm/vprofile/values.yaml`, including the app, db, memcached, rabbitmq, ingress, secret, and Docker registry settings.

The ingress is enabled by default and configured for AWS ALB with TLS termination using ACM.
