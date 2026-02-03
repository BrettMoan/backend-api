# Specification Gap Analysis

This document analyzes the current state of the backend-api repository against the target specification defined in `PROJECT_SPEC.md`.

## Executive Summary

The repository has a solid FastAPI foundation and is already deployed on AWS infrastructure. The target specification requires expanding the existing AWS setup with Generative AI capabilities via Amazon Bedrock, plus additional AWS services for file storage and enhanced functionality.

---

## Current State vs. Target State

### ✅ What We Already Have

#### 1. FastAPI Foundation
- **Status:** ✅ **COMPLETE**
- **Current:** FastAPI application with async support (Python 3.11)
- **Target:** FastAPI with async endpoints (Python 3.10+)
- **Gap:** None - meets or exceeds requirements
- **Files:** `backend_api/main.py`

#### 2. Pydantic Models
- **Status:** ✅ **COMPLETE**
- **Current:** Pydantic models for Task CRUD operations
- **Target:** Pydantic models for Request/Response bodies
- **Gap:** None - pattern is established and working
- **Files:** `backend_api/models.py`

#### 3. Swagger UI
- **Status:** ✅ **COMPLETE**
- **Current:** FastAPI `/docs` endpoint enabled and redirected from root
- **Target:** Enable Swagger UI for interviewer testing
- **Gap:** None - already functional
- **Files:** `backend_api/main.py` (line 28-30)

#### 4. CI/CD Pipeline
- **Status:** ✅ **COMPLETE**
- **Current:** GitHub Actions workflow with OIDC for AWS deployment
- **Target:** Automated deployment pipeline
- **Gap:** None - already fully functional with Terraform
- **Files:** `.github/workflows/build_deploy.yml`

#### 5. Lambda + API Gateway Deployment
- **Status:** ✅ **COMPLETE**
- **Current:** Serverless deployment with Lambda and API Gateway
- **Target:** Serverless deployment
- **Gap:** None - already matches target architecture
- **Files:** `main.tf`, `backend_api/handler.py`

#### 6. DynamoDB Database
- **Status:** ✅ **COMPLETE**
- **Current:** DynamoDB table for tasks with pay-per-request billing
- **Target:** Database for metadata and chat history
- **Gap:** Schema needs extension for chat history; infrastructure is ready
- **Files:** `main.tf` (line 52-64), `backend_api/db.py`

---

### ❌ What We Need to Build

#### 1. Amazon Bedrock Integration
- **Status:** ❌ **MISSING**
- **Current:** No AI/ML integration
- **Target:** Amazon Bedrock with Claude 3.5 Haiku or Titan models
- **Required Actions:**
  - Enable Amazon Bedrock in AWS Console (us-east-1 or us-west-2)
  - Add IAM permissions for `bedrock:InvokeModel` to Lambda role
  - Create AI service module for Bedrock API calls (boto3)
  - Add AI endpoints to API (e.g., `/chat`, `/generate`)
  - Handle prompt engineering and response streaming
- **Estimated Complexity:** Medium (boto3 already in dependencies)

#### 2. Amazon S3 File Storage
- **Status:** ❌ **MISSING**
- **Current:** No file storage
- **Target:** S3 for raw file uploads
- **Required Actions:**
  - Create S3 bucket with Terraform
  - Add `s3:GetObject`, `s3:PutObject` IAM permissions to Lambda role
  - Create storage service module (boto3 S3 client)
  - Add file upload/download endpoints
  - Implement presigned URLs for secure access
- **Estimated Complexity:** Low (boto3 already in dependencies)

#### 3. DynamoDB Chat History Schema
- **Status:** ❌ **MISSING**
- **Current:** DynamoDB schema for tasks only
- **Target:** Store chat history with AI conversations
- **Required Actions:**
  - Extend DynamoDB table or create new table for chat sessions
  - Design schema: `chat_id`, `user_id`, `messages[]`, `timestamp`
  - Update `backend_api/db.py` with chat history operations
  - Add chat history endpoints (list, get, delete)
- **Estimated Complexity:** Low (DynamoDB already deployed)

#### 4. API Key Authentication
- **Status:** ❌ **MISSING**
- **Current:** No authentication (open API)
- **Target:** `X-API-KEY` header validation
- **Required Actions:**
  - Store API keys in AWS Secrets Manager or SSM Parameter Store
  - Implement FastAPI dependency for API key validation
  - Add middleware for header checking
  - Document authentication in OpenAPI spec
  - Consider API Gateway API Keys as alternative
- **Estimated Complexity:** Low

#### 5. AWS Secrets Manager Integration
- **Status:** ❌ **MISSING**
- **Current:** Environment variables only
- **Target:** Secrets Manager for sensitive keys
- **Required Actions:**
  - Create secrets in AWS Secrets Manager
  - Add `secretsmanager:GetSecretValue` IAM permission to Lambda role
  - Create secrets service module (boto3)
  - Load secrets at Lambda initialization
- **Estimated Complexity:** Low

