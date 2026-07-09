# AI_QA_system

문서 기반 RAG QA 챗봇. Colab에서 개발·실행.

**최종 수정:** 2026-07-10

---

## 프로세스

```
[사전 작업 — 문서 인덱싱]
  PDF / DOCX 업로드
    → 파싱 (본문 + 표)
    → 청킹 (슬라이딩 윈도우)
    → 임베딩 (sentence-transformers)
    → ChromaDB 저장

[대화 — RAG 답변]
  사용자 질문
    → 쿼리 임베딩
    → ChromaDB 유사도 검색 (Top-K)
    → Window Sizing (인접 청크 확장)
    → Ollama (Qwen2.5-7B) 답변 생성
```

---

## 기술 스택

| 구분 | 사용 기술 |
|------|-----------|
| 문서 파싱 | PyMuPDF (PDF), python-docx (DOCX) |
| 벡터 DB | ChromaDB (로컬 persistent) |
| 임베딩 | paraphrase-multilingual-MiniLM-L12-v2 |
| LLM | Ollama + Qwen2.5-7B-Instruct (`qwen2.5:7b`) |
| 실행 환경 | Google Colab (GPU) |

---

## 파일

| 파일 | 설명 |
|------|------|
| `rag_chatbot_colab.ipynb` | 전체 파이프라인 (인덱싱 + RAG 채팅) |
| `docs/사규 데이터.docx` | 테스트용 한글 사규 샘플 (연차·경조휴가·표 포함) |

---

## 실행 순서 (Colab)

1. GPU 런타임 선택
2. 패키지 설치 → Ollama 설치 및 `qwen2.5:7b` pull
3. PDF/DOCX 업로드 → `index_documents()` 실행
4. `RAGChatbot.ask()` 또는 `chat_loop()` 로 질의
