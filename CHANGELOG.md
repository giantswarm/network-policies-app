# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.1] - 2026-12-03

### Added

- Add `allowEgressToDNS.nodeLocal` to allow DNS to a resolver on the node itself, such as AKS LocalDNS.

### Changed

- Align the chart `appVersion` with the chart version.

## [0.6.0] - 2026-11-09

### Added

- Add `denyByDefault.clusterWide` to replace the per-namespace default deny with a single clusterwide policy, with the namespace opt-out label `policy.giantswarm.io/default-deny: "false"`.
- Add `denyByDefault.clusterWide.allowDNS` to allow DNS egress for every namespace the clusterwide deny covers.
- Add five standard allows, always rendered and purely additive, each selecting the namespaces labelled `policy.giantswarm.io/allow-<dns|kube-apiserver|webhook-ingress|ingress-controller|metrics-scraping>: "true"`, and `standardAllows.webhookIngress.fromEntities` for the webhook ingress source.
- Add the `clusterwide-deny` E2E test suite for the clusterwide default deny, its opt-out label, the Same-namespace policy and the standard allow labels.

## [0.5.0] - 2026-10-26

### Added

- Add `hubbleRelay` to allow the AKS ACNS `hubble-relay` through the default deny.

### Changed

- Move the chart to `helm/network-policies` to match its name, in preparation for devctl-generated CI.

## [0.4.0] - 2026-10-19

### Added

- Add `allowEgressToUpstreamDNS` to allow pods with `dnsPolicy: Default` to reach upstream DNS resolvers.
- Add `azureWorkloadIdentityWebhook` to allow the AKS workload identity webhook through the default deny.

## [0.3.2] - 2026-09-29

### Changed

- Convert the `allow-ingress-from-konnectivity` `CiliumNetworkPolicy` into a `CiliumClusterwideNetworkPolicy` named
  `allow-kyverno-ingress-from-konnectivity`, selecting the Kyverno admission controller pods by namespace label.

## [0.3.1] - 2026-09-22

### Changed

- Always exclude the `karpenter` and `aws-load-balancer-controller` namespaces from `denyEgressToIMDS`.

## [0.3.0] - 2026-09-04

### Changed

- Move the team annotation from the legacy `application.giantswarm.io/team` key to
  `io.giantswarm.application.team`, and point `_helpers.tpl` at the new key. The emitted label key is
  unchanged, and `labels.common` is not included by any template, so rendered output is identical.

### Added

- Add `keywords` to `Chart.yaml`.
- Declare the `io.giantswarm.application.audience` (`all`) and
  `io.giantswarm.application.managed` (`true`) annotations, completing the
  [chart metadata standard](https://docs.giantswarm.io/reference/platform-api/chart-metadata/).
- Add optional `denyEgressToIMDS` policy denying pod egress to the instance metadata service. Disabled by default.
- Add apptest-framework e2e test suite.

## [0.2.0] - 2026-06-05

### Added

- Add support for AKS selector labels.

### Changed

- Deprecated the .Values.kamaji in favour of the more generic .Values.konnectivityAgent to control the behaviour for the `konnectivity-agent`.

## [0.1.3] - 2026-01-06

### Fixed

- Fixed broken templating.

## [0.1.2] - 2025-12-29

### Added

- Add support for Kamaji.

## [0.1.1] - 2024-04-10

### Changed

- Ownership in Chart.yaml

### Fixed

- Build with ABS.

## [0.1.0] - 2024-03-26

### Added

- Add `allowEgressToDNS` policy disabled by default.
- Add `allowEgressToProxy` policy disabled by default.

### Removed

- Remove coredns `CiliumClusterwideNetworkPolicy`.

## [0.0.4] - 2024-02-13

- Changed: Disable coredns `CiliumClusterwideNetworkPolicy` by default.

## [0.0.3] - 2023-11-21

- Fixed: Minor fixes.

## [0.0.2] - 2023-11-21

- added: `CiliumClusterwideNetworkPolicy` for coredns

## [0.0.1] - 2023-11-02

- changed: `app.giantswarm.io` label group was changed to `application.giantswarm.io`

[Unreleased]: https://github.com/giantswarm/network-policies-app/compare/v0.6.1...HEAD
[0.6.1]: https://github.com/giantswarm/network-policies-app/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/giantswarm/network-policies-app/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/giantswarm/network-policies-app/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/giantswarm/network-policies-app/compare/v0.3.2...v0.4.0
[0.3.2]: https://github.com/giantswarm/network-policies-app/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/giantswarm/network-policies-app/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/giantswarm/network-policies-app/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/network-policies-app/compare/v0.1.3...v0.2.0
[0.1.3]: https://github.com/giantswarm/network-policies-app/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/giantswarm/network-policies-app/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/giantswarm/network-policies-app/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/giantswarm/network-policies-app/compare/v0.0.4...v0.1.0
[0.0.4]: https://github.com/giantswarm/network-policies-app/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/giantswarm/network-policies-app/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/giantswarm/network-policies-app/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/giantswarm/network-policies-app/releases/tag/v0.0.1