#### 6. CloudWatch Structured Logging
- **Status:** ❌ **PARTIAL**
- **Current:** Basic print/console logging (goes to CloudWatch by default)
- **Target:** Structured JSON logging for better querying
- **Required Actions:**
  - Add Python `logging` configuration with JSON formatter
  - Log request/response metadata
  - Log AI prompts and responses for debugging
  - Add correlation IDs for tracing
- **Estimated Complexity:** Low

#### 7. API Gateway Usage Plan (Rate Limiting)
- **Status:** ❌ **MISSING**
- **Current:** No rate limiting
- **Target:** Cap API requests to 100/day
- **Required Actions:**
  - Create API Gateway Usage Plan with Terraform
  - Configure throttling and quota limits
  - Associate with API Keys if using API Gateway auth
  - Test rate limiting behavior
- **Estimated Complexity:** Low

#### 8. Cost Monitoring & Alerts
- **Status:** ❌ **MISSING**
- **Current:** No budget tracking
- **Target:** $1 billing alert
- **Required Actions:**
  - Set up billing alerts in AWS Budgets
  - Configure CloudWatch alarms for Lambda invocations
  - Monitor Bedrock API usage and costs
  - Document cost-saving measures in README
- **Estimated Complexity:** Low (mostly AWS Console configuration)

---

## Infrastructure Expansion Plan

### Leveraging Existing AWS Resources

The current infrastructure is well-suited for the target specification. Here's what we keep and what we add:

| Component | Current Status | Action Required |
|-----------|---------------|-----------------|
| FastAPI | ✅ Deployed | None - keep as is |
| Lambda + API Gateway | ✅ Deployed | Extend with new endpoints |
| DynamoDB | ✅ Deployed | Extend schema for chat history |
| IAM Role | ✅ Exists | Add Bedrock and S3 permissions |
| GitHub Actions CI/CD | ✅ Working | None - keep as is |
| Terraform IaC | ✅ Working | Add S3 bucket, update IAM |
| **Amazon Bedrock** | ❌ Not enabled | Enable in AWS Console, add IAM |
| **S3 Bucket** | ❌ Not created | Add to Terraform |
| **Secrets Manager** | ❌ Not used | Create secrets, add IAM |
| **API Gateway Keys** | ❌ Not configured | Optional: Add usage plans |

### Files Requiring Changes
- `main.tf` → Add S3 bucket, update IAM role with Bedrock + S3 permissions
- `pyproject.toml` → No changes needed (boto3 already included)
- `backend_api/db.py` → Extend with chat history operations
- `backend_api/main.py` → Add AI and file upload endpoints

### New Files to Create
- `backend_api/bedrock_service.py` (Amazon Bedrock integration)
- `backend_api/s3_service.py` (S3 file operations)
- `backend_api/secrets_service.py` (Secrets Manager client)
- `backend_api/auth.py` (API key validation)
- `backend_api/chat_models.py` (Pydantic models for chat)

---

## Recommended Implementation Order

### Phase 1: Bedrock AI Integration (Week 1-2)
1. Enable Amazon Bedrock in AWS Console (us-east-1)
2. Update IAM role in Terraform with `bedrock:InvokeModel` permission
3. Create `backend_api/bedrock_service.py` with boto3 Bedrock Runtime client
4. Add simple `/chat` endpoint to `main.py`
5. Test locally with AWS credentials
6. Deploy to Lambda and test

### Phase 2: File Storage with S3 (Week 2-3)
7. Add S3 bucket to Terraform (`main.tf`)
8. Update IAM role with S3 permissions
9. Create `backend_api/s3_service.py`
10. Add `/upload` and `/files/{file_id}` endpoints
11. Implement presigned URLs for downloads
12. Deploy and test

### Phase 3: Chat History & DynamoDB (Week 3-4)
13. Design chat history schema (same table or new table)
14. Extend `backend_api/db.py` with chat operations
15. Create `backend_api/chat_models.py` Pydantic models
16. Add chat history endpoints (`GET /chats`, `GET /chats/{id}`, `DELETE /chats/{id}`)
17. Store AI conversations with metadata
18. Deploy and test

### Phase 4: Security & Authentication (Week 4-5)
19. Create API keys in Secrets Manager
20. Add IAM permission for Secrets Manager
21. Create `backend_api/secrets_service.py`
22. Create `backend_api/auth.py` with FastAPI dependency
23. Apply authentication to sensitive endpoints
24. Update OpenAPI docs with security scheme
25. Deploy and test

### Phase 5: Cost Controls & Monitoring (Week 5-6)
26. Set up $1 billing alert in AWS Budgets
27. Create API Gateway Usage Plan with 100/day quota
28. Add structured JSON logging
29. Create CloudWatch dashboard for monitoring
30. Document cost breakdown in README

### Phase 6: Portfolio Polish (Week 6-7)
31. Update README with architecture diagram (AWS-focused)
32. Add "Cost & Architecture" section
33. Document API usage examples with curl commands
34. Add demo screenshots or video
35. Write usage guide for interviewers

---

## AWS Service Feature Parity Analysis

The user asked: "Does AWS have feature parity for the spec I uploaded?"

**Answer: Yes, AWS has full feature parity.** Here's the mapping:

