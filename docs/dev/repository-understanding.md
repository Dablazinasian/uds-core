# UDS Core repository understanding guide

This page is a wiki-ready repository guide for UDS Core. It is written for readers who need to understand how the repository fits together before they make changes, review pull requests, debug CI, or explain the project to another developer.

The repository is large because it packages a secure Kubernetes platform, not because every file is equally meaningful. Read the sections you need. Skip generated files, bulk certificate inventory, package lock files, dashboard JSON, and embedded icon metadata unless you are changing the system that generates or consumes them.

<details>
<summary>How to use this page</summary>

Use this guide as a map, not as a replacement for source code.

- Start with "Repository mental model" if you are new.
- Use "Top-level directory map" to find the right area.
- Use "Functional layers and packages" to understand how UDS Core is composed and released.
- Use "Pepr operator and policy engine" when changing CRDs, admission policy, SSO, network policy, Istio, Authservice, Keycloak, monitoring, uptime checks, or trust bundles.
- Use "Build, deploy, test, and release workflow" when diagnosing CI, local test tasks, package creation, deployment, or release mechanics.
- Use "Files to summarize, not inspect one by one" before you spend hours in generated output or bulk assets.

Most wiki systems can convert each `<details>` block into an expand macro. The page assumes sections start collapsed.

</details>

<details>
<summary>Repository mental model</summary>

UDS Core is a Zarf-packaged secure baseline for cloud-native systems. It bundles and configures a set of platform services for Kubernetes environments, including Istio, Keycloak, Authservice, Pepr, Prometheus, Grafana, Loki, Vector, Falco, Velero, and supporting components.

The repository has three main layers of meaning:

1. Product documentation and decisions.
   The `docs/`, `adrs/`, `VERSIONING.md`, `DEPRECATIONS.md`, and `README.md` files explain what UDS Core is, what is supported, why major design decisions were made, and what user-facing contracts exist.

2. Package composition.
   The `packages/`, `src/*/zarf.yaml`, `bundles/`, and `tasks/` files define how components become functional layers, how layers become the standard package, and how packages are created, deployed, tested, and published.

3. Operator and policy behavior.
   The `pepr.ts` entrypoint and `src/pepr/` source tree implement the UDS Operator, CRDs, admission policies, package reconciliation, networking, SSO, Authservice integration, monitoring resources, uptime probes, CA bundles, and supporting generated artifacts.

The most important architectural idea is that UDS Core is not one monolith at runtime. It is a monorepo that composes functional layers. The standard package installs the normal full baseline, while individual layer packages support smaller, dependency-aware deployments.

</details>

<details>
<summary>What UDS Core provides</summary>

UDS Core provides a secure platform baseline for Kubernetes clusters, especially environments that need repeatable packaging, hardened defaults, airgap friendliness, and operational observability.

Major capabilities include:

- Service mesh and traffic control through Istio.
- Identity and authorization through Keycloak and Authservice.
- Admission policy and platform automation through Pepr.
- Package-driven application integration through UDS `Package` custom resources.
- Policy exceptions through UDS `Exemption` custom resources.
- Cluster-wide operator configuration through the `ClusterConfig` custom resource.
- Metrics and alerting through kube-prometheus-stack, Prometheus Operator CRDs, Alertmanager, node exporter, kube-state-metrics, and Blackbox Exporter.
- Dashboards and visualization through Grafana.
- Logging through Loki and Vector.
- Runtime security detection through Falco.
- Backup and restore through Velero.
- Optional portal, Envoy Gateway, metrics-server, passthrough gateway, and egress gateway features.

The project treats several things as public API:

- CRD schemas and behavior.
- UDS Core configuration values and exposed Zarf variables.
- Package composition and included components in published packages.
- Default security posture, including policy mutations, validations, network restrictions, and mesh behavior.

Internal helper code, test utilities, generated files, and non-configurable templates are usually not public API unless they affect those user-facing contracts.

</details>

<details>
<summary>Top-level directory map</summary>

| Path | What it is | How much to inspect |
| --- | --- | --- |
| `.ai/` | Local guidance for documentation and code work. | Read for instructions before docs or code edits. |
| `.agents/` | Agent skills and workflow helpers. | Usually not part of product behavior. |
| `.github/` | Workflows, reusable actions, path filters, and cloud test infrastructure. | Important for CI, release, publishing, and test routing. |
| `adrs/` | Architecture decision records. | High value for "why" questions. |
| `bundles/` | UDS bundles for local and CI deployment shapes. | Inspect bundle YAML and README files, not generated package artifacts. |
| `certs/` | DoD and public CA trust bundle inputs. | Treat as bulk certificate inventory. Do not summarize every certificate. |
| `docs/` | User docs, reference docs, release notes, operations docs, and developer docs. | Important for public behavior and change validation. |
| `hack/` | Small helper assets or scripts. | Inspect only when referenced by a task or workflow. |
| `packages/` | Functional layer Zarf package composition. | High value. This is how source components become layer packages. |
| `schemas/` | Generated JSON schemas for UDS CRDs. | Generated artifact. Check when CRD schemas change. |
| `scripts/` | Root CA updater, Renovate readiness scripts, Keycloak CRL airgap helper. | Important for automation and maintenance. |
| `src/` | Component source packages, Helm charts, values, Pepr operator, test app package. | Highest value for product behavior. |
| `tasks/` | UDS task files for create, deploy, test, lint, publish, setup, IAC, and utilities. | High value for local dev and CI. |
| `test/` | Non-unit integration, system, and browser tests. | High value for behavior validation. |

</details>

<details>
<summary>Root files worth knowing</summary>

| File | Purpose |
| --- | --- |
| `README.md` | Product overview, supported core applications, high-level usage, and local development entry points. |
| `package.json` | Node/Pepr dependency root. Requires Node 20 or newer and configures the Pepr package metadata. |
| `pepr.ts` | Main Pepr entrypoint. Starts config, package, exemption, API server, node, Authservice, Keycloak, uptime, operator, policy, Prometheus, and patch capabilities. |
| `tasks.yaml` | Root task entrypoint. Includes create, setup, deploy, test, lint, diagrams, docs, CA certificate, and dev helper tasks. |
| `zarf-config.yaml` | Zarf package create defaults. Output goes to `build`; progress is disabled to reduce noisy logs. |
| `renovate.json` | Renovate grouping and version rules by component, support dependency, Pepr, IAC, and special pinned dependencies. |
| `release-please-config.json` | Release automation. Bumps changelog and versioned package, bundle, workflow, and task files. |
| `.release-please-manifest.json` | Current release-please version state. |
| `VERSIONING.md` | Defines the UDS Core public API and what changes require a major version. |
| `DEPRECATIONS.md` | Source of truth for active and recently removed deprecations. |
| `CONTRIBUTING.md` | Contributor workflow, development setup, testing strategy, PR expectations, and definition of done. |
| `SECURITY.md` | Supported security patch window and vulnerability reporting path. |
| `CHANGELOG.md` | Generated release history. |
| `vitest.config.js` | Root unit-test configuration for Pepr unit tests under `src/pepr`. |
| `tsconfig.json` | Root TypeScript configuration. |
| `eslint.config.mjs` | Root lint configuration. |
| `commitlint.config.js` | Conventional commit validation. |
| `LICENSING.md`, `LICENSE.md` | Dual licensing details. |
| `AGENTS.md`, `CLAUDE.md` | Local AI and assistant guidance. Not product runtime code. |

</details>

<details>
<summary>Functional layers and packages</summary>

UDS Core packages are organized around functional layers. A functional layer is a deployable capability group, such as base, identity, logging, monitoring, or backup.

