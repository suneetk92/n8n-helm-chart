# Changelog

All notable changes to the n8n chart are documented here. The chart follows
[semantic versioning](https://semver.org/); breaking changes bump the major version and are
accompanied by upgrade steps in the chart README's "Upgrading" section.

<!-- next-release --><!-- chart-version.yml inserts each release directly below this marker. Do not remove or reword it: the workflow fails if it is missing. -->

## 5.7.5

### Changed

- n8n `3.8.4` -> `3.8.6` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.7.4

### Changed

- n8n `3.8.3` -> `3.8.4` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.7.3

### Changed

- n8n `3.8.2` -> `3.8.3` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.20.0` -> `1.21.0` (all three `n8n-sandbox-service-*` images).

## 5.7.2

### Changed

- n8n `3.8.1` -> `3.8.2` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.7.1

### Changed

- n8n `3.8.0` -> `3.8.1` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.7.0

### Changed

- n8n `3.7.4` -> `3.8.0` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.6.2

### Changed

- n8n `3.7.2` -> `3.7.4` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.6.1

### Changed

- n8n `3.7.0` -> `3.7.2` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.6.0

### Changed

- n8n `3.6.4` -> `3.7.0` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.5.3

### Changed

- n8n `3.6.2` -> `3.6.4` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.5.2

### Changed

- n8n `3.6.1` -> `3.6.2` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.18.1` -> `1.19.0` (all three `n8n-sandbox-service-*` images).

## 5.5.1

### Changed

- n8n `3.6.0` -> `3.6.1` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.5.0

### Changed

- n8n `3.5.4` -> `3.6.0` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.18.0` -> `1.18.1` (all three `n8n-sandbox-service-*` images).

## 5.4.4

### Changed

- n8n `3.5.3` -> `3.5.4` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.4.3

### Changed

- n8n `3.5.2` -> `3.5.3` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.17.0` -> `1.18.0` (all three `n8n-sandbox-service-*` images).

## 5.4.2

### Changed

- n8n `3.5.1` -> `3.5.2` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.4.1

### Changed

- n8n `3.5.0` -> `3.5.1` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.4.0

### Changed

- n8n `3.4.1` -> `3.5.0` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.16.0` -> `1.17.0` (all three `n8n-sandbox-service-*` images).

## 5.3.1

### Changed

- n8n `3.4.0` -> `3.4.1` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.3.0

### Changed

- n8n `3.3.0` -> `3.4.0` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.15.0` -> `1.16.0` (all three `n8n-sandbox-service-*` images).

## 5.2.0

### Changed

- n8n `3.2.2` -> `3.3.0` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.1.1

### Changed

- n8n `3.2.0` -> `3.2.2` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.14.0` -> `1.15.0` (all three `n8n-sandbox-service-*` images).
- npm-install init container `node:24-alpine` -> `node:26-alpine`.

## 5.1.0

### Changed

- n8n `3.1.0` -> `3.2.0` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 5.0.0

Moves the chart to **n8n 3.x**. See "To 5.0.0" in the chart README for upgrade steps.

### Changed

- **Breaking:** the chart now targets n8n 3.x: `appVersion` moves from `2.47.2` to `3.1.0` (the tag for
  both `n8nio/n8n` and `n8nio/runners`). Review the
  [n8n 3.0 breaking changes](https://docs.n8n.io/changelog/v30-breaking-changes): removed nodes, the
  Execute Sub-workflow Local File / URL sources, `$getPairedItem` and AI Agent v1 are workflow-level
  and need migrating by hand.
- **Breaking:** `binaryData.localStoragePath` now renders `N8N_STORAGE_PATH` (previously
  `N8N_BINARY_DATA_STORAGE_PATH`, deprecated in n8n 3.0) and does so in every binary data mode, not
  only `filesystem`. n8n 3.0 renames its `binaryData` directory to `storage`; a volume mounted at
  `/home/node/.n8n/binaryData` must move to `/home/node/.n8n/storage`.
- `webhook.url` renders `N8N_WEBHOOK_URL` instead of the deprecated `WEBHOOK_URL`, which now also
  covers test webhooks.
- n8n 3.0 stops loading unverified community packages by default. The chart sets
  `N8N_UNVERIFIED_PACKAGES_ENABLED=true` whenever `nodes.external.packages` lists a community package
  (`n8n-nodes-*`), so installed community nodes keep loading.
- Queue mode: manual executions always run on workers in n8n 3.0. Size worker memory accordingly.
- `taskRunners.taskTimeout`, `binaryData.mode`, `binaryData.localStoragePath` and the SSRF and
  `aiAssistant.modules` documentation reflect the n8n 3.0 defaults (task timeout 60 s, expanded SSRF
  block list, Chat Hub off by default).
- The S3 credential env vars for the binary data store are rendered from one shared helper
  (`n8n.binaryData.secretEnv`) instead of four copies.

### Added

- `binaryData.mode: azure` and `binaryData.azure.*` for Azure Blob Storage: container, account name,
  endpoint, connection string, account key, an existing Secret, or `authAutoDetect` for workload and
  managed identity.
- `binaryData.s3.authAutoDetect` (`N8N_EXTERNAL_STORAGE_S3_AUTH_AUTO_DETECT`) to authenticate with the
  pod's own AWS identity (IRSA, EKS Pod Identity, instance profile) instead of an access key pair.
- `nodes.external.unverifiedPackages` to force `N8N_UNVERIFIED_PACKAGES_ENABLED` on or off.

### Removed

- `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` is no longer set in queue mode; n8n 3.0 removed the variable.
## 4.9.2

### Changed

- n8n `2.47.1` -> `2.47.2` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.9.1

### Changed

- n8n `2.47.0` -> `2.47.1` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.9.0

### Changed

- n8n `2.46.4` -> `2.47.0` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.8.4

### Changed

- n8n `2.46.3` -> `2.46.4` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.12.0` -> `1.13.0` (all three `n8n-sandbox-service-*` images).

## 4.8.3

### Changed

- n8n `2.46.2` -> `2.46.3` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.8.2

### Changed

- n8n `2.46.1` -> `2.46.2` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.8.1

### Changed

- n8n `2.46.0` -> `2.46.1` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.11.0` -> `1.12.0` (all three `n8n-sandbox-service-*` images).

## 4.8.0

### Changed

- n8n `2.45.4` -> `2.46.0` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.7.4

### Changed

- n8n `2.45.3` -> `2.45.4` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.7.3

### Changed

- n8n `2.45.2` -> `2.45.3` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.10.0` -> `1.11.0` (all three `n8n-sandbox-service-*` images).

## 4.7.2

### Changed

- n8n `2.45.1` -> `2.45.2` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.9.0` -> `1.10.0` (all three `n8n-sandbox-service-*` images).

## 4.7.1

### Changed

- n8n `2.45.0` -> `2.45.1` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.7.0

### Changed

- n8n `2.44.4` -> `2.45.0` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.6.4

### Changed

- n8n `2.44.3` -> `2.44.4` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.8.1` -> `1.9.0` (all three `n8n-sandbox-service-*` images).

## 4.6.3

### Changed

- n8n `2.44.2` -> `2.44.3` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.6.2

### Changed

- n8n `2.44.1` -> `2.44.2` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.6.1

### Changed

- n8n `2.44.0` -> `2.44.1` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.8.0` -> `1.8.1` (all three `n8n-sandbox-service-*` images).

## 4.6.0

### Changed

- n8n `2.43.4` -> `2.44.0` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.7.0` -> `1.8.0` (all three `n8n-sandbox-service-*` images).

## 4.5.4

### Changed

- n8n `2.43.3` -> `2.43.4` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.6.0` -> `1.7.0` (all three `n8n-sandbox-service-*` images).

## 4.5.3

### Changed

- n8n `2.43.2` -> `2.43.3` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.5.2

### Changed

- n8n `2.43.1` -> `2.43.2` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.5.1

### Changed

- n8n `2.43.0` -> `2.43.1` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.5.0

### Changed

- n8n `2.42.3` -> `2.43.0` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.4.2

### Changed

- n8n `2.42.2` -> `2.42.3` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.5.0` -> `1.6.0` (all three `n8n-sandbox-service-*` images).

## 4.4.1

### Changed

- n8n `2.42.0` -> `2.42.2` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.4.0

### Changed

- n8n `2.41.3` -> `2.42.0` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.3.3

### Changed

- n8n `2.41.2` -> `2.41.3` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.3.2

### Changed

- n8n `2.41.1` -> `2.41.2` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.3.1

### Changed

- n8n `2.41.0` -> `2.41.1` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.3.0

### Changed

- n8n `2.40.5` -> `2.41.0` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.2.2

### Changed

- n8n `2.40.4` -> `2.40.5` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.2.1

### Changed

- n8n `2.40.3` -> `2.40.4` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).

