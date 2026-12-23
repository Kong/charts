## Kong AI Gateway

[Kong AI Gateway](https://hub.docker.com/r/kong/kong-ai-gateway) is Kong's
dedicated AI Gateway runtime. This chart deploys a DB-less data plane for
Konnect by default. For self-managed hybrid mode, install this same chart
twice: once as a control plane and once as a data plane. Neither deployment
requires another chart, Kong Operator, or its CRDs.

## Table of contents

- [Kong AI Gateway](#kong-ai-gateway)
- [Table of contents](#table-of-contents)
- [Prerequisites](#prerequisites)
- [Install](#install)
- [Configuration](#configuration)
  - [Konnect connection](#konnect-connection)
  - [Self-managed hybrid mode](#self-managed-hybrid-mode)
  - [Certificates](#certificates)
  - [Exposing the AI Gateway ingress listener](#exposing-the-ai-gateway-ingress-listener)
  - [Google Cloud Marketplace tracking label](#google-cloud-marketplace-tracking-label)
- [Uninstall](#uninstall)

## Prerequisites

For Konnect:

- A Konnect AI Gateway control plane already created in
  [Konnect](https://konghq.com/products/kong-konnect). Note its control plane
  and telemetry hybrid connection hostnames from its connection details page.
- A client mTLS certificate/key pair that Konnect is configured to trust for
  that control plane, either as a Kubernetes Secret you create yourself, or
  issued in-cluster via [cert-manager](https://cert-manager.io/).

For self-managed deployments, see [Self-managed hybrid mode](#self-managed-hybrid-mode).

## Install

```shell
helm repo add kong https://charts.konghq.com
helm repo update
helm install my-ai-gateway kong/kong-ai-gateway -f my-values.yaml
```

See [`example-values/`](./example-values) for Konnect and self-managed
starting points.

## Configuration

### Konnect connection

Set the following under `env` to your Konnect AI Gateway control plane's
connection details (see
[`example-values/minimal-konnect-byo-cert.yaml`](./example-values/minimal-konnect-byo-cert.yaml)):

```yaml
env:
  cluster_control_plane: CHANGEME-control-plane-endpoint.konghq.com:443
  cluster_server_name: CHANGEME-control-plane-endpoint.konghq.com
  cluster_telemetry_endpoint: CHANGEME-telemetry-endpoint.konghq.com:443
  cluster_telemetry_server_name: CHANGEME-telemetry-endpoint.konghq.com
```

All other `KONG_*` environment variables required to boot as a Konnect data
plane (`role`, `database`, `cluster_mtls`, `vitals`, `konnect_mode`,
`lua_ssl_trusted_certificate`, `status_listen`, etc.) are already set by this
chart's defaults and normally should not need to change.

### Self-managed hybrid mode

Use two releases of the `kong-ai-gateway` chart at the same chart version.
If you override the image version, use the same version for both releases.
Only the control plane connects to PostgreSQL. The chart runs migrations
but does not provision PostgreSQL.

The examples assume both releases are in the same namespace. Before
installing:

1. Provision PostgreSQL with a database and user named `kong`, or update
   `env.pg_host`, `env.pg_database`, and `env.pg_user` in the control-plane
   values. Create a Secret named `postgres-auth` with the database password
   in its `password` key.
2. Obtain a valid [Kong Gateway Enterprise license](https://developer.konghq.com/gateway/entities/license/)
   and create a Secret with the license JSON in its `license` key:
   `kubectl create secret generic kong-enterprise-license --from-file=license=license.json`.
   A Konnect access token is not an on-premises license.
3. [Generate a shared mTLS certificate](https://developer.konghq.com/gateway/install/kubernetes/on-prem/#create-clustering-certificates)
   and key for `kong_clustering`, and
   create the `kong-cluster-cert` TLS Secret as described in [Certificates](#certificates).
   Both planes must use the **same certificate and private key**.

Install each release with its corresponding values file from
[`example-values/`](./example-values):

```shell
helm install ai-gateway-cp kong/kong-ai-gateway -f example-values/minimal-self-managed-hybrid-control.yaml --wait --wait-for-jobs
helm install ai-gateway-dp kong/kong-ai-gateway -f example-values/minimal-self-managed-hybrid-data.yaml --wait
```

The [control-plane example](./example-values/minimal-self-managed-hybrid-control.yaml)
enables the TLS `cluster` and `clustertelemetry` Services and the internal
Admin API. Keep the Admin API private and restrict access to authorized
clients. The example enables `migrations.enabled`, which bootstraps the
database on install. On control-plane upgrades, use `helm upgrade --wait`;
the chart runs `kong migrations up` before updating the release and
`kong migrations finish` after the updated workload is ready. Set
`migrations.enabled: false` if you manage migrations separately.

The [data-plane example](./example-values/minimal-self-managed-hybrid-data.yaml)
sets `env.konnect_mode` to `"off"`, selects `env.cluster_mtls: shared`, and
uses the control plane's two TLS Services: configuration on port `8005`
and telemetry on port `8006`. It unsets the Konnect SNI defaults with `null`.
If your control plane is already running or is in a different namespace,
update `env.cluster_control_plane` and `env.cluster_telemetry_endpoint` to
its reachable `host:port` addresses. Create the Secrets in the namespace
of each release that uses them.

### Certificates

By default, `env.cluster_cert` / `env.cluster_cert_key` point at
`/etc/secrets/kong-cluster-cert/tls.crt` and `tls.key`. Create a Secret named
`kong-cluster-cert` containing the certificate and key:

```shell
kubectl create secret tls kong-cluster-cert --cert=tls.crt --key=tls.key
```

List it in `secretVolumes` so the chart mounts it:

```yaml
secretVolumes:
- kong-cluster-cert
```

For a Konnect data plane, you can instead set `certificates.enabled: true`
and `certificates.cluster.enabled: true` to have
[cert-manager](https://cert-manager.io/docs/) issue the client certificate
(see [`example-values/minimal-konnect-cert-manager.yaml`](./example-values/minimal-konnect-cert-manager.yaml)).
When using cert-manager, point `env.cluster_cert` / `env.cluster_cert_key` at
`/etc/cert-manager/cluster/tls.crt` / `tls.key` instead.

### Exposing the AI Gateway ingress listener

The `proxy` section configures the Kubernetes Service that exposes the AI
Gateway's ingress listener. `admin.enabled` defaults to `false` on a data
plane; enable it only if you need local Admin API access for debugging.

### Google Cloud Marketplace tracking label

Google Cloud Marketplace requires the `goog-partner-solution` consumption
tracking label on Kong Pod templates when the chart is deployed into a
customer-owned Google Cloud project. By default
(`gcp.marketplace.enabled: null`), the chart auto-detects a GKE/GCP cluster by
listing cluster Nodes (any Node with a `gce://` providerID or a
`cloud.google.com/gke-*` label) and adds the label when one is found. Set
`gcp.marketplace.enabled: true` to force the label on (for example when the
Helm client cannot list Nodes, or the chart is rendered offline), or `false`
to always omit it.

## Uninstall

```shell
helm uninstall my-ai-gateway
```
