# RAG Chatbot on AWS Architecture

## Project Overview
### Introduction
 - A demo Retrieval-Augmented Generation (RAG) chatbot that answers questions about **Miracle Technologies** using its company profile. 

### Feature
- RAG chatbot that answers questions about **Miracle Technologies** using its company profile.
- The chatbot lets a user **switch models** (Amazon Nova Lite, Claude Haiku 4.5, Claude Sonnet 4.5) and shows **per-query learning metrics** (token-in / token-out, cost, latency, tokens/sec, retrieval scores) so learners can compare models side by side.

### Technology Stack
- It runs on AWS native services: Amazon Bedrock Knowledge Bases, Amazon S3 Vectors, AWS Lambda, Amazon API Gateway (HTTP API), and an Amazon S3 static website for the frontend.

| Resource                            | Created by | Purpose                                                                                               |
|-------------------------------------|------------|-------------------------------------------------------------------------------------------------------|
| S3 data bucket                      | Console    | The single RAG knowledge source (company profile)                                                     |
| Bedrock Knowledge Base              | Console    | Give foundation models and agents contextual information from your company’s proprietary data sources |
| S3 Vectors bucket                   | Console    | Store, index, and run similarity searches on vector embedding                                         |
| IAM role `ChatbotRagRole`           | CLI        | Bedrock invoke + KB retrieve + CloudWatch Logs                                                        |
| Lambda `chatbot-rag`                | CLI        | Manual RAG handler: Retrieve + Generate, model switching, metrics                                     |
| API Gateway HTTP API `chatbot-http` | CLI        | Creates HTTP API, route, integration, CORS, Lambda permission                                         |
| S3 website bucket                   | CLI        | Chat UI with model-selector dropdown + metrics panel                                                  |

## Architecture Overview
![RAG Chatbot Architecture Diagram](images/RAG-Chatbot-Architecting.jpg)

### Solution - Bedrock Guardrails
- Decision made: Involve Bedrock Guardrails to improve the safety and trustworthiness of our RAG chatbot knowledge assistant
- Advantages:
    - Prompt attack, sensitive information protection
    - Grounding – This checks if the model response is factually accurate based on the source and is grounded in the source. Any new information introduced in the response will be considered un-grounded.
    - Relevance – This checks if the model response is relevant to the user query.
- Disadvantages:
    - Guardrail evaluations incur additional costs.
    - Accept additional latency and operational cost in exchange
- Trade-off:
    - Eliminate `hallucinations` and `irrelevant` in model responses
    - Accept additional latency and operational cost in exchange

## Project Onboarding
### 1. Create the S3 data bucket and upload the document
**CLI (Console alternative):**
```bash
REGION=ap-southeast-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET_NAME="miracle-kb-data-${ACCOUNT_ID}"

aws s3api create-bucket \
  --bucket "${BUCKET_NAME}" \
  --region "${REGION}" \
  --create-bucket-configuration LocationConstraint="${REGION}"

aws s3 cp miracle-profile.md "s3://${BUCKET_NAME}/"
```
### 2. Create the Knowledge Base (vector store = S3 Vectors)
1. Bedrock console (region **ap-southeast-1**) → left nav → **Knowledge bases**.
2. **Create** → **Knowledge Base with vector store**.

**Details**
- **Name**: `miracle-knowledge-base`
- **Description**: `Knowledge base for Miracle Technologies company profile`
- **IAM permissions**: **Create and use a new service role** (Bedrock auto-creates it).
  Because the embedding model (Cohere Embed English v3) is a **third-party** model, the
  first sync triggers a Marketplace auto-subscription — if it fails, see
  **"Activate the Cohere embedding subscription"** in Troubleshooting.

**Data source**
- **Name**: `miracle-s3-source` · **Type**: **Amazon S3** ·
  **S3 URI**: `s3://miracle-kb-data-<account-id>/`
- **Chunking**: **Default** (300 tokens, 20% overlap).
  Keep chunks **≤ 512 tokens** — Cohere embedding models cap input at ~512 tokens per
  request; default chunking is safely under this.

**Embedding model**
- Choose **Embed English v3** (`cohere.embed-english-v3`), **Dimensions** `1024`,
  **Floating-point**.
