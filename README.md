# ModelOps

<img width="1425" height="781" alt="Screenshot 2026-12-05 at 3 22 10 PM" src="https://github.com/user-attachments/assets/875dc644-8b02-40fd-aa59-8fc0f3ed0b57" />

### End-to-End MLOps Platform for Payment Fraud Detection

ModelOps is an end-to-end machine learning operations platform built around the lifecycle of a payment fraud detection model.

The platform covers data generation and validation, model training, experiment tracking, model registration, API-based serving, production monitoring, drift detection, and controlled model promotion.

It integrates machine learning workflows with containerization, Kubernetes, CI/CD, and observability to establish a repeatable approach to deploying and maintaining models beyond the experimentation stage.

The system uses a champion-challenger model strategy to ensure that newly trained models are evaluated against the currently deployed model before promotion. Retraining and deployment are gated by validation and performance criteria, with canary releases and rollback mechanisms protecting the serving environment.

## Problem Context

Machine learning models can lose effectiveness as real-world data distributions and underlying behaviour change.

In payment fraud detection, evolving transaction patterns can introduce data drift and concept drift, potentially reducing model performance over time.

ModelOps addresses these operational challenges by establishing a structured model lifecycle with:

- Reproducible data preparation and model training.
- Experiment tracking and model version management.
- Automated model validation and evaluation.
- Containerized model serving.
- Production performance and drift monitoring.
- Conditional retraining and model promotion.
- Controlled deployment and rollback.

## Architecture Overview

The platform consists of six interconnected stages.

**1. Data Generation and Validation**

A synthetic payment transaction dataset is generated to simulate legitimate and fraudulent transactions.

Python, Pandas, and NumPy handle data preparation, while Great Expectations validates incoming datasets before training.

**2. Model Training**

Scikit-learn and XGBoost are used to develop fraud detection models.

The initial implementation includes a Logistic Regression baseline and a gradient-boosting model. Evaluation accounts for class imbalance using metrics such as PR-AUC, precision, recall, and F1-score.

**3. Experiment Tracking and Model Registry**

MLflow tracks training parameters, evaluation metrics, and model artifacts.

The model registry maintains versioned models and uses aliases such as `champion` and `challenger` to distinguish the currently approved model from candidate versions.

PostgreSQL and MinIO provide the local tracking and artifact storage infrastructure, with S3 available as an optional cloud storage backend.

**4. Model Serving**

Approved models are exposed through a FastAPI prediction service.

The service is containerized using Docker and deployed on Kubernetes, providing a REST API for transaction scoring.

**5. Monitoring and Drift Detection**

Prometheus and Grafana monitor serving performance and operational metrics.

Evidently and custom Population Stability Index (PSI) and Kolmogorov-Smirnov (KS) checks identify changes in incoming data distributions.

**6. Automated Retraining and Promotion**

Airflow orchestrates scheduled and condition-triggered retraining workflows.

New candidate models are validated and compared against the current champion. Only models that satisfy the defined evaluation criteria proceed to promotion.

ArgoCD and Argo Rollouts support GitOps-based deployment, canary releases, and rollback.

## Key Engineering Capabilities

**Data Engineering and Validation**
- Synthetic payment transaction generation.
- Data preparation and feature engineering.
- Dataset validation using Great Expectations.
- Reproducible training inputs and data version tracking.

**Machine Learning Lifecycle**
- Fraud detection using Logistic Regression and XGBoost.
- Experiment tracking with MLflow.
- Model versioning and registry management.
- Champion-challenger evaluation.
- Reproducible model training.

**Model Deployment and Serving**
- FastAPI-based prediction service.
- Docker-based model packaging.
- Kubernetes-based model deployment.
- Health checks and prediction metrics.
- CI/CD integration through GitHub Actions.

**Model and Data Monitoring**
- Production inference monitoring.
- Data drift detection using PSI and KS statistics.
- Evidently-based monitoring reports.
- Prediction latency and throughput tracking.
- Model performance monitoring using delayed labels.

**Automated Model Lifecycle Management**
- Scheduled and drift-triggered retraining.
- Automated candidate model evaluation.
- Performance-gated model promotion.
- Canary-based deployment.
- Rollback to previously approved model versions.

## Technology Stack

| Area | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Data Validation | Great Expectations |
| Machine Learning | Scikit-learn, XGBoost |
| Experiment Tracking | MLflow |
| Model Registry | MLflow Model Registry |
| API Serving | FastAPI |
| Containerization | Docker |
| Orchestration | Kubernetes |
| CI/CD | GitHub Actions |
| GitOps | ArgoCD |
| Progressive Delivery | Argo Rollouts |
| Model Monitoring | Evidently |
| Drift Detection | PSI, KS Statistics |
| Observability | Prometheus, Grafana |
| Workflow Orchestration | Apache Airflow |
| Metadata Storage | PostgreSQL |
| Artifact Storage | MinIO, AWS S3 |
| Infrastructure as Code | Terraform (optional AWS deployment) |

## Model Lifecycle Workflow

The complete workflow follows a controlled promotion process:

1. Generate or ingest payment transaction data.
2. Validate the dataset and reject invalid records.
3. Execute feature preparation and model training.
4. Log parameters, metrics, and artifacts in MLflow.
5. Register the trained model as a challenger.
6. Evaluate the challenger against the current champion.
7. Promote the candidate only when it satisfies evaluation criteria.
8. Package the approved model into a container.
9. Deploy the prediction service to Kubernetes.
10. Monitor inference performance and incoming data distributions.
11. Trigger retraining when scheduled or when drift conditions are met.
12. Evaluate the retrained model before promotion.
13. Deploy through a canary release and roll back if health checks fail.

## Model Evaluation

Fraud detection involves an imbalanced classification problem, so accuracy alone is insufficient to assess model performance.

The platform uses metrics that better reflect the trade-offs between detecting fraudulent transactions and incorrectly flagging legitimate payments.

| Metric | Purpose |
|---|---|
| Precision | Measures the proportion of flagged transactions that are actually fraudulent |
| Recall | Measures the proportion of fraudulent transactions successfully detected |
| F1-score | Balances precision and recall |
| PR-AUC | Evaluates performance under class imbalance |
| PSI | Measures changes in feature distributions |
| KS Statistic | Quantifies differences between data distributions |
| p95 Latency | Measures prediction response-time performance |

Model promotion is governed by explicit evaluation thresholds rather than simply accepting the latest trained version.

## Failure Testing and Reliability

The platform incorporates controlled failure scenarios to validate the model lifecycle.

| Scenario | Expected Behaviour |
|---|---|
| Invalid training data | Data validation rejects the dataset |
| Underperforming model | Evaluation gate blocks promotion |
| Model serving failure | Health checks identify the unhealthy service |
| Data drift | Monitoring generates a drift alert |
| Challenger performance degradation | Existing champion remains active |
| Unhealthy canary release | Rollout is aborted and rolled back |
| MLflow unavailability | Already-loaded models continue serving |
| Increased request volume | Serving capacity and latency are evaluated |

## Design Principles

**Reproducibility:** Training runs, model versions, and datasets should be traceable.

**Quality Gates:** New models must satisfy validation and evaluation criteria before promotion.

**Production Observability:** Model performance, service health, and data drift must be monitored independently.

**Controlled Automation:** Retraining does not automatically imply promotion.

**Safe Deployment:** Canary releases and rollback mechanisms protect the prediction service from unhealthy model releases.

## License

MIT License
