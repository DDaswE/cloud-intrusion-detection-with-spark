# Cloud Intrusion Detection with Spark

Spark-assisted intrusion detection workflow for the KDD Cup 1999 dataset, implemented in both a notebook-style Colab run and a Databricks-style Spark workflow.

## Preview

<table>
  <tr>
    <td width="50%">
      <img src="./preview_protocol.png" alt="Protocol distribution" width="100%">
    </td>
    <td width="50%">
      <img src="./preview_attack_types.png" alt="Attack type distribution" width="100%">
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%">
      <img src="./preview_confusion_matrix.png" alt="Logistic regression confusion matrix" width="100%">
    </td>
    <td width="50%">
      <img src="./preview_service.png" alt="Service distribution" width="100%">
    </td>
  </tr>
</table>

## Project summary

This project builds an intrusion-detection pipeline around the KDD Cup 1999 network traffic dataset. The workflow includes distributed data ingestion with Spark, feature preparation, protocol and service profiling, attack-type analysis, and a lightweight sklearn classification stage for binary intrusion detection.

## Problem

The project asks how network connections can be separated into normal and malicious classes, and how a small feature set can support a practical baseline classifier.

## Data

- `KDD Cup 1999 10%` network traffic sample
- raw records include connection metadata, protocol/service fields, traffic statistics, and attack labels
- notebook runs also create a sampled pandas frame for the sklearn baseline

## Cloud / big data techniques

- Spark DataFrame ingestion and schema inspection
- distributed parsing of a large network-traffic table
- Spark-based frequency summaries for protocol, service, and attack labels
- notebook execution in both Colab-style and Databricks-style environments
- sklearn logistic regression baseline on a sampled feature set

## Key outputs

- protocol distribution chart
- service distribution chart
- attack-type distribution chart
- binary class distribution
- logistic-regression confusion matrix
- accuracy / precision / recall / F1 / AUC metrics

## Repository structure

| File | Role |
| --- | --- |
| `MIE1628A3_ColabVersion_For Q8.ipynb` | Colab-oriented notebook version of the intrusion-detection workflow |
| `MIE1628A3_databrickVersion.ipynb` | Databricks-oriented notebook version of the same workflow |
| `Assignment3_Report.pdf` | Project report with the written analysis |
| `preview_protocol.png` | Protocol distribution preview for the README |
| `preview_attack_types.png` | Attack-type distribution preview for the README |
| `preview_service.png` | Service distribution preview for the README |
| `preview_confusion_matrix.png` | Logistic-regression confusion matrix preview for the README |

## Notes

The two notebooks are intentionally kept together because they represent the same project executed in different cloud notebook environments, not two separate assignments.
