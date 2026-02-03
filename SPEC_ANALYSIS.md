# Specification Gap Analysis

This document analyzes the current state of the backend-api repository against the target specification defined in `PROJECT_SPEC.md`.

## Executive Summary

The repository has a solid FastAPI foundation but is currently architected for AWS infrastructure. The target specification requires a complete migration to GCP with the addition of Generative AI capabilities via Vertex AI.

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
- **Status:** ✅ **PARTIAL**
- **Current:** GitHub Actions workflow for build and deploy
- **Target:** Automated deployment pipeline
- **Gap:** Needs adaptation for GCP/Docker (currently AWS-focused)
- **Files:** `.github/workflows/build_deploy.yml`

---

### ❌ What We Need to Build

#### 1. Vertex AI Integration
- **Status:** ❌ **MISSING**
- **Current:** No AI/ML integration
- **Target:** Vertex AI with Gemini 1.5 Flash
- **Required Actions:**
  - Add `google-cloud-aiplatform` to dependencies
  - Create AI service module for Vertex AI calls
  - Add AI endpoints to API
  - Handle prompt engineering and response streaming
- **Estimated Complexity:** High

#### 2. Docker Containerization
- **Status:** ❌ **MISSING**
- **Current:** Lambda deployment package (ZIP)
- **Target:** Multi-stage Dockerfile for Cloud Run
- **Required Actions:**
  - Create `Dockerfile` with multi-stage build
  - Optimize image size (use slim Python base)
  - Configure port 8080 for Cloud Run
  - Add `.dockerignore`
- **Estimated Complexity:** Medium

#### 3. GCP Cloud Run Deployment
- **Status:** ❌ **MISSING**
- **Current:** AWS Lambda + API Gateway deployment
- **Target:** Google Cloud Run (serverless)
- **Required Actions:**
  - Create Cloud Run service configuration
  - Set `min-instances` to 0 for cost savings
  - Configure service account with proper IAM roles
  - Update CI/CD for GCP deployment
- **Estimated Complexity:** High

#### 4. Cloud Storage Integration
- **Status:** ❌ **MISSING**
- **Current:** No file storage
- **Target:** Google Cloud Storage for raw files
- **Required Actions:**
  - Add `google-cloud-storage` to dependencies
  - Create storage service module
  - Add file upload/download endpoints
  - Implement signed URLs for secure access
- **Estimated Complexity:** Medium

#### 5. Firestore Database
- **Status:** ❌ **INCOMPATIBLE**
- **Current:** DynamoDB for task storage
- **Target:** Firestore for metadata and chat history
- **Required Actions:**
  - Add `google-cloud-firestore` to dependencies
  - Replace `backend_api/db.py` DynamoDB client with Firestore
  - Migrate data model to Firestore collections
  - Update CRUD operations for Firestore API
  - Store chat history with AI conversations
- **Estimated Complexity:** High

#### 6. API Key Authentication
- **Status:** ❌ **MISSING**
- **Current:** No authentication
- **Target:** `X-API-KEY` header validation or IAP
- **Required Actions:**
  - Implement FastAPI dependency for API key validation
  - Store keys in GCP Secret Manager
  - Add middleware for header checking
  - Document authentication in OpenAPI spec
- **Estimated Complexity:** Low

#### 7. GCP Secret Manager
- **Status:** ❌ **MISSING**
- **Current:** Environment variables
- **Target:** Secret Manager for sensitive keys
- **Required Actions:**
  - Add `google-cloud-secret-manager` to dependencies
  - Create secrets service module
  - Store API keys, credentials in Secret Manager
  - Load secrets at runtime
- **Estimated Complexity:** Low

#### 8. Cloud Logging
- **Status:** ❌ **MISSING**
- **Current:** Basic print/console logging
- **Target:** Structured logging with Cloud Logging
- **Required Actions:**
  - Add `google-cloud-logging` to dependencies
  - Configure structured logging
  - Add request/response logging middleware
  - Log AI prompts and responses for debugging
- **Estimated Complexity:** Low

#### 9. GCP Artifact Registry
- **Status:** ❌ **MISSING**
- **Current:** No container registry
- **Target:** Push Docker images to Artifact Registry
- **Required Actions:**
  - Create Artifact Registry repository
  - Configure authentication in CI/CD
  - Update workflow to build and push images
  - Tag images appropriately (git SHA, env)
- **Estimated Complexity:** Medium

#### 10. Cost Controls & Monitoring
- **Status:** ❌ **MISSING**
- **Current:** No budget tracking
- **Target:** $1 billing alert, quota limits
- **Required Actions:**
  - Set up billing alerts in GCP Console
  - Configure API quotas (100 requests/day)
  - Document cost-saving measures in README
  - Monitor usage in Cloud Monitoring
- **Estimated Complexity:** Low (mostly manual GCP console config)

---

## Infrastructure Migration Required

### From AWS to GCP

| AWS Service | GCP Service | Migration Complexity |
|-------------|-------------|---------------------|
| Lambda | Cloud Run | High |
| API Gateway | Cloud Run (built-in HTTP) | Medium |
| DynamoDB | Firestore | High |
| IAM Roles | Service Accounts | Medium |
| (None) | Vertex AI | High (New) |
| (None) | Cloud Storage | Medium (New) |
| (None) | Secret Manager | Low (New) |
| (None) | Cloud Logging | Low (New) |

