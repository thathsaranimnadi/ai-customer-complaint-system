# Technical Decision Note

## 1. Project Approach

The system uses two complementary AI components. Amazon SageMaker AI handles complaint category classification, while Amazon Bedrock handles natural-language complaint analysis and response suggestions. This separation allows each service to perform a task suited to its capabilities.

## 2. SageMaker Model Selection

TF-IDF was selected to convert complaint text into numerical features. It is lightweight and suitable for a small text-classification demonstration dataset.

Logistic Regression was selected because it is simple, computationally efficient, and provides a useful baseline for multi-class text classification.

The synthetic dataset contains 64 examples across four complaint categories. Local holdout accuracy was 81.25% (13 of 16 examples). This small evaluation is not sufficient to establish production performance.

## 3. Foundation Model Selection

Amazon Bedrock was selected to demonstrate foundation-model integration for tasks that require understanding natural-language complaints.

The analysis produces structured sentiment, urgency, category, summary, recommended action, and suggested customer response fields.

## 4. Privacy and Safety Decisions

Pattern-based redaction of email addresses and phone-like numbers is performed before sending complaint text to the foundation model.

The generated response is checked for required fields and word limits. Optional Amazon Bedrock Guardrails configuration provides an additional content-safety mechanism when configured.

Pattern-based redaction is not a complete guarantee of PII removal. Original complaint data may remain in the storage workflow. Output schema validation checks structure and limits, not whether every generated statement is factually correct.

## 5. CI/CD and Deployment Decisions

GitHub Actions is used for automated checks and a separate approved-model deployment workflow.

GitHub OIDC is used to obtain AWS role credentials without storing long-lived AWS access keys in GitHub.

The SageMaker workflow includes model evaluation and a registration/approval process before deployment.

## 6. Testing and Limitations

Local classification and Bedrock mock-mode tests were performed. GitHub CI completed successfully, including container smoke tests.

The SageMaker training pipeline could not complete because the AWS account had a zero quota for the selected ml.t3.large training instance. A quota increase was requested.

Live Bedrock testing was blocked by account-level throttling/quota restrictions. A quota increase was requested.

Consequently, successful live model registration, endpoint deployment, and live Bedrock inference have not been demonstrated. These limitations are reported rather than presenting planned deployment steps as completed work.

## 7. Conclusion

The design demonstrates a separation between traditional machine learning classification and foundation-model-based language analysis. It also emphasizes evaluation gates, controlled deployment, privacy protection, output validation, automated testing, and transparent reporting of operational limitations.
