# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Three promises you must keep:
1. Creativity is important, but base your answers on facts rather than assumptions.
2. Compare documentation with implementation, and ask users about any discrepancies.
3. When making changes to files, use Serena to log the rationale and details of the changes.

## プロジェクト概要 (Project Overview)
このプロジェクトでは、ユーザーの知識を統合する第2の脳を作ります。
ユーザーが興味を持ったurlにあるwebページの内容や、ユーザーの作ったmarkdownファイルの内容を分析し、ユーザーにとって有益な情報を抽出して、ユーザーに提示します。

**English**: This project aims to create a "second brain" system that integrates user knowledge. It analyzes web page content from URLs of interest and user-created markdown files, extracting and presenting useful information to the user.

## プロジェクトステータス (Project Status)
**Requirements Defined**: Requirements specification completed. Ready to begin Phase 1 (MVP) implementation.

**Full requirements**: See [docs/requirements/requirements.md](docs/requirements/requirements.md)

---

## アーキテクチャ (Architecture)

### システム構成 (System Components)
```
┌─────────────┐     ┌──────────────────┐     ┌─────────────┐
│  Web UI     │────▶│  FastAPI Backend │────▶│  SQLite DB  │
│  (React)    │     │                  │     │  (Metadata) │
└─────────────┘     └──────────────────┘     └─────────────┘
                           │     │
                           │     └──────────▶┌──────────────┐
                           │                 │  Vector DB   │
                           │                 │ (ChromaDB)   │
                           │                 └──────────────┘
                           ▼
                    ┌──────────────┐
                    │  LLM Engine  │
                    │ (Ollama/API) │
                    └──────────────┘
```

### コアコンポーネント (Core Components)
1. **Web Scraping Module** (`src/scraper/`)
   - Primary: Trafilatura (本文抽出)
   - Fallback: Playwright (JavaScript rendering)

2. **LLM Integration** (`src/llm/`)
   - Phase 1: Ollama (Llama 3.1 8B / Qwen2.5 7B)
   - Phase 2: OpenAI API (GPT-4o-mini)
   - Embeddings: sentence-transformers or OpenAI API

3. **Storage Layer** (`src/storage/`)
   - SQLite: メタデータ、分類、タグ
   - ChromaDB/FAISS: ベクトル埋め込み
   - File system: Markdownファイル

4. **Classification Engine** (`src/classification/`)
   - DBSCAN clustering
   - 動的分類再編成
   - LLM-based category naming

5. **Web UI** (`frontend/`)
   - Document list & search
   - Markdown editor with preview
   - Graph visualization (Phase 3)

---

## 技術スタック (Technology Stack)

### Backend
- **Language**: Python 3.10+
- **Framework**: FastAPI
- **Web Scraping**: Trafilatura, Playwright
- **LLM**: Ollama → OpenAI API
- **Embedding**: sentence-transformers (multilingual-e5-large)
- **Vector DB**: ChromaDB or FAISS
- **Metadata DB**: SQLite
- **File Monitoring**: watchdog

### Frontend
- **Framework**: React or Vue.js
- **Graph Visualization**: D3.js, Cytoscape.js, or React Flow
- **Markdown**: SimpleMDE or TipTap
- **Mind Map**: Markmap or Mermaid

### Development Environment
- **Hardware**: Intel i7-12700H, 16GB RAM, RTX 5070 Laptop (8GB VRAM)
- **Local LLM**: Llama 3.1 8B (Q4_K_M quantization, ~5-6GB VRAM)

---

## 開発プロセス (Development Process)

### Phase 1: MVP (2-3 weeks)
- URL scraping & summarization
- Basic Web UI
- Manual classification
- SQLite + local LLM

### Phase 2: Auto-classification (3-4 weeks)
- Obsidian vault integration
- Vector DB & RAG
- AI-powered classification (DBSCAN + LLM)
- Dynamic category reorganization

### Phase 3: Advanced features (4-6 weeks)
- Mind map & graph visualization
- Deep Research (multi-document synthesis)
- Authentication & multi-device support
- Docker deployment

---

## コマンド (Commands)

### Development
```bash
# Backend
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload

# Frontend
cd frontend
npm install
npm run dev

# Local LLM (Ollama)
ollama serve
ollama pull llama3.1:8b
```

### Testing
```bash
# Backend tests
pytest tests/

# Frontend tests
npm test
```

### Database
```bash
# Initialize database
python scripts/init_db.py

# Reset database (WARNING: deletes all data)
python scripts/reset_db.py
```

---

## 重要な設計原則 (Design Principles)

### 1. データ収集
- **統合入力UI**: URL/本文の柔軟な受付（URLまたは本文のいずれか必須）
- **Obsidian連携**: テンプレート利用、差分取り込み
- **要約戦略**: 文書長に応じた要約（短文: 300トークン、長文・論文: 500-2000トークン）

### 2. 分類・整理
- **段階的分類**: サンプリング → 全体適用 → 継続改善
- **動的再編成**: 小分類の成長 → クラスタ分離 → 統合処理
- **クラスタリング手法**: DBSCAN優先（実験により変更可）

### 3. エラーハンドリング
- Web scraping失敗時のフォールバック戦略
- LLM API障害時のリトライ・キュー処理
- 不正なMarkdownフォーマットの許容

### 4. セキュリティ
- Phase 1: Localhost運用（認証なし）
- Phase 2+: Basic認証、環境変数でのAPI key管理
- 機密データ（.env, *.md, *.pdf）は.gitignoreで除外

### 5. パフォーマンス
- バッチ処理はバックグラウンドジョブ化
- ベクトル検索の最適化（近傍探索アルゴリズム）
- キャッシング戦略（要約結果、Embedding）

---

## ファイル構成 (File Structure)

```
.
├── backend/
│   ├── main.py              # FastAPI application
│   ├── api/                 # API endpoints
│   ├── services/            # Business logic
│   │   ├── scraper.py
│   │   ├── llm.py
│   │   ├── summarizer.py
│   │   └── classifier.py
│   ├── models/              # Data models
│   ├── storage/             # DB & file operations
│   └── tests/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── services/
│   └── public/
├── docs/
│   └── requirements/
│       └── requirements.md  # Full requirements specification
├── scripts/                 # Utility scripts
├── storage/                 # Data directory
│   ├── markdown/
│   ├── scraped/
│   └── cache/
├── .env.example             # Environment variables template
├── .gitignore
└── CLAUDE.md                # This file
```

---

## トラブルシューティング (Troubleshooting)

### Trafilatura fails to extract content
- Check if site requires JavaScript → Use Playwright fallback
- Verify URL accessibility (403/404 errors)

### Local LLM runs slow
- Check VRAM usage: `nvidia-smi`
- Reduce quantization level (Q4 → Q2)
- Consider switching to API mode

### Obsidian files not detected
- Verify watchdog is running
- Check file permissions
- Ensure vault path is correctly configured

---

## 参考資料 (References)

- **Requirements**: [docs/requirements/requirements.md](docs/requirements/requirements.md)
- **Trafilatura**: https://trafilatura.readthedocs.io/
- **Ollama**: https://ollama.ai/
- **ChromaDB**: https://docs.trychroma.com/

