# ContractedYouth

> 청년 계약서 독소조항 점검 서비스
>
> 근로 · 주택임대차 · 금전차용 계약서를 올리면 위험 조항을 표시하고, 근거 조문과 수정 문구를 보여 주는 로컬 RAG 서비스

<p align="center">
  <img src="app_rag/docs/flowchart/service_flow_simple.png" width="90%" alt="전체 서비스 흐름">
</p>

## 소개

계약 경험이 적은 대학생은 알바 근로계약서나 원룸 임대차 계약서를 받아도 어느 조항이 문제인지 알기 어렵습니다. ContractedYouth는 계약서를 조항 단위로 나눠 관련 법 조문을 찾고, 조항마다 위반 여부를 판정해 근거와 함께 보여 줍니다.

계약서에는 개인정보가 들어 있으므로 외부 API로 보내지 않고 로컬 GPU에서 추론합니다.

| 항목 | 내용 |
|:---|:---|
| 기간 | 2026.10 ~ 2026.12 |
| 형태 | 2026년 2학기 학부 팀 프로젝트 (AI서비스개발) |
| 대상 계약 | 알바 근로계약, 원룸 · 오피스텔 임대차, 차용 · 보증 |

초기에는 법률 QA(LawQA) 소형 언어 모델 실험을 진행했고, 이후 대학생 계약서 분석으로 방향을 바꿨습니다. 초기 실험 코드는 `experiments/`에 남아 있습니다.

## 동작 방식

```text
계약서 업로드 (PDF · HWP · TXT)
  → 전처리      텍스트 추출, 개인정보 마스킹, 계약 유형 판별
  → 조항 분리    조 · 항 단위 분할, 임금 · 이자율 · 날짜 등 수치를 정규식으로 추출
  → 검색        계약 유형으로 필터한 뒤 BM25(문자 bigram) + bge-m3 코사인을 RRF로 결합, 상위 3개 조문
  → 판정        로컬 LLM이 조항별로 JSON 판정 (temperature 0)
  → 코드 검증    근거 ID, 인용문, 숫자 규칙(최저임금 · 이자율)을 코드로 재확인
  → 리포트      치명 항목, 요약, 조항별 카드, 누락 항목, 다음 행동
```

| 단계 | 내용 |
|:---|:---|
| 검색 | BM25와 임베딩 순위를 RRF(k=60)로 합치고 하한 0.016 미만은 버립니다. |
| 판정 | 학습시킨 모델 없이 A.X 4.0 Light 또는 EXAONE을 llama.cpp로 로컬 실행합니다. |
| 검증 | LLM이 고른 근거가 실제 검색 후보에 있는지, 인용문이 원문과 일치하는지, 수치가 법정 기준을 넘는지를 코드로 다시 확인합니다. |
| 법령 개정 추적 | 국가법령정보 API로 개정 여부를 확인하고, 관리자가 승인하면 판정 기준표에 새 버전으로 반영합니다. |
| 보안 | 업로드 원본은 AES-256-GCM으로 암호화해 보관하고 만료되면 삭제합니다. 추출 텍스트는 마스킹 후에만 저장하고, 로그에는 조항 수 · 지연 시간 · 판정 수 · 근거 ID만 남깁니다. |

## 기술 스택

| 영역 | 기술 |
|:---|:---|
| Backend | Python, FastAPI, Uvicorn |
| Frontend | HTML, CSS, JavaScript (정적 페이지) |
| Retrieval | BM25(문자 bigram), bge-m3 임베딩, RRF |
| LLM | A.X 4.0 Light, EXAONE 4.0 (llama.cpp, GGUF) |
| Data | 국가법령정보 API, AI Hub 계약 · 약관 데이터, 표준계약서 |
| 실험 | SFT / QLoRA, 교사 모델 증류 |

## 빠른 시작

메인 앱은 `app_rag/`에 있습니다. Windows와 Python(Anaconda) 환경을 기준으로 합니다.

```text
python app_rag\start_ax.py                                          # 로컬 LLM 서버 (8082)
python app_rag\server.py                                            # 웹 서비스 (http://127.0.0.1:8091)
python app_rag\run_report.py --file app_rag\samples\alba_cafe.txt   # 명령줄에서 리포트 생성
python app_rag\run_report.py --file 계약서.txt --no-llm              # LLM 없이 검색 · 규칙만 실행
```

모델 가중치(GGUF)와 비밀값은 저장소에 없습니다. 비밀값은 환경 변수로만 넣습니다.

| 환경 변수 | 용도 |
|:---|:---|
| `LAW_OC` | 국가법령정보 API 인증값 |
| `HF_TOKEN` | Hugging Face 모델 내려받기 |
| `FREELLM_KEY` | FreeLLMAPI 실험용 |

자세한 실행 방법과 평가 절차는 [app_rag/README.md](app_rag/README.md)에 있습니다.

## 디렉터리

| 경로 | 용도 |
|:---|:---|
| `app_rag/` | 계약 검토 서비스 (FastAPI, 판정 기준 카드, 법령 개정 추적). 메인 앱 |
| `app_compare/` | 모델 · 설정 비교용 점검 화면 |
| `data_contract/` | 법령 API, 판례, 서식, 사례집 OCR, 임베딩 모델, 준비 리포트 |
| `exp_gap1/`, `exp_gap2/` | GAP 실험 스크립트, 프롬프트, 증류 export |
| `experiments/run3/` | LawQA SFT / QLoRA / 평가 |
| `experiments/pilot/` | 교사 모델 비교, 파일럿 셋 |
| `freellm/` | FreeLLMAPI 준비 문서와 클라이언트 |
| `docs/` | 폴더 구조 설명, 일별 실험 기록 |

폴더 구조에 대한 자세한 설명은 [docs/STRUCTURE.md](docs/STRUCTURE.md)에 있습니다.

## 문서

| 문서 | 내용 |
|:---|:---|
| [서비스 흐름도](app_rag/docs/flowchart) | 전체 서비스 흐름과 아키텍처 |
| [app_rag/README.md](app_rag/README.md) | 파이프라인, 실행, 평가 |
| [app_rag/V2_REPORT.md](app_rag/V2_REPORT.md) | v1 대비 v2 변경점과 측정 결과 |
| [docs/experiments](docs/experiments) | 일별 실험 기록 |

## Git에 올리는 것과 올리지 않는 것

- **포함**: 코드, 프롬프트, 문서, `exp_gap2/distill_export/`(교사 모델의 reason만)
- **제외**: AI Hub 원본 약관 패키지, 조항 원문과 임베딩, FreeLLMAPI 실행 파일, API 키, `.env`, `data_local/`, 모델 가중치

## 라이선스와 데이터 고지

AI Hub, 국가법령정보, 공정거래위원회 등 원 데이터는 각 제공처의 이용약관을 따릅니다. 이 저장소는 학부 학습 · 연구 목적의 정리본입니다.