The pattern is:

- `src/<component>/` defines a component package, chart, values, images, and validation task.
- `packages/<layer>/zarf.yaml` imports one or more source components into a layer package.
- `packages/standard/zarf.yaml` imports the layers into the full `core` package.
- `bundles/*/uds-bundle.yaml` composes UDS Core with cluster or test infrastructure for specific workflows.

This means a change can be local to a component, local to a layer, or visible through the standard package.

</details>

<details>
<summary>Package and layer inventory</summary>

| Package path | Package name | Purpose | Components |
| --- | --- | --- | --- |
| `packages/crds` | `core-crds` | Standalone UDS Core CRDs for pre-core use cases. | `uds-crds` from `src/pepr` |
| `packages/base` | `core-base` | Required platform base for other layers. | UDS CRDs, Prometheus Operator CRDs, UDS operator config, Pepr module, exemptions, Istio control plane, Gateway API CRDs, admin gateway, tenant gateway, optional passthrough gateway, ambient egress, optional sidecar egress gateway, optional Envoy Gateway |
| `packages/identity-authorization` | `core-identity-authorization` | Identity and app authorization. | Keycloak, Authservice |
| `packages/logging` | `core-logging` | Log aggregation and forwarding. | Loki, Vector |
| `packages/runtime-security` | `core-runtime-security` | Runtime detection. | Falco |
| `packages/backup-restore` | `core-backup-restore` | Backup and restore. | Velero |
| `packages/metrics-server` | `core-metrics-server` | Kubernetes resource metrics. | metrics-server |
| `packages/monitoring` | `core-monitoring` | Metrics, alerting, uptime checks, dashboards. | kube-prometheus-stack, prometheus-blackbox-exporter, Grafana |
| `packages/portal` | `core-portal` | Portal UI layer for supported flavors. | UDS Portal |
| `packages/standard` | `core` | Full UDS Core package. | Imports base, identity, runtime security, logging, monitoring, backup, optional metrics-server, optional Envoy Gateway, and portal for upstream/unicorn |
| `packages/checkpoint-dev` | `k3d-core-slim-dev` | Rehydratable K3d checkpoint for faster dev startup. | Docker volume and K3d checkpoint restoration |

The standard package currently uses version `1.7.0` in the inspected manifests. Release automation updates the version in all versioned package and bundle files.

</details>

<details>
<summary>Standard package composition</summary>

`packages/standard/zarf.yaml` is the full distribution package named `core`.

Required components include:

- `uds-crds`
- `prometheus-operator-crds`
- `uds-operator-config`
- `pepr-uds-core`
- `uds-exemptions`
- `istio-controlplane`
- `gateway-api-crds`
- `istio-admin-gateway`
- `istio-tenant-gateway`
- `istio-egress-ambient`
- `keycloak`
- `falco`
- `loki`
- `kube-prometheus-stack`
- `prometheus-blackbox-exporter`
- `vector`
- `grafana`
- `authservice`
- `velero`
- `uds-portal` for `upstream` and `unicorn` flavors

Optional components include:

- `istio-passthrough-gateway`
- `istio-egress-gateway`
- `metrics-server`
- `envoy-gateway`

Embedded SVG icons in package annotations are metadata. They make manifests noisy but do not explain package behavior.

</details>

<details>
<summary>Source component inventory</summary>

| Source path | Component | Main role |
| --- | --- | --- |
| `src/authservice` | Authservice | Protects apps through Envoy external authorization and Keycloak-backed login. |
| `src/envoy-gateway` | Envoy Gateway | Optional Gateway API implementation support. |
| `src/falco` | Falco | Runtime security detection and event forwarding through falcosidekick. |
| `src/grafana` | Grafana | Dashboards, datasources, identity integration, and UDS package wiring. |
| `src/istio` | Istio | Mesh control plane, gateways, CNI, ztunnel, egress, Gateway API CRDs, and UDS Istio config charts. |
| `src/keycloak` | Keycloak | Identity provider, realm setup, SSO, admin/API exposure, observability, and HA settings. |
| `src/loki` | Loki | Log storage and query backend. |
| `src/metrics-server` | metrics-server | Kubernetes metrics API support. |
| `src/pepr` | Pepr operator and policies | UDS Operator, CRDs, policy engine, package reconciliation, generated resources, and admission behavior. |
| `src/portal` | UDS Portal | Optional portal layer for upstream and unicorn flavors. |
| `src/prometheus-stack` | Prometheus stack | Prometheus Operator CRDs, kube-prometheus-stack, Blackbox Exporter, alerting, and dashboards. |
| `src/test` | Test apps | UDS package and workload examples used by CI and local validation. |
| `src/vector` | Vector | Log forwarding. |
| `src/velero` | Velero | Backup and restore plus Velero CRDs. |

Most component directories follow the same shape:

- `zarf.yaml` declares Zarf components, charts, manifests, images, variables, and flavor-specific values.
- `common/zarf.yaml` usually holds shared component definition pieces.
- `values/` contains base and flavor-specific values.
- `chart/` contains the UDS wrapper chart for package CRs, exemptions, dashboards, recording rules, secrets, or component-specific glue.
- `tasks.yaml` provides component validation or package helpers.
- `README.md` explains component-specific behavior when present.

</details>

<details>
<summary>Component versions and important packaged images</summary>

These versions come from the inspected source package manifests.

| Component | Key packaged versions and images |
| --- | --- |
| Authservice | `ghcr.io/istio-ecosystem/authservice/authservice:1.1.5`; registry1 and unicorn FIPS variants are also handled. |
| Envoy Gateway | Envoy Gateway `v1.8.1`; Envoy distroless `v1.38.3`; optional. |
| Falco | Falco `0.44.1`; falcosidekick `2.34.1`; Falco chart `9.1.0`; UDS config chart. |
| Grafana | Grafana `13.0.1`; curl `8.20.0`; busybox `1.37`; k8s-sidecar `2.7.3`; upstream Grafana chart `12.3.3`; UDS config chart. |
| Istio | Istio `1.29.3`; base, istiod, CNI, ztunnel, gateway charts; admin, tenant, passthrough, ambient egress, and sidecar egress pieces. |
| Keycloak | Keycloak `26.6.2`; identity-config `0.28.0`; custom UDS chart. |
| Loki | Loki `3.7.2`; nginx-unprivileged; memcached `1.6.42`; k8s-sidecar `2.7.4`; Loki chart `17.4.10`; UDS config chart. |
| Metrics Server | metrics-server `v0.8.1`; chart `3.13.0`; optional in standard package. |
| Portal | `ghcr.io/defenseunicorns/uds-portal:0.3.0`; chart tag `v0.3.0`; upstream and unicorn flavors. |
| Prometheus stack | Prometheus Operator CRDs chart `30.0.0`; kube-prometheus-stack chart `87.2.0`; blackbox-exporter chart `11.13.0`; Prometheus `v3.12.0`; Alertmanager `v0.33.0`; Prometheus Operator `v0.92.0`; node-exporter `v1.11.1`; kube-state-metrics `v2.19.1`; blackbox-exporter `v0.28.0`. |
| Vector | Vector `0.56.0`; UDS config chart. |
| Velero | Velero `v1.18.1`; AWS and Azure plugins `v1.14.1`; chart `12.0.1`. |

Flavor-specific values support upstream, registry1, and unicorn image sources where applicable.

</details>

<details>
<summary>Pepr operator and policy engine</summary>

Pepr is the repo's custom control plane. It provides both admission policy and reconciliation logic.

The Pepr runtime has four registered capabilities:

