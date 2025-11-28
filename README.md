# 🛍️ E-commerce Review Agent

AWS Bedrock을 활용한 전자상거래 리뷰 분석 및 자동 응답 시스템입니다. 이 프로젝트는 Amazon Bedrock의 Claude 모델과 AgentCore를 사용하여 한국어 리뷰를 분석하고 자동으로 응답을 생성하는 워크샵입니다.

## 📋 목차

- [개요](#개요)
- [프로젝트 구조](#프로젝트-구조)
- [주요 기능](#주요-기능)
- [사전 요구사항](#사전-요구사항)
- [설치 및 실행](#설치-및-실행)
- [Lab별 설명](#lab별-설명)
- [기술 스택](#기술-스택)
- [참고 자료](#참고-자료)

## 🎯 개요

이 프로젝트는 전자상거래 플랫폼에서 고객 리뷰를 자동으로 분석하고 관리하는 AI 에이전트 시스템을 구현합니다. 각 Lab은 점진적으로 기능을 추가하여 최종적으로 통합된 리뷰 분석 시스템을 구축합니다.

### 주요 목표

- 한국어 리뷰의 감정 분석
- 키워드 기반 리뷰 분류 및 필터링
- 부적절한 리뷰 자동 검수
- 고객 리뷰에 대한 자동 응답 생성
- 통합 분석 워크플로우 구축
- AWS AgentCore를 통한 프로덕션 배포

## 📁 프로젝트 구조

```
ecomm-review-agent/
├── bedrock_model_list.txt          # 사용 가능한 Bedrock 모델 목록
├── lab01_review_sentiment_analyzer/ # Lab 01: 감정 분석
│   ├── sentiment_analyzer/
│   │   ├── __init__.py
│   │   └── agent.py
│   └── streamlit_app.py
├── lab02_review_keyword_extractor/  # Lab 02: 키워드 추출
│   ├── keyword_extractor/
│   │   ├── __init__.py
│   │   ├── agent.py
│   │   └── registered_keywords.txt
│   └── streamlit_app.py
├── lab03_review_moderator/          # Lab 03: 리뷰 검수
│   ├── images/
│   ├── review_moderator/
│   │   ├── __init__.py
│   │   ├── agent.py
│   │   └── tools.py
│   └── streamlit_app.py
├── lab04_review_auto_response/      # Lab 04: 자동 응답
│   ├── auto_response/
│   │   ├── __init__.py
│   │   └── agent.py
│   ├── knowledge-base/
│   │   └── ecommerce_customer_service_guide.pdf
│   └── streamlit_app.py
├── lab05_orchestrator/              # Lab 05: 통합 오케스트레이터
│   ├── images/
│   ├── orchestrator/
│   │   ├── __init__.py
│   │   ├── agent.py
│   │   └── sub_agents/
│   │       ├── auto_responser/
│   │       ├── keyword_extractor/
│   │       ├── review_moderator/
│   │       └── sentiment_analyzer/
│   └── streamlit_app.py
└── lab06_deployment/                # Lab 06: 배포
    ├── agent/
    │   ├── agentcore_agent.py
    │   └── orchestrator/
    └── deploy_agent.py
```

## ✨ 주요 기능

### Lab 01: 감정 분석 (Sentiment Analysis)
- 한국어 리뷰 텍스트의 감정 분류 (긍정/부정/중립)
- 감정 점수 및 신뢰도 계산
- 반어법 및 복합 감정 감지

### Lab 02: 키워드 추출 (Keyword Extraction)
- 등록된 키워드와 리뷰 텍스트 매칭
- 정확 매칭, 부분 매칭, 의미적 매칭 지원
- 키워드 기반 리뷰 필터링

### Lab 03: 리뷰 검수 (Review Moderation)
- 욕설 및 부적절한 언어 검사
- 이미지와 제품 정보 일치성 검사
- 별점과 리뷰 내용 일관성 검사

### Lab 04: 자동 응답 (Auto Response)
- 고객 리뷰에 대한 셀러 자동 답변 생성
- 지식 베이스를 활용한 맥락적 응답
- 감정에 맞춘 맞춤형 응답

### Lab 05: 통합 오케스트레이터 (Orchestrator)
- 모든 서브 에이전트를 통합한 워크플로우
- 검수 → 키워드 분석 → 감정 분석 → 자동 응답 순차 실행
- 통합 분석 결과 제공

### Lab 06: 배포 (Deployment)
- AWS AgentCore를 통한 프로덕션 배포
- 런타임 환경 구성 및 실행

## 🔧 사전 요구사항

### 필수 요구사항

- Python 3.9 이상
- AWS 계정 및 적절한 IAM 권한
- AWS CLI 설정 완료
- Bedrock 모델 접근 권한

### AWS 권한

다음 권한이 필요합니다:
- `bedrock:InvokeModel`
- `bedrock:ListFoundationModels`
- `iam:PassRole` (AgentCore 배포 시)
- `ecr:*` (AgentCore 배포 시)

## 🚀 설치 및 실행

### 1. 저장소 클론

```bash
git clone <repository-url>
cd ecomm-review-agent
```

### 2. 가상환경 설정

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

### 3. 의존성 설치

각 Lab별로 필요한 패키지를 설치합니다:

```bash
# Lab 01-05 공통
pip install streamlit pillow pydantic

# Lab 06 배포용
cd lab06_deployment
pip install -r requirements.txt
```

### 4. AWS 자격 증명 설정

```bash
aws configure
```

또는 환경 변수 설정:

```bash
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_DEFAULT_REGION=us-east-1
```

### 5. Streamlit 앱 실행

각 Lab의 Streamlit 앱을 실행합니다:

```bash
# Lab 01 실행 예시
cd lab01_review_sentiment_analyzer
streamlit run streamlit_app.py

# Lab 02 실행 예시
cd lab02_review_keyword_extractor
streamlit run streamlit_app.py

# ... 다른 Lab들도 동일한 방식으로 실행
```

## 📚 Lab별 설명

### Lab 01: 감정 분석 Agent

**목적**: 리뷰 텍스트의 감정을 분석하여 긍정/부정/중립으로 분류합니다.

**주요 기능**:
- Claude 모델을 사용한 감정 분석
- 감정 점수 (-1.0 ~ 1.0) 및 신뢰도 제공
- 분석 근거 제공

**실행 방법**:
```bash
cd lab01_review_sentiment_analyzer
streamlit run streamlit_app.py
```

### Lab 02: 키워드 검색 Agent

**목적**: 리뷰에서 등록된 키워드를 검색하고 매칭합니다.

**주요 기능**:
- 키워드 등록 및 관리
- 정확 매칭, 부분 매칭, 의미적 매칭
- 키워드 기반 리뷰 필터링

**실행 방법**:
```bash
cd lab02_review_keyword_extractor
streamlit run streamlit_app.py
```

### Lab 03: 리뷰 검수 Agent

**목적**: 부적절한 리뷰를 자동으로 검수합니다.

**주요 기능**:
- 욕설/비속어 검사
- 이미지와 제품 정보 일치성 검사
- 별점과 리뷰 내용 일관성 검사

**실행 방법**:
```bash
cd lab03_review_moderator
streamlit run streamlit_app.py
```

### Lab 04: 자동 응답 Agent

**목적**: 고객 리뷰에 대한 셀러의 자동 답변을 생성합니다.

**주요 기능**:
- 지식 베이스 기반 응답 생성
- 감정에 맞춘 맞춤형 응답
- 도구 사용 추적

**실행 방법**:
```bash
cd lab04_review_auto_response
streamlit run streamlit_app.py
```

### Lab 05: 통합 오케스트레이터

**목적**: 모든 서브 에이전트를 통합하여 종합적인 리뷰 분석을 수행합니다.

**주요 기능**:
- 순차적 워크플로우 실행
- 검수 실패 시 조기 종료
- 통합 분석 결과 제공

**실행 방법**:
```bash
cd lab05_orchestrator
streamlit run streamlit_app.py
```

### Lab 06: 배포

**목적**: AWS AgentCore를 사용하여 에이전트를 프로덕션 환경에 배포합니다.

**주요 기능**:
- AgentCore 런타임 구성
- ECR 자동 생성
- 에이전트 런타임 실행

**배포 방법**:
```bash
cd lab06_deployment
python deploy_agent.py
```

**에이전트 호출**:
```bash
python invoke_agent.py
```

## 🛠️ 기술 스택

- **AI/ML**: Amazon Bedrock (Claude 모델)
- **프레임워크**: Strands Agents
- **UI**: Streamlit
- **언어**: Python 3.9+
- **배포**: AWS AgentCore
- **이미지 처리**: Pillow (PIL)
- **데이터 검증**: Pydantic

## 📖 참고 자료

- [AWS Bedrock 문서](https://docs.aws.amazon.com/bedrock/)
- [AWS AgentCore 문서](https://docs.aws.amazon.com/bedrock/latest/userguide/agent-core.html)
- [Strands Agents 문서](https://docs.strands.ai/)
- [Streamlit 문서](https://docs.streamlit.io/)

## 📝 라이선스

이 프로젝트는 교육 목적으로 제공됩니다.

## 🤝 기여

이슈 및 풀 리퀘스트를 환영합니다. 프로젝트 개선을 위한 제안이 있으시면 이슈를 생성해주세요.

## ⚠️ 주의사항

- 이 프로젝트는 AWS 서비스를 사용하므로 비용이 발생할 수 있습니다.
- Bedrock 모델 사용 시 리전별 가용성을 확인하세요.
- 프로덕션 환경에 배포하기 전에 보안 설정을 검토하세요.

---

**참고**: 이 프로젝트는 [AWS 워크샵](https://catalog.us-east-1.prod.workshops.aws/event/dashboard/ko-KR/workshop)을 기반으로 제작되었습니다.

