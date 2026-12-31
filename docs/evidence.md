# Supporting Evidence

## Source code and documentation
- [GitHub repository](https://github.com/thathsaranimnadi/ai-customer-complaint-system)
- [Technical Decision Note](technical-decision.md)
- [Architecture Description](architecture.md)

## Automated testing and CI/CD
- [GitHub Actions workflows and CI results](https://github.com/thathsaranimnadi/ai-customer-complaint-system/actions)

## AWS deployment limitation
The SageMaker training pipeline was started but failed because the AWS account had zero quota for ml.t3.large training jobs. Live endpoint inference could therefore not be demonstrated. Live Bedrock inference was also blocked by account-level throttling/quota restrictions. These limitations are documented in the Technical Decision Note.