## 4.2.0

### Changed

- n8n `2.39.2` -> `2.40.3` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- Sandbox service `1.3.4` -> `1.4.0` (all three `n8n-sandbox-service-*` images).
- npm-install init container `node:20-alpine` -> `node:24-alpine`.

## 4.1.1

### Changed

- n8n `2.38.4` -> `2.39.2` (`appVersion`, the tag for both `n8nio/n8n` and `n8nio/runners`).
- wait-for-main init container `busybox:1.36` -> `busybox:1.38`.

## 4.1.0

### Added

- `waitContainer.image` (`repository`, `tag`, `pullPolicy`) for the `wait-for-main` init containers.
  `busybox:1.36` was hardcoded in four templates, so it could neither be overridden for an air-gapped
  registry nor be seen by a dependency updater. The default is unchanged.

### Changed

- **Renovate replaces Dependabot.** Dependabot could not see any of this chart's image versions:
  `appVersion` is not a dependency manifest entry, and its docker ecosystem does not parse the
  `repository`/`tag` split that Helm values use. Renovate's `helm-values` manager handles the values
  images, and two custom managers track `Chart.yaml` `appVersion` and
  `sandboxService.image.version`. Patch-level n8n updates and base-image minor/patch updates
  automerge; sandbox-service updates and n8n *major* updates wait for review.
  `appVersion` is tracked against `n8nio/n8n`. Because it is also the tag for `n8nio/runners`, CI and
  `chart-version.yml` both verify that `n8nio/runners:<appVersion>` exists before the chart can be
  merged, tagged or published — a release that reached `n8nio/n8n` first would otherwise break every
  install using `taskRunners.mode: external`. The check fails closed on a definitive 404 and only
  warns on other registry errors, so a Docker Hub outage cannot block a release.
