# Project Specification: [Your Project Name]

## 1. Project Overview
*   **Goal:** A production-ready API that leverages Generative AI to solve [Specific Problem].
*   **Stack:** 
    *   **Backend:** FastAPI (Python 3.10+)
    *   **AI:** Amazon Bedrock (Claude 3 Haiku or Amazon Titan models)
    *   **Cloud:** Amazon Web Services (AWS)
    *   **DevOps:** AWS Lambda & API Gateway (Serverless)

## 2. Technical Architecture
- [ ] **API:** FastAPI with asynchronous endpoints.
- [ ] **Validation:** Pydantic models for all Request/Response bodies.
- [ ] **Deployment:** [AWS Lambda](https://aws.amazon.com/lambda/) with [API Gateway](https://aws.amazon.com/api-gateway/) (Serverless).
- [ ] **Storage:** [Amazon S3](https://aws.amazon.com/s3/) for raw files.
- [ ] **Database:** [DynamoDB](https://aws.amazon.com/dynamodb/) for metadata and chat history.

## 3. FinOps & Cost Controls (The "$0 Budget" Plan)
- [ ] **Scaling:** Lambda scales to zero automatically (pay-per-request).
- [ ] **Budgeting:** Set a $1.00 alert in the [AWS Billing Console](https://console.aws.amazon.com/billing/).
- [ ] **Model Selection:** Use `anthropic.claude-3-haiku` or `amazon.titan-text-express` on Bedrock for the best cost-to-performance ratio.
- [ ] **Quotas:** Use [API Gateway Usage Plans](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-usage-plans.html) to cap requests at 100/day.

## 4. Security Requirements
- [ ] **IAM:** Create an IAM Role with limited permissions (`bedrock:InvokeModel`, `s3:GetObject`, `dynamodb:*`).
- [ ] **Auth:** Implement an `X-API-KEY` header check or use [API Gateway API Keys](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-key-source.html).
- [ ] **Secrets:** Use [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/) or [Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html) for sensitive keys.

## 5. Development Roadmap
### Phase 1: Local Development
- [ ] Setup FastAPI boilerplate with Pydantic.
- [ ] Integrate [AWS Bedrock Python SDK (boto3)](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/bedrock-runtime.html).
- [ ] Test AI responses using local AWS credentials.

### Phase 2: AWS Service Integration
- [ ] Add S3 integration for file storage.
- [ ] Extend DynamoDB schema for chat history.
- [ ] Deploy Lambda function with updated dependencies.

### Phase 3: Portfolio Polish
- [ ] Enable Swagger UI (`/docs`) for interviewer testing.
- [ ] Add a "Cost & Architecture" section to the `README.md`.
- [ ] Add structured logging using [CloudWatch Logs](https://aws.amazon.com/cloudwatch/).

## 6. Constraints & Limitations
*   No RDS (too expensive for a hobby project).
*   Lambda cold starts are acceptable for the first request (saves money).
*   Bedrock model availability varies by region (use `us-east-1` or `us-west-2`).
