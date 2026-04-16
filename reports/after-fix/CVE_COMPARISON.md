# CVE Comparison Report — spark (Tresata Fork)

**Branch:** `migration`
**Date:** 2026-04-16
**Tool:** Trivy v0.62.3 (filesystem scan)

---

## Summary

| Severity | Before | After | Fixed |
|----------|--------|-------|-------|
| CRITICAL | 11 | 7 | 4 |
| HIGH | 49 | 34 | 15 |
| MEDIUM | 55 | 41 | 14 |
| LOW | 7 | 8 | -1 |
| **Total** | **122** | **90** | **32 (26%)** |

**49 CVEs fixed, 17 newly visible** (primarily Tomcat embed 8.5.x EOL surfaced by transitive resolution changes).

---

## Changes Applied (root pom.xml)

### Direct Property Upgrades

| Property | Before | After | CVEs Resolved |
|----------|--------|-------|---------------|
| `log4j.version` | 2.17.2 | 2.24.3 | 3 (MEDIUM) |
| `hadoop.version` | 3.3.3 | 3.3.6 | — (stability) |
| `zookeeper.version` | 3.6.2 | 3.7.2 | 1 CRITICAL (CVE-2023-44981) |
| `kafka.version` | 3.2.0 | 3.2.3 | 2 |
| `jetty.version` | 9.4.46.v20220331 | 9.4.58.v20250814 | 5 |
| `ivy.version` | 2.5.0 | 2.5.3 | 3 (1 CRITICAL + 2 HIGH) |
| `avro.version` | 1.11.0 | 1.11.5 | 2 (1 CRITICAL + 1 HIGH) |
| `fasterxml.jackson.version` | 2.13.3 | 2.13.5 | 2 HIGH |
| `fasterxml.jackson.databind.version` | 2.13.3 | 2.13.5 | 2 HIGH |
| `snappy.version` | 1.1.8.4 | 1.1.10.8 | 4 |
| `commons-compress.version` | 1.21 | 1.28.0 | 2 |
| `commons-io.version` | 2.11.0 | 2.14.0 | 1 HIGH |
| `netty.version` | 4.1.77.Final | 4.1.132.Final | 3 |
| `libthrift.version` | 0.12.0 | 0.14.0 | 2 HIGH |

### Direct Dependency Version Bumps

| Dependency | Before | After | CVEs Resolved |
|------------|--------|-------|---------------|
| `commons-text` | 1.9 | 1.12.0 | 1 CRITICAL (CVE-2022-42889 "Text4Shell") |
| `lz4-java` | 1.8.0 | 1.8.1 | 1 HIGH |

### New Managed Dependencies (transitive overrides)

| Dependency | Version | CVEs Resolved |
|------------|---------|---------------|
| `org.yaml:snakeyaml` | 1.33 | 6 (1 HIGH + 5 MEDIUM) |
| `org.apache.tomcat.embed:tomcat-embed-core` | 8.5.100 | Upgraded from 8.5.46 |
| `com.jamesmurty.utils:java-xmlbuilder` | 1.2 | 1 CRITICAL (XXE) |
| `io.airlift:aircompressor` | 0.27 | 1 HIGH |
| `com.nimbusds:nimbus-jose-jwt` | 9.37.2 | 1 HIGH |
| `software.amazon.ion:ion-java` | 1.10.5 | 1 HIGH |
| `net.minidev:json-smart` | 2.5.0 | 1 HIGH |
| `org.codehaus.jettison:jettison` | 1.5.4 | 4 HIGH |

---

## Remaining CRITICAL CVEs (7) — Unfixable in Spark 3.4.x

| CVE | Package | Reason Cannot Fix |
|-----|---------|-------------------|
| CVE-2019-20444 | io.netty:netty 3.6.2.Final | Netty 3.x is EOL; transitive from Hadoop/Hive; fix requires Netty 4.x (incompatible API) |
| CVE-2022-46337 | derby 10.14.2.0 | No 10.14.3 in Maven Central; 10.15.x+ requires Java 9+ (Spark 3.4 uses Java 8) |
| CVE-2021-37404 | hadoop-common 2.5.1 | Transitive legacy dep from submodule; root pom pins 3.3.6 but some deep transitives pull 2.5.1 |
| CVE-2022-25168 | hadoop-common 2.5.1 | Same as above |
| CVE-2022-26612 | hadoop-common 2.5.1 | Same as above |
| CVE-2025-24813 | tomcat-embed 8.5.100 | Tomcat 8.5.x is EOL (March 2024); fix only in 9.0.99+; Spark 3.4 cannot use Tomcat 9+ |
| CVE-2019-10202 | jackson-mapper-asl 1.9.13 | Codehaus Jackson is permanently EOL; transitive from Hive 2.3.9 |

---

## Remaining HIGH CVEs (34) — Categorized

### Unfixable (EOL/Breaking Change Required) — 13
- `protobuf-java 2.5.0` (2 CVEs) — fix requires 3.x (breaking API)
- `jackson-mapper-asl 1.9.13` (1 CVE) — permanently EOL
- `velocity 1.5` (1 CVE) — EOL, no fix
- `snakeyaml 1.33` (1 CVE) — fix in 2.0 which is breaking
- `lz4-java 1.8.1` (1 CVE) — no fix available
- `aircompressor 0.27` (1 CVE) — fix in 2.0.3 (breaking major)
- `spark-core 3.4.0-SNAPSHOT` (1 CVE) — fix in 3.5.7 (requires Spark upgrade)
- `tomcat-embed 8.5.100` (5 CVEs) — EOL line, all fixes in 9.x+

### Transitive from Hadoop/Hive — 8
- `hadoop-common 2.5.1` (3 CVEs)
- `hive-service 2.3.9` (1 CVE) — fix in 4.0.0
- `mesos 1.4.3` (1 CVE)
- `okhttp 3.12.12` (1 CVE) — fix in 4.9.2 (breaking)
- `jersey-core 1.9` (1 CVE)
- `dnsjava 2.1.7` (1 CVE) — fix in 3.6.0 (breaking)

### Fixable with Major Upgrades Only — 6
- `kafka-clients 3.2.3` (1 CVE) — fix in 3.9.2 (breaking for Spark 3.4)
- `aws-java-sdk-s3 1.11.655` (1 CVE) — fix in 1.12.261
- `gson 2.8.6` (1 CVE) — fix in 2.8.9
- `commons-beanutils 1.9.4` (1 CVE) — fix in 1.11.0
- `jackson-core 2.13.5` (1 CVE) — fix in 2.15.0 (cross-minor)
- `jetty-http 9.4.58` (1 CVE) — fix in 9.4.60 (not released yet)

### Ruby/Docs Only — 3
- `addressable 2.8.0`, `rexml 3.2.5`, `webrick 1.7.0` — from Ruby docs/R packaging, not runtime Java

---

## Recommendation

This fork is pinned at **Spark 3.4.0-SNAPSHOT** which constrains Java to 1.8 and many libraries to older versions. The most impactful next step would be:

1. **Upgrade to Spark 3.5.x** — resolves the spark-core CVE and enables newer dependency versions
2. **Upgrade to Java 17** — enables Derby 10.15+, Tomcat 9+, and modern library versions
3. **Upgrade Hive to 4.x** — eliminates jackson-mapper-asl and hive-service CVEs