- (Titan V2 is not available here. Use **Embed Multilingual v3** only if you add
  non-English content. Avoid **Embed v4** — it requires an inference profile the KB
  console flow doesn't accept for embeddings.)

**Vector store**
- **Quick create a new vector store** → **Amazon S3 Vectors**. Bedrock creates an S3
  vector bucket (e.g. `bedrock-kb-...`) and index. Leave encryption default (SSE-S3).

### 3. Sync the data source
**Console:** open `miracle-knowledge-base` → **Data source** → select `miracle-s3-source`
→ **Sync** → wait for **Ready** (under a minute for one small file).

### 4. Verify retrieval
**Console:** open the KB → **Test Knowledge Base** → toggle **Generate responses OFF** to
see raw **retrieved chunks + scores** (exactly what the Lambda's `Retrieve` returns).

*Sample prompts** (all grounded in `miracle-profile.md`):

| Prompt                                           | Expected source      |
|--------------------------------------------------|----------------------|
| `What products does Miracle Technologies offer?` | Products / FAQ       |
| `What was Miracle's revenue in FY 2025?`         | Revenue table / FAQ  |

### 5. Deploy the Lambda (CLI)
```bash
export KNOWLEDGE_BASE_ID=ABCD1234EF        
export REGION=ap-southeast-1              

./scripts/deploy-lambda.sh
```

### 6. Deploy the API Gateway HTTP API (CLI)
```bash
./scripts/deploy-apigw.sh
```

### 7. Deploy the Frontend (CLI)
```bash
export API_URL=https://XXXX.execute-api.ap-southeast-1.amazonaws.com
./scripts/deploy-frontend.sh
```

### 8. Validation
Open the chatbot. Browse to the S3 static website endpoint (e.g. http://miracle-chatbot-frontend-<acct>.s3-website-ap-southeast-1.amazonaws.com).Ask a grounded question with the default model (Nova Lite):
"What products does Miracle Technologies offer?"

Expect a grounded answer listing MiracleConnect, MiracleVault, MiracleFlow, MiracleInsight, and Professional Services.  
Watch the metrics panel: input tokens, output tokens, total tokens, estimated cost, latency, tokens/sec, retrieved chunk count + top similarity scores.

## Troubleshooting
### Activate the Cohere embedding subscription (fixes a stuck data sync)
If the sync fails with a message like:
```
Knowledge base role ...AmazonBedrockExecutionRoleForKnowledgeBase_xxxxx is not able to
call specified bedrock embedding model .../cohere.embed-english-v3: Model access is
denied due to IAM user or service role is not authorized to perform the required AWS
Marketplace actions (aws-marketplace:ViewSubscriptions, aws-marketplace:Subscribe) ...
```
The IAM permissions may already be correct — the real problem is that the **Marketplace
agreement for the model was never created** (the automatic subscription did not
complete). Confirm and fix it directly:  
**1. Check the agreement status.**
```bash
REGION=ap-southeast-1
aws bedrock get-foundation-model-availability \
  --region "$REGION" --model-id cohere.embed-english-v3
```
You should also see
```
{
    "modelId": "cohere.embed-english-v3",
    "agreementAvailability": {
        "status": "AVAILABLE"
    },
    "authorizationStatus": "AUTHORIZED",
    "entitlementAvailability": "AVAILABLE",
    "regionAvailability": "AVAILABLE"
}
```
Look at `agreementAvailability.status`:
- `AVAILABLE` → agreement exists
- `NOT_AVAILABLE` → no agreement yet, create ones

**2. Create the agreement (starts a usage-based Marketplace subscription).**
```bash
OFFER_TOKEN=$(aws bedrock list-foundation-model-agreement-offers \
  --region "$REGION" --model-id cohere.embed-english-v3 \
  --query 'offers[0].offerToken' --output text)

aws bedrock create-foundation-model-agreement \
  --region "$REGION" --model-id cohere.embed-english-v3 \
  --offer-token "$OFFER_TOKEN"
```
**3. Confirm it's active, then re-sync.**
```bash
aws bedrock get-foundation-model-availability \
  --region "$REGION" --model-id cohere.embed-english-v3 \
  --query 'agreementAvailability.status'
# expect: "AVAILABLE"
```
Then return to the Knowledge Base and click **Sync** again (allow up to ~2 min for the entitlement to propagate)