# AI_QA_system

문서 기반 RAG QA 챗봇. Colab에서 개발·실행.

**최종 수정:** 2026-07-23

---

## 프로세스

```
[사전 작업 — 문서 인덱싱]
  PDF / DOCX 업로드
    → 파싱 (본문 + 표)
    → 청킹 → 임베딩 → ChromaDB (벡터)
    → 장·조·개념 추출 → Neo4j (그래프)

[대화 — Hybrid RAG]
  사용자 질문
    → ChromaDB Vector Search + Window Sizing
    → Neo4j Graph Search (조항·개념 관계)
    → Ollama (Qwen2.5-7B) 답변 생성
```

---

## 기술 스택

| 구분 | 사용 기술 |
|------|-----------|
| 문서 파싱 | PyMuPDF (PDF), python-docx (DOCX) |
| 벡터 DB | ChromaDB (로컬 persistent) |
| 그래프 DB | Neo4j AuraDB |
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
2. [Neo4j AuraDB Free](https://neo4j.com/cloud/aura-free/) 인스턴스 생성
3. Colab Secrets: `NEO4J_URI`, `NEO4J_USER`, `NEO4J_PASSWORD`
4. 패키지 설치 → Ollama `qwen2.5:7b` pull
5. `index_documents()` → ChromaDB + Neo4j 동시 적재
6. `RAGChatbot.ask()` 또는 `chat_loop()` 로 질의
