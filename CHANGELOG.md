# Changelog

## 0.3.3

- Security: pin `react-router` to 7.18.7 under `@grafana/ui` (GHSA-x8j4-g9rr-8j87). Build and types only: Grafana provides it at runtime, and the bundle is unchanged.

## 0.3.2

- Security: bump transitive `cross-spawn`, `websocket-driver`, `ws`, `dompurify` and `minimatch` to patched versions.
- Add a plugin description to `plugin.json`.
- Release built and submitted from the `v0.3.2` tag so the archive matches its source and `package.json` version.
- Dev server: provisioned dashboard now queries the provisioned TestData datasource and shows the hostmap.

## 0.3.1

- Security: pin patched transitive dependencies.
- Target Grafana >= 13.0.0, `@grafana/*` 13.3 and React 19.

## 0.3.0

- Allow dashboard variables as group-by / node ID labels.

## 0.2.0

- Support multiple queries and a node tooltip on click.

## 0.1.0

Initial release.
