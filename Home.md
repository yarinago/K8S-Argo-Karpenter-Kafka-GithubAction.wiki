# K8S-Argo-Karpenter-Kafka-GithubAction Wiki

This project has two environments, documented separately:

- **[[Local-Home]] — Local (k3d)**: the fully built-out GitOps stack running on k3d — Argo CD, Traefik, Strimzi Kafka, the split Prometheus/Grafana/Alertmanager/Loki monitoring stack, and the Splitwise demo app. Start here.
- **[[Aws-Home]] — AWS (Terraform/EKS/Karpenter)**: the same GitOps pattern on a real EKS cluster — Terraform-provisioned VPC/EKS, Karpenter node autoscaling, ALB/`external-dns` ingress, Secrets Manager + External Secrets, and the same Splitwise demo app running on real infrastructure with real cloud-scale incidents.