### Files Requiring Major Changes
- `main.tf` → Replace with Cloud Run deployment config or Terraform GCP resources
- `backend.tf` → Update for GCP backend
- `backend_api/db.py` → Complete rewrite for Firestore
- `backend_api/handler.py` → Remove Mangum, use Uvicorn directly
- `.github/workflows/build_deploy.yml` → Replace AWS auth with GCP auth
- `pyproject.toml` → Replace boto3 with GCP libraries

### Files to Create
- `Dockerfile` (multi-stage)
- `.dockerignore`
- `backend_api/ai_service.py` (Vertex AI integration)
- `backend_api/storage_service.py` (Cloud Storage)
- `backend_api/secrets_service.py` (Secret Manager)
- `backend_api/auth.py` (API key validation)
- Documentation updates in `README.md`

---

## Recommended Implementation Order

### Phase 1: Local Development Foundation (Week 1-2)
1. ✅ Add PROJECT_SPEC.md
2. ✅ Create this analysis document
3. Add Vertex AI SDK and create basic AI service
4. Create simple AI endpoint (e.g., `/chat`)
5. Test with local credentials

### Phase 2: Containerization (Week 3)
6. Write multi-stage Dockerfile
7. Test locally with `docker build` and `docker run`
8. Add .dockerignore
9. Optimize image size

### Phase 3: GCP Services Integration (Week 4-5)
10. Replace DynamoDB with Firestore
11. Add Cloud Storage for file uploads
12. Integrate Secret Manager
13. Add Cloud Logging
14. Implement API key authentication

### Phase 4: Deployment & CI/CD (Week 6)
15. Create GCP project and enable APIs
16. Push image to Artifact Registry
17. Deploy to Cloud Run manually
18. Update GitHub Actions for automated deployment
19. Configure OIDC for GCP (similar to current AWS setup)

### Phase 5: Cost & Security (Week 7)
20. Set min-instances=0 in Cloud Run
21. Configure billing alerts ($1.00)
22. Set API quotas (100/day)
23. Create limited service account
24. Document security model

### Phase 6: Portfolio Polish (Week 8)
25. Update README with architecture diagram
26. Add "Cost & Architecture" section
27. Document API usage examples
28. Add demo video/screenshots
29. Write blog post or case study

---

## Risk Assessment

### High Risk Items
- **Firestore Migration:** Data model may need redesign; no direct DynamoDB equivalent
- **Vertex AI Rate Limits:** Free tier has strict limits; may hit them quickly
- **Cold Start Latency:** Cloud Run cold starts + Vertex AI initialization could be slow
- **GCP Costs:** Even with min-instances=0, storage and AI calls can add up

### Medium Risk Items
- **CI/CD Transition:** Changing from Terraform/AWS to Docker/GCP requires workflow overhaul
- **Authentication:** Simple API key is weak; may need OAuth2 for production
- **Testing:** No test suite exists; adding tests for new AI features is important

### Low Risk Items
- **Docker:** Well-documented and straightforward
- **FastAPI:** Already working well
- **Secret Manager:** Simple API and good documentation

---

## Dependencies to Add

```toml
[project.dependencies]
# Remove AWS-specific
# - "boto3"

# Add GCP services
"google-cloud-aiplatform",      # Vertex AI
"google-cloud-storage",         # Cloud Storage  
"google-cloud-firestore",       # Firestore
"google-cloud-secret-manager",  # Secret Manager
"google-cloud-logging",         # Cloud Logging

# Keep existing
"fastapi",
"uvicorn",
# Remove: "mangum"  (AWS Lambda adapter not needed)
```

---

## Estimated Effort

- **Total Development Time:** 6-8 weeks (solo developer, part-time)
- **Lines of Code Changed:** ~1,500-2,000
- **New Files:** ~8-10
- **Deleted Files:** ~3 (Terraform AWS configs)
- **Testing Time:** Additional 1-2 weeks
- **Documentation:** 3-5 days

---

## Success Criteria

### Functional Requirements
- [ ] AI chat endpoint responds with Gemini-powered answers
- [ ] Files can be uploaded to Cloud Storage
- [ ] Metadata stored in Firestore
- [ ] API requires valid X-API-KEY header
- [ ] Swagger UI accessible at `/docs`
- [ ] Docker image builds and runs locally
- [ ] Deployed to Cloud Run with public URL

### Non-Functional Requirements
- [ ] Cold start under 5 seconds
- [ ] API response time under 2 seconds (excluding AI)
- [ ] Monthly cost under $1.00
- [ ] No secrets in source code
- [ ] All API endpoints documented
- [ ] README includes architecture diagram

---

## Conclusion

This is a **significant migration project** that will essentially rebuild the backend on GCP while adding Generative AI capabilities. The current FastAPI foundation is solid and reusable, but nearly all infrastructure and external service integrations need to be replaced.

**Key Recommendation:** Consider whether to:
1. **Migrate incrementally:** Keep AWS version, create parallel GCP version
2. **Full rewrite:** Start fresh in a new branch
3. **Dual cloud:** Support both AWS and GCP with abstraction layer (not recommended for this scope)

For a portfolio project, option #2 (fresh start in a `gcp-migration` branch) is cleanest and demonstrates clear architectural decision-making.

---

*Last Updated: 2026-02-03*