- `uds-core-operator`: UDS Package, Exemption, ClusterConfig, networking, Istio, SSO, monitoring, uptime, trust bundle, and reload behavior.
- `uds-core-policies`: Admission policies for Pods, Services, storage, security, networking, and Istio guardrails.
- `prometheus`: Admission mutations and validations for Prometheus custom resources.
- `patches`: Placeholder capability for miscellaneous patching behavior.

The highest-value files are:

- `pepr.ts`
- `src/pepr/operator/index.ts`
- `src/pepr/operator/reconcilers/package-reconciler.ts`
- `src/pepr/operator/crd/validators/package-validator.ts`
- `src/pepr/policies/security.ts`
- `src/pepr/policies/networking.ts`
- `src/pepr/policies/storage.ts`
- `src/pepr/policies/istio.ts`

</details>

<details>
<summary>Pepr startup flow</summary>

`pepr.ts` is the runtime entrypoint for the Pepr module.

At startup it:

1. Loads UDS operator configuration.
2. Starts the `ClusterConfig` watch.
3. Starts the exemption watch.
4. Starts the package watch and in-memory package store.
5. Initializes API server CIDR tracking.
6. Initializes node CIDR tracking.
7. Sets up Authservice config state.
8. Sets up Keycloak client secret state.
9. Initializes uptime blackbox exporter config.
10. Registers Pepr capabilities for the UDS operator, policies, Prometheus, and miscellaneous patches.

The Pepr package config in `package.json` names the module `UDS Core`, uses uuid `uds-core`, sets `onError` to `reject`, sets log level `info`, ignores the `zarf` namespace, and sets an additional webhook rule to ignore `istio-system` for specific webhook behavior.

</details>

<details>
<summary>Pepr operator overview</summary>

The UDS Operator capability lives under `src/pepr/operator/`.

Important files:

| File | Purpose |
| --- | --- |
| `src/pepr/operator/common.ts` | Creates the `uds-core-operator` Pepr capability and exports shared `When` and `Store`. |
| `src/pepr/operator/index.ts` | Wires the admission handlers and watches for Packages, Exemptions, ClusterConfig, Secrets, ConfigMaps, node updates, API server changes, Istio config changes, and Keycloak state. |
| `src/pepr/operator/reconcilers/package-reconciler.ts` | Main Package reconciliation flow. Creates network, Istio, SSO, Authservice, monitoring, uptime, and CA bundle resources. |
| `src/pepr/operator/reconcilers/index.ts` | Generic reconcile wrapper. Handles status, retries, events, pending/current/removing states, readiness conditions, and failure handling. |
| `src/pepr/operator/controllers/utils.ts` | Shared helpers for watches, owner refs, orphan purging, retries, event creation, namespace validation, mutexes, and resource naming. |
| `src/pepr/operator/controllers/domain-utils.ts` | Computes FQDNs for exposed services using cluster domain, admin domain, or custom domain. |
| `src/pepr/operator/controllers/ssa-field-cleanup.ts` | Removes stale Pepr server-side apply managedFields ownership where older code over-claimed fields. |

The operator is package-driven: a `Package` CR tells UDS Core what a namespace needs, and the reconciler creates the network, mesh, SSO, Authservice, monitoring, uptime, and trust bundle resources needed to satisfy that declaration.

</details>

<details>
<summary>Package reconciliation flow</summary>

`src/pepr/operator/reconcilers/package-reconciler.ts` is one of the best files to read when learning the system.

The reconciliation flow:

1. Skip packages that are pending, current, or being removed when appropriate.
2. Migrate deprecated fields in the incoming resource.
3. Apply retry behavior with exponential backoff up to the configured maximum.
4. Mark status `Pending`.
5. Determine mesh mode, defaulting to ambient.
6. Apply Kubernetes `NetworkPolicy` resources.
7. Apply Istio `AuthorizationPolicy` resources.
8. Enable namespace mesh labels and restart pods if the sidecar state changes.
9. If identity is deployed, sync Keycloak clients and Authservice configuration.
10. Reject SSO-enabled packages when identity is not deployed.
11. Create ingress Istio resources.
12. Reconcile egress resources.
13. Create PodMonitor and ServiceMonitor resources.
14. Create uptime probes and SSO probe clients.
15. Purge orphan SSO clients.
16. Create a package CA bundle ConfigMap when requested.
17. Mark status `Ready` with endpoints, monitors, probes, counts, mesh mode, and conditions.

Finalization reverses ownership-sensitive work:

- Restore namespace mesh labels where needed.
- Purge Authservice entries.
- Delete SSO clients and SSO secrets.
- Remove blackbox config for the package namespace.
- Remove shared egress resources when they are no longer needed.
- Keep the finalizer if cleanup fails so Kubernetes retries later.

</details>

<details>
<summary>Package store and one package per namespace</summary>

`src/pepr/operator/controllers/packages/` keeps an in-memory view of all UDS Packages.

Key files:

- `packages.ts` watches Package resources and updates the store.
- `package-store.ts` tracks namespace-to-package ownership and SSO client IDs.

The Package validator enforces one `Package` per namespace. This reduces ambiguous ownership for generated NetworkPolicies, Istio resources, Authservice selectors, SSO clients, monitor resources, and CA bundle ConfigMaps.

The store is also used to enforce globally unique SSO client IDs and to support ambient waypoint mutation decisions.

</details>

<details>
<summary>CRD source, generation, and validation</summary>

UDS Core owns three primary CRDs:

- `Package`
- `Exemption`
- `ClusterConfig`

The source schemas live under `src/pepr/operator/crd/sources/`.

Generated outputs include:

- Rendered CRD YAML under `src/pepr/uds-cluster-crds/templates/`.
- Generated TypeScript types under `src/pepr/operator/crd/generated/`.
- Generated JSON schemas under `schemas/`.
- Generated reference docs under `docs/reference/operator-and-crds/`.

Generation flow:

- `src/pepr/scripts/gen-crds.ts` renders the CRD YAML from TypeScript source schemas.
- `src/pepr/scripts/gen-istio-crd-sources.ts` fetches the Istio VirtualService CRD for a configured Istio version and extracts the supported `advancedHTTP` schema subset.
- `src/pepr/tasks.yaml` runs the full chain: generate Istio source subset, generate CRD YAML, generate TypeScript types, generate JSON schemas, add license headers, generate CRD docs, and run Pepr format.
- `src/pepr/docs-gen/main.ts` converts CRD schemas into Markdown reference pages.

Validation files:

| File | What it validates |
| --- | --- |
| `package-validator.ts` | Namespace restrictions, one package per namespace, gateway naming, exposure uniqueness, uptime probe paths and FQDN uniqueness, allowed network rule combinations, SSO client uniqueness and safety, public client rules, Authservice restrictions, and monitor name uniqueness. |
| `exempt-validator.ts` | Exemption namespace restrictions, matcher kind to policy compatibility, and regex validity. |
| `clusterconfig-validator.ts` | Base64 and X.509 validity for provided CA bundle certificates. |

Generated files should not be manually edited unless you are repairing the generation workflow itself.

</details>

<details>
<summary>Package CRD in plain English</summary>

A `Package` is a namespace-level request for platform integration.

It can declare:

- `network.expose`: how services are exposed through Istio gateways.
- `network.allow`: what ingress or egress traffic the namespace can use under default-deny networking.
- `network.serviceMesh.mode`: `ambient` or `sidecar`, defaulting to `ambient`.
- `monitor`: ServiceMonitor or PodMonitor resources for metrics scraping.
- `sso`: Keycloak client configuration and optional Authservice protection.
- `caBundle`: package-specific trust bundle ConfigMap settings.