- **Only tagged versions are published.** `oci-registry.yml` triggers on `v*` tags rather than racing
  CI on push, verifies a human-pushed tag has a green `CI` run, and skips a version that is already
  published. OCI tags are immutable, so a bad chart previously could not be unpublished.
- New `chart-version.yml` does the release bookkeeping Renovate cannot: when an image version lands
  on `main` it bumps the chart version, adds a CHANGELOG entry, regenerates the README, validates,
  tags, creates the GitHub release, and dispatches the publish — **only when `appVersion` changed.**

## 4.0.0

### Removed

- **The nine deprecated root-level values are gone.** Move each to the per-component block that
  replaces it — `main`, `worker`, `webhook`, `webhook.mcp`:
  `extraEnvVars`, `extraEnv`, `extraSecretNamesForEnvFrom`, `resources`, `livenessProbe`,
  `readinessProbe`, `volumes`, `volumeMounts`, `affinity`. They had been deprecated with a NOTES
  warning, and each was resolved through a `default .Values.<x> .Values.<component>.<x>` fallback
  at 42 sites plus 12 probe merges across the six pod templates. Removing them deletes that
  duplication, which is the same per-template divergence that produced several of the bugs fixed in
  3.1.0 and 3.3.0.
- **`license.autoNenew`** (and its `enabled` / `offsetInHours`), a misspelled alias kept for
  back-compat. Use `license.autoRenew`.
- **`binaryData.availableModes`**, ignored since 3.0.0 because n8n 2.0 removed
  `N8N_AVAILABLE_BINARY_DATA_MODES`. Use `binaryData.mode`.

All three are now rejected by `values.schema.json` rather than silently ignored, so an upgrade that
still sets them fails with a clear validation error instead of quietly dropping the setting. See the
chart README's "To 4.0.0" section.

### Changed

- CI dropped `chart-testing` in favour of calling `helm lint`, `helm unittest` and a plain
  `helm install --wait` into kind directly, removing `.github/configs/ct-lint.yaml` and
  `lintconf.yaml`. `helm lint` still validates `values.schema.json`.
- Removed the KubeLinter/Trivy `security-scan` workflow, `.kube-linter.yaml`, the three now-dead
  `ignore-check.kube-linter.io` annotations in `pdb.yaml`, and the inert `.pre-commit-config.yaml`
  (its single `helm-docs` hook duplicates the CI drift check).

## 3.3.1

### Fixed

- Sandbox container creation no longer fails with
  `rpc error: code = Unauthenticated desc = invalid api key`. `auth.runnerApiKey` is the credential
  the API presents to the runner and `auth.runnerApiKeys` is the list the runner accepts, but each
  fell back to its own `generateRandomHex`, so on a default install the two were unrelated random
  values and the runner rejected every request. `runnerApiKeys` is now derived from `runnerApiKey`
  when it is not set explicitly, and the chart refuses to install if both are set and the presented
  key is absent from the accepted list.

## 3.3.0

### Fixed

- The sandbox pods are no longer picked up as endpoints of the main `n8n` Service. Both sandbox
  `selectorLabels` helpers set `app.kubernetes.io/name` from `n8n.name`, which is exactly what the
  main Service selects on — that selector carries no component label — so the Service adopted the
  sandbox API and runner pods alongside the real one. Roughly two thirds of the traffic to the n8n
  host was answered by the wrong pod: `401` from the sandbox API, and `502` from the runner, whose
  HTTP port serves TLS and reset the ingress controller's plaintext connections. In practice the
  n8n Assistant could not work at all. The sandbox selectors now use dedicated
  `n8n-sandbox-api` / `n8n-sandbox-runner` names, matching what the worker, webhook and MCP webhook
  components already did.

  **This changes `spec.selector` on the sandbox Deployment and StatefulSet, which Kubernetes treats
  as immutable.** See the chart README's "To 3.3.0" section for the manual step.

## 3.2.0

### Fixed

- `sandboxService.enabled: true` with default TLS settings is now rejected at install time instead of
  producing pods that hang forever. `tls.mode` defaults to `existingSecret`, but nothing required the
  four `tls.certificates.*.secretName` values, so the chart fell back to derived
  `<release>-sandbox-*-tls` names that it never creates and the API and runner pods sat in
  `FailedMount` indefinitely (`secret "…-sandbox-runner-registration-tls" not found`). The API and
  runner authenticate each other with mTLS and there is no plaintext mode, so all four Secrets must
  exist: either pre-create them and set the names, or use `tls.mode: certManager` with an
  `issuerRef`.
- Four documented values that reached no rendered output are now honoured:
  `sandboxService.tls.certManager.duration` / `renewBefore` (never emitted on any of the four
  Certificates, so cert-manager silently applied its own 90d/30d defaults instead of the documented
  values), `db.sqlite.database` (no `DB_SQLITE_DATABASE`), `db.postgresdb.ssl.rejectUnauthorized`
  (no `DB_POSTGRESDB_SSL_REJECT_UNAUTHORIZED`, so SSL verification could not be relaxed), and
  `npmRegistry.url`, which is now turned into a minimal `.npmrc` when `customNpmrc` and
  `secretName` are unset rather than doing nothing.
- `waitContainerSecurityContext` is now nil-guarded in the four templates that use it. It is the only
  optional root value that was dereferenced unguarded, so setting it to `null` emitted
  `securityContext: null` and silently discarded the hardening defaults.

### Changed

- `values.schema.json` now declares five keys that ship as defaults in `values.yaml` but were
  previously accepted only because their parent allowed additional properties, so they received no
  validation: `securityContext.privileged`, `securityContext.runAsGroup`,
  `waitContainerSecurityContext.privileged`, `waitContainerSecurityContext.runAsGroup` and
  `strategy.rollingUpdate` (whose `maxSurge`/`maxUnavailable` accept a count or a percentage).
  Typos and wrong types in these are now rejected at install rather than silently ignored.

## 3.1.0

### Fixed

