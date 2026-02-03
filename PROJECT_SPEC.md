# Project Specification: [Your Project Name]

## 1. Project Overview
*   **Goal:** A production-ready API that leverages Generative AI to solve [Specific Problem].
*   **Stack:** 
    *   **Backend:** FastAPI (Python 3.10+)
    *   **AI:** Vertex AI (Gemini 1.5 Flash)
    *   **Cloud:** Google Cloud Platform (GCP)
    *   **DevOps:** Docker & Cloud Run

## 2. Technical Architecture
- [ ] **API:** FastAPI with asynchronous endpoints.
- [ ] **Validation:** Pydantic models for all Request/Response bodies.
- [ ] **Deployment:** [Google Cloud Run](https://cloud.google.com) (Serverless).
- [ ] **Storage:** [Google Cloud Storage](https://cloud.google.com) for raw files.
- [ ] **Database:** [Firestore](https://cloud.google.com) for metadata and chat history.

## 3. FinOps & Cost Controls (The "$0 Budget" Plan)
- [ ] **Scaling:** Set `min-instances` to 0 in Cloud Run.
- [ ] **Budgeting:** Set a $1.00 alert in the [GCP Billing Console](https://console.cloud.google.com).
- [ ] **Model Selection:** Use `gemini-1.5-flash` for the best cost-to-performance ratio.
- [ ] **Quotas:** Cap API requests to 100/day in [GCP Quotas](https://console.cloud.google.com).

## 4. Security Requirements
- [ ] **IAM:** Create a Service Account with limited roles (`roles/aiplatform.user`).
- [ ] **Auth:** Implement an `X-API-KEY` header check or use [Identity-Aware Proxy](https://cloud.google.com).
- [ ] **Secrets:** Use [Secret Manager](https://cloud.google.com) for sensitive keys.

## 5. Development Roadmap
### Phase 1: Local Development
- [ ] Setup FastAPI boilerplate with Pydantic.
- [ ] Integrate [Vertex AI Python SDK](https://cloud.google.com).
- [ ] Test AI responses using local environment variables.

### Phase 2: Containerization & GCP
- [ ] Write a multi-stage `Dockerfile`.
- [ ] Push image to [Artifact Registry](https://cloud.google.com).
- [ ] Deploy to Cloud Run via CLI or Console.

### Phase 3: Portfolio Polish
- [ ] Enable Swagger UI (`/docs`) for interviewer testing.
- [ ] Add a "Cost & Architecture" section to the `README.md`.
- [ ] Add basic logging using [Cloud Logging](https://cloud.google.com).

## 6. Constraints & Limitations
*   No Cloud SQL (too expensive for a hobby project).
*   Cold starts are acceptable for the first request (saves money).