The operator turns that desired state into Kubernetes and Istio resources. The status tells the user which endpoints, monitors, probes, SSO clients, Authservice clients, mesh mode, and generated policy counts exist.

</details>

<details>
<summary>Exemption CRD in plain English</summary>

An `Exemption` is a controlled exception to a Pepr policy.

It declares:

- A set of policies to exempt.
- A matcher for resource namespace, name regex, and kind.
- Optional title and description for reporting.

By default exemptions must live in `uds-policy-exemptions`. `ClusterConfig.spec.policy.allowAllNsExemptions` can allow exemptions from any namespace when explicitly enabled.

The policy engine caches exemptions by policy and checks admission requests against that cache. Exemptions are not just comments in YAML; they alter admission behavior.

</details>

<details>
<summary>ClusterConfig CRD in plain English</summary>

`ClusterConfig` is the cluster-wide operator configuration singleton. The only valid name is `uds-cluster-config`.

It can define:

- Friendly cluster attributes such as cluster name and tags.
- Kubernetes API CIDR override.
- Kubernetes node CIDR override list.
- CA bundle contents and whether to include DoD and public CA bundles.
- Public domain and admin domain.
- Policy setting for whether exemptions can live outside `uds-policy-exemptions`.

The operator loads this config, merges it with the `uds-operator-config` Secret, updates global runtime state, and reconciles dependent resources such as CA bundles and Authservice settings.

</details>

<details>
<summary>Config controller and global operator state</summary>

`src/pepr/operator/controllers/config/config.ts` owns global `UDSConfig`.

It:

- Loads the `uds-operator-config` Secret.
- Watches `ClusterConfig`.
- Decodes Zarf-provided or user-provided configuration.
- Handles `AUTHSERVICE_REDIS_URI`.
- Handles `ALLOW_PUBLIC_CLIENTS`.
- Handles `KEYCLOAK_CLIENT_MODE` with `AUTO`, `CLIENT_SECRET`, and `SIGNED_JWT`.
- Tracks whether identity is deployed by watching the Keycloak package.
- Manages domain, admin domain, kube API CIDR, node CIDRs, CA bundle flags, and exemption policy settings.
- Updates Authservice config and CA bundle ConfigMaps when relevant config changes.
- Prefetches DoD and public CA bundles from the operator config chart.
- Patches ClusterConfig status to `Pending`, `Ready`, or `Failed`.

This is a central file for changes that look like "a config value should affect multiple controllers."

</details>

<details>
<summary>NetworkPolicy generation</summary>

Network policy generation lives under `src/pepr/operator/controllers/network/`.

Important files:

| File | Purpose |
| --- | --- |
| `policies.ts` | Main NetworkPolicy reconciliation. Creates defaults, package-specific rules, ingress policies for exposes, egress rules for Authservice and Keycloak JWKS, monitor ingress, waypoint policies, and orphan cleanup. |
| `generate.ts` | Converts each `allow` entry into concrete Kubernetes NetworkPolicy peers and ports. |
| `authorizationPolicies.ts` | Generates Istio AuthorizationPolicies that complement NetworkPolicies. |
| `defaults/default-deny-all.ts` | Baseline deny-all policy for managed namespaces. |
| `defaults/allow-egress-dns.ts` | DNS egress policy. |
| `defaults/allow-egress-istiod.ts` | Istio control plane egress policy. |
| `defaults/allow-ingress-sidecar-monitoring.ts` | Sidecar metrics scrape support. |
| `generators/kubeAPI.ts` | Kube API CIDR tracking and generated policy update. |
| `generators/kubeNodes.ts` | Node CIDR tracking and generated policy update. |
| `generators/cloudMetadata.ts` | Cloud metadata endpoint rule generation. |
| `generators/anywhere.ts` | Anywhere and anywhere-in-cluster generation. |
| `generators/intraNamespace.ts` | Intra-namespace rule generation. |
| `generators/remoteCidr.ts` | Remote CIDR peer generation. |
| `generators/egress.ts` | Sidecar and ambient egress peer generation. |
| `generators/ambientHealthprobes.ts` | Ambient health probe policy support. |

The generated resources use labels such as `uds/package` and `uds/generation` so orphan cleanup can remove stale resources after package changes.

Network generation is tightly coupled to the Package validator. The validator prevents combinations the generator cannot safely implement, such as UDP to `remoteHost`, wildcard remote hosts, unsupported serviceAccount combinations, or remote target combinations that would create ambiguous policies.

</details>

<details>
<summary>Istio resource generation</summary>

Istio integration lives under `src/pepr/operator/controllers/istio/`.

Important files:

| File | Purpose |
| --- | --- |
| `istio-resources.ts` | Top-level ingress and egress Istio resource reconciliation. Applies VirtualServices, ServiceEntries, Sidecars, and purges orphans. |
| `virtual-service.ts` | Ingress VirtualServices and sidecar egress VirtualServices. |
| `service-entry.ts` | Ingress ServiceEntries, local egress ServiceEntries, sidecar shared ServiceEntries, and ambient shared ServiceEntries. |
| `gateway.ts` | Sidecar egress Gateway creation and conflict warnings. |
| `sidecar.ts` | Istio Sidecar resources, including `REGISTRY_ONLY` egress behavior. |
| `namespace.ts` | Mesh mode namespace labeling, original label tracking, and pod restarts when sidecar state changes. |
| `egress.ts` | Main egress orchestration. Tracks sidecar and ambient maps, handles mode transitions, protocol conflict detection, mutex serialization, and shared resource reconciliation. |
| `egress-sidecar.ts` | Sidecar egress gateway resources and package remapping to shared egress resources. |
| `egress-ambient.ts` | Shared ambient egress waypoint, ServiceEntries, central AuthorizationPolicies, and identity merging. |
| `egress-orchestrator.ts` | Mode-specific egress namespace validation and shared resource orchestration. |
| `egress-ports.ts` | Default egress ports, with HTTP defaulting to 80 and TLS defaulting to 443. |
| `ambient-waypoint.ts` | Per-client waypoint Gateway creation, readiness checks, Service/Pod label mutation, and shared egress waypoint creation. |
| `waypoint-utils.ts` | Ambient waypoint decision helpers. |
| `auth-policy.ts` | Central ambient egress AuthorizationPolicy generation. |
| `istio-configmap-sync.ts` | Watches Istio config changes and restarts admin or tenant gateway pods when relevant mesh settings change. |

The egress subsystem is one of the more senior-level areas of the repo. It coordinates shared resources across namespaces and mesh modes, so changes need careful tests.

</details>

<details>
<summary>Keycloak and SSO synchronization</summary>

Keycloak integration lives under `src/pepr/operator/controllers/keycloak/`.

Important files:

| File | Purpose |
| --- | --- |
| `client-sync.ts` | Converts `Package.spec.sso` into Keycloak clients, updates clients, creates Kubernetes Secrets, extracts SAML certificates, and purges orphan SSO clients and secrets. |
| `clients/client-credentials.ts` | Authenticates to the Keycloak Admin API using signed JWT, client secret, or auto fallback. Caches tokens until expiry. |
| `client-secret-sync.ts` | Ensures and rotates the `keycloak/keycloak-client-secrets` Secret key used by the operator. |
| `config.ts` | Sets up Keycloak client secret namespace and secret references. |
| `types.ts` | Internal Keycloak client types and constants. |

The SSO validation rules are intentionally strict:

- Client IDs must be unique within a package and across packages.
- Authservice clients cannot include `:` in client IDs.
- Authservice clients cannot use root path redirect URIs.
- Public clients are disabled by default except device-flow-only public clients.
- Non-device-flow public clients require `ALLOW_PUBLIC_CLIENTS=true`, OIDC only, PKCE `S256`, no service accounts, no secret material, and no Authservice selector.
- Non-public service account clients cannot also use standard flow.
- Only approved Keycloak client attributes are allowed.

</details>

<details>
<summary>Authservice integration</summary>

Authservice controller logic lives under `src/pepr/operator/controllers/keycloak/authservice/`.

Important files:

| File | Purpose |
| --- | --- |
| `authservice.ts` | Selects SSO clients with Authservice enabled, manages ambient waypoints when needed, updates Authservice config, applies policies, and cleans removed clients. |
| `authorization-policy.ts` | Creates custom Authservice AuthorizationPolicy, RequestAuthentication, and JWT deny policies. It computes monitor exemptions so Prometheus can scrape metrics paths when appropriate. |
| `config.ts` | Initializes the `authservice/authservice-uds` Secret, builds placeholder config, caches config in memory, debounces writes, patches checksums into the deployment, includes trust CA data, and supports optional Redis-backed sessions. |
| `types.ts` | Authservice config and event types. |

Authservice behavior depends on SSO clients, package selectors, mesh mode, and monitoring. In ambient mode, it also interacts with waypoint targeting.

</details>

<details>
<summary>Monitoring and uptime controllers</summary>

Monitoring controller logic lives under `src/pepr/operator/controllers/monitoring/`.

Important files:

- `service-monitor.ts` creates Prometheus `ServiceMonitor` resources from `Package.spec.monitor` entries.
- `pod-monitor.ts` creates `PodMonitor` resources when `monitor.kind` is `PodMonitor`.
- `common.ts` creates deterministic monitor names.

Both monitor types default `fallbackScrapeProtocol` to `PrometheusText0.0.4` when needed.

Uptime monitoring lives under `src/pepr/operator/controllers/uptime/`.

Important files:

- `probe.ts` creates Prometheus Operator `Probe` resources from `expose[].uptime.checks.paths`.
- `config.ts` owns the shared Blackbox Exporter config Secret named `uds-prometheus-blackbox-config` in the `monitoring` namespace.
- `types.ts` defines Blackbox config structures.

For normal HTTP probes, the default blackbox module is `http_2xx`. For SSO-protected probes, the operator creates dedicated Keycloak probe clients and adds namespaced OAuth2 blackbox modules following the pattern `http_200x_sso_<namespace>_<clientId>`.

The Prometheus capability also validates Probe CRs so a Probe in one namespace cannot reference another namespace's SSO blackbox module.

</details>

<details>
<summary>CA bundle and trust bundle handling</summary>

CA bundle logic exists in two places:

1. Runtime operator logic:
   `src/pepr/operator/controllers/ca-bundles/ca-bundle.ts`

2. Certificate maintenance scripts:
   `scripts/root-ca-retriever/`

At runtime, the operator:

- Builds a combined CA bundle from user-provided certs, DoD certs, and public certs based on `UDSConfig`.
- Creates or updates package namespace ConfigMaps, defaulting to `uds-trust-bundle` with key `ca-bundle.pem`.
- Deletes package CA bundle ConfigMaps when no bundle content exists.
- Updates the Istio `istio-system/uds-trust-bundle` ConfigMap with key `extra.pem`.
- Updates all package CA bundle ConfigMaps when global CA config changes.

The root CA retriever script:

- Downloads and inventories DoD certs.
- Downloads Mozilla public CA data.
- Applies the public CA trust config.
- Produces the public bundle.
- Updates `src/pepr/uds-operator-config/templates/uds-ca-certs.yaml` with base64 DoD and public bundles.
- Supports a check mode for CI drift detection.

The `certs/` directory contains many certificate files. Summarize the directory by trust source and purpose. Do not create a paragraph for every `.cer` file.

</details>

<details>
<summary>Secret and ConfigMap pod reload controller</summary>

Pod reload support lives under `src/pepr/operator/controllers/reload/`.

Important files:

| File | Purpose |
| --- | --- |
| `pod-reload.ts` | Watches Secret and ConfigMap data changes, computes checksums, discovers consuming pods, parses optional reload selectors, and triggers reloads. |
| `reload-utils.ts` | Restarts Deployments, StatefulSets, DaemonSets, and ReplicaSets through a narrow pod template annotation patch, with fallback pod eviction for standalone pods. Also cleans stale over-claimed Pepr managedFields entries. |

The reload controller is careful about Kubernetes server-side apply ownership. Older code could claim too many controller fields. The current code cleans that up and applies only the `uds.dev/restartedAt` annotation to trigger rolling restarts.

Resources can opt into targeted reload behavior through labels and annotations such as `uds.dev/pod-reload` and `uds.dev/pod-reload-selector`.

</details>

<details>
<summary>Pepr policy engine</summary>

Policy code lives under `src/pepr/policies/`.

The policy engine is a Pepr capability named `uds-core-policies`. It mutates and validates Kubernetes resources during admission.

Policy groups:

| File | Policy area |
| --- | --- |
| `security.ts` | Pod security posture: privilege escalation, root user, proc mount, seccomp, SELinux, capabilities. |
| `networking.ts` | Host namespace, host port, ExternalName service, and NodePort service restrictions. |
| `storage.ts` | Volume type restrictions and hostPath write restrictions. |
| `istio.ts` | Istio sidecar override restrictions, traffic interception override restrictions, ambient override restrictions, and protection of Istio UID/GID 1337. |
| `exemptions/index.ts` | Admission-time exemption matching and mutation annotations. |
| `common.ts` | Shared capability, helper functions, Istio proxy image validation, mutation annotations, and security context helpers. |
| `index.ts` | Imports all policy modules and starts the exemption watch. |

Examples of enforced policies:

- Disallow privilege escalation and privileged containers.
- Require non-root users.
- Restrict proc mount.
- Restrict seccomp.
- Disallow risky SELinux options.
- Drop all capabilities.
- Restrict added capabilities to approved values.
- Disallow host namespaces.
- Disallow host ports.
- Restrict ExternalName services.
- Disallow NodePort services.
- Restrict volume types.
- Require hostPath mounts to be read-only.
- Restrict Istio annotations that can bypass secure sidecar or ambient behavior.
- Restrict UID/GID 1337 to trusted Istio proxy containers.

Some policies mutate resources to safer defaults, such as setting `allowPrivilegeEscalation=false`, adding non-root defaults, or adding `drop: ["ALL"]`.

</details>

<details>
<summary>Exemption watch and policy matching</summary>

The exemption system uses:

- `src/pepr/operator/controllers/exemptions/exemptions.ts`
- `src/pepr/operator/controllers/exemptions/exemption-store.ts`
- `src/pepr/policies/exemptions/index.ts`

Flow:

1. The operator watches `UDSExemption` resources.
2. Add and modify events update the in-memory exemption store.
3. Delete events remove exemptions from the store.
4. Policies look up matchers by policy.
5. A request is exempt only when namespace and resource name regex match the request.
6. Mutating policies can annotate admitted resources to show that a policy exemption applied.

The exemption store maps each policy to stored matchers and tracks ownership by exemption UID, which lets modified exemptions replace their old matchers cleanly.

</details>

<details>
<summary>Prometheus capability</summary>

The Pepr Prometheus capability lives under `src/pepr/prometheus/`.

It does three things:

- Mutates `ServiceMonitor` resources to set `fallbackScrapeProtocol` to `PrometheusText0.0.4` when missing.
- Mutates `PodMonitor` resources the same way.
- Validates `Probe` resources so SSO blackbox modules are namespace-scoped.