| Requirement | Original (GCP) | AWS Equivalent | Feature Parity |
|-------------|----------------|----------------|----------------|
| Serverless API | Cloud Run | Lambda + API Gateway | ✅ Yes |
| Generative AI | Vertex AI (Gemini) | Bedrock (Claude/Titan) | ✅ Yes |
| File Storage | Cloud Storage | S3 | ✅ Yes |
| NoSQL Database | Firestore | DynamoDB | ✅ Yes (already deployed) |
| Secrets Management | Secret Manager | Secrets Manager / SSM | ✅ Yes |
| Structured Logging | Cloud Logging | CloudWatch Logs | ✅ Yes |
| IAM | Service Accounts | IAM Roles | ✅ Yes (already configured) |
| API Rate Limiting | Cloud Armor / Quotas | API Gateway Usage Plans | ✅ Yes |
| Cost Alerts | Billing Alerts | AWS Budgets | ✅ Yes |
| CI/CD | Cloud Build | GitHub Actions | ✅ Yes (already working) |

**Key AWS Advantages:**
- **No migration needed** - infrastructure already deployed
- **boto3 already in dependencies** - no new SDKs required
- **Lower complexity** - extend existing resources vs. rebuild
- **Bedrock models** - Claude 3.5 Haiku is comparable to Gemini Flash in cost/performance
- **Lambda cold starts** - already acceptable per spec constraints

**Note on Bedrock:** 
- Must enable Bedrock and request model access in AWS Console
- Available in `us-east-1`, `us-west-2`, `eu-central-1`, etc.
- Claude 3.5 Haiku: ~$0.25 per 1M input tokens (similar to Gemini Flash)
- Titan Text Express: ~$0.20 per 1M tokens (even cheaper)

---

## Risk Assessment

### Low Risk Items
- **Bedrock Integration:** Well-documented boto3 API, similar to other AWS services
- **S3 Storage:** Straightforward implementation with boto3
- **DynamoDB Extension:** Table already exists, just need schema design
- **Secrets Manager:** Simple key-value storage with boto3
- **CloudWatch Logging:** Lambda logs go to CloudWatch by default

### Medium Risk Items
- **Bedrock Model Access:** Must request access in AWS Console; approval can take hours to days
- **Cold Start with Bedrock:** First Bedrock call can add 1-2 seconds to Lambda cold start
- **API Key Management:** Need secure key generation and rotation strategy
- **Rate Limiting:** API Gateway usage plans require careful configuration

### High Risk Items (Mitigated by AWS)
- **Cost Overruns:** Bedrock can be expensive if not monitored; set billing alarms ASAP
- **Token Limits:** Bedrock models have context window limits (varies by model)
- **Region Availability:** Bedrock not available in all regions; must use supported region

---

## Dependencies to Update

```toml
[project.dependencies]
# Keep existing AWS dependencies
"boto3",                # Already includes Bedrock, S3, Secrets Manager, DynamoDB
"fastapi",              # Keep
"uvicorn",              # Keep
"mangum",               # Keep for Lambda adapter

# Optional: Add for better logging
"python-json-logger",   # For structured JSON logging
```

**No major dependency changes needed!** boto3 already supports all required AWS services.

---

## Estimated Effort

- **Total Development Time:** 4-6 weeks (solo developer, part-time)
- **Lines of Code Changed:** ~800-1,200 (much less than GCP migration)
- **New Files:** ~5-6
- **Deleted Files:** 0
- **Testing Time:** 1-2 weeks
- **Documentation:** 2-3 days

**Comparison to GCP Migration:**
- 50% less development time (no cloud provider switch)
- 60% fewer lines of code (leverage existing infrastructure)
- Zero infrastructure rewrites (extend, don't replace)

---

## Success Criteria

### Functional Requirements
- [ ] AI chat endpoint responds with Bedrock-powered answers
- [ ] Files can be uploaded to S3
- [ ] Presigned URLs work for secure downloads
- [ ] Chat history stored in DynamoDB
- [ ] API requires valid X-API-KEY header
- [ ] Swagger UI accessible at `/docs` (already working)
- [ ] Deployed to Lambda with public API Gateway URL (already working)

### Non-Functional Requirements
- [ ] Cold start under 5 seconds (including Bedrock initialization)
- [ ] API response time under 2 seconds (excluding AI generation)
- [ ] Monthly cost under $1.00
- [ ] No secrets in source code
- [ ] All API endpoints documented
- [ ] README includes AWS architecture diagram

---

## Conclusion

**This is a much simpler expansion project** compared to a cloud migration. The existing AWS infrastructure is solid and fully compatible with the target specification. We only need to:

1. **Add AI capabilities** via Amazon Bedrock (boto3 + IAM permissions)
2. **Add file storage** via S3 (boto3 + Terraform)
3. **Extend database schema** for chat history (existing DynamoDB)
4. **Add authentication** with API keys (Secrets Manager + FastAPI)
5. **Configure cost controls** (AWS Budgets + Usage Plans)

**Key Recommendation:** Proceed with AWS expansion. No need to migrate to GCP since AWS has full feature parity, and you already have a working deployment pipeline.

---

*Last Updated: 2026-02-03*
