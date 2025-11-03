# 要件定義書 (Requirements Specification)
# 第2の脳: 知識統合システム (Second Brain: Knowledge Integration System)

**Version**: 1.0  
**Date**: 2025-01-04  
**Status**: Draft

---

## 1. プロジェクト概要 (Project Overview)

### 1.1 目的
ユーザーの知識を統合する「第2の脳」システムを構築する。Web上の記事、技術論文、個人のMarkdownノートを収集・分析し、知識の構造化、分類、関連付けを行い、ユーザーに有益な洞察を提供する。

### 1.2 想定ユーザー
- **対象**: 個人ユーザー（開発者本人）
- **利用シーン**: 
  - 日常的な情報収集・整理
  - 技術調査・研究
  - 知識の振り返り・再発見
- **アクセス環境**: 
  - Phase 1: デスクトップPC（localhost）
  - Phase 2以降: ブラウザ経由（PC・スマホ）

---

## 2. 機能要件 (Functional Requirements)

### 2.1 データ収集

#### 2.1.1 URL入力によるWebページ取り込み
- **入力項目**:
  - URL（必須）
  - ユーザーコメント（任意）: ユーザーの着眼点や観点
- **処理フロー**:
  1. URLを受信
  2. Trafilaturaで本文抽出（フォールバック: Playwright）
  3. タイトル、本文、URL、コメントを取得
  4. LLMで要約生成:
     - コメントあり: 着眼点に沿った要約
     - コメントなし: 標準的な要約
  5. SQLiteとベクトルDBに保存
  6. Markdownファイルとして出力

#### 2.1.2 Markdownファイル取り込み
- **入力ソース**:
  - 特定フォルダ（例: Obsidian vault）
  - 再帰的にスキャン
- **入力項目**:
  - URL（任意）
  - 本文（必須）
  - コメント（任意）
- **処理ロジック**:
  ```
  if URL exists and accessible:
      fetch_content = scrape(URL)
      final_content = markdown_body + "\n\n" + fetch_content
  else:
      final_content = markdown_body
  ```
- **更新検知**:
  - ファイル監視（watchdog）
  - 差分検出して更新分を再処理

#### 2.1.3 統合入力UI
- **Web UI入力フォーム**:
  - URL欄（任意）
  - 本文欄（任意、Markdown対応）
  - コメント欄（任意）
  - **バリデーション**: URLまたは本文のいずれか必須
- **Markdownプレビュー**:
  - リアルタイムプレビュー（split view）
  - または「プレビュー」ボタン式（実験後決定）

### 2.2 要約生成

#### 2.2.1 文書タイプ別要約戦略

| 文書タイプ | 文書長 | 短要約（分類・検索用） | 長要約（閲覧用） | 構造化要約 |
|-----------|--------|---------------------|--------------|----------|
| 短文（ブログ記事等） | <3,000トークン | 200-300トークン | なし | なし |
| 中文（技術記事等） | 3,000-8,000トークン | 300-400トークン | 800-1,000トークン | なし |
| 長文（論文等） | >8,000トークン | 400-500トークン | 1,500-2,000トークン | あり（背景・手法・結果・結論） |

#### 2.2.2 言語
- 日本語で要約生成

### 2.3 分類・整理

#### 2.3.1 Phase 1: 初期分類
1. **ランダムサンプリング**: 100-200文書を抽出
2. **クラスタリング**: 
   - 手法: DBSCAN または Hierarchical DBSCAN
   - 代替案: FAISS近傍検索 + グラフネットワーク + Louvainコミュニティ検出
   - 実装時に実験して決定
3. **分類名生成**: LLMに各クラスタの代表的な分類名を提案させる
4. **ユーザー承認**: 分類名を確認・調整

#### 2.3.2 Phase 2: 全文書への適用
5. **自動割り当て**: 全文書を初期分類に割り当て
6. **外れ値検出**: 既存分類に適合しない文書を検出
7. **新カテゴリ提案**: 外れ値群を分析し新分類候補を提示
8. **ユーザー承認**: 新分類を承認 → 再分類実行

#### 2.3.3 動的分類再編成
- **課題**: 
  - 初期は少数の記事が大分類に混在
  - 文書数増加で小分類がクラスタとして成長
  - 成長したクラスタは独立分類として分離すべき
