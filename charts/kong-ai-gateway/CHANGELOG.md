# Changelog

## 0.5.0

### Changes

- Update the default AI Gateway DataPlane image to `kong/kong-ai-gateway:2.4.1`.

## Unreleased

## 0.4.2

### Changes

- Added the `gcp.marketplace.enabled` value. When enabled, or when a GKE/GCP
  cluster is auto-detected (default), the `goog-partner-solution` label
  required for Google Cloud Marketplace consumption tracking is added to Kong
  Pod templates.

### Fixes

- The PodDisruptionBudget now selects pods with the same labels as the
  Deployment selector. Previously it also matched `helm.sh/chart` and
  `app.kubernetes.io/version`, so after an upgrade that changed either label it
  did not cover the pods from the previous release until they were replaced.
  [#1593](https://github.com/Kong/charts/pull/1593)
- The ingress `duplication of specified ingress path` check now fails only when
  two rules use the same host and path, whether they come from
  `ingress.hostname` and `ingress.path` or from `ingress.hosts` entries.
  Previously, an `ingress.hosts` entry that reused the `ingress.path` path
  failed to render even for a different host, and two `ingress.hosts` entries
  with the same host and path rendered without error.
  [#1586](https://github.com/Kong/charts/pull/1586)

## 0.4.1

### Changes

- Update the default AI Gateway DataPlane image to `kong/kong-ai-gateway:2.3.1`.

## 0.4.0

### Changes

- Update the default AI Gateway DataPlane image to `kong/kong-ai-gateway:2.3.0`.

## 0.3.0

### Changes

- Update the default AI Gateway DataPlane image to `kong/kong-ai-gateway:2.2.0`.

## 0.2.1

### Fixes

- Preserve the configured readiness probe path instead of applying Kong Gateway
  version compatibility rules to the AI Gateway image version.

## 0.2.0

### Changes

- Update the default AI Gateway DataPlane image to
  `kong/kong-ai-gateway-dev:2.0.3`.
  [#5459](https://github.com/Kong/kong-operator/pull/5459)

## 0.1.0

### Changes

- Initial release of the `kong-ai-gateway` chart: deploys Kong AI Gateway as
  a standalone, Konnect-only hybrid-mode data plane without requiring Kong
  Operator.
  [#1554](https://github.com/Kong/charts/issues/1554)