This is separate from the Package reconciler's monitor generation. The reconciler creates monitor resources from Packages. The Prometheus capability protects and normalizes Prometheus custom resources admitted into the cluster.

</details>

<details>
<summary>Patches capability</summary>

`src/pepr/patches/index.ts` defines a Pepr capability named `patches`.

At the time of inspection it is a placeholder capability for miscellaneous patching behavior. It matters because it is registered in `pepr.ts`, but it does not currently contain the same density of behavior as the operator, policies, or Prometheus capability.

</details>

<details>
<summary>Build, deploy, test, and release workflow</summary>

UDS Core uses UDS task files heavily. The root `tasks.yaml` includes task files from `tasks/` and component directories.

The key pattern:

- `tasks/create.yaml` builds packages and bundles.
- `tasks/setup.yaml` creates local or CI cluster infrastructure.
- `tasks/deploy.yaml` deploys packages and bundles.
- `tasks/test.yaml` runs unit, integration, E2E, HA, upgrade, slim-dev, private PKI, and single-layer tests.
- `tasks/lint.yaml` runs formatting, lint, spelling, license, Helm unittest, and Kubernetes version checks.
- `tasks/publish.yaml` publishes packages, layers, bundles, and snapshot tags to OCI repositories.
- `tasks/iac.yaml` manages cloud test infrastructure through OpenTofu.
- `tasks/utils.yaml` provides shared helper tasks.
- `tasks/backport.yaml` automates backport branch and PR creation.
- `tasks/diagrams.yaml` validates and exports LikeC4 diagrams.

The `tasks/README.md` file is a good lightweight index of task files.

</details>

<details>
<summary>Create tasks</summary>

`tasks/create.yaml` creates UDS Core packages and bundles.

Important behavior:

- Builds the Pepr module with `npx pepr build -z chart`.
- Creates functional layer packages.
- Creates the standard package.
- Supports flavors such as `upstream`, `registry1`, and `unicorn`.
- Supports custom Pepr images.
- Creates a base shim bundle for dev/CI override support.
- Creates the slim dev bundle.
- Creates the K3d checkpoint dev package.

Use this file when package output is wrong, component inclusion changes, or flavor-specific build behavior breaks.

</details>

<details>
<summary>Deploy tasks</summary>

`tasks/deploy.yaml` deploys local and CI packages or bundles.

Important behavior:

- Deploys K3d standard bundles.
- Deploys slim dev bundles.
- Deploys HA variants.
- Deploys private PKI variants.
- Deploys upgrade variants.
- Deploys a single functional layer for focused testing.
- Resolves latest release artifacts from the OCI registry.
- Deploys latest release bundle and test resources for upgrade testing.

Use this file when the package builds but local or CI deployment behaves differently than expected.

</details>

<details>
<summary>Test tasks</summary>

`tasks/test.yaml` is the main test orchestrator.

It covers:

- Unit tests.
- Layer package tests.
- Full UDS Core tests.
- End-to-end tests.
- HA tests.
- Upgrade tests.
- Non-K3d tests.
- Private PKI tests.
- Slim dev tests.
- Single-layer tests.

Unit tests live next to Pepr source under `src/pepr/**`.

Non-unit tests live under `test/`.

The test strategy focuses on UDS Core's unique configuration and integration behavior, not exhaustive testing of upstream projects that already have their own test suites.

</details>

<details>
<summary>Lint tasks</summary>

`tasks/lint.yaml` handles formatting and quality checks.

It includes:

- `uv` setup for lint tooling.
- Pepr format.
- YAML lint.
- codespell.
- addlicense checks and fixes.
- Helm unittest.
- Kubernetes version consistency checks against Terraform and related infrastructure.

This file has a copyright header. If edited in 2026 or later, its year range should include 2026.

</details>

<details>
<summary>Setup, utility, publish, IAC, and backport tasks</summary>

`tasks/setup.yaml`:

- Deploys `uds-k3d`.
- Runs Zarf init.
- Starts local HA PostgreSQL and Redis services for HA tests.

`tasks/utils.yaml`:

- Calculates target OCI repository paths.
- Sets up AKS CoreDNS.
- Configures EKS storage class behavior.
- Fetches gateway IPs.
- Updates local host entries.
- Renames flavored packages.
- Checks multi-architecture images.

`tasks/publish.yaml`:

- Publishes packages, layers, bundles, and snapshot latest tags to OCI repositories.

`tasks/iac.yaml`:

- Applies and destroys OpenTofu-managed test infrastructure.
- Waits for cluster readiness.
- Retrieves kubeconfigs for EKS and RKE2 flows.

`tasks/backport.yaml`:

- Automates branch creation, cherry-pick, and PR creation for backports.

</details>

<details>
<summary>Bundles</summary>

`bundles/` contains deployment bundles used for local development and CI.

| Bundle | Purpose |
| --- | --- |
| `bundles/k3d-standard` | Full local K3d development and test bundle. Includes UDS Core plus the `uds-k3d` dev stack with K3d, Minio, local path provisioner, MetalLB, and NGINX. |
| `bundles/k3d-slim-dev` | Trimmed local development bundle with Istio, Keycloak, and Pepr. Useful for faster feedback. |
| `bundles/base-shim` | Dev/CI shim bundle that exposes override values that Zarf variables cannot currently express well. |

The standard and slim bundles include override examples for Minio, TLS, Keycloak, Grafana, Loki, and related services.

</details>

<details>
<summary>Test applications and test resources</summary>

`src/test/` packages common test applications and test Package CRs.

It deploys:

- Loki ruler test ConfigMap.
- Admin and tenant demo applications.
- Sidecar Authservice protected app.
- Ambient Authservice protected app.
- Curl test workloads.
- Ambient and sidecar egress tests.
- Podinfo with both ServiceMonitor and PodMonitor coverage.

`src/test/tasks.yaml` builds and deploys the test package, verifies admin and tenant routes, checks Authservice redirects, verifies monitor resources, runs network tests, runs test resource tests, runs ambient Playwright tests, runs pod reload tests, and removes test apps.

This folder is valuable because it shows real examples of UDS Packages exercising core behavior.

</details>

<details>
<summary>Test directory</summary>

`test/` contains non-unit tests.

Important areas:

| Path | Purpose |
| --- | --- |
| `test/README.md` | Testing guide. Explains unit vs non-unit tests and how to run them. |
| `test/playwright/` | Browser-driven E2E tests for Grafana, podinfo, portal, ambient waypoint behavior, authentication setup, and private PKI. |
| `test/vitest/` | Cluster-level integration and system tests for Envoy Gateway, probes, Blackbox Exporter, Falco, Loki, Keycloak, network controls, metrics-server, Prometheus, pod reload, uptime, and test resources. |
| `test/vitest/helpers/` | Shared helpers for Kubernetes, Keycloak, Prometheus, Loki, Alertmanager, polling, and port-forward behavior. |
| `test/vitest/pepr-policies/` | Policy-focused tests for storage, security, probes, network, and Istio policy behavior. |
| `test/vitest/trust-bundle/` | Trust bundle tests and manifests. |

Unit tests for Pepr logic are colocated under `src/pepr/**` and are run by the root Vitest config.

</details>

<details>
<summary>GitHub automation and CI</summary>

`.github/` is large, but the main ideas are straightforward.

Important files and directories:

| Path | Purpose |
| --- | --- |
| `.github/filters.yaml` | Maps path changes to functional layers. Used for PR routing and conditional tests. |
| `.github/workflows/` | CI workflows for tests, release, publishing, IAC, CA cert checks, docs shim, scorecard, LULA, slim dev, private PKI, and cloud provider test matrices. |
| `.github/actions/` | Reusable local actions for setup, tool setup, unit tests, lint checks, save logs, debug output, test routing, Slack alerting, autogenerated checks, multiarch checks, and Renovate readiness. |
| `.github/actions/renovate-readiness/README.md` | Explains the custom Renovate readiness process. |
| `.github/test-infra/` | OpenTofu/Terraform infrastructure for AWS EKS, AWS RKE2, Azure AKS, storage, IRSA, KMS, S3, RDS, Loki, and Velero test dependencies. |

Layer path routing from `.github/filters.yaml`:

- `crds`: `packages/crds/**`, `src/pepr/uds-cluster-crds/**`
- `base`: `packages/base/**`, `src/istio/**`, `src/pepr/**`, `bundles/base-shim/**`
- `identity-authorization`: `packages/identity-authorization/**`, `src/keycloak/**`, `src/authservice/**`
- `logging`: `packages/logging/**`, `src/loki/**`, `src/vector/**`
- `runtime-security`: `packages/runtime-security/**`, `src/falco/**`
- `backup-restore`: `packages/backup-restore/**`, `src/velero/**`
- `metrics-server`: `packages/metrics-server/**`, `src/metrics-server/**`
- `monitoring`: `packages/monitoring/**`, `src/prometheus-stack/**`, `src/grafana/**`
- `portal`: `packages/portal/**`, `src/portal/**`

</details>

<details>
<summary>Renovate readiness automation</summary>

UDS Core supports upstream, registry1, and unicorn flavors. Dependency updates often arrive for one flavor before corresponding images are ready in the others.

The Renovate readiness flow exists to prevent expensive CI from running too early.

Pieces:

- `renovate.json` groups dependency updates by component and support area.
- `.github/actions/renovate-readiness/` orchestrates PR labeling and readiness decisions.
- `scripts/renovate/getImagesAndCharts.ts` extracts charts and images from `zarf.yaml` files.
- `scripts/renovate/compareImagesAndCharts.ts` compares old and new extracted data and emits labels.

Labels include:

- `waiting on ironbank`
- `waiting on unicorn`
- `helm-chart-only`
- `needs-review`
- `major-helm-update`
- `major-image-update`

Pepr updates are a special case. The action checks the package dependency and Pepr controller image variables in `tasks/create.yaml` so upstream, registry1, and unicorn Pepr versions stay aligned.

</details>

<details>
<summary>Documentation structure</summary>

`docs/` is the published documentation source plus developer docs.

Main areas:

| Path | Purpose |
| --- | --- |
| `docs/index.mdx` | Product landing page and key capabilities. |
| `docs/getting-started/` | Local demo and production setup. |
| `docs/concepts/` | Conceptual docs for platform, core features, configuration, packaging, CRDs, layers, environments, flavors, releases, and security. |
| `docs/how-to-guides/` | Task-oriented docs for networking, identity, monitoring, logging, backup, runtime security, policy, packaging, HA, and platform features. |
| `docs/reference/` | Reference material for configuration, policies, operator, CRDs, schemas, security, versioning, and deprecations. |
| `docs/operations/` | Troubleshooting, runbooks, upgrades, configuration changes, and release notes. |
| `docs/dev/` | Developer-facing docs and internal guidance. |

Useful docs to read early:

- `docs/concepts/overview.mdx`
- `docs/concepts/platform/functional-layers.mdx`
- `docs/concepts/configuration-and-packaging/crd-overviews.mdx`
- `docs/reference/operator-and-crds/overview.mdx`
- `docs/reference/operator-and-crds/packages-v1alpha1-cr.md`
- `docs/reference/operator-and-crds/exemptions-v1alpha1-cr.md`
- `docs/reference/operator-and-crds/clusterconfig-v1alpha1-cr.md`

Docs style guidance lives in:

- `docs/dev/style-rules.md`
- `docs/dev/voice-profile.md`
- `.ai/docs/`

</details>

<details>
<summary>Architecture decision records</summary>

`adrs/` explains why the architecture looks the way it does.

Important ADRs:

| ADR | Decision |
| --- | --- |
| `0001-record-architecture-decisions.md` | Use ADRs to record significant decisions. |
| `0002-uds-core-functional-layers.md` | Keep functional layers in the monorepo and group components by capability. |
| `0003-exclude-istio-from-policy-engine.md` | Superseded proposal about excluding Istio from policy enforcement to avoid bootstrapping deadlocks. |
| `0004-implement-per-namespace-webhook-failure-policy.md` | Use webhook failure policy behavior to protect Istio availability while keeping policy enforcement active where possible. |
| `0005-switch-neuvector-to-falco.md` | Replace NeuVector runtime security with Falco because of complexity and resource overhead. |
| `0006-deprecation-policy.md` | Remove deprecated features only in major releases and track them in `DEPRECATIONS.md`. |
| `0007-cluster-less-crd-generation-workflow.md` | Generate CRDs without needing a cluster, from TypeScript source to static YAML and generated types. |
| `0008-crd-versioning.md` | Use Kubernetes-native CRD versioning principles. |
| `0009-standalone-crd-layer.md` | Add a standalone CRD layer for pre-core infrastructure and exemptions. |
| `0010-allow-opt-in-public-clients.md` | Allow public SSO clients only through explicit opt-in and strict safeguards. |

Read ADRs when a design feels more complicated than expected. The complication usually came from an operational constraint.

</details>

<details>
<summary>Scripts and maintenance tooling</summary>

`scripts/` contains focused maintenance tools rather than general application code.

| Path | Purpose |
| --- | --- |
| `scripts/root-ca-retriever/` | Downloads, inventories, checks, filters, and writes DoD and public CA certificates. Updates the operator config chart with base64 trust bundles. |
| `scripts/renovate/` | Extracts images and charts from Zarf packages and compares dependency updates across flavors for Renovate readiness. |
| `scripts/keycloak-crl-airgap/` | Builds a small airgap package for Keycloak CRL support. |
| `scripts/check-multiarch.sh` | Checks image architecture support for release and CI workflows. |
| `scripts/postgres-ha-setup.sql` | Supports local HA database setup for tests. |

The script subdirectories have their own `package.json`, `package-lock.json`, TypeScript config, test config, and unit tests.

</details>

<details>
<summary>Generated and bulky files to avoid summarizing one by one</summary>

These files matter, but they are not useful to document individually:

| Area | Why not inspect one by one | What to say instead |
| --- | --- | --- |
| `certs/dod/**/*.cer` | Large trust anchor and intermediate certificate inventory. | Explain that DoD, ECA, federal SSP, NFI, partner, and cross-certificate chains are maintained for trust bundle generation. |
| `certs/public/ca-bundle.pem` | Generated or maintained bundle of trusted public CAs. | Explain that public trust is controlled by `certs/public/uds-core-public-ca-trust-config.yaml`. |
| `src/pepr/operator/crd/generated/**` | Generated TypeScript clients and types. | Explain source-to-generated chain and update task. |
| `schemas/*.schema.json` | Generated JSON schema artifacts. | Verify when CRDs change. Do not hand edit. |
| `docs/reference/operator-and-crds/*-cr.md` | Generated reference docs from CRD schemas. | Regenerate from `src/pepr/tasks.yaml gen-crds`. |
| `package-lock.json` files | Dependency lockfiles. | Inspect only for dependency reviews or lockfile conflicts. |
| Dashboard JSON files | Grafana dashboards can be large. | Summarize dashboard purpose and owning component. |
| Embedded `dev.uds.icon` base64 values | Large inline SVG metadata in Zarf manifests. | Treat as package metadata noise. |
| Helm test snapshots and generated chart output | Mechanically consumed by Helm tests. | Summarize test purpose unless debugging a failed assertion. |