- **解決策**:
  1. **クラスタ内再分析**: 
     - 定期的に各クラスタをLLMで分析
     - 異質な記事群を検出
  2. **再分割処理**: クラスタを複数の小分類に分割
  3. **統合処理**: 複数クラスタに分散していた小グループを統合

#### 2.3.4 Phase 3: 継続的改善
- **新規文書**: 既存分類に自動割り当て
- **定期再評価**: 
  - 直近の新規文書にフォーカス
  - または全体の再分類（Phase 2の処理を再実行）

### 2.4 情報提示

#### 2.4.1 基本表示（MVP）
- 文書リスト
- 検索（全文・タグ・カテゴリ）
- フィルタリング（日付・分類）

#### 2.4.2 高度な可視化（Phase 3）
- **マインドマップ**: 分類の階層構造を表示
- **グラフネットワーク**: 文書間の関連をノード・エッジで表示
- **元文書リンク**: 各ノードから元のURL/ファイルへリンク

#### 2.4.3 Deep Research機能（Phase 3）
- **ユーザー入力**: トピックまたは観点を指定
- **処理**: 
  1. 関連文書を複数検索（RAG）
  2. 統合レポート生成
  3. 観点に沿った分析提供

---

## 3. 非機能要件 (Non-Functional Requirements)

### 3.1 性能
- **想定文書数**: 5,000文書程度
- **応答時間**: 
  - 検索: <1秒
  - 要約生成: <30秒/文書
  - 分類処理: バッチ処理（バックグラウンド）

### 3.2 セキュリティ
- **Phase 1**: 最低限（localhost実行、認証なし）
- **Phase 2以降**: 
  - Basic認証またはトークン認証
  - HTTPS対応

### 3.3 拡張性
- 初期: SQLite + ローカルベクトルDB
- 将来: PostgreSQL + クラウドベクトルDB対応可能な設計

---

## 4. 技術スタック (Technology Stack)

### 4.1 バックエンド
- **言語**: Python 3.10+
- **Webフレームワーク**: FastAPI
- **Web Scraping**: 
  - Trafilatura（メイン）
  - Playwright（フォールバック）
- **LLM**:
  - Phase 1: **ローカルLLM**（Ollama + Llama 3.1 8B または Qwen2.5 7B）
  - Phase 2: **OpenAI API**（GPT-4o-mini）
- **Embedding**:
  - Phase 1: sentence-transformers（multilingual-e5-large）
  - Phase 2: OpenAI Embeddings API
- **ベクトルDB**: ChromaDB または FAISS
- **メタデータDB**: SQLite
- **ファイル監視**: watchdog

### 4.2 フロントエンド
- **フレームワーク**: React または Vue.js
- **グラフ可視化**: 
  - D3.js
  - Cytoscape.js
  - React Flow
- **マインドマップ**: Markmap または Mermaid
- **Markdownエディタ**: SimpleMDE または TipTap

### 4.3 インフラ
- **Phase 1**: localhost（開発用サーバー）
- **Phase 2**: Docker化
- **Phase 3**: クラウド展開可能な構成

### 4.4 ハードウェア要件（開発環境）
- **CPU**: Intel i7-12700H
- **メモリ**: 16GB
- **GPU**: NVIDIA RTX 5070 Laptop（8GB VRAM）
- **ローカルLLM構成**:
  - Llama 3.1 8B（量子化: Q4_K_M）
  - VRAM使用量: 5-6GB
  - 推論速度: 実用レベル

---

## 5. データモデル (Data Model)

### 5.1 SQLiteスキーマ（案）

```sql
-- 文書テーブル
CREATE TABLE documents (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    url TEXT,                    -- 任意
    source_type TEXT NOT NULL,   -- 'url', 'markdown', 'manual'
    file_path TEXT,              -- Markdownファイルの場合
    content TEXT NOT NULL,       -- 元の全文
    user_comment TEXT,           -- ユーザーコメント
    short_summary TEXT,          -- 短要約（分類・検索用）
    long_summary TEXT,           -- 長要約（閲覧用）
    structured_summary JSON,     -- 構造化要約（論文用）
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 分類テーブル
CREATE TABLE categories (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    parent_id INTEGER,           -- 階層構造用
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (parent_id) REFERENCES categories(id)
);

-- 文書-分類関連テーブル
CREATE TABLE document_categories (
    document_id INTEGER,
    category_id INTEGER,
    confidence REAL,             -- 分類の確信度
    PRIMARY KEY (document_id, category_id),
    FOREIGN KEY (document_id) REFERENCES documents(id),
    FOREIGN KEY (category_id) REFERENCES categories(id)
);

-- タグテーブル（将来拡張用）
CREATE TABLE tags (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT UNIQUE NOT NULL
);

CREATE TABLE document_tags (
    document_id INTEGER,
    tag_id INTEGER,
    PRIMARY KEY (document_id, tag_id),
    FOREIGN KEY (document_id) REFERENCES documents(id),
    FOREIGN KEY (tag_id) REFERENCES tags(id)
);
```

### 5.2 ベクトルDB
- **保存内容**: 短要約のEmbeddingベクトル
- **メタデータ**: document_id、category_id、created_at

### 5.3 ファイルシステム
```
storage/
  ├── markdown/          # 元のMarkdownファイル（Obsidian連携）
  ├── scraped/           # URLから取得した文書のMarkdown
  └── cache/             # 一時ファイル
```

---

## 6. 開発フェーズ (Development Phases)

### Phase 1: MVP（最小実行可能製品）
**目標**: 基本的なデータ収集と閲覧

- [ ] URL入力 → Web scraping → 要約 → SQLite保存
- [ ] 基本的なWeb UI（文書リスト、検索）
- [ ] 手動での分類タグ付け
- [ ] ローカルLLM統合（Ollama）
- [ ] 基本的なMarkdownファイル取り込み

**期間**: 2-3週間

### Phase 2: 自動分類と高度な統合
**目標**: AIによる自動分類と外部ツール連携

- [ ] Obsidian vault監視・差分取り込み
- [ ] ベクトルDB導入 → 類似文書検索
- [ ] AI自動分類（DBSCAN + LLM）
- [ ] 動的分類再編成機能
- [ ] OpenAI API統合（コスト最適化）

**期間**: 3-4週間

### Phase 3: 高度な可視化と分析
**目標**: 知識の統合と洞察

- [ ] マインドマップ表示
- [ ] グラフネットワーク表示
- [ ] Deep Research機能（複数文書統合）
- [ ] 認証・マルチデバイス対応
- [ ] Docker化・デプロイメント準備

**期間**: 4-6週間

---

## 7. 制約事項 (Constraints)

### 7.1 技術的制約
- コンテキストウィンドウ: LLMは一度に全文書を処理不可（要約必須）
- VRAM制限: ローカルLLMは8B以下のモデルに限定
- API制限: OpenAI APIのレート制限・コスト考慮

### 7.2 機能的制約
- Phase 1では分類は手動または半自動
- 完全自動分類の精度は100%でない（人間の確認推奨）

### 7.3 運用制約
- 初期は個人利用のみ（マルチユーザー非対応）
- バックアップは手動実行

---

## 8. 今後の検討事項 (Future Considerations)

### 8.1 技術実験
- [ ] DBSCAN vs Louvainコミュニティ検出の性能比較
- [ ] Llama vs Qwenの要約品質評価
- [ ] Trafilaturaの精度検証（多様なWebサイト）

### 8.2 機能拡張
- PDFファイル対応
- 画像からのテキスト抽出（OCR）
- 音声ファイルの文字起こし（Whisper）
- Obsidian双方向連携（プラグイン開発）

### 8.3 UI/UX改善
- モバイルアプリ化
- ブラウザ拡張機能（ワンクリック保存）
- キーボードショートカット

---

## 9. 参考資料 (References)

### 類似プロジェクト
- [Obsidian](https://obsidian.md/)
- [Notion](https://www.notion.so/)
- [Roam Research](https://roamresearch.com/)
- [Zotero](https://www.zotero.org/)

### 技術文献
- [RAG (Retrieval-Augmented Generation)](https://arxiv.org/abs/2005.11401)
- [Sentence Transformers](https://www.sbert.net/)
- [DBSCAN Clustering](https://scikit-learn.org/stable/modules/clustering.html#dbscan)

---

**Document End**
