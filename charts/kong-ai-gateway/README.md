## Kong AI Gateway

[Kong AI Gateway](https://hub.docker.com/r/kong/kong-ai-gateway) is Kong's
dedicated AI Gateway runtime. This chart deploys a DB-less hybrid-mode data
plane for a Konnect (default) or self-managed AI Gateway control plane,
without requiring [Kong Operator](https://github.com/Kong/kong-operator) or its
CRDs.

This chart is derived from the [`kong` chart](https://github.com/Kong/charts/tree/main/charts/kong)
and shares most of its configuration surface (`env`, `proxy`, `admin`,
`secretVolumes`, `certificates`, etc.) but removes everything that doesn't
apply to a hybrid-mode data plane: Kong Ingress Controller, PostgreSQL and
database migrations, Kong Manager, and the Developer Portal.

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

Install the [`kong` chart](../kong) for the control plane and this chart for
the data plane. Both examples pin the same `kong/kong-ai-gateway` image
version. If you change the version, update both examples. The control plane
uses PostgreSQL and the `kong` chart runs migrations. This chart does not
deploy or migrate the database.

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

Install each release with its corresponding values file:

```shell
helm install ai-gateway-cp kong/kong -f example-values/minimal-self-managed-hybrid-control.yaml --wait
helm install ai-gateway-dp kong/kong-ai-gateway -f example-values/minimal-self-managed-hybrid-data.yaml --wait
```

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
Gateway's ingress listener, the same way it does in the `kong` chart's
`proxy` section. `admin.enabled` defaults to `false`; enable it only if you
need local Admin API access for debugging.

## Uninstall

```shell
helm uninstall my-ai-gateway
```