</details>

<details>
<summary>Change impact map</summary>

Use this section to know what else to check when changing a file.

| If you change | Also inspect or update |
| --- | --- |
| `src/pepr/operator/crd/sources/**` | `src/pepr/tasks.yaml gen-crds`, `schemas/`, `src/pepr/uds-cluster-crds/templates/`, `src/pepr/operator/crd/generated/`, and `docs/reference/operator-and-crds/`. |
| Package CRD fields | Package validator, docs reference, examples under docs and `src/test`, deprecation notes if fields replace old fields. |
| Network `allow` behavior | Package validator, network generators, NetworkPolicy tests, docs networking guides, test app packages. |
| Mesh mode or Istio egress behavior | Istio egress controllers, namespace controller, authorization policies, network policies, docs networking pages, E2E network tests. |
| SSO client behavior | Package validator, Keycloak client sync, Authservice controllers, docs identity guides, Keycloak tests, public client tests. |
| Authservice behavior | Authservice config, authorization policies, ambient waypoint logic, monitoring exemptions, Playwright auth tests. |
| Monitoring fields | ServiceMonitor/PodMonitor controllers, Prometheus capability, docs monitoring guides, Prometheus and blackbox tests. |
| Uptime probe behavior | Uptime probe controller, blackbox config, Prometheus Probe validator, docs uptime guide, uptime tests. |
| CA bundle behavior | CA bundle controller, root CA retriever scripts, operator config chart, trust bundle tests, docs trust bundle guide. |
| Component versions | `src/<component>/zarf.yaml`, flavor values, Renovate grouping, scripts/renovate behavior, release notes when user-visible. |
| Functional layer composition | `packages/<layer>/zarf.yaml`, `packages/standard/zarf.yaml`, `.github/filters.yaml`, docs functional layers, tests for layer builds. |
| Standard package composition | `packages/standard/zarf.yaml`, bundles, release-please extra files, docs overview, CI path filters. |
| Test tasks | `tasks/test.yaml`, component `tasks.yaml`, workflows that call the task, `test/README.md`. |
| Docs structure or conventions | `.ai/docs/`, `docs/dev/style-rules.md`, `docs/dev/voice-profile.md`. |
| Deprecation behavior | `DEPRECATIONS.md`, ADR 0006, validators, migration code, release notes, docs references. |

</details>

<details>
<summary>Junior developer path through the repo</summary>

If you are newer to this repository, follow this path:

1. Read `README.md` to understand the product.
2. Read `docs/concepts/overview.mdx`.
3. Read `docs/concepts/platform/functional-layers.mdx`.
4. Read `packages/standard/zarf.yaml` but ignore the embedded icon blob.
5. Read one simple layer, such as `packages/metrics-server/zarf.yaml`.
6. Read the matching source component under `src/metrics-server/`.
7. Read `src/test/zarf.yaml` to see Package CRs and test workloads in action.
8. Read `test/README.md`.
9. Then read `pepr.ts` and the Package reconciler.

The key skill is learning the package-to-layer-to-standard flow before trying to understand every controller.

</details>

<details>
<summary>Mid-level developer path through the repo</summary>

If you are comfortable with Kubernetes and TypeScript, focus on behavior boundaries:

1. Start with the Package CRD source schema.
2. Read the Package validator.
3. Read the Package reconciler.
4. Follow one feature end to end:
   - For networking, follow `Package.spec.network.allow` into validators, NetworkPolicies, Istio AuthorizationPolicies, and tests.
   - For SSO, follow `Package.spec.sso` into Keycloak client sync, Authservice config, generated secrets, and tests.
   - For monitoring, follow `Package.spec.monitor` into generated monitor resources and Prometheus mutations.
   - For uptime, follow `expose[].uptime` into Probe creation and blackbox config.
5. Check docs and tests for that same path.

This is where the repo gets interesting: most features are declarative in CRDs but procedural in the reconciler.

</details>

<details>
<summary>Senior developer path through the repo</summary>

For architectural review, focus on ownership, contracts, and failure modes:

- Public API boundaries in `VERSIONING.md`.
- Deprecation process in ADR 0006 and `DEPRECATIONS.md`.
- Functional layer model in ADR 0002 and `packages/`.
- Standalone CRD layer in ADR 0009.
- Webhook failure policy and Istio bootstrapping constraints in ADRs 0003 and 0004.
- CRD generation workflow in ADR 0007.
- Public SSO client risk controls in ADR 0010 and `package-validator.ts`.
- Package finalizer behavior and retry semantics in `reconcilers/`.
- Server-side apply ownership cleanup in reload and namespace controllers.
- Shared egress orchestration across ambient and sidecar modes.
- CI layer routing in `.github/filters.yaml`.
- Renovate readiness for multi-flavor dependency consistency.

The main senior-level questions are:

- Does this change alter the public API?
- Does it change default security posture?
- Does it create a reconciliation ownership conflict?
- Does it work in both ambient and sidecar mode?
- Does it work before and after identity is deployed?
- Does it work across upstream, registry1, and unicorn flavors?
- Does it preserve airgap and egress-limited assumptions?

</details>

<details>
<summary>Common debugging entry points</summary>

| Symptom | Start with |
| --- | --- |
| Package is stuck pending, failed, retrying, or removing | `package-reconciler.ts`, `reconcilers/index.ts`, Package status conditions, operator logs. |
| Generated NetworkPolicy is missing or wrong | `network/policies.ts`, `network/generate.ts`, Package validator, Package `allow` entry. |
| Istio route does not work | `istio-resources.ts`, `virtual-service.ts`, `service-entry.ts`, gateway values, Package `expose` entry. |
| Egress is broken | `istio/egress.ts`, `egress-sidecar.ts`, `egress-ambient.ts`, network generators, mesh mode. |
| SSO client did not appear | `keycloak/client-sync.ts`, Keycloak credentials mode, Package `sso` validation, identity deployed state. |
| Authservice does not protect a workload | `authservice/authservice.ts`, `authservice/authorization-policy.ts`, selector labels, waypoint logic, mesh mode. |
| Prometheus is not scraping | `monitoring/service-monitor.ts`, `monitoring/pod-monitor.ts`, Prometheus capability mutations, monitor NetworkPolicies. |
| Uptime probe does not authenticate | `uptime/probe.ts`, `uptime/config.ts`, Probe validator, generated Keycloak probe client. |
| CA bundle not present | `ca-bundles/ca-bundle.ts`, `config/config.ts`, `ClusterConfig`, `uds-operator-config` Secret. |
| Pods do not restart after Secret or ConfigMap change | `reload/pod-reload.ts`, `reload/reload-utils.ts`, resource labels and annotations. |
| CI did not run expected tests | `.github/filters.yaml`, workflow conditionals, `.github/actions/test-routing`. |
| Renovate PR is stuck | `.github/actions/renovate-readiness/README.md`, `scripts/renovate/`, PR labels. |

</details>

<details>
<summary>Final quality checklist for docs changes</summary>

Before publishing docs or wiki content based on this repo:

- Use active voice.
- Use sentence case headings.
- Avoid em dashes.
- Avoid emojis.
- Use fenced code blocks with language identifiers.
- Add a lead-in sentence before lists and code blocks.
- Keep instructions direct and reader-focused.
- Match the existing docs voice: practical, confident, precise, and operational.
- Update `.ai/docs/` if a documentation convention changes.
- Update product docs when code changes alter user-facing behavior.
- Update generated CRD docs only through generation tasks.

</details>
