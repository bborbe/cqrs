# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

- chore: update github.com/bborbe/collection to v1.21.12, github.com/bborbe/errors to v1.7.5, github.com/bborbe/k8s to v1.17.3, github.com/bborbe/kafka to v1.31.1, github.com/bborbe/kv to v1.21.34, github.com/bborbe/log to v1.7.13, github.com/bborbe/parse to v1.12.12, github.com/bborbe/run to v1.13.3, github.com/bborbe/sentry to v1.11.5, github.com/bborbe/strimzi to v1.9.5, github.com/bborbe/time to v1.27.33, github.com/bborbe/validation to v1.5.16, github.com/getsentry/sentry-go to v0.50.1, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v0.6.21

- chore: update go module dependencies

## v0.6.20

- chore: update Go to 1.27.5 and github.com/bborbe/collection to v1.21.10, github.com/bborbe/errors to v1.7.2, github.com/bborbe/k8s to v1.17.1, github.com/bborbe/kv to v1.21.32, github.com/bborbe/log to v1.7.11, github.com/bborbe/parse to v1.12.10, github.com/bborbe/run to v1.13.1, github.com/bborbe/sentry to v1.11.2, github.com/bborbe/strimzi to v1.9.2, github.com/bborbe/time to v1.27.31, github.com/bborbe/validation to v1.5.13, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0, k8s.io/apiextensions-apiserver to v0.39.0-alpha.0, k8s.io/apimachinery to v0.39.0-alpha.0, k8s.io/client-go to v0.39.0-alpha.0

## v0.6.19

- chore: update github.com/bborbe/k8s to v1.17.0, github.com/bborbe/kafka to v1.30.5, github.com/bborbe/parse to v1.12.9, github.com/bborbe/time to v1.27.30, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.6.18

- chore: update github.com/IBM/sarama to v1.62.0, github.com/bborbe/collection to v1.21.9, github.com/bborbe/errors to v1.7.1, github.com/bborbe/k8s to v1.16.2, github.com/bborbe/kafka to v1.30.3, github.com/bborbe/kv to v1.21.31, github.com/bborbe/log to v1.7.10, github.com/bborbe/parse to v1.12.8, github.com/bborbe/run to v1.13.0, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/strimzi to v1.9.1, github.com/bborbe/time to v1.27.29, github.com/bborbe/validation to v1.5.12

## v0.6.17

- chore: remove stale vulnerability ignore IDs that no longer apply
- ci: install Trivy from a pinned release tarball with sha256 verification (apt-key is gone from Ubuntu 26.04)

## v0.6.16

- fix: keep `k8s.io/apiextensions-apiserver` as the schema connectors' import path rather than importing `k8s.io/apiextensions-api` directly
- chore: update github.com/bborbe/collection to v1.21.6, github.com/bborbe/errors to v1.6.6, github.com/bborbe/k8s to v1.14.33, github.com/bborbe/kafka to v1.29.13, github.com/bborbe/kv to v1.21.29, github.com/bborbe/log to v1.7.8, github.com/bborbe/parse to v1.12.6, github.com/bborbe/run to v1.11.11, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/strimzi to v1.8.24, github.com/bborbe/time to v1.27.27, github.com/bborbe/validation to v1.5.9, github.com/onsi/ginkgo/v2 to v2.34.0, k8s.io/apimachinery to v0.38.0-beta.0, k8s.io/client-go to v0.38.0-beta.0

## v0.6.15

- chore: update github.com/bborbe/errors to v1.6.5, github.com/bborbe/kafka to v1.29.1, github.com/bborbe/run to v1.11.4

## v0.6.14

- chore: update github.com/bborbe/collection to v1.21.4, github.com/bborbe/errors to v1.6.4, github.com/bborbe/k8s to v1.14.24, github.com/bborbe/kafka to v1.29.0, github.com/bborbe/kv to v1.21.19, github.com/bborbe/log to v1.7.5, github.com/bborbe/run to v1.11.3, github.com/bborbe/sentry to v1.10.6, github.com/bborbe/strimzi to v1.8.22, github.com/bborbe/time to v1.27.18, github.com/bborbe/validation to v1.5.6, sigs.k8s.io/structured-merge-diff/v7 to v7.0.1

## v0.6.13

- chore: update Go to 1.27.3 and github.com/IBM/sarama to v1.61.1, github.com/bborbe/collection to v1.21.3, github.com/bborbe/errors to v1.6.3, github.com/bborbe/k8s to v1.14.23, github.com/bborbe/kafka to v1.28.4, github.com/bborbe/kv to v1.21.18, github.com/bborbe/log to v1.7.4, github.com/bborbe/parse to v1.12.4, github.com/bborbe/run to v1.11.2, github.com/bborbe/sentry to v1.10.5, github.com/bborbe/strimzi to v1.8.21, github.com/bborbe/time to v1.27.17, github.com/bborbe/validation to v1.5.5, github.com/getsentry/sentry-go to v0.50.0, github.com/onsi/ginkgo/v2 to v2.33.1, github.com/onsi/gomega to v1.44.0, github.com/prometheus/client_golang to v1.25.0, k8s.io/apiextensions-apiserver to v0.38.0-alpha.2, k8s.io/apimachinery to v0.38.0-alpha.2, k8s.io/client-go to v0.38.0-alpha.2

## v0.6.12

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v0.6.11

- chore: update Go to 1.27.1

## v0.6.10

- chore: update github.com/bborbe/errors to v1.6.0, github.com/bborbe/kv to v1.21.12, github.com/bborbe/parse to v1.11.0, github.com/bborbe/run to v1.10.0, github.com/bborbe/sentry to v1.10.0, github.com/bborbe/time to v1.27.11, github.com/getsentry/sentry-go to v0.49.0, github.com/onsi/gomega to v1.43.0, k8s.io/apiextensions-apiserver to v0.37.0, k8s.io/apimachinery to v0.37.0, k8s.io/client-go to v0.37.0

## v0.6.9

- chore: update Go to 1.27.0 and github.com/IBM/sarama to v1.60.2, github.com/bborbe/collection to v1.20.24, github.com/bborbe/errors to v1.5.21, github.com/bborbe/k8s to v1.14.16, github.com/bborbe/kafka to v1.25.9, github.com/bborbe/kv to v1.21.11, github.com/bborbe/log to v1.6.25, github.com/bborbe/parse to v1.10.21, github.com/bborbe/run to v1.9.37, github.com/bborbe/sentry to v1.9.27, github.com/bborbe/strimzi to v1.8.15, github.com/bborbe/time to v1.27.10, github.com/bborbe/validation to v1.4.23, k8s.io/apiextensions-apiserver to v0.36.4, k8s.io/apimachinery to v0.36.4, k8s.io/client-go to v0.36.4

## v0.6.8

- chore: run `gofmt -w` last in the `format` target so golines' wrapping is normalized before the gofmt lint check
- chore: bump golangci-lint to v2.13.1 (fixes staticcheck `buildir` panic on Go 1.27 AST) and errcheck to v1.20.0 (fixes `package "context" without types` on Go 1.27)
- chore: use `reflect.Pointer` instead of deprecated `reflect.Ptr` alias in `base.Event` to satisfy the new govet `inline` check

## v0.6.7

- update Go to 1.26.6 and update dependencies (fixes GO-2026-6179, GO-2026-6180)

## v0.6.6

- fix: stamp and expire commands with the injectable libtime clock instead of time.Now

## v0.6.5

- update Go to 1.26.5 and update dependencies (fixes GO-2026-5841)

## v0.6.4

- Bump `golang.org/x/text` to v0.39.0 (CVE-2026-56852)

## v0.6.3

- Bump bborbe/* dependencies (collection, errors, k8s, kafka, kv, log, parse, sentry, strimzi, time, http, math)
- Bump go toolchain to 1.26.5 and structured-merge-diff to v6.4.2
- Ignore no-fix advisory GO-2026-5932 in vulncheck/osv-scanner/trivy configs

## v0.6.2

- Bump bborbe/collection, kafka, parse, run, strimzi, time, validation dependencies
- Bump bborbe/math indirect dependency

## v0.6.1

- Update bborbe/collection to v1.20.15
- Update bborbe/errors to v1.5.15
- Update bborbe/k8s to v1.14.4
- Update bborbe/kv, log, parse, run, sentry, time, validation dependencies

## v0.6.0

- feat: add `TopicPrefix` string type with `String()` method to `base` package (empty = no prefix)
- feat: add `TopicPrefixFromBranch` bridge to `base` package preserving legacy `dev`→`develop`/`prod`→`master` mapping for Quant/trading topic names
- refactor: replace `base.Branch` with `base.TopicPrefix` throughout `cdb/` package; empty prefix yields unprefixed topic names for Octopus, non-empty prefix preserves legacy Quant/trading topic names
- refactor: replace `base.Branch` with `base.TopicPrefix` throughout `raw/` package; empty prefix yields `raw-<group>-<kind>-<suffix>` with no leading dash, non-empty prefix preserves legacy Quant/trading topic names; remove internal dev/prod branch switch from `raw.BuildTopic`
- BREAKING: cdb/raw topic builders and SchemaID topic methods now take an explicit `base.TopicPrefix` instead of `base.Branch`; an empty `TopicPrefix` produces an unprefixed topic name (no leading dash). Use `base.TopicPrefixFromBranch(branch)` to preserve the legacy `dev`→`develop` / `prod`→`master` names.

## v0.5.4

- Bump github.com/bborbe/kafka from v1.23.2 to v1.25.1
- Bump k8s.io dependencies from v0.36.1 to v0.36.2
- Bump github.com/getsentry/sentry-go from v0.46.2 to v0.47.0
- Bump testing deps (ginkgo v2.32.0, gomega v1.42.1)

## v0.5.3

- bump go 1.26.3 → 1.26.4
- bump IBM/sarama v1.50.1 → v1.50.2
- bump bborbe/* deps (collection, k8s, kafka, kv, log, parse, run, sentry, strimzi, time, validation)
- consolidate go-openapi/swag sub-modules → v0.23.0
- bump indirect deps (cbor, lz4, pierrec, spf13/pflag, k8s.io/*)

## v0.5.2

- bump IBM/sarama v1.48.0 → v1.50.1
- bump bborbe/* deps (kafka, kv, time, run, errors, etc.)
- bump k8s.io/* v0.36.0 → v0.36.1 and golang.org/x/* packages
- drop standalone errcheck/gosec; configure via golangci-lint
- add vulncheck ignore-list support in Makefile

## v0.5.1

- chore: migrate to tools.env + Makefile @version pattern; remove tools.go and obsolete replace block; go.mod reduced from 505 to 97 lines

## v0.5.0

- feat: add RunResultConsumer and RunResultConsumerDefault to raw package for Kafka result-topic consumption

## v0.4.0

- feat: add ResultBroadcaster, ResultBroadcasterFunc, ResultBroadcasterList, ResultProvider, ResultChannelProviderForRequestID to raw package for synchronous command/result correlation

## v0.3.4

- Update bborbe/* dependencies (collection, errors, k8s, kafka, kv, log, parse, run, sentry, strimzi, time, validation)
- Update Go toolchain to 1.26.2
- Update transitive dependencies (opentelemetry, docker, containerd, prometheus, etc.)
- Add vulnerability suppressions to osv-scanner and trivyignore
- Improve Makefile: add .PHONY targets, vulncheck filtering, go mod tidy -e

## v0.3.3

- Update go-git/go-git to v5.17.1 (fix security vulnerabilities)

## v0.3.2

- add comprehensive documentation for all packages (architecture, base types, schema/topics, commands, consumers, results, events, IAM)
- update README with badges, package table, and documentation links

## v0.3.1

- add generated CDBTopicsCreator mock

## v0.3.0

- add TopicsCreator to cdb package (migrated from trading/lib)
- allow parallel golangci-lint runners
- update moby/buildkit to v0.28.1 (fix CVE vulnerabilities)

## v0.2.3

- test: increase test coverage for raw package from 37.7% to ≥70% with tests for SchemaID topics, CommandObjectHandler, FetchTimestamp, InputSender, EventObject, CommandObjectExecutors, and result wrapping
- test: increase test coverage for base package from 61.5% to ≥91% with tests for EventID, Event, Object clone, Cache clean, RequestID, ResultMessageHandler, and ResultMessageHandlerTx

## v0.2.2

- test: increase test coverage for iam package from 0.9% to ≥80% with Ginkgo/Gomega tests for permissions, roles, role bindings, and permission checks
- test: increase test coverage for topic package from 22.7% to 100% with tests for suffix, creator, and provider
- test: increase test coverage for cdb package from 29.0% to ≥60% with tests for command handlers, executors, stores, schema operations, and event objects

## v0.2.1

- chore: verify all tests pass, linting clean, and Definition of Done satisfied

## v0.2.0

### Added
- `topic` package — Strimzi topic builder with cleanup policies
- `cdb` package — schema-based CQRS framework (command/event/result objects, K8s schema deployer, consumers)
- `raw` package — raw CQRS framework (command/event/result objects, K8s schema deployer, consumers)
- Ginkgo test suites with GinkgoConfiguration timeout for all packages
- Counterfeiter mocks for all interfaces
- Deprecated aliases for renamed error sentinels (CommandObjectSkippedError, UnsupportedOperationError, CommandExpiredError)

## v0.1.0

### Added
- `base` package — core CQRS types (Command, Result, Event, EventID, Identifier, Cache, etc.)
- `iam` package — generic IAM types (Initiator, Permission, Role, RoleBinding, PermissionCheck, PermissionChecker)
- Deprecated aliases for renamed error sentinels (CacheNotFoundError, CacheExpiredError, PermissionDeniedError)
- CI workflows, linter config, Makefile, tools.go
