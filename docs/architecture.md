# System Architecture

The project contains two complementary workflows. They have not been connected through a demonstrated live end-to-end integration.

## SageMaker Classification Workflow

Synthetic complaint dataset -> Preprocessing -> TF-IDF -> Logistic Regression -> Evaluation -> Model Registry -> Approval -> GitHub Actions -> SageMaker Endpoint.

The evaluation gate rejects candidates that do not meet the configured evaluation criteria.

## Bedrock Complaint Analysis Workflow

Customer complaint -> Ingest Lambda -> S3 -> EventBridge -> PII Redaction -> Analysis Lambda -> Amazon Bedrock -> Output Validation -> DynamoDB -> EventBridge -> Action Lambda -> Support Action and Suggested Customer Response.

## Design

SageMaker provides supervised complaint classification and model lifecycle management. Bedrock provides natural-language analysis and response suggestions. These are complementary components.

## Architecture Diagram

```mermaid
flowchart TD
    A[Synthetic Complaint Dataset] --> B[Preprocessing and TF-IDF]
    B --> C[Logistic Regression]
    C --> D[Model Evaluation]
    D --> E[Model Registry]
    E --> F[Manual Approval]
    F --> G[GitHub Actions Deployment]
    G --> H[SageMaker Endpoint]

    I[Customer Complaint] --> J[Ingest Lambda]
    J --> K[S3 Storage]
    K --> L[EventBridge]
    L --> M[Analysis Lambda]
    M --> N[PII Redaction]
    N --> O[Amazon Bedrock]
    O --> P[Output Validation]
    P --> Q[DynamoDB]
    Q --> R[Action Lambda]
    R --> S[Support Action and Suggested Response]
```
