# Foundation Model Parser를 이용한 RAG 구현

## 개요

Amazon Bedrock Knowledge Bases의 **Foundation Model Parser**는 파운데이션 모델을 이용해 PDF·이미지 등 복합 문서를 파싱합니다. 기본 파서보다 도표·표·이미지 설명이 풍부하고, 파싱 프롬프트를 커스터마이즈할 수 있으며, 비용은 모델 입·출력 토큰 기준으로 산정됩니다.

전체 architecture는 아래와 같습니다. 사용자는 FastAPI + React UI로 접속해서 파일을 업로드하면 Amazon S3에 저장됩니다. 이후 Knowledge Base로 sync 요청을 하면 Foundation Model Parser로 문서가 파싱된 뒤 chunking/embedding을 거쳐 Serverless OpenSearch에 저장됩니다. 이후로 사용자가 Agent 채팅으로 질의하면 MCP를 이용해 Knowledge Base를 조회합니다. Knowledge Base는 Hybrid로 vector/keyword 검색이 가능하며, 문서 추가나 삭제가 용이합니다.

<img width="679" height="317" alt="image" src="https://github.com/user-attachments/assets/e7c55cfc-2059-4627-921a-f0847b4bf177" />


## Foundation Model Parser

Amazon Bedrock Knowledge Bases의 데이터 소스 수집(Ingestion) 단계에서 파싱 전략을 `BEDROCK_FOUNDATION_MODEL`으로 지정하면, Claude 등 지원 모델이 PDF·JPEG·PNG·구조화 문서의 텍스트와 시각 요소를 해석해 RAG 품질을 높입니다.


### Operation Architecture

```mermaid
flowchart TB
  subgraph UI["React SPA + FastAPI (server.py)"]
    SKUI[Skill / MCP / RAG Upload]
    CHAT[Agent Chat SSE]
  end

  subgraph LLM["Amazon Bedrock"]
    BR[Bedrock Runtime]
  end

  subgraph Chat["chat.py"]
    GC[get_chat / ChatBedrock]
    RET[retrieve]
    RAG[get_rag_prompt]
  end

  subgraph Skills["Agent Skills (skill.py)"]
    SRC["skills/*/SKILL.md"]
    BSP[build_skill_prompt]
    GSI[get_skill_instructions]
  end

  subgraph LangGraphStack["LangGraph Agent (langgraph_agent.py)"]
    RLA[run_langgraph_agent]
    SG[StateGraph ReAct]
    CM[call_model]
    TN[ToolNode]
    BT["Built-in: execute_code, bash, read_file, write_file, upload_file_to_s3, get_current_time"]
    MCPC[MultiServerMCPClient]
  end

  subgraph MCPServers["MCP Servers (mcp_config.py)"]
    KB[kb-retrieve]
    AWS[aws_documentation]
    WF[web_fetch]
    TE[text_extraction]
    UC[사용자 설정]
  end

  subgraph Storage["Artifacts / S3"]
    ART[artifacts/]
    S3[(S3)]
  end

  M -->|일상 대화 / 번역 / 이미지| GC
  M -->|RAG| RET
  M -->|Agent / Agent Chat| RLA
  SKUI -->|skill_list| BSP

  RET --> RAG
  RAG --> GC
  GC --> BR

  RLA --> SG
  SG --> CM
  CM --> GC
  SG --> TN
  TN --> BT
  TN --> MCPC
  TN --> GSI
  BSP -->|system_prompt| CM
  GSI --> SRC
  MCPC --> MCPServers
  BT --> ART
  BT --> S3
```

### 파서 옵션 비교

Knowledge Bases에서 사용할 수 있는 파서는 세 가지입니다. **이 프로젝트는 파운데이션 모델 파서를 사용합니다.**

| 구분 | 기본 파서 (Default) | BDA 파서 | 파운데이션 모델 파서 (본 저장소) |
|------|---------------------|----------|----------------------------------|
| 지원 형식 | .txt, .md, .html, .docx, .xlsx, .pdf (텍스트만) | PDF, JPEG, PNG, 오디오, 비디오 | PDF, JPEG, PNG, 구조화 문서 |
| 멀티모달 처리 | 불가 | 가능 (이미지, 도표, 표, 오디오, 비디오) | 가능 (이미지, 도표, 표) |
| 프롬프트 커스터마이징 | 불가 | 불가 | 가능 |
| 비용 구조 | 무료 | 페이지/이미지 수 기준 과금 | 입출력 토큰 수 기준 과금 |
| 파일 크기 합계 제한 | - | - | 최대 100 GB |

> **중요:** 파운데이션 모델 파서를 선택하면 해당 데이터 소스의 모든 PDF에 적용되며, 텍스트만 있는 PDF도 과금 대상이 됩니다. 파싱 전략 타입(`BEDROCK_FOUNDATION_MODEL` ↔ `BEDROCK_DATA_AUTOMATION`)은 데이터 소스 생성 후 변경할 수 없습니다.


### 본 저장소 Knowledge Base 설정

`installer.py`는 Knowledbe Base를 아래와 같이 설정합니다.

- **파싱 전략:** `BEDROCK_FOUNDATION_MODEL`
- **파싱 모델:** `global.anthropic.claude-sonnet-4-6` inference profile
- **청킹:** Hierarchical (1500 / 300, overlap 60) + Titan Embed v2

| 항목 | 값 |
|------|-----|
| 파싱 전략 | `BEDROCK_FOUNDATION_MODEL` |
| 파싱 모델 | `arn:aws:bedrock:{region}:{account-id}:inference-profile/global.anthropic.claude-sonnet-4-6` |
| Chunking | `HIERARCHICAL` — parent 1500 / child 300 tokens, overlap 60 |
| Embedding | `amazon.titan-embed-text-v2:0` (1024 dim) |
| Data source prefix | `docs/{project_name}/` |
| Vector store | OpenSearch Serverless (Customer-managed) |

### Managed Knowledge Base의 벡터 스토어

**고객이 고르는 벡터 DB는 없습니다.** Bedrock가 내부에서 완전 관리하는 스토어를 씁니다.

Amazon Bedrock **Managed Knowledge Base**는 OpenSearch Serverless·Aurora·Pinecone 같은 고객 관리형 벡터 스토어를 두지 않고, Bedrock 서비스가 프로비저닝·스케일·백업하는 **통합 스토리지**에 임베딩·텍스트·메타데이터·원본을 넣습니다. API에도 `storageConfiguration`이 없고, 사용자는 인덱스/엔진에 직접 접근하지 않습니다.

| 구분 | Managed Knowledge Base | Customer-managed (본 저장소) |
|------|------------------------|------------------------------|
| 벡터 스토어 | Bedrock 관리 (비공개) | OpenSearch Serverless 등 **직접 선택** |
| 스케일/튜닝 | 자동 | 고객 책임 |
| 직접 접근 | 불가 | 가능 |
| Create API | `type=MANAGED`, `storageConfiguration` 없음 | `type=VECTOR` + `storageConfiguration` |

본 저장소(`rag-foundation-model`)는 Customer-managed 경로로 **OpenSearch Serverless**를 사용합니다. Managed KB를 쓰는 프로젝트(예: `rag-managed-kb`)에서는 AOSS 컬렉션을 만들지 않습니다. 데이터 소스 S3 URI 예시는 다음과 같습니다.

```text
s3://storage-for-rag-project-262976740991-us-west-2/docs/rag-managed-kb/
```


### API 구성 방법

데이터 소스 생성 시 `vectorIngestionConfiguration.parsingConfiguration`을 아래와 같이 설정합니다.

#### ParsingConfiguration 구조

```json
{
  "parsingStrategy": "BEDROCK_FOUNDATION_MODEL",
  "bedrockFoundationModelConfiguration": {
    "modelArn": "arn:aws:bedrock:us-west-2:<account-id>:inference-profile/global.anthropic.claude-sonnet-4-6"
  }
}
```

- `parsingStrategy`: `BEDROCK_FOUNDATION_MODEL`
- `modelArn`: 파싱에 사용할 파운데이션 모델(또는 inference profile) ARN
- 선택적으로 `parsingModality: MULTIMODAL`, `parsingPrompt`를 추가할 수 있음
- 파운데이션 모델 파서가 실패하면 기본 파서로 폴백(fallback)

#### `installer.py` 핵심 코드

```python
parsing_model_arn = (
    f"arn:aws:bedrock:{region}:{account_id}:inference-profile/global.anthropic.claude-sonnet-4-6"
)

vectorIngestionConfiguration={
    "chunkingConfiguration": {
        "chunkingStrategy": "HIERARCHICAL",
        "hierarchicalChunkingConfiguration": {
            "levelConfigurations": [
                {"maxTokens": 1500},
                {"maxTokens": 300},
            ],
            "overlapTokens": 60,
        },
    },
    "parsingConfiguration": {
        "parsingStrategy": "BEDROCK_FOUNDATION_MODEL",
        "bedrockFoundationModelConfiguration": {
            "modelArn": parsing_model_arn,
        },
    },
}
```


### IAM 권한 구성

Foundation Model Parser는 Knowledge Base 역할에 Bedrock 모델 호출 권한이 필요합니다. `installer.py`의 `create_knowledge_base_role()`이 아래를 포함합니다.

```json
{
  "Effect": "Allow",
  "Action": [
    "bedrock:InvokeModel",
    "bedrock:InvokeModelWithResponseStream",
    "bedrock:GetInferenceProfile",
    "bedrock:GetFoundationModel"
  ],
  "Resource": [
    "arn:aws:bedrock:<region>:<account-id>:inference-profile/*",
    "arn:aws:bedrock:<region>:*:inference-profile/*",
    "arn:aws:bedrock:*::foundation-model/*"
  ]
}
```

추가로 S3(`s3:*`) 및 OpenSearch Serverless(`aoss:APIAccessAll`) 권한이 필요합니다.


### 주요 활용 사례

- **복합 PDF RAG:** 도표·차트·표가 포함된 기술 문서의 시맨틱 검색
- **프롬프트 커스텀 파싱:** 도메인별 추출 지침이 필요한 계약서·보고서 처리
- **Agent + MCP retrieve:** LangGraph 에이전트가 Knowledge Base를 도구로 조회
- **사용자별 문서 스코프:** metadata sidecar(`owner` STRING_LIST) + `listContains` 필터


## 프로젝트 구조

본 프로젝트는 크게 **AWS 인프라 자동화 스크립트**(루트 레벨)와 **FastAPI + React 기반 RAG Agent 애플리케이션**(`application/`)으로 구성되어 있습니다.

```
rag-foundation-model/
├── README.md                  # 프로젝트 개요 및 Foundation Model Parser/RAG 가이드 (본 문서)
├── requirements.txt           # Python 패키지 의존성 정의
├── run_local.sh               # 프론트 빌드 + uvicorn :8501
├── Dockerfile                 # FastAPI + React 컨테이너
│
├── installer.py               # AWS 인프라 일괄 배포 스크립트 (boto3)
├── installer.md               # installer.py 상세 문서 (생성 리소스/배포 순서)
├── uninstaller.py             # installer.py가 생성한 리소스 일괄 삭제 스크립트
│
└── application/               # FastAPI + React 기반 Agent / RAG 애플리케이션
    ├── server.py              # FastAPI 진입점 + SPA 서빙
    ├── api/                   # REST/SSE 라우트
    ├── web/                   # React Vite SPA
    ├── services/              # rag_service 등
    ├── chat.py                # Bedrock 호출, RAG/이미지 분석 등 채팅 로직 핵심
    ├── info.py                # 사용 가능한 Bedrock 모델 카탈로그 정의
    ├── langgraph_agent.py     # LangGraph 기반 ReAct 에이전트 그래프 정의
    ├── mcp_config.py          # MCP 서버 프로파일 로더 (KB, AWS Docs, Tavily 등)
    ├── mcp_retrieve.py        # Bedrock Knowledge Base retrieve API 래퍼
    ├── mcp_server_retrieve.py # FastMCP 기반 KB retrieve MCP 서버 진입점
    ├── utils.py               # 공통 유틸리티 (설정 로드, 시크릿 조회 등)
    └── config.json            # 런타임 설정 (region, KB ID, S3 버킷, ARN 등)
```

### 루트 레벨 구성요소

| 파일 | 역할 |
|------|------|
| `installer.py` | S3, IAM, Secrets Manager, OpenSearch Serverless, VPC, ALB, CloudFront, EC2, Bedrock Knowledge Base를 순서대로 생성합니다. **Foundation Model Parser**가 적용된 Knowledge Base를 자동으로 구성하고, 결과를 `application/config.json`에 기록합니다. 자세한 내용은 `installer.md` 참조. |
| `uninstaller.py` | `installer.py`가 만든 모든 AWS 리소스를 의존성 역순으로 안전하게 삭제합니다. |
| `requirements.txt` | `fastapi`, `uvicorn`, `boto3`, `langchain_aws`, `langgraph`, `mcp`, `langchain-mcp-adapters` 등 애플리케이션 실행에 필요한 Python 패키지를 정의합니다. |
| `run_local.sh` | React 프론트 빌드 후 `uvicorn application.server:app`를 포트 8501에서 기동합니다. |

### `application/` 디렉터리 구성요소

| 파일 | 역할 |
|------|------|
| `server.py` | FastAPI 진입점. `/api/*` 라우터와 React `web/dist` SPA를 동일 프로세스에서 서빙합니다. |
| `web/` | Vite + React UI (Agent 채팅, Skill/MCP 선택, RAG 업로드, 로컬 User ID 세션). |
| `api/` | 세션·설정·태스크·채팅 SSE·파일/RAG 업로드 라우트. |
| `chat.py` | 핵심 비즈니스 로직. `run_agent()`로 FastAPI에서 LangGraph 에이전트를 동기 실행합니다. |
| `info.py` | Nova Premier/Pro/Lite/Micro, Claude 등 사용 가능한 Bedrock 모델과 리전별 모델 ID를 카탈로그 형태로 정의합니다. |
| `langgraph_agent.py` | LangGraph `StateGraph` 기반 ReAct 에이전트를 정의합니다. MCP 툴을 바인딩한 LLM 노드와 `ToolNode`를 연결해 도구 호출 루프를 실행합니다. |
| `mcp_config.py` | 선택된 MCP 서버 종류(`RAG`, `aws_documentation`, `websearch`, 사용자 설정 등)에 따라 `MultiServerMCPClient`가 사용할 설정을 동적으로 빌드합니다. |
| `mcp_retrieve.py` | `bedrock-agent-runtime.retrieve`로 Hybrid 검색 + `owner` metadata 필터(`listContains`)를 적용합니다. MCP env의 `RAG_USER_ID`로 사용자 스코프를 강제합니다. |
| `mcp_server_retrieve.py` | `FastMCP`로 노출되는 MCP 서버. `retrieve` 툴 하나를 제공하며 내부적으로 `mcp_retrieve.retrieve`를 호출하여, 에이전트가 RAG 검색을 도구로 사용할 수 있도록 합니다. |
| `utils.py` | `config.json` 로드, S3 업로드, KB sync, 사용자 세션 디렉터리 등 공통 헬퍼. |
| `config.json` | `installer.py` 실행 결과로 생성/갱신되며 `region`, `projectName`, `accountId`, `knowledge_base_id`, `collectionArn`, `s3_bucket`, `sharing_url`(CloudFront 도메인) 등 런타임에서 참조하는 핵심 식별자를 보관합니다. |

### 실행 흐름 요약

1. **인프라 프로비저닝** — `python installer.py` 실행 시 Foundation Model Parser가 적용된 Knowledge Base와 EC2/ALB/CloudFront 스택이 생성되고 `application/config.json`이 자동으로 채워집니다.
2. **콘텐츠 적재** — `python add_content.py` 로 로컬 파일을 S3에 업로드하고 Foundation Model Parser 기반 인제스션 잡을 트리거합니다.
3. **애플리케이션 실행** — `uvicorn application.server:app --port 8501` (또는 `./run_local.sh`)로 FastAPI + React UI를 기동하며, CloudFront 도메인을 통해 외부에서 접속합니다.
4. **질의 처리** — React UI에서 Agent 채팅을 보내면 `/api/tasks/{id}/chat` SSE → `chat.run_agent` → `langgraph_agent`로 Skill/MCP(RAG 포함) 도구를 호출합니다.


### Multimodal Parser 적용시 비용

본 저장소는 Self-Managed Knowledge Base에 **Foundation Model Parser**(`BEDROCK_FOUNDATION_MODEL`, `global.anthropic.claude-sonnet-4-6`)를 사용합니다. AWS 문서에서 말하는 multimodal parser는 기본 파서가 아니라, 도표·표·이미지를 해석하는 **Foundation Model Parser**와 **Bedrock Data Automation(BDA) Parser**를 가리킵니다. 과금 단위가 서로 다르므로 예측 전에 파서 종류를 구분해야 합니다.

> **Managed Knowledge Base와의 차이:** Amazon Bedrock Managed Knowledge Base의 managed parser는 요금표상 multimodal document parsing이 **$0**입니다. 본 저장소처럼 직접 데이터 소스와 파서 모델을 지정하는 Self-Managed Knowledge Base에는 이 면제가 적용되지 않습니다. 또한 Managed KB는 벡터 스토어를 Bedrock가 완전 관리하므로 OpenSearch Serverless 같은 고객 관리형 스토어 비용이 발생하지 않습니다(대신 Managed KB 스토리지·Retrieve 요금이 적용됩니다). 벡터 스토어 비교는 [Managed Knowledge Base의 벡터 스토어](#managed-knowledge-base의-벡터-스토어)를 참고하세요.

#### 파서별 과금 단위 (공식 문서)

| 파서 | 과금 단위 | 본 저장소 | 근거 |
|------|-----------|-----------|------|
| Default parser | 파서 사용 요금 **없음** (텍스트만 추출) | 미사용 | [Parsing options](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-advanced-parsing.html) |
| Foundation Model Parser | 선택한 모델의 **input + output 토큰** | **사용 중** (Claude Sonnet 4.6) | 동일 문서 + [Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/) |
| BDA Parser (KB 연동) | **페이지 수**(문서) 또는 **이미지 수**. KB 연동은 Standard Output | 미사용 | 동일 문서 + Pricing Example 3 |

공식 산정 공식 (FM parser):

```text
parser_cost =
  (input_tokens  / 1,000,000 × 모델 input 단가)
+ (output_tokens / 1,000,000 × 모델 output 단가)
```

- **Input 토큰:** 파싱 프롬프트 + 페이지 텍스트 + (멀티모달 시) 이미지 visual token
- **Output 토큰:** 모델이 추출·서술한 텍스트 (표 마크다운, 도표 설명 등). 문서가 복잡하고 `parsingPrompt`가 길수록 증가
- 단가는 파서에 지정한 **inference profile / 모델**의 On-Demand 요금을 따릅니다. 본 저장소는 Global profile이므로 Global 토큰 단가를 사용합니다.

#### 반드시 반영해야 하는 과금 규칙

AWS 문서([Parsing options](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-advanced-parsing.html), [Customize ingestion](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-customize-ingestion.html)) 기준:

1. **텍스트만 있는 PDF도 과금됩니다.** FM/BDA 파서를 선택하면 해당 데이터 소스의 **모든 PDF**에 적용되며, 기본 파서로 폴백되어 무료 처리되지 않습니다.
2. **재동기화(re-ingest)마다 다시 과금됩니다.** 파서·청킹·임베딩 설정을 바꾸거나 문서를 다시 sync하면 파싱 토큰이 재발생합니다.
3. **파서 전략 타입은 데이터 소스 생성 후 변경할 수 없습니다.** (`BEDROCK_FOUNDATION_MODEL` ↔ `BEDROCK_DATA_AUTOMATION`) 비용 최적화를 위해 BDA로 바꾸려면 새 데이터 소스가 필요합니다.
4. **FM 파서 총 파일 크기 한도는 100 GB**입니다. 개별 소스 파일은 일반적으로 50 MB, JPEG/PNG는 3.75 MB입니다. ([Data source limits](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-ds.html))
5. **FM 파서는 이미지·구조화 문서(PDF/JPEG/PNG)만** 처리합니다. 오디오·비디오는 BDA가 필요합니다. ([Multimodal approach](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-multimodal-choose-approach.html))
6. **`parsingModality: MULTIMODAL`** 을 켜면 도표·이미지 파일을 supplemental S3에 저장하고 검색 시 반환할 수 있습니다. 이 설정은 Knowledge Base 생성 시 supplemental S3 URI가 필요하며, **생성 후에는 추가할 수 없습니다.** 이미지 입력이 input 토큰을 늘립니다.
7. 지원 파서 모델은 Claude / Nova / Llama 4 **vision** 계열입니다. ([Supported models for parsing](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-supported.html#knowledge-base-supported-parsing))

#### 본 저장소 파서 모델 단가 (예측용)

`installer.py` 기본값: `inference-profile/global.anthropic.claude-sonnet-4-6`

| 항목 | 값 (On-Demand, Global, 2026-08 기준) | 출처 |
|------|--------------------------------------|------|
| 파싱 모델 | Claude Sonnet 4.6 Global | 본 저장소 `parsing_model_arn` |
| Input | **$3.00 / 1M tokens** | [AWS Marketplace: Claude Sonnet 4.6 (Bedrock)](https://aws.amazon.com/marketplace/pp/prodview-o6w4hyizv7g64), [Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/) |
| Output | **$15.00 / 1M tokens** | 동일 |
| (대안) Haiku 4.5 Input / Output | $1.00 / $5.00 per 1M | `installer.py` 주석 대안 모델. [Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)에서 리전·profile 확인 |

리전 전용(CRIS) 엔드포인트는 Global 대비 가산이 있을 수 있습니다. 예측 전에 [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)에서 해당 모델·리전 단가를 재확인하세요.

#### AWS 공개 토큰 가정으로 1,000페이지 예측

[Bedrock Pricing — Data Automation Example 3](https://aws.amazon.com/bedrock/pricing/)은 Knowledge Bases 파서 비용 구조를 이렇게 구분합니다.

- BDA: 페이지 단가. KB 연동 Standard Output **$0.010 / page** → 1,000페이지 = **$10**
- FM parser: input/output 토큰. 표 30%·도표 30%인 문서의 전형적인 소비로 **2,900 input + 750 output 토큰**을 제시

동일 예시의 비교 맥락(페이지 단가 vs 토큰 단가)과 물리적으로 타당한 규모를 고려하면, 위 2,900 / 750은 **페이지당** 계획값으로 쓰는 것이 맞습니다. AWS도 “콘텐츠 유형에 따라 달라지므로 자체 데이터로 검증하라”고 명시합니다.

**1,000페이지, AWS 전형 토큰, Claude Sonnet 4.6 Global**

| 항목 | 계산 | 예상 비용 |
|------|------|-----------|
| Parser input | 1,000 × 2,900 = 2.9M tokens × $3.00 | **$8.70** |
| Parser output | 1,000 × 750 = 0.75M tokens × $15.00 | **$11.25** |
| **FM parser 합계** | | **$19.95** |
| 동일 문서를 BDA Standard Output으로 파싱할 경우 | 1,000 × $0.010 | **$10.00** |
| (참고) 동일 토큰을 Haiku 4.5로 파싱 | 2.9M × $1.00 + 0.75M × $5.00 | **$6.65** |

페이지당 대략:

```text
Sonnet 4.6 ≈ (2,900 / 1e6 × $3) + (750 / 1e6 × $15) ≈ $0.0087 + $0.01125 ≈ $0.020 / page
Haiku 4.5  ≈ (2,900 / 1e6 × $1) + (750 / 1e6 × $5)  ≈ $0.0029 + $0.00375 ≈ $0.0067 / page
BDA KB     ≈ $0.010 / page   (페이지 수·이미지만으로 예측 가능, 토큰 변동 없음)
```

스캔본·고해상도 도표·긴 `parsingPrompt`가 있으면 input(시각 토큰)과 output(서술 길이)이 모두 늘어 **페이지당 $0.02를 크게 초과**할 수 있습니다. Claude 이미지 입력은 대략 `⌈width/28⌉ × ⌈height/28⌉` visual token으로 잡히며, 이 값이 파서 input에 포함됩니다. ([Anthropic Vision](https://platform.claude.com/docs/en/build-with-claude/vision), [Count tokens](https://docs.aws.amazon.com/bedrock/latest/userguide/count-tokens.html))

#### 파서 외에 같이 발생하는 인제스션 비용

FM parser 요금만으로 Knowledge Base 전체 비용이 끝나지 않습니다.

| 구성요소 | 과금 | 본 저장소 |
|----------|------|-----------|
| Embedding (인제스션 + 질의) | Titan Text Embeddings V2 **$0.02 / 1M input tokens** (output 없음) | `amazon.titan-embed-text-v2:0` 1024 dim. 파서 대비 보통 작음 |
| OpenSearch Serverless | Indexing/Search OCU-hour + 스토리지. 상시 가동 시 월 비용의 대부분 | 본 저장소 벡터 스토어. 파서와 무관한 **고정/가동 비용** |
| S3 | 원본 문서 + (MULTIMODAL 시) 추출된 도표/이미지 객체 | `docs/{project}/` |
| 질의 경로 | Retrieve는 KB/OpenSearch 비용. 답변 생성은 채팅 모델 토큰 | Agent Chat / `RetrieveAndGenerate` 는 파서 요금과 별도 |

임베딩은 Hierarchical chunk(parent 1500 / child 300, overlap 60)로 잘린 **텍스트 토큰**에만 부과됩니다. 파서가 도표를 길게 서술할수록 청크 수와 임베딩 토큰도 함께 늘어납니다.

#### 예측 절차 (권장)

1. 대표 문서(텍스트 PDF, 표 중심, 스캔/도표 중심)를 소수만 업로드하고 sync합니다.
2. CloudWatch / Cost Explorer에서 파서 모델(`claude-sonnet-4-6`)의 **input/output 토큰**을 확인합니다. Inference profile을 쓰면 파싱 호출을 추적하기 쉽습니다. ([Inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-supported.html))
3. `페이지당 평균 input/output` 을 구한 뒤 전체 페이지 수에 곱합니다.
4. 텍스트 전용 문서는 **별도 데이터 소스 + Default parser**(파서 $0)로 분리하면, 시각 정보가 없는 PDF에 FM 토큰이 나가지 않습니다. AWS도 파서를 데이터 소스 단위로 고른다고 명시합니다.

자체 실측값이 없을 때의 보수적 범위 (Sonnet 4.6, 페이지당):

| 문서 성격 | Input 가정 | Output 가정 | 페이지당 파서 비용 |
|-----------|------------|-------------|-------------------|
| 텍스트 위주 PDF | 1,500 | 400 | ≈ $0.011 |
| AWS 전형 (표 30% · 도표 30%) | 2,900 | 750 | ≈ $0.020 |
| 스캔·이미지 다수 | 5,000+ | 1,200+ | ≈ $0.033 이상 |

예: 월 5,000페이지를 AWS 전형 가정으로 인제스션하면 파서만 **약 $100** (`5,000 × $0.020`). 같은 양을 매월 재인제스션하면 파서 비용이 반복됩니다.

#### 비용 제어

- 시각 정보가 필요한 문서만 FM 파서 prefix에 두고, 나머지는 Default parser 데이터 소스로 분리합니다.
- 품질이 충분하면 `installer.py`의 Haiku 4.5 대안 모델로 바꾸면 동일 토큰 기준 약 1/3 수준입니다. (`modelArn`은 같은 전략 안에서 갱신 가능)
- 페이지 단가가 예측 가능해야 하면 BDA(KB Standard Output **$0.010/page**)를 검토합니다. 다만 전략 타입은 새 데이터 소스로만 전환됩니다.
- `parsingPrompt`를 짧게 유지하고, 불필요한 전체 재sync를 피웁니다.


## Metadata Filtering (OpenSearch + Foundation Model Parser)

Amazon Bedrock Knowledge Bases는 원본 문서와 함께 `파일명.확장자.metadata.json` sidecar를 S3에 올리면 문서별 커스텀 메타데이터를 인덱싱합니다.
조회 시 `Retrieve`의 `vectorSearchConfiguration.filter`로 사전 필터링한 뒤 유사도/하이브리드 검색을 수행합니다.

- 문서: [Include metadata](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-metadata.html)
- 검색 옵션: [Configure queries](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-config.html) (`overrideSearchType`, metadata filters)
- 파서: [Parsing options / Foundation models](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-advanced-parsing.html) — Foundation Model Parser는 인제스션 시 복합 PDF/이미지를 텍스트로 파싱하며, metadata sidecar 인덱싱과는 독립입니다.

이 프로젝트(OpenSearch Serverless)는 UI/API RAG 업로드 시 `application/services/rag_service.py`가
`docs/{projectName}/{user_id}/{file}.metadata.json` sidecar를 함께 올립니다.

### OpenSearch에서 허용되는 타입

OpenSearch Serverless는 `STRING` / `NUMBER` / `BOOLEAN` / **`STRING_LIST`** 를 지원합니다.

| 속성 | 타입 | 예시 | 용도 |
|------|------|------|------|
| `owner` | `STRING_LIST` | `["user01"]` | 업로더 `user_id` (listContains 필터) |
| `team` | `STRING` | `"mycompany"` | 팀/조직 스코프 |
| `created_time` | `NUMBER` | `1786366000` | Unix epoch(초). 범위 필터용 |
| `is_confidential` | `BOOLEAN` | `false` | 기밀 여부 |

> Neptune GraphRAG는 list 메타데이터를 거부하므로 `STRING` + `equals`를 씁니다.  
> 본 저장소(OpenSearch)는 `STRING_LIST` + `listContains`를 사용합니다.

메타데이터 파일 예시:

```json
{
  "metadataAttributes": {
    "owner": {
      "value": { "type": "STRING_LIST", "stringListValue": ["user01"] },
      "includeForEmbedding": false
    },
    "team": {
      "value": { "type": "STRING", "stringValue": "mycompany" },
      "includeForEmbedding": false
    },
    "created_time": {
      "value": { "type": "NUMBER", "numberValue": 1786366000 },
      "includeForEmbedding": false
    },
    "is_confidential": {
      "value": { "type": "BOOLEAN", "booleanValue": false },
      "includeForEmbedding": false
    }
  }
}
```

### 검색 설정

`mcp_retrieve.retrieve()` / `chat.retrieve()` 기본값:

```python
retrievalConfiguration={
    "vectorSearchConfiguration": {
        "numberOfResults": 5,
        "overrideSearchType": "HYBRID",  # OpenSearch: vector + keyword
        "filter": {
            "listContains": {"key": "owner", "value": "<user_id>"}
        },
    }
}
```

- **HYBRID**: OpenSearch Serverless에서 벡터 + 원문 키워드 검색 (Foundation Model Parser로 추출된 텍스트 청크에도 적용).
- **owner 필터**: `langgraph_agent.create_agent()`가 RAG MCP(`kb-retrieve`)에 `RAG_USER_ID`를 주입하고, retrieve는 해당 사용자 문서만 반환합니다.
- **페이지 번호**: OpenSearch + PDF에서 KB가 `x-amz-bedrock-kb-document-page-number`를 부여하면 참조에 1-based page로 표시합니다.




## 설치 및 실행

여기서는 [installer.py](./installer.py) 하나로 RAG 시스템 구동에 필요한 AWS 인프라(S3, OpenSearch Serverless, Bedrock Knowledge Base, VPC, ALB, CloudFront, EC2)를 일괄 배포하고, 애플리케이션은 FastAPI(`uvicorn application.server:app`, 포트 8501)로 기동하도록 설계되어 있습니다.

### 사전 준비 (Prerequisites)

| 항목 | 요구사항 |
|------|----------|
| AWS 계정 | 관리자 권한 또는 인프라 생성 권한 (IAM, S3, EC2, VPC, ALB, CloudFront, OpenSearch Serverless, Bedrock, Secrets Manager) |
| AWS 리전 | `us-west-2` (기본값, Claude / Titan Embed / Nova 모델 사용 가능 리전) |
| Bedrock 모델 액세스 | AWS 콘솔 → Bedrock → **Model access** 에서 사용할 모델(Nova, Claude, Titan Embed v2 등) 활성화 필요 |
| Python | 3.10 이상 |
| AWS CLI | 자격증명 설정 완료 (`aws configure` 또는 SSO) |

### 1단계: 저장소 클론 및 의존성 설치

```bash
git clone https://github.com/kyopark2014/rag-foundation-model && cd rag-foundation-model

pip install -r requirements.txt
```

### 2단계: AWS 자격증명 설정

`installer.py`, `uninstaller.py`, `add_content.py` 모두 boto3 기본 자격증명 체인을 사용합니다. 다음 중 하나를 구성하세요.

```bash
aws configure                      # Access Key 방식
```

기본 리전 및 프로젝트명은 `installer.py` 상단에서 수정할 수 있습니다.

```python
project_name = "rag-automation"   # 최소 3자
region = "us-west-2"
```

### 3단계: AWS 인프라 배포

루트 디렉터리에서 `installer.py`를 실행하면 약 15~25분에 걸쳐 모든 리소스가 생성됩니다.

```bash
python installer.py
```

배포가 완료되면 콘솔에 다음 정보가 출력되고 `application/config.json`이 자동으로 채워집니다.

```
================================================================
Infrastructure Deployment Completed Successfully!
================================================================
  S3 Bucket:           storage-for-rag-project-<account_id>-us-west-2
  Knowledge Base ID:   XXXXXXXXXX
  OpenSearch Endpoint: https://xxxxxxxx.us-west-2.aoss.amazonaws.com
  ALB DNS:             http://alb-for-rag-automation-xxxx.us-west-2.elb.amazonaws.com/
  CloudFront URL:      https://xxxxxxxxx.cloudfront.net
================================================================
```

> CloudFront 배포는 완전히 활성화되기까지 15~20분이 추가로 소요될 수 있습니다. 자세한 옵션(`--run-setup`, `--verify-deployment`)과 생성 리소스 명세는 [`installer.md`](installer.md) 참조.


### 4단계: 문서 적재 및 Knowledge Base 동기화

배포가 끝나면 UI에서 파일을 업로드하면 문서와 함께 `.metadata.json` sidecar가 올라가고 Knowledge Base sync가 수행됩니다. 진행 상황은 AWS 콘솔 → **Bedrock → Knowledge Bases → 데이터 소스 → Sync history** 에서 확인할 수 있습니다.

### 로컬에서 애플리케이션 실행

로컬에서 아래처럼 UI를 띄워 테스트할 수 있습니다.

```bash
# 프론트 빌드 후 uvicorn (포트 8501)
./run_local.sh
```

또는 수동으로:

```bash
cd application/web && npm install && npm run build && cd ../..
uvicorn application.server:app --host 0.0.0.0 --port 8501
```

개발 시 HMR:

```bash
uvicorn application.server:app --host 0.0.0.0 --port 8501
cd application/web && npm run dev   # http://localhost:5173  (/api → :8501 프록시)
```

브라우저에서 `http://localhost:8501` 로 접속한 뒤 User ID로 로컬 세션을 시작합니다. Knowledge Base / S3 / Bedrock 호출은 모두 `config.json`에 기록된 리전·KB ID·역할을 통해 이루어집니다.

### 리소스 정리 (Uninstall)

테스트가 끝났다면 `uninstaller.py`로 `installer.py`가 만든 모든 리소스를 안전하게 삭제합니다.

```bash
python uninstaller.py            # 확인 프롬프트 표시
python uninstaller.py --yes      # 프롬프트 없이 즉시 삭제
```

CloudFront 비활성화에 시간이 걸려 일부 리소스가 남을 수 있으며, 이 경우 안내 메시지에 따라 잠시 후 다시 실행하면 됩니다.

### 문제 해결 (Troubleshooting)

| 증상 | 확인 사항 |
|------|----------|
| `AccessDeniedException` (Bedrock 호출) | Bedrock **Model access**에서 사용 모델(Claude Sonnet 4.6, Titan Embed v2 등)을 활성화했는지, IAM 역할에 `bedrock:InvokeModel` / `bedrock:GetInferenceProfile` 권한이 있는지 확인 |
| `ResourceNotFoundException` (Knowledge Base) | `application/config.json`의 `knowledge_base_id`가 실제 KB와 일치하는지 확인 (mismatch 시 `mcp_retrieve.py`가 프로젝트명 기준으로 자동 복구 시도) |
| CloudFront 도메인 502/503 | 배포 직후 15~20분 활성화 대기, EC2 인스턴스 상태 및 ALB 타겟 그룹 헬스 확인 (포트 8501) |
| `add_content.py` 실행 시 config 로드 실패 | `python installer.py`로 인프라 배포가 정상 완료되어 `application/config.json`이 생성되었는지 확인 |
| Foundation Model Parser 인제스션 실패 | 파싱 모델 액세스·inference profile ARN이 올바른지, 파일이 FM 파서 지원 형식인지, 비밀번호로 보호된 PDF가 아닌지 확인 |





## 실행 결과

채팅창의 '+' 버튼을 눌러서 [Upload to RAG]를 선택후 파일을 업로드 합니다. 업로드후 Amazon S3를 보면 아래와 같이 업로드한 "error_code.pdf"에 더해 "error_code.pdf.metadata.json"가 업로드 됩니다. sidecar 스키마·필터 연산자는 [Metadata Filtering](#metadata-filtering-s3-vectors--bedrock-knowledge-bases)을 참고하세요.

<img width="421" height="189" alt="image" src="https://github.com/user-attachments/assets/7cbf851e-699f-4167-8b7b-e6447cc0d09c" />

이때, "error_code.pdf.metadata.json"에는 아래와 같이 문서의 owner, team과 함께 생성시간 정보가 함께 기입됩니다.

```json
{
  "metadataAttributes": {
    "owner": {
      "value": {
        "type": "STRING_LIST",
        "stringListValue": [
          "user01"
        ]
      },
      "includeForEmbedding": false
    },
    "team": {
      "value": {
        "type": "STRING",
        "stringValue": "mycompany"
      },
      "includeForEmbedding": false
    },
    "created_time": {
      "value": {
        "type": "NUMBER",
        "numberValue": 1786452602
      },
      "includeForEmbedding": false
    },
    "is_confidential": {
      "value": {
        "type": "BOOLEAN",
        "booleanValue": false
      },
      "includeForEmbedding": false
    }
  }
}
```

이후 "보일러 에러 코드"라고 입력하면 아래와 같은 결과를 얻을 수 있습니다. 이때 Knowledge Base를 조회하는 retrieve tool이 이용되었습니다.

<img width="924" height="653" alt="image" src="https://github.com/user-attachments/assets/15194566-1cb0-4b2e-af73-66131437a4e1" />




## 참고 문서 링크

| 문서 | URL |
|------|-----|
| Parsing options for your data source | https://docs.aws.amazon.com/bedrock/latest/userguide/kb-advanced-parsing.html |
| Customize ingestion for your data source | https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-customize-ingestion.html |
| ParsingConfiguration API Reference | https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent_ParsingConfiguration.html |
| BedrockFoundationModelConfiguration API | https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent_BedrockFoundationModelConfiguration.html |
| Supported models and Regions for parsing | https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-supported.html |
| Create a knowledge base | https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-create.html |
| Choosing your multimodal processing approach | https://docs.aws.amazon.com/bedrock/latest/userguide/kb-multimodal-choose-approach.html |
| Knowledge base data source formats and limits | https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-ds.html |
| Amazon Bedrock Pricing (FM 토큰 / BDA 페이지 단가) | https://aws.amazon.com/bedrock/pricing/ |
| Claude Sonnet 4.6 (Bedrock Edition) Marketplace 단가 | https://aws.amazon.com/marketplace/pp/prodview-o6w4hyizv7g64 |

### Context Window Management

긴 대화·거대 도구 결과(문서 fetch 등)를 처리하기 위하여 [runtime_agent/langgraph/langgraph_agent.py](./application/langgraph_agent.py)는 **두 계층**으로 컨텍스트를 관리합니다. 도구 출력 크기를 제한하고, 토큰이 임계치 이상이면 Codex처럼 compaction을 수행합니다. checkpointer·UI의 전체 대화는 유지하고, **모델에 넣는 입력만** 줄입니다.

```text
call_model 파이프라인
  sanitize (Bedrock용)
    → Tool Result Cap          # Codex: ~10k tok, head+tail
    → thinking sanitize
    → Codex Compaction         # 토큰 90% 임계치 + handoff 요약
    → system + messages → LLM
```

| 계층 | 역할 | 기준 |
|------|------|------|
| **Tool Result Cap** | 개별 도구 출력 크기 억제 | **~10k tokens**, head+tail middle truncate, **LLM 요약 없음** |
| **Conversation Compaction** | 대화가 길어질 때 오래된 구간을 handoff 요약으로 접기 | tokens (window의 90%), Codex local 스타일 |

#### Tool Result Cap (Codex local)

Compaction만으로는 **한 턴 안의 거대 `ToolMessage`**(예: `web_fetch`의 `get_raw_text`, MCP 조회 JSON)를 막지 못합니다. OpenAI Codex와 같이 **토큰 예산 + 가운데 truncate(head+tail)** 로 자릅니다. **LLM으로 도구 결과를 요약하지 않습니다.**

참고: [Codex truncate.rs](https://github.com/openai/codex/blob/main/codex-rs/utils/string/src/truncate.rs), 기본 `tool_output_token_limit` ≈ 10,000 tokens.

**기본값**

| 항목 | 상수 | 값 |
|------|------|-----|
| 도구 결과 1개 | `TOOL_RESULT_MAX_TOKENS` | **10,000** tokens |
| 토큰 추정 | `approx_tokens_from_text` | UTF-8 bytes / 4 |
| 자르기 | `truncate_middle_with_token_budget` | head 50% + tail 50%, 가운데 삭제 |
| 턴 합산 budget | (없음) | Codex와 같이 **결과마다 독립** cap |

**초과 시 형태**

```text
Warning: truncated tool output (original token count: N)
<head>…M tokens truncated…<tail>
```

마커/`Warning` 헤더는 retained text 예산 바깥에 붙습니다(Codex와 동일).

**삽입 위치**

1. **`_action_node`** — `ToolNode.ainvoke` 직후, state/checkpointer에 넣기 **전** (`_cap_tool_node_result`)
2. **`call_model`** — Bedrock용 메시지 정규화 후 `cap_tool_messages` 재적용 (옛 체크포인트 방어)

UI/SSE의 `truncate_for_stream`(약 8k)과 **별개**입니다. `tool_call_id`는 유지됩니다.

```python
# runtime_agent/langgraph/langgraph_agent.py
TOOL_RESULT_MAX_TOKENS = 10_000

def truncate_middle_with_token_budget(content, *, max_tokens=10_000) -> str: ...
def cap_tool_messages(messages, *, per_result_max_tokens=10_000) -> list: ...
def _cap_tool_node_result(result) -> dict: ...
```

단위 테스트: [runtime_agent/langgraph/test_tool_result_cap.py](./application/test_tool_result_cap.py)  
(head+tail 보존, 결과별 독립 cap, 요약 헬퍼 부재, 뒤 턴 본문 보존)

#### Conversation Compaction (Codex local)

OpenAI Codex **로컬** compaction을 LangGraph/`call_model`에 맞게 이식했습니다. 대화가 모델 context window의 **약 90%**에 이르면 오래된 구간을 handoff 요약으로 접고, 최근 사용자 발화와 **현재 턴**만 자세히 남깁니다.

참고 모델: [Codex Book — Compaction](https://xjli1972.github.io/the-codex-book-public/ch08-compaction.html), [codex compact.rs](https://github.com/openai/codex/blob/main/codex-rs/core/src/compact.rs)

**기본값**

| 항목 | 상수 | 값 |
|------|------|-----|
| 트리거 | `COMPACTION_TRIGGER_FRACTION` | context window의 **90%** |
| Hard cap | `COMPACTION_HARD_FRACTION` | **95%** (초과 시 retain user 예산 축소) |
| 최근 user 유지 | `COMPACTION_RETAIN_USER_TOKENS` | **20,000** tokens (newest-first) |
| 토큰 추정 | `approx_tokens_from_text` | UTF-8 bytes / 4 (Codex `APPROX_BYTES_PER_TOKEN`) |
| 요약 목표 | `COMPACTION_SUMMARY_TARGET_CHARS` | **8,000** chars |
| 기본 window | `COMPACTION_DEFAULT_CONTEXT_WINDOW` | **200,000** |

`get_model_context_window(model_id, model_type)`가 모델별로 window를 고릅니다. 예: Claude 1M급 ID → 1,000,000, OpenAI/GPT → 272,000, Nova/Ergo → 300,000, 그 외 → 200,000.

**State 필드** (모델 입력용 메타; UI 메시지 삭제 아님)

| 필드 | 의미 |
|------|------|
| `conversation_summary` | 지금까지 접힌 구간의 handoff 요약 텍스트 |
| `conversation_summary_through` | `messages`에서 이미 요약에 포함된 선두 인덱스 (증분 요약용) |

**모델 입력 레이아웃 (compaction 후)**

1. `[conversation summary]` — Codex식 checkpoint (Progress/Decisions, Constraints, Next steps, Critical data)
2. 최근 **HumanMessage**들 — ≤20k tokens, newest-first. 오래된 assistant/tool 본문은 verbatim으로 두지 않고 요약에 흡수
3. **마지막 HumanMessage → 끝까지** (`current_turn_tail`) — 해당 턴의 `AIMessage` / `ToolMessage` 쌍을 **그대로** 유지

3번은 Codex 원본(최근 user만 유지)과 다른 **필수 적응**입니다. Bedrock/LangGraph는 미해결 `tool_calls`↔`ToolMessage` 쌍이 필요하므로, 방금 받은 `use-context` 등 현재 턴 도구 결과를 요약만으로 대체하면 API 오류나 “본문을 못 봤다” 응답이 납니다.

**동작 단계**

1. `estimate_model_input_tokens` — 가능하면 최근 `AIMessage.usage_metadata`를 앵커로 쓰고, 그 이후 메시지만 bytes/4로 가산. 없으면 summary + uncovered tail을 bytes/4로 추정.
2. `tokens <= 90% * window` — 추가 compact 없이, 이미 요약이 있으면 `summary + retained users + tail` 뷰 유지.
3. 초과 시 — `conversation_summary_through`부터 **마지막 Human 직전**까지를 `summarize_conversation_segment`로 증분 요약.
4. `_retain_recent_user_messages` — 마지막 Human 이전의 실제 사용자 발화를 newest-first로 최대 20k tokens 복원.
5. `through`를 마지막 Human 인덱스로 갱신해 다음 호출에서 같은 구간을 재요약하지 않음.
6. 요약 실패 시 — 새 summary 없이 retained users + current-turn tail만 유지 (fallback).
7. 뷰가 95% hard cap을 넘으면 retain user 예산을 줄여 재구성.

```python
# runtime_agent/langgraph/langgraph_agent.py
COMPACTION_TRIGGER_FRACTION = 0.90
COMPACTION_HARD_FRACTION = 0.95
COMPACTION_RETAIN_USER_TOKENS = 20_000

def approx_tokens_from_text(text) -> int: ...
def get_model_context_window(model_id=None, model_type=None) -> int: ...
def estimate_model_input_tokens(messages, *, prior_summary="", prior_through=0) -> int: ...
def compact_messages_for_model(messages, *, prior_summary="", prior_through=0, context_window=...) -> tuple[list, str, int]: ...
def summarize_conversation_segment(messages, *, prior_summary="", target_chars=...) -> str | None: ...
```

단위 테스트: [runtime_agent/langgraph/test_conversation_compaction.py](./application/test_conversation_compaction.py)  
(트리거 미달 no-op, current-turn tool pair 보존, 증분 요약, fallback, retain user 예산, window 분기)

**Session Storage와의 관계**

- checkpointer(SQLite)에는 **전체 대화 이력**이 남습니다. Codex처럼 `replace_compacted_history`로 UI/롤아웃을 물리 교체하지 않습니다.
- compaction·cap은 LLM 컨텍스트 관리용이며, 화면 타임라인의 tool 결과 표시와는 별개입니다(SSE는 별도 truncate).

**CloudWatch 로그 키워드**

| 로그 | 의미 |
|------|------|
| `tool result truncated (codex middle):` | Tool Result Cap (head+tail) 적용 |
| `compacted conversation (codex-local):` | 대화 요약 성공 후 모델 뷰 재구성 |
| `compaction fallback without new summary (codex-local):` | 대화 요약 실패, users+tail만 유지 |

#### 두 계층의 관계 / 업계 대비

| 보호 | 무엇을 줄이는가 | 무엇을 못 막는가 |
|------|-----------------|------------------|
| Tool Result Cap (Codex middle) | **개별** tool 결과 크기 (~10k tok) | 오래된 대화 턴 자체 |
| Conversation Compaction | 오래된 **대화** (요약 + 최근 user) | 한 턴 안의 거대 tool 결과 |

**정상 구성 = Tool Result Cap + Codex Compaction.** 둘 다 `call_model` 경로에서 순서대로 동작합니다. 도구 결과에는 LLM 요약을 쓰지 않고, 대화가 길어질 때만 compaction 요약을 씁니다.

| | Codex (참고) | rag-foundation-model (현재) |
|--|--------------|---------------------|
| 대화 압축 트리거 | window **90%** tokens | 동일 |
| 대화 압축 후 유지 | 최근 user ≤20k tok + summary | 동일 + **current-turn tail** (Bedrock용) |
| Tool 출력 | ~10k tok, **head+tail**, 요약 없음 | **동일** |
| History | compaction 시 세션 history 교체 가능 | checkpointer/UI **유지**, 모델 뷰만 압축 |