- `smtp` and `instanceOwner` are now actually wired up. Both Secrets were created but never
  referenced by any container, so `N8N_SMTP_PASS` and `N8N_INSTANCE_OWNER_PASSWORD_HASH` never
  reached n8n — SMTP auth failed (no invites or password resets) and the instance owner was pinned
  by `N8N_INSTANCE_OWNER_MANAGED_BY_ENV` without the hash it needs. `existingSecret`,
  `passwordKey` and `passwordHashKey` were consequently inert and now work.
- `license.enabled: true` without an activation key no longer breaks the pod. Every pod template
  added an `envFrom.secretRef` for the activation-key Secret, which is only created when
  `license.activationKey` is set, so the pod failed with `CreateContainerConfigError`. The
  reference is now rendered only when `activationKey` or `existingActivationKeySecret` is set.
- `aiAssistant.enabled: true` without a model key no longer breaks the pod, and
  `aiAssistant.existingModelApiKeySecret` now works. The guard was
  `or modelApiKey (not existingModelApiKeySecret)`, which was true when *neither* was set (pointing
  at a Secret the chart never creates) and false when *only* the existing-secret was set.
- `main.count: 1` combined with `persistence.accessMode: ReadWriteMany` now creates its PVC. The
  Deployment renders for `count == 1` or `ReadWriteMany` but the PVC condition tested accessMode
  per count, leaving that intersection with a Deployment referencing a claim that never existed and
  a permanently unschedulable pod.
- The worker headless Service is now created whenever the worker StatefulSet needs it. It was
  nested inside the webhook Service's `webhook.mode == queue` block, so a queue-mode worker with a
  regular-mode webhook produced a StatefulSet whose `serviceName` pointed at a missing Service,
  costing the pods stable DNS. Its labels also said `component: main`; they now say `worker`.
- `N8N_EDITOR_BASE_URL` is now set on the multi-main StatefulSet path. Only `deployment.yaml` set
  it, so `main.editorBaseUrl` (and the ingress-host fallback) was a silent no-op for multi-main
  installs, breaking OAuth callbacks and links in outbound email.
- Worker containers now get the `npm-home` volume mount and `NPM_CONFIG_CACHE`, matching the main
  container. Without a writable npm cache, runtime package installation
  (`nodes.external.reinstallMissingPackages`) failed against the read-only root filesystem.
- The external task runner now honours the chart's module allow-lists. The `n8nio/runners` image
  ships its own `/etc/n8n-task-runners.json`, whose `env-overrides` block hard-codes
  `NODE_FUNCTION_ALLOW_EXTERNAL=moment`, `NODE_FUNCTION_ALLOW_BUILTIN=crypto` and blank
  `N8N_RUNNERS_STDLIB_ALLOW` / `N8N_RUNNERS_EXTERNAL_ALLOW`. Those overrides silently won over the
  container environment variables the chart sets, so `nodes.external.packages`, `nodes.builtin` and
  `nodes.python.*` had no effect whenever `taskRunners.mode: external`. The chart now generates a
  replacement config file from those same values and mounts it over the image's default.
- JavaScript Code nodes can now resolve packages installed by `nodes.external.packages`. The runner
  subprocess resolves `require()` relative to its own install path, which never reaches the
  persistence volume, so `NODE_PATH` is now set to `<persistence.mountPath>/node_modules`.
- Python Code nodes can now import packages installed by `nodes.python.external.packages`. The
  launcher always starts the Python runner with `-I` (isolated mode), which makes Python ignore
  `PYTHONPATH`; the chart now mounts a `.pth` file into the runner venv's `site-packages` instead.

### Added

- `taskRunners.external.pythonSitePackagesDir` — path to the Python venv's `site-packages` directory
  inside the `n8nio/runners` image, used to place the `.pth` file above. Bump this if the image's
  bundled Python minor version changes.

## 3.0.0

### Removed

- The bundled `redis`, `postgresql` and `minio` subcharts are no longer shipped. Provide external
  services instead: an external PostgreSQL for `db.type: postgresdb`, an external Redis for queue
  mode, and an S3-compatible object store (`binaryData.s3.*`) for the `s3` binary data mode.
- `N8N_AVAILABLE_BINARY_DATA_MODES` is no longer rendered. n8n 2.0 dropped the variable, so
  `binaryData.availableModes` had no effect; it is now accepted for one release and emits a NOTES
  warning.
- `default` (in-memory) is no longer a valid `binaryData.mode`. Valid values are `filesystem`,
  `database` and `s3`; the chart default is now unset so n8n picks `filesystem` in regular mode and
  `database` in queue mode.

### Changed

- New `<release>-security-configmap`, consumed by every n8n container, carries the instance security
  settings that n8n 2.0 changed its defaults for: `security.enforceSettingsFilePermissions`,
  `security.blockEnvAccessInNode`, `security.gitNodeDisableBareRepos` and
  `security.restrictFileAccessTo`.
  See the [n8n 2.0 breaking changes](https://docs.n8n.io/changelog/v20-breaking-changes).
- `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` moved out of the hardcoded container environment into the
  security ConfigMap and is now configurable.
- `db.sqlite.poolSize` is now rendered as `DB_SQLITE_POOL_SIZE` and defaults to `3`. n8n 2.0 removed
  the legacy non-pool SQLite driver and rejects `0`, which the chart previously shipped as the
  default.

### Added

- `nodes.exclude` and `nodes.include` (`NODES_EXCLUDE` / `NODES_INCLUDE`). n8n 2.0 excludes
  `n8n-nodes-base.executeCommand` and `n8n-nodes-base.localFileTrigger` by default; set
  `nodes.exclude: []` to load every node.
- `nodes.compression.maxDecompressedSizeBytes` and `nodes.compression.maxZipEntries`, needed to
  restore the pre-3.0 limits after n8n 3.0 lowered them to 256 MiB / 1000 ZIP entries.
  See the [n8n 3.0 breaking changes](https://docs.n8n.io/changelog/v30-breaking-changes).
- `encryptionKeyRotation.enabled` (`N8N_ENV_FEAT_ENCRYPTION_KEY_ROTATION`). The chart keeps it
  `false` because the migration is one-way and irreversible; see the Upgrading section in the README
  before enabling it.
- `binaryData.databaseMaxFileSize` (`N8N_BINARY_DATA_DATABASE_MAX_FILE_SIZE`) for the `database`
  binary data mode.
- `operations` block (always rendered): execution lifecycle and request-size limits in a dedicated
  operations ConfigMap — `N8N_EXECUTIONS_TIMEOUT`, `N8N_EXECUTIONS_TIMEOUT_MAX`, the
  `EXECUTIONS_DATA_*` save/pruning knobs, and `N8N_PAYLOAD_SIZE_MAX` / `N8N_FORMDATA_FILE_SIZE_MAX`.
- `ssrfProtection` block (disabled by default): application-level SSRF protection for outbound
  requests from user-controllable nodes (`N8N_SSRF_PROTECTION_ENABLED` plus allowed/blocked host and
  IP-range lists). Defence-in-depth only; does not replace network policy.
- `durableScheduler` block (disabled by default): the durable, database-backed scheduler for
  time-based workflows (`N8N_SCHEDULER_ENABLED`, `N8N_USE_WORKFLOW_PUBLICATION_SERVICE`,
  `N8N_SCHEDULER_POLL_TRIGGERS_ENABLED`). Preview upstream.
- `smtp` block (disabled by default): outbound email configuration. The password is stored in a
  generated `<release>-smtp` Secret unless `existingSecret` is set.
- `instanceOwner` block (disabled by default): bootstrap and pin the instance owner from the
  environment using a bcrypt hash, for GitOps installs. Requires `passwordHash`; a plaintext
  password breaks login.
- `aiAssistant` block (disabled by default): n8n Assistant and agents
  (`N8N_ENABLED_MODULES: instance-ai,agents`) plus model settings. Preview upstream.
  `aiAssistant.searxng.url` points the Assistant at an externally managed SearXNG instance
  (`N8N_INSTANCE_AI_SEARXNG_URL`); the chart does not deploy SearXNG.
- `sandboxService` block (disabled by default): deploys the n8n Sandbox Service as separate pods — a
  control-plane API plus an in-cluster runner that executes AI-generated code via Docker-in-Docker.
  The runner defaults to `isolation: privileged`; set `runner.acknowledgePrivileged: true` to accept
  it.
