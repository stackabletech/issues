---
name: OLM Manifest Guide
about: A task list for OLM manifest generation, testing and certification of an SDP release on OpenShift
title: 'tracking: OLM Manifests for SDP Release YY.M.X'
labels: ''
assignees: ''
---

## Description

Part of: <https://github.com/stackabletech/issues/issues/SDP_RELEASE_TRACKING_ISSUE>

Refer to the `stackable-development-plugin/openshift-certification` skill when implementing this issue.

## OLM manifests for SDP YY.M.X

Supported OpenShift range: A.B to C.D (`com.redhat.openshift.versions: vA.B-vC.D`). Manifests generated from the `release-YY.M` branch of each operator.

| Operator | Maintainer | Branch | Kuttl Tests | Notes |
| -------- | ---------- | ------ | ----------- | ----- |
| commons | GH handle | [stackable-commons-YY.M.X](https://github.com/stackabletech/openshift-certified-operators/tree/stackable-commons-YY.M.X) | :hourglass: | |
| secret | | | :hourglass: | Manifests generated with `scripts/generate-olm.py` (deployer pattern) |
| listener | | | :hourglass: | Manifests generated with `scripts/generate-olm.py` (deployer pattern) |
| zookeeper | | | :hourglass: | |
| hdfs | | | :hourglass: | |
| hive | | | :hourglass: | |
| hbase | | | :hourglass: | |
| opa | | | :hourglass: | |
| opensearch | | | :hourglass: | |
| druid | | | :hourglass: | |
| kafka | | | :hourglass: | |
| nifi | | | :hourglass: | |
| spark | | | :hourglass: | |
| superset | | | :hourglass: | |
| airflow | | | :hourglass: | |
| trino | | | :hourglass: | |

Kuttl column: :hourglass: pending, :white_check_mark: passed, :warning: passed with a remaining failure. See the Notes column for caveats.

## Bundles

Bundles built with `olm/build-bundles.sh` and published to `oci.stackable.tech/sandbox/<operator>-bundle:YY.M.X`, then installed on an OpenShift (or OKD) cluster in namespace `stackable-operators`.

| Operator | Bundle | Bundle validated | Published | CSV `Succeeded` |
| -------- | ------ | ---------------- | --------- | --------------- |
| commons | [`sandbox/commons-bundle:YY.M.X`](https://oci.stackable.tech/harbor/projects/PROJECT_ID/repositories/commons-bundle) | :hourglass: | :hourglass: | :hourglass: |
| secret | | :hourglass: | :hourglass: | :hourglass: |
| listener | | :hourglass: | :hourglass: | :hourglass: |
| zookeeper | | :hourglass: | :hourglass: | :hourglass: |
| hdfs | | :hourglass: | :hourglass: | :hourglass: |
| hive | | :hourglass: | :hourglass: | :hourglass: |
| hbase | | :hourglass: | :hourglass: | :hourglass: |
| opa | | :hourglass: | :hourglass: | :hourglass: |
| opensearch | | :hourglass: | :hourglass: | :hourglass: |
| druid | | :hourglass: | :hourglass: | :hourglass: |
| kafka | | :hourglass: | :hourglass: | :hourglass: |
| nifi | | :hourglass: | :hourglass: | :hourglass: |
| spark | | :hourglass: | :hourglass: | :hourglass: |
| superset | | :hourglass: | :hourglass: | :hourglass: |
| airflow | | :hourglass: | :hourglass: | :hourglass: |
| trino | | :hourglass: | :hourglass: | :hourglass: |

## Upgrade test: OO.M.X → YY.M.X

Verifies that a cluster running the previous release (OO.M.X) operators reaches YY.M.X via OLM, with every operator running and reporting no errors afterwards. Start from a clean slate: remove the YY.M.X operators **and all Stackable CRDs** first, otherwise leftover CRD storage versions break the older operators.

| Operator | Upgrade | Notes |
| -------- | ------- | ----- |
| commons | :hourglass: | |
| secret | :hourglass: | |
| listener | :hourglass: | |
| zookeeper | :hourglass: | |
| hdfs | :hourglass: | |
| hive | :hourglass: | |
| hbase | :hourglass: | |
| opa | :hourglass: | |
| opensearch | :hourglass: | |
| druid | :hourglass: | |
| kafka | :hourglass: | |
| nifi | :hourglass: | |
| spark | :hourglass: | |
| superset | :hourglass: | |
| airflow | :hourglass: | |
| trino | :hourglass: | |

## Certification pipeline (submit: true)

Run first with `submit=false` (dry run, no upstream PR) and fix any failure. Then run `submit=true`, which opens the bundle PR upstream.

| Operator | PR | State | PipelineRun | Notes |
| -------- | -- | ----- | ----------- | ----- |
| commons | | :hourglass: | | |
| secret | | :hourglass: | | |
| listener | | :hourglass: | | |
| zookeeper | | :hourglass: | | |
| hdfs | | :hourglass: | | |
| hive | | :hourglass: | | |
| hbase | | :hourglass: | | |
| opa | | :hourglass: | | |
| opensearch | | :hourglass: | | |
| druid | | :hourglass: | | |
| kafka | | :hourglass: | | |
| nifi | | :hourglass: | | |
| spark | | :hourglass: | | |
| superset | | :hourglass: | | |
| airflow | | :hourglass: | | |
| trino | | :hourglass: | | |

## Catalog pull requests (version graph)

Only after the bundle PRs above are merged. Adds the YY.M.X bundle to the version graph: per operator a `YY.M` channel, and `stable` extended with `YY.M.X replaces OO.M.X`.

| Operator | Catalog PR | Branch | Bundle PR |
| -------- | ---------- | ------ | --------- |
| commons | | `stackable-catalog-commons-YY.M.X` | |
| secret | | `stackable-catalog-secret-YY.M.X` | |
| listener | | `stackable-catalog-listener-YY.M.X` | |
| zookeeper | | `stackable-catalog-zookeeper-YY.M.X` | |
| hdfs | | `stackable-catalog-hdfs-YY.M.X` | |
| hive | | `stackable-catalog-hive-YY.M.X` | |
| hbase | | `stackable-catalog-hbase-YY.M.X` | |
| opa | | `stackable-catalog-opa-YY.M.X` | |
| opensearch | | `stackable-catalog-opensearch-YY.M.X` | |
| druid | | `stackable-catalog-druid-YY.M.X` | |
| kafka | | `stackable-catalog-kafka-YY.M.X` | |
| nifi | | `stackable-catalog-nifi-YY.M.X` | |
| spark | | `stackable-catalog-spark-YY.M.X` | |
| superset | | `stackable-catalog-superset-YY.M.X` | |
| airflow | | `stackable-catalog-airflow-YY.M.X` | |
| trino | | `stackable-catalog-trino-YY.M.X` | |

