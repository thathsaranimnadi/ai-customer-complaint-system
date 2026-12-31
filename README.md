# AI-Based Customer Complaint Classification and Intelligent Response System

## Project Overview

This project demonstrates an AI-based customer complaint management system using Amazon SageMaker AI and Amazon Bedrock.

It contains two complementary components:

1. SageMaker: Classifies complaints into billing, delivery, service, and technical categories.
2. Bedrock: Analyses sentiment and urgency, generates summaries, recommends actions, and suggests customer responses.

## Technologies

- Python and scikit-learn
- Amazon SageMaker AI
- Amazon Bedrock
- AWS Lambda, S3, EventBridge and DynamoDB
- Docker
- GitHub Actions
- AWS IAM and GitHub OIDC

## SageMaker Component

A synthetic dataset of 64 complaints was used. The model uses TF-IDF features and Logistic Regression. Local holdout accuracy was 81.25% (13 out of 16 examples).

## Bedrock Component

The analysis generates sentiment, urgency, category, summary, recommended action, and suggested customer response. Pattern-based PII redaction and output validation were implemented. Optional Bedrock Guardrails configuration is supported.

## Testing and Deployment

GitHub Actions CI completed successfully, including container smoke tests.

Local mock-mode tests were performed for complaint analysis, PII redaction, output validation, and simulated failures.

The SageMaker pipeline was submitted but training was blocked by an AWS training-instance quota of zero. Live Bedrock testing was blocked by account-level throttling/quota restrictions. Quota requests were submitted.

A complete live cloud deployment and integration of both components have not yet been demonstrated.

## Reused Work

This project adapts open-source workshop materials:

- https://github.com/aws-samples/sagemaker-ai-signal-to-action-workshop
- https://github.com/rav94/ai-signal-insight-action-workshop

The adaptations include complaint-specific configuration and data, PII redaction, response validation, failure testing, and repository-level CI/CD workflows.

See the README files inside each component folder for setup instructions.

