# AWS-Fraud-Credit-Risk-engine

# Autonomous Financial Risk Decisioning Engine
### A unified Production-Grade Credit Risk Underwriting & Real-Time Fraud Detection Platform on AWS

## Executive Overview
This repository contains the architecture and implementation of an end-to-end, production-grade financial risk platform built natively on AWS. The system provides a unified decisioning gateway for digital onboarding by running decoupled machine learning pipelines to simultaneously evaluate credit risk (Probability of Default) and transaction-layer fraud anomalies.

## Core Architectural Tracks
1. **Credit Risk Analytics (Tabular):** Optimising for Gini coefficient and AUC-ROC to predict customer insolvency using supervised ensembles.
2. **Fraud Detection Architecture (Streaming/Velocity):** Feature engineering for highly imbalanced transactional telemetry focusing on Precision-Recall metrics.
3. **MLOps & Infrastructure-as-Code:** Orchestrating model versioning via AWS SageMaker Model Registry, serverless inference via AWS Lambda, and automated drift telemetry.

### Data Engineering & Ingestion Orchestration (Relational SQL layer)
To replicate a production retail banking environment, the pipeline begins by orchestrating relational data preparation. Rather than relying on fragile, memory-intensive local pandas joins, the data architecture enforces database-level compute efficiency using optimised SQL scripts (`/sql/`) executed programmatically during pipeline triggers.
