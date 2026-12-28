# VProfile Helm Chart

This repository contains Kubernetes manifests in `kubedefs/` and a Helm chart at `helm/vprofile`.

## Install

```sh
helm install vprofile ./helm/vprofile
```

The chart uses an internet-facing AWS ALB ingress by default. Update `ingress.host` in `helm/vprofile/values.yaml` to the DNS name routed to the ALB. The configured ACM certificate must exist in the ALB's AWS region.

## Configure

Override chart settings with a values file or `--set`. Images and tags are separate values, and all image tags default to `latest`. The database PVC uses the AWS EBS `gp2` storage class by default.

Set registry credentials and enable the pull secret when using private images:

```sh
helm upgrade --install vprofile ./helm/vprofile \
  --set dockerregistry.enabled=true \
  --set dockerregistry.server=https://index.docker.io/v1/ \
  --set dockerregistry.username=YOUR_USERNAME \
  --set dockerregistry.password=YOUR_PASSWORD \
  --set dockerregistry.email=YOUR_EMAIL
```

The registry pull secret is attached to the app and database deployments only.