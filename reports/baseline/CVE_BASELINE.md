# CVE Baseline Report — spark (Tresata Fork)

**Branch:** `migration` (from `master`)
**Date:** 2026-04-16
**Tool:** Trivy v0.62.3 (filesystem scan)
**Source:** Fork of Apache Spark 3.4.0-SNAPSHOT (`tresata-opensource/spark`)

---

## Project Overview

- **Spark Version:** 3.4.0-SNAPSHOT (based on upstream apache/spark)
- **Java Version:** 1.8
- **Scala Version:** 2.12.16
- **Build System:** Maven (multi-module, 25+ submodules)
- **Tresata Customizations:** Feature branches with patches (avro schema evolution, Scala 2.13 fixes, CSV header fixes, etc.)

---

## CVE Summary

| Severity | Total (all modules) | Unique (deduplicated) |
|----------|--------------------|-----------------------|
| CRITICAL | 33 | 11 |
| HIGH | 250 | 49 |
| MEDIUM | 228 | 55 |
| LOW | 20 | 7 |
| **Total** | **531** | **122** |

---

## CRITICAL CVEs (11)

| CVE | Package | Installed | Fixed In |
|-----|---------|-----------|----------|
| CVE-2014-125087 | java-xmlbuilder | 0.4 | 1.2 |
| CVE-2019-20444 | io.netty:netty | 3.6.2.Final | 4.0.0 |
| CVE-2024-47561 | org.apache.avro:avro | 1.11.0 | 1.11.4 |
| CVE-2022-42889 | commons-text | 1.9 | 1.10.0 |
| CVE-2022-46337 | org.apache.derby:derby | 10.14.2.0 | 10.14.3 |
| CVE-2021-37404 | hadoop-common | 2.5.1 | 3.3.2 |
| CVE-2022-25168 | hadoop-common | 2.5.1 | 3.3.3 |
| CVE-2022-26612 | hadoop-common | 2.5.1 | 3.3.3 |
| CVE-2022-37865 | org.apache.ivy:ivy | 2.5.0 | 2.5.1 |
| CVE-2023-44981 | zookeeper | 3.6.2 | 3.7.2 |
| CVE-2019-10202 | jackson-mapper-asl | 1.9.13 | N/A (EOL) |

---

## Key Observations

### 1. CRITICAL: Hadoop 2.5.1 (3 CVEs) — Legacy Transitive
- `hadoop-common` 2.5.1 appears as a transitive dependency (root pom pins hadoop 3.3.3)
- Includes heap buffer overflow, command injection, and arbitrary file write
- The root pom already declares `hadoop.version=3.3.3` but some modules may pull 2.5.1 transitively

### 2. CRITICAL: Netty 3.6.2.Final (10 CVEs) — Legacy Netty 3.x
- Ancient Netty 3.x is pulled transitively (root pom pins netty 4.1.77)
- HTTP request smuggling, cookie bypass, compression DoS
- **Fix:** Exclude `io.netty:netty` (3.x) and ensure only netty 4.x is used

### 3. CRITICAL: Apache Avro 1.11.0 — RCE via Schema Parsing
- CVE-2024-47561: Remote Code Execution through schema parsing
- **Fix:** Upgrade `avro.version` from 1.11.0 to 1.11.4

### 4. CRITICAL: Commons Text 1.9 — RCE via Variable Interpolation
- CVE-2022-42889: "Text4Shell" vulnerability
- **Fix:** Upgrade `commons-text` to 1.10.0+

### 5. CRITICAL: Derby 10.14.2.0 — LDAP Auth Bypass
- **Fix:** Upgrade `derby.version` to 10.14.3+ (test-only dependency)

### 6. CRITICAL: ZooKeeper 3.6.2 — Authorization Bypass
- **Fix:** Upgrade `zookeeper.version` to 3.7.2+

### 7. CRITICAL: Ivy 2.5.0 — Directory Traversal + XXE
- **Fix:** Upgrade `ivy.version` to 2.5.2

### 8. CRITICAL: jackson-mapper-asl 1.9.13 — EOL, No Fix Available
- Codehaus Jackson is end-of-life; no fix will ever be released
- Used by Hive 2.3.9 transitively
- **Fix:** Only removable by upgrading Hive (major change)

### 9. HIGH: Jetty 9.4.46 (5 CVEs)
- Request smuggling, buffer corruption, DoS
- **Fix:** Upgrade `jetty.version` to 9.4.60.v20250318

### 10. HIGH: Netty 4.1.77 (2 CVEs)
- DoS vulnerabilities in netty-common
- **Fix:** Upgrade `netty.version` to 4.1.132.Final

### 11. HIGH: Jackson 2.13.3 (4 CVEs)
- StackOverflow, deep nesting attacks
- **Fix:** Upgrade `fasterxml.jackson.version` to 2.13.5+ (patch-level safe)

### 12. HIGH: SnakeYAML 1.30 (7 CVEs)
- Constructor deserialization RCE, DoS
- **Fix:** Upgrade to 1.33+ (2.0 would require code changes)

### 13. HIGH: Snappy-Java 1.1.8.4 (4 CVEs)
- DoS and buffer overflow
- **Fix:** Upgrade `snappy.version` to 1.1.10.4+

### 14. HIGH: Kafka 3.2.0 (3 CVEs)
- Message corruption, producer misrouting
- **Fix:** Upgrade `kafka.version` to 3.9.2+

### 15. HIGH: Protobuf 2.5.0 (3 CVEs)
- DoS and StackOverflow
- **Fix:** Upgrade very risky (2.x -> 3.x is breaking)

---

## Dependency Version Map (Root pom.xml properties)

| Property | Current | Recommended | CVEs Fixed |
|----------|---------|-------------|------------|
| `java.version` | 1.8 | 1.8 (Spark 3.x constraint) | — |
| `netty.version` | 4.1.77.Final | 4.1.132.Final | 2 |
| `jetty.version` | 9.4.46.v20220331 | 9.4.60.v20250318 | 5 |
| `fasterxml.jackson.version` | 2.13.3 | 2.13.5 | 4 |
| `avro.version` | 1.11.0 | 1.11.4 | 2 |
| `snappy.version` | 1.1.8.4 | 1.1.10.5 | 4 |
| `zookeeper.version` | 3.6.2 | 3.6.4 | 2 |
| `ivy.version` | 2.5.0 | 2.5.2 | 3 |
| `derby.version` | 10.14.2.0 | 10.14.3.0 | 1 |
| `kafka.version` | 3.2.0 | 3.2.3 | 3 |
| `commons-compress.version` | 1.21 | 1.26.0 | 2 |
| `commons-io.version` | 2.11.0 | 2.14.0 | 1 |
| `log4j.version` | 2.17.2 | 2.24.3 | 3 |
| `hadoop.version` | 3.3.3 | 3.3.6 | — |
| `libthrift.version` | 0.12.0 | 0.14.0 | 2 |
