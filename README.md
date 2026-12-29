#  Kubernetes Ecosystem Schema Catalog

<!-- stats:start -->
![Projects](https://img.shields.io/badge/Projects-132-2088FF?style=flat-square) ![Schemas](https://img.shields.io/badge/Schemas-9%2C763-3FB950?style=flat-square) ![Catalog size](https://img.shields.io/badge/Catalog%20size-695%20MB-8957E5?style=flat-square)
<!-- stats:end -->

A hosted catalog of JSON Schemas and LLM-optimized indexes for Kubernetes and the CNCF Ecosystem,
generated with [flux-schema](https://github.com/fluxcd/flux-schema) and refreshed daily from
upstream stable releases.

## Using the catalog for validation

The catalog is served from Cloudflare's global network at
[schemas.fluxoperator.dev](https://schemas.fluxoperator.dev), where you can
also search and browse every project and their schemas.

```shell
flux schema validate ./manifests -s ecosystem
```

The `ecosystem` schema location expands to
`https://schemas.fluxoperator.dev/catalog`.

The catalog also keeps versioned snapshots for the six most recent minor
releases of Kubernetes, OpenShift and Flux, so validation can be pinned to
the minors your clusters run; see
[Kubernetes versioning](https://schemas.fluxoperator.dev/cli#versions).

See the [CLI guide](https://schemas.fluxoperator.dev/cli) for installation,
CI usage and configuration.

## Explaining fields without a cluster

The `explain` command is like `kubectl explain` without a cluster at
hand (AI agents get the same capability through the MCP server below):

```shell
flux schema explain -s ecosystem hr.spec.dependsOn
```

```text
GROUP:      helm.toolkit.fluxcd.io
KIND:       HelmRelease
VERSION:    v2

FIELD: dependsOn <[]Object>

DESCRIPTION:
    DependsOn may contain a DependencyReference slice with references to
    HelmRelease resources that must be ready before this HelmRelease can be
    reconciled.
...
```

Add `--recursive` to print nested fields, and `--api-version` to pick a
specific group/version when a kind is served by more than one.

## MCP Server for AI agents

The catalog is exposed as a remote MCP server (streamable HTTP, no
authentication) at `https://schemas.fluxoperator.dev/mcp`. It gives AI agents
an offline replacement for `kubectl explain`, backed by the `.fields.txt`
[field indexes](https://github.com/fluxcd/flux-schema/blob/main/docs/field-index.md)
that ship alongside every schema.

To use it, add the MCP config to your project's `.mcp.json`:

```json
{
  "mcpServers": {
    "flux-schema-catalog": {
      "type": "http",
      "url": "https://schemas.fluxoperator.dev/mcp"
    }
  }
}
```

See the [AI agents guide](https://schemas.fluxoperator.dev/agents) for the
available tools and per-client setup instructions.

## Catalog

Each project's ID names its provenance manifest, which pins the upstream
commit and the digests of the generated files. The manifests are signed with
[GitHub Artifact Attestations](https://github.com/controlplaneio-fluxcd/schema-catalog/attestations)
and can be verified with the GitHub CLI:

```shell
curl -sO https://schemas.fluxoperator.dev/history/<ID>.json
gh attestation verify <ID>.json -R controlplaneio-fluxcd/schema-catalog
```

<!-- versions:start -->
### Platform

| Project | ID | Version | Schemas | Updated |
| --- | --- | --- | --- | --- |
| [Kubernetes](https://schemas.fluxoperator.dev/p/kubernetes) | `kubernetes` | v1.38.0 | 103 | 2026-12-17 |
| [OpenShift](https://schemas.fluxoperator.dev/p/openshift) | `openshift` | v4.22 | 138 | 2026-11-20 |

### Provisioning

| Project | ID | Version | Schemas | Updated |
| --- | --- | --- | --- | --- |
| [1Password Operator](https://schemas.fluxoperator.dev/p/onepassword-operator) | `onepassword-operator` | v1.12.1 | 1 | 2026-11-20 |
| [Accurate](https://schemas.fluxoperator.dev/p/accurate) | `accurate` | v2.2.0 | 1 | 2026-12-17 |
| [AWS ACK Runtime](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-runtime` | v0.69.0 | 2 | 2026-12-11 |
| [AWS ACM Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-acm` | v1.13.0 | 4 | 2026-12-11 |
| [AWS API Gateway v2 Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-apigatewayv2` | v1.10.0 | 9 | 2026-12-11 |
| [AWS CloudFront Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-cloudfront` | v1.12.0 | 9 | 2026-12-11 |
| [AWS CloudWatch Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-cloudwatch` | v1.13.1 | 3 | 2026-12-12 |
| [AWS CloudWatch Logs Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-cloudwatchlogs` | v1.12.0 | 6 | 2026-12-11 |
| [AWS DynamoDB Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-dynamodb` | v1.17.1 | 3 | 2026-12-24 |
| [AWS EC2 Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-ec2` | v1.28.0 | 20 | 2026-12-18 |
| [AWS ECR Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-ecr` | v1.13.0 | 3 | 2026-12-11 |
| [AWS EFS Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-efs` | v1.10.0 | 3 | 2026-12-11 |
| [AWS EKS Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-eks` | v1.29.2 | 8 | 2026-12-24 |
| [AWS Elastic Load Balancing v2 Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-elbv2` | v1.13.0 | 4 | 2026-12-11 |
| [AWS ElastiCache Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-elasticache` | v1.14.0 | 9 | 2026-12-11 |
| [AWS EventBridge Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-eventbridge` | v1.11.0 | 4 | 2026-12-11 |
| [AWS IAM Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-iam` | v1.14.0 | 9 | 2026-12-11 |
| [AWS Kinesis Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-kinesis` | v1.9.0 | 1 | 2026-12-11 |
| [AWS KMS Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-kms` | v1.9.0 | 3 | 2026-12-11 |
| [AWS Lambda Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-lambda` | v1.21.0 | 7 | 2026-12-11 |
| [AWS MemoryDB Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-memorydb` | v1.11.0 | 6 | 2026-12-11 |
| [AWS OpenSearch Service Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-opensearchservice` | v1.11.1 | 3 | 2026-12-12 |
| [AWS Prometheus Service Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-prometheusservice` | v1.11.0 | 4 | 2026-12-11 |
| [AWS RDS Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-rds` | v1.16.1 | 10 | 2026-12-18 |
| [AWS Route 53 Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-route53` | v1.10.0 | 3 | 2026-12-11 |
| [AWS S3 Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-s3` | v1.17.0 | 1 | 2026-12-11 |
| [AWS SageMaker Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-sagemaker` | v1.15.1 | 26 | 2026-12-12 |
| [AWS Secrets Manager Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-secretsmanager` | v1.10.0 | 1 | 2026-12-11 |
| [AWS SNS Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-sns` | v1.15.0 | 4 | 2026-12-11 |
| [AWS SQS Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-sqs` | v1.11.0 | 1 | 2026-12-11 |
| [AWS WAFv2 Controller](https://schemas.fluxoperator.dev/p/aws-ack) | `ack-wafv2` | v1.11.0 | 3 | 2026-12-11 |
| [Azure Service Operator](https://schemas.fluxoperator.dev/p/azure-service-operator) | `azure-service-operator` | v2.23.0 | 1736 | 2026-11-30 |
| [Banlieue](https://schemas.fluxoperator.dev/p/banlieue) | `banlieue` | v0.7.8 | 25 | 2026-12-29 |
| [Capsule](https://schemas.fluxoperator.dev/p/capsule) | `capsule` | v0.16.1 | 13 | 2026-12-24 |
| [Cert Manager](https://schemas.fluxoperator.dev/p/cert-manager) | `cert-manager` | v1.22.0 | 6 | 2026-12-18 |
| [Cluster API](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api` | v1.15.1 | 36 | 2026-12-18 |
| [Cluster API Add-on Provider Helm](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api-addon-provider-helm` | v0.6.6 | 2 | 2026-11-20 |
| [Cluster API AWS](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api-provider-aws` | v2.13.1 | 37 | 2026-11-20 |
| [Cluster API Azure](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api-provider-azure` | v1.29.0 | 28 | 2026-12-24 |
| [Cluster API GCP](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api-provider-gcp` | v1.14.0 | 13 | 2026-12-24 |
| [Cluster API Hetzner](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api-provider-hetzner` | v1.1.15 | 11 | 2026-12-10 |
| [Cluster API k0smotron Bootstrap](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api-provider-k0smotron-bootstrap` | v2.3.5 | 6 | 2026-12-24 |
| [Cluster API k0smotron Control Plane](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api-provider-k0smotron-control-plane` | v2.3.5 | 12 | 2026-12-24 |
| [Cluster API k0smotron Infrastructure](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api-provider-k0smotron-infrastructure` | v2.3.5 | 10 | 2026-12-24 |
| [Cluster API Metal3](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api-provider-metal3` | v1.15.0 | 18 | 2026-12-24 |
| [Cluster API Nutanix](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api-provider-nutanix` | v1.10.4 | 8 | 2026-11-25 |
| [Cluster API OpenStack](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api-provider-openstack` | v0.15.2 | 11 | 2026-11-20 |
| [Cluster API Operator](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api-operator` | v0.30.1 | 7 | 2026-11-20 |
| [Cluster API RKE2 Bootstrap](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api-provider-rke2-bootstrap` | v0.27.4 | 4 | 2026-12-06 |
| [Cluster API RKE2 Control Plane](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api-provider-rke2-control-plane` | v0.27.4 | 4 | 2026-12-06 |
| [Cluster API vSphere](https://schemas.fluxoperator.dev/p/cluster-api) | `cluster-api-provider-vsphere` | v1.18.0 | 16 | 2026-12-24 |
| [Crossplane](https://schemas.fluxoperator.dev/p/crossplane) | `crossplane` | v2.5.0 | 25 | 2026-11-25 |
| [External Secrets](https://schemas.fluxoperator.dev/p/external-secrets) | `external-secrets` | v3.0.0 | 25 | 2026-12-24 |
| [Falco Operator](https://schemas.fluxoperator.dev/p/falco-operator) | `falco-operator` | v0.5.0 | 6 | 2026-11-20 |
| [GCP Config Connector](https://schemas.fluxoperator.dev/p/config-connector) | `config-connector` | v1.163.0 | 947 | 2026-12-15 |
| [Image Scanner Operator](https://schemas.fluxoperator.dev/p/image-scanner-operator) | `image-scanner-operator` | v0.16.43 | 1 | 2026-12-29 |
| [Keycloak Operator](https://schemas.fluxoperator.dev/p/keycloak) | `keycloak` | 26.8.4 | 6 | 2026-12-24 |
| [kro](https://schemas.fluxoperator.dev/p/kro) | `kro` | v0.10.0 | 3 | 2026-11-20 |
| [Kubescape Operator](https://schemas.fluxoperator.dev/p/kubescape-operator) | `kubescape-operator` | 1.43.0 | 5 | 2026-12-18 |
| [Kubewarden](https://schemas.fluxoperator.dev/p/kubewarden) | `kubewarden` | v1.40.0 | 8 | 2026-12-24 |
| [Kyverno](https://schemas.fluxoperator.dev/p/kyverno) | `kyverno` | v1.20.0 | 47 | 2026-11-20 |
| [OPA Gatekeeper](https://schemas.fluxoperator.dev/p/gatekeeper) | `gatekeeper` | v3.24.0 | 29 | 2026-12-09 |
| [OpenReports](https://schemas.fluxoperator.dev/p/openreports) | `openreports` | v0.2.1 | 2 | 2026-11-20 |
| [Rancher Elemental Operator](https://schemas.fluxoperator.dev/p/rancher-elemental-operator) | `rancher-elemental-operator` | v1.9.2 | 9 | 2026-11-20 |
| [Rancher Turtles](https://schemas.fluxoperator.dev/p/rancher-turtles) | `rancher-turtles` | v0.28.1 | 2 | 2026-12-12 |
| [Sealed Secrets](https://schemas.fluxoperator.dev/p/sealed-secrets) | `sealed-secrets` | v0.41.2 | 1 | 2026-11-20 |
| [Secrets Store CSI Driver](https://schemas.fluxoperator.dev/p/secrets-store-csi-driver) | `secrets-store-csi-driver` | v1.6.2 | 4 | 2026-11-20 |
| [Sigstore Policy Controller](https://schemas.fluxoperator.dev/p/sigstore-policy-controller) | `sigstore-policy-controller` | v0.15.1 | 3 | 2026-11-20 |
| [SPIRE Controller Manager](https://schemas.fluxoperator.dev/p/spire-controller-manager) | `spire-controller-manager` | v0.7.1 | 4 | 2026-11-20 |
| [Trivy Operator](https://schemas.fluxoperator.dev/p/trivy-operator) | `trivy-operator` | v0.37.0 | 12 | 2026-12-08 |
| [Trust Manager](https://schemas.fluxoperator.dev/p/trust-manager) | `trust-manager` | v0.26.0 | 2 | 2026-11-20 |
| [Upbound AWS Provider](https://schemas.fluxoperator.dev/p/provider-upjet-aws) | `provider-upjet-aws` | v2.11.0 | 2514 | 2026-12-25 |
| [Upbound Azure Provider](https://schemas.fluxoperator.dev/p/provider-upjet-azure) | `provider-upjet-azure` | v3.0.0 | 1707 | 2026-12-11 |
| [Upbound GCP Provider](https://schemas.fluxoperator.dev/p/provider-upjet-gcp) | `provider-upjet-gcp` | v3.2.0 | 899 | 2026-12-09 |
| [Vault Secrets Operator](https://schemas.fluxoperator.dev/p/vault-secrets-operator) | `vault-secrets-operator` | v1.6.2 | 8 | 2026-11-20 |

### Runtime

| Project | ID | Version | Schemas | Updated |
| --- | --- | --- | --- | --- |
| [Amazon VPC CNI Network Policy Controller](https://schemas.fluxoperator.dev/p/amazon-network-policy-controller) | `amazon-network-policy-controller` | v1.1.13 | 4 | 2026-12-17 |
| [Amazon VPC Resource Controller](https://schemas.fluxoperator.dev/p/amazon-vpc-resource-controller) | `amazon-vpc-resource-controller` | v1.7.2 | 2 | 2026-11-20 |
| [Antrea](https://schemas.fluxoperator.dev/p/antrea) | `antrea` | v2.8.0 | 23 | 2026-12-18 |
| [Calico](https://schemas.fluxoperator.dev/p/calico) | `calico` | v3.33.1 | 22 | 2026-11-20 |
| [Cilium](https://schemas.fluxoperator.dev/p/cilium) | `cilium` | v1.20.6 | 30 | 2026-12-18 |
| [Container Object Storage Interface](https://schemas.fluxoperator.dev/p/cosi) | `cosi` | v0.3.0-rc1 | 5 | 2026-12-24 |
| [CSI External Snapshotter](https://schemas.fluxoperator.dev/p/external-snapshotter) | `external-snapshotter` | v8.7.1 | 15 | 2026-11-24 |
| [Garage Operator](https://schemas.fluxoperator.dev/p/garage-operator) | `garage-operator` | v0.10.0 | 13 | 2026-12-24 |
| [Kube-OVN](https://schemas.fluxoperator.dev/p/kube-ovn) | `kube-ovn` | v1.17.5 | 25 | 2026-12-24 |
| [Longhorn](https://schemas.fluxoperator.dev/p/longhorn) | `longhorn` | v1.13.1 | 28 | 2026-12-15 |
| [Multi-Cluster Services API](https://schemas.fluxoperator.dev/p/mcs-api) | `mcs-api` | v0.5.2 | 4 | 2026-11-20 |
| [Multus CNI](https://schemas.fluxoperator.dev/p/multus-cni) | `multus-cni` | v4.3.2 | 1 | 2026-11-20 |
| [Network Policy API](https://schemas.fluxoperator.dev/p/network-policy-api) | `network-policy-api` | v0.3.1 | 2 | 2026-11-20 |
| [NVIDIA GPU Operator](https://schemas.fluxoperator.dev/p/nvidia-gpu-operator) | `nvidia-gpu-operator` | v26.7.3 | 5 | 2026-11-20 |
| [NVIDIA Network Operator](https://schemas.fluxoperator.dev/p/nvidia-network-operator) | `nvidia-network-operator` | v26.10.1 | 5 | 2026-12-11 |
| [OVN-Kubernetes](https://schemas.fluxoperator.dev/p/ovn-kubernetes) | `ovn-kubernetes` | v1.4.0 | 13 | 2026-11-20 |
| [Rook](https://schemas.fluxoperator.dev/p/rook) | `rook` | v1.21.5 | 21 | 2026-12-24 |
| [Skupper](https://schemas.fluxoperator.dev/p/skupper) | `skupper` | 2.3.0 | 12 | 2026-11-20 |
| [Spiderpool](https://schemas.fluxoperator.dev/p/spiderpool) | `spiderpool` | v1.3.0 | 6 | 2026-11-20 |
| [Submariner](https://schemas.fluxoperator.dev/p/submariner) | `submariner` | v0.25.0 | 9 | 2026-11-20 |
| [Submariner Operator](https://schemas.fluxoperator.dev/p/submariner) | `submariner-operator` | v0.25.0 | 3 | 2026-11-20 |
| [Tailscale](https://schemas.fluxoperator.dev/p/tailscale) | `tailscale` | v1.106.7 | 8 | 2026-12-17 |
| [Tigera Operator](https://schemas.fluxoperator.dev/p/calico) | `tigera-operator` | v3.33.1 | 9 | 2026-11-20 |
| [Velero](https://schemas.fluxoperator.dev/p/velero) | `velero` | v1.19.0 | 11 | 2026-11-24 |

### Orchestration & Management

| Project | ID | Version | Schemas | Updated |
| --- | --- | --- | --- | --- |
| [Agentgateway](https://schemas.fluxoperator.dev/p/agentgateway) | `agentgateway` | v1.8.1 | 4 | 2026-12-02 |
| [AWS Load Balancer Controller](https://schemas.fluxoperator.dev/p/aws-load-balancer-controller) | `aws-load-balancer-controller` | v3.8.0 | 11 | 2026-12-15 |
| [Bindy](https://schemas.fluxoperator.dev/p/bindy) | `bindy` | v0.8.3 | 13 | 2026-11-20 |
| [Cloudflare Gateway Controller](https://schemas.fluxoperator.dev/p/cloudflare-gateway-controller) | `cloudflare-gateway-controller` | v0.17.1 | 2 | 2026-12-29 |
| [Cluster Inventory API](https://schemas.fluxoperator.dev/p/cluster-inventory-api) | `cluster-inventory-api` | v0.2.0 | 4 | 2026-11-20 |
| [Envoy Gateway](https://schemas.fluxoperator.dev/p/envoy-gateway) | `envoy-gateway` | v1.10.1 | 8 | 2026-12-10 |
| [ExternalDNS](https://schemas.fluxoperator.dev/p/external-dns) | `external-dns` | v0.24.0 | 2 | 2026-11-20 |
| [Gateway API](https://schemas.fluxoperator.dev/p/gateway-api) | `gateway-api` | v1.7.1 | 23 | 2026-12-24 |
| [Gateway API Inference Extension](https://schemas.fluxoperator.dev/p/gateway-api-inference-extension) | `gateway-api-inference-extension` | v1.6.2 | 2 | 2026-11-20 |
| [Istio](https://schemas.fluxoperator.dev/p/istio) | `istio` | 1.32.2 | 33 | 2026-12-18 |
| [JobSet](https://schemas.fluxoperator.dev/p/jobset) | `jobset` | v0.13.1 | 1 | 2026-11-20 |
| [Karmada](https://schemas.fluxoperator.dev/p/karmada) | `karmada` | v1.19.2 | 19 | 2026-12-01 |
| [Karpenter](https://schemas.fluxoperator.dev/p/karpenter) | `karpenter` | v1.16.0 | 4 | 2026-12-25 |
| [Karpenter AWS](https://schemas.fluxoperator.dev/p/karpenter) | `karpenter-aws` | v1.16.0 | 1 | 2026-12-25 |
| [Karpenter Azure](https://schemas.fluxoperator.dev/p/karpenter) | `karpenter-azure` | v1.15.2 | 2 | 2026-11-20 |
| [Karpenter Cluster API](https://schemas.fluxoperator.dev/p/karpenter) | `karpenter-provider-cluster-api` | v0.3.0 | 1 | 2026-12-06 |
| [Karpenter IBM Cloud](https://schemas.fluxoperator.dev/p/karpenter) | `karpenter-provider-ibm-cloud` | v1.0.5 | 1 | 2026-11-20 |
| [KEDA](https://schemas.fluxoperator.dev/p/keda) | `keda` | v2.21.2 | 6 | 2026-12-17 |
| [kgateway](https://schemas.fluxoperator.dev/p/kgateway) | `kgateway` | v2.5.3 | 7 | 2026-12-18 |
| [kjob](https://schemas.fluxoperator.dev/p/kjob) | `kjob` | v0.1.0 | 5 | 2026-11-20 |
| [KubeEdge](https://schemas.fluxoperator.dev/p/kubeedge) | `kubeedge` | v1.23.1 | 18 | 2026-11-20 |
| [KubeRay](https://schemas.fluxoperator.dev/p/kuberay) | `kuberay` | v1.8.0 | 7 | 2026-11-26 |
| [Kueue](https://schemas.fluxoperator.dev/p/kueue) | `kueue` | v0.21.2 | 11 | 2026-12-18 |
| [Kuma](https://schemas.fluxoperator.dev/p/kuma) | `kuma` | v3.0.1 | 32 | 2026-11-20 |
| [KWOK](https://schemas.fluxoperator.dev/p/kwok) | `kwok` | v0.8.0 | 12 | 2026-11-20 |
| [LeaderWorkerSet](https://schemas.fluxoperator.dev/p/lws) | `lws` | v1.1.0 | 3 | 2026-12-06 |
| [Linkerd](https://schemas.fluxoperator.dev/p/linkerd) | `linkerd` | 26.12.5 | 19 | 2026-12-24 |
| [MetalLB](https://schemas.fluxoperator.dev/p/metallb) | `metallb` | v0.16.2 | 10 | 2026-11-20 |
| [NFD NodeResourceTopology](https://schemas.fluxoperator.dev/p/node-feature-discovery) | `node-feature-discovery-nrt` | v0.20.1 | 2 | 2026-11-20 |
| [Node Feature Discovery](https://schemas.fluxoperator.dev/p/node-feature-discovery) | `node-feature-discovery` | v0.20.1 | 3 | 2026-11-20 |
| [Rancher System Upgrade Controller](https://schemas.fluxoperator.dev/p/rancher-system-upgrade-controller) | `rancher-system-upgrade-controller` | v0.21.1 | 1 | 2026-11-20 |
| [Traefik](https://schemas.fluxoperator.dev/p/traefik) | `traefik` | v3.8.3 | 10 | 2026-12-18 |
| [Vertical Pod Autoscaler](https://schemas.fluxoperator.dev/p/vertical-pod-autoscaler) | `vertical-pod-autoscaler` | 1.8.1 | 4 | 2026-11-20 |
| [Volcano](https://schemas.fluxoperator.dev/p/volcano) | `volcano` | v1.16.1 | 10 | 2026-11-26 |
| [Volcano JobFlow](https://schemas.fluxoperator.dev/p/volcano) | `volcano-jobflow` | v1.16.1 | 2 | 2026-11-26 |

### App Definition & Development

| Project | ID | Version | Schemas | Updated |
| --- | --- | --- | --- | --- |
| [Actions Runner Controller](https://schemas.fluxoperator.dev/p/actions-runner-controller) | `actions-runner-controller` | 0.15.1 | 9 | 2026-11-20 |
| [AIBrix](https://schemas.fluxoperator.dev/p/aibrix) | `aibrix` | v0.8.0 | 10 | 2026-11-20 |
| [Altinity ClickHouse Operator](https://schemas.fluxoperator.dev/p/altinity-clickhouse-operator) | `altinity-clickhouse-operator` | 0.28.1 | 7 | 2026-12-29 |
| [Argo CD](https://schemas.fluxoperator.dev/p/argo) | `argo-cd` | v3.6.7 | 3 | 2026-12-16 |
| [Argo Events](https://schemas.fluxoperator.dev/p/argo) | `argo-events` | v1.9.14 | 3 | 2026-12-15 |
| [Argo Rollouts](https://schemas.fluxoperator.dev/p/argo) | `argo-rollouts` | v1.11.0 | 5 | 2026-12-10 |
| [Argo Workflows](https://schemas.fluxoperator.dev/p/argo) | `argo-workflows` | v4.1.8 | 8 | 2026-12-24 |
| [CloudNativePG](https://schemas.fluxoperator.dev/p/cloudnative-pg) | `cloudnative-pg` | v1.31.0 | 11 | 2026-12-11 |
| [CNPG Barman Cloud Plugin](https://schemas.fluxoperator.dev/p/cloudnative-pg) | `plugin-barman-cloud` | v0.16.0 | 1 | 2026-11-20 |
| [Crunchy Postgres Operator](https://schemas.fluxoperator.dev/p/crunchy-postgres-operator) | `crunchy-postgres-operator` | v6.0.2 | 4 | 2026-11-20 |
| [Dapr](https://schemas.fluxoperator.dev/p/dapr) | `dapr` | v1.19.3 | 8 | 2026-12-06 |
| [Dragonfly Operator](https://schemas.fluxoperator.dev/p/dragonfly-operator) | `dragonfly-operator` | v1.9.0 | 1 | 2026-12-11 |
| [Flagger](https://schemas.fluxoperator.dev/p/flagger) | `flagger` | v1.45.0 | 3 | 2026-11-20 |
| [Flux](https://schemas.fluxoperator.dev/p/flux) | `flux` | v2.10.2 | 17 | 2026-12-11 |
| [Flux Operator](https://schemas.fluxoperator.dev/p/flux-operator) | `flux-operator` | v0.65.0 | 4 | 2026-12-11 |
| [k3s Helm Controller](https://schemas.fluxoperator.dev/p/k3s-helm-controller) | `k3s-helm-controller` | v0.17.13 | 2 | 2026-12-24 |
| [Kargo](https://schemas.fluxoperator.dev/p/kargo) | `kargo` | v1.12.10 | 11 | 2026-12-24 |
| [Knative Eventing](https://schemas.fluxoperator.dev/p/knative) | `knative-eventing` | v1.24.1 | 20 | 2026-12-02 |
| [Knative Serving](https://schemas.fluxoperator.dev/p/knative) | `knative-serving` | v1.24.2 | 12 | 2026-12-09 |
| [KServe](https://schemas.fluxoperator.dev/p/kserve) | `kserve` | v0.21.0 | 6 | 2026-11-20 |
| [KServe LLM](https://schemas.fluxoperator.dev/p/kserve) | `kserve-llmisvc` | v0.21.0 | 4 | 2026-11-20 |
| [Kubeflow Notebooks](https://schemas.fluxoperator.dev/p/kubeflow) | `notebook-controller` | v1.11.1 | 3 | 2026-11-20 |
| [Kubeflow Pipelines](https://schemas.fluxoperator.dev/p/kubeflow) | `kubeflow-pipelines` | 2.18.3 | 2 | 2026-12-06 |
| [Kubeflow PodDefaults](https://schemas.fluxoperator.dev/p/kubeflow) | `poddefaults-webhook` | v2.0.1 | 1 | 2026-11-20 |
| [Kubeflow Profiles](https://schemas.fluxoperator.dev/p/kubeflow) | `profile-controller` | v2.0.1 | 2 | 2026-11-20 |
| [Kubeflow PVCViewer](https://schemas.fluxoperator.dev/p/kubeflow) | `pvcviewer-controller` | v1.11.1 | 1 | 2026-11-20 |
| [Kubeflow Tensorboard](https://schemas.fluxoperator.dev/p/kubeflow) | `tensorboard-controller` | v1.11.1 | 1 | 2026-11-20 |
| [Kubeflow Trainer](https://schemas.fluxoperator.dev/p/kubeflow) | `kubeflow-trainer` | v2.4.0 | 4 | 2026-11-20 |
| [Kubeflow Workspaces](https://schemas.fluxoperator.dev/p/kubeflow) | `kubeflow-workspaces` | v2.0.0 | 2 | 2026-11-20 |
| [MariaDB Operator](https://schemas.fluxoperator.dev/p/mariadb-operator) | `mariadb-operator` | 26.10.2 | 12 | 2026-11-20 |
| [Marimo Operator](https://schemas.fluxoperator.dev/p/marimo-operator) | `marimo-operator` | v0.3.0 | 1 | 2026-11-20 |
| [MPI Operator](https://schemas.fluxoperator.dev/p/kubeflow) | `mpi-operator` | v0.8.2 | 1 | 2026-11-20 |
| [NATS](https://schemas.fluxoperator.dev/p/nats) | `nats` | v0.25.0 | 8 | 2026-11-20 |
| [OpenFeature Operator](https://schemas.fluxoperator.dev/p/open-feature-operator) | `open-feature-operator` | v0.9.4 | 9 | 2026-11-20 |
| [OpenKruise](https://schemas.fluxoperator.dev/p/openkruise) | `openkruise` | v1.9.3 | 26 | 2026-11-20 |
| [RabbitMQ Cluster Operator](https://schemas.fluxoperator.dev/p/rabbitmq) | `rabbitmq-cluster-operator` | v2.23.3 | 1 | 2026-11-20 |
| [RabbitMQ Messaging Topology Operator](https://schemas.fluxoperator.dev/p/rabbitmq) | `rabbitmq-messaging-topology-operator` | v1.20.6 | 13 | 2026-11-20 |
| [Rancher Fleet](https://schemas.fluxoperator.dev/p/rancher-fleet) | `rancher-fleet` | v0.17.1 | 14 | 2026-12-12 |
| [Redis Operator](https://schemas.fluxoperator.dev/p/redis-operator) | `redis-operator` | v0.28.1 | 4 | 2026-12-24 |
| [Renovate Operator](https://schemas.fluxoperator.dev/p/renovate-operator) | `renovate-operator` | 7.2.0 | 5 | 2026-12-11 |
| [ScyllaDB Operator](https://schemas.fluxoperator.dev/p/scylla-operator) | `scylla-operator` | v1.24.0 | 8 | 2026-12-18 |
| [Seldon Core v2](https://schemas.fluxoperator.dev/p/seldon-core) | `seldon-core` | v2.10.2 | 7 | 2026-11-20 |
| [Shipwright](https://schemas.fluxoperator.dev/p/shipwright) | `shipwright` | v0.22.3 | 8 | 2026-12-29 |
| [Spark Operator](https://schemas.fluxoperator.dev/p/kubeflow) | `spark-operator` | v2.6.1 | 3 | 2026-12-09 |
| [Strimzi](https://schemas.fluxoperator.dev/p/strimzi) | `strimzi` | 0.51.0 | 24 | 2026-11-20 |
| [Tekton Pipeline](https://schemas.fluxoperator.dev/p/tekton-pipeline) | `tekton-pipeline` | v1.20.0 | 15 | 2026-12-25 |
| [Vitess Operator](https://schemas.fluxoperator.dev/p/vitess-operator) | `vitess-operator` | v2.17.1 | 8 | 2026-11-20 |

### Observability & Analysis

| Project | ID | Version | Schemas | Updated |
| --- | --- | --- | --- | --- |
| [Datadog Operator](https://schemas.fluxoperator.dev/p/datadog-operator) | `datadog-operator` | v1.33.0 | 15 | 2026-12-24 |
| [Elastic Cloud](https://schemas.fluxoperator.dev/p/eck-operator) | `eck-operator` | v3.6.0 | 19 | 2026-12-08 |
| [Fluent Operator](https://schemas.fluxoperator.dev/p/fluent-operator) | `fluent-operator` | v3.12.0 | 22 | 2026-12-02 |
| [Grafana Operator](https://schemas.fluxoperator.dev/p/grafana-operator) | `grafana-operator` | v5.26.0 | 14 | 2026-11-20 |
| [Jaeger Operator](https://schemas.fluxoperator.dev/p/jaeger-operator) | `jaeger-operator` | v1.65.0 | 1 | 2026-11-20 |
| [Kiali Operator](https://schemas.fluxoperator.dev/p/kiali-operator) | `kiali-operator` | v2.36.1 | 2 | 2026-12-15 |
| [Litmus](https://schemas.fluxoperator.dev/p/litmus) | `litmus` | 3.34.0 | 3 | 2026-11-20 |
| [Logging Operator](https://schemas.fluxoperator.dev/p/logging-operator) | `logging-operator` | 6.10.0 | 21 | 2026-12-15 |
| [Loki Operator](https://schemas.fluxoperator.dev/p/loki-operator) | `loki-operator` | v0.12.0 | 9 | 2026-11-20 |
| [OpenSearch Operator](https://schemas.fluxoperator.dev/p/opensearch-operator) | `opensearch-operator` | 3.0.14 | 20 | 2026-11-20 |
| [OpenTelemetry Operator](https://schemas.fluxoperator.dev/p/opentelemetry) | `opentelemetry` | v0.165.0 | 5 | 2026-12-06 |
| [Perses Operator](https://schemas.fluxoperator.dev/p/perses-operator) | `perses-operator` | v0.6.1 | 7 | 2026-11-20 |
| [Prometheus Operator](https://schemas.fluxoperator.dev/p/prometheus-operator) | `prometheus-operator` | v0.96.0 | 10 | 2026-12-15 |
| [Sloth](https://schemas.fluxoperator.dev/p/sloth) | `sloth` | v0.16.0 | 1 | 2026-11-26 |
| [Tempo Operator](https://schemas.fluxoperator.dev/p/tempo-operator) | `tempo-operator` | v0.25.0 | 2 | 2026-12-18 |
| [VictoriaMetrics Operator](https://schemas.fluxoperator.dev/p/victoriametrics-operator) | `victoriametrics-operator` | v0.76.0 | 27 | 2026-11-28 |
<!-- versions:end -->

## Documentation

- [Flux Schema CLI](https://github.com/fluxcd/flux-schema): the validator this catalog serves.
- [Manifest validation guide](https://github.com/fluxcd/flux-schema/blob/main/docs/manifests-validation.md): flags, schema resolution, CEL rules and config files.
- [Custom catalog guide](https://github.com/fluxcd/flux-schema/blob/main/docs/custom-schema-catalog.md): extract and host your own schemas.
