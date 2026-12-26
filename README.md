# Scam Alert

![Language](https://img.shields.io/badge/language-Go%20%7C%20React-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-GCP-orange)

Release type: `service`

---

## Status / 現状

- Updated: 2026-12-26
- Stage: The first version (Phase 1), which reads text from a screenshot and shows how often it was recorded, landed on 2026-06-27. Only CI and docs have changed since. No deployment is recorded.
- Next: Finish draft PR #9, which moves CI to Node 22. Phase 2 (LLM-based trend display) has not been started.

- 更新日: 2026-12-26
- 段階: 画像の文字を読み取り、同じ文言の記録件数を返す最初の版(Phase 1)を 2026-06-27 に入れた。その後は CI と文書の変更だけ。公開した記録は無い。
- 次にやること: CI の Node を 22 に上げる下書きの PR #9 を仕上げる。Phase 2(LLM での傾向表示)は未着手。

## English

A web app that lets you upload a screenshot and instantly see how many times the same text pattern has been recorded in the database — powered by OCR, not AI judgment.

- **No AI verdict** — the user decides whether it's a scam
- **No image storage** — the image is discarded after OCR; privacy is preserved
- **Network effect** — the database grows as more users contribute

### Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Go (Cloud Run) |
| Frontend | React (Vite) |
| Database | PostgreSQL (Cloud SQL) |
| OCR | Google Cloud Vision API |
| Deployment | GCP |

### Roadmap

#### Phase 1 (MVP)
- Upload screenshot → OCR via Vision API
- Text normalization → pattern matching
- Show match count → record button

#### Phase 2
- LLM-based context analysis (trend display, no danger score)

#### Phase 3
- Monetization (job ad targeting)

### Project Structure

```
scam-alert/
├── backend/          # Go API
│   ├── cmd/api/
│   ├── internal/
│   └── go.mod
├── frontend/         # React (Vite)
│   ├── src/
│   └── package.json
├── db/
│   └── schema.sql
└── docs/
    └── api.md
```

### Getting Started

#### Backend

```bash
cd backend
go mod download
go run cmd/api/main.go
```

#### Frontend

```bash
cd frontend
npm install
npm run dev
```

#### Database (Local PostgreSQL)

```bash
psql -U postgres -f db/schema.sql
```

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/analyze` | Upload screenshot → OCR + pattern match |
| `POST` | `/api/report` | Record a pattern to the DB |
| `GET` | `/api/patterns` | List all patterns (for statistics) |

### License

MIT

---

## 日本語

スクリーンショットを投げるだけで、同じ文言パターンが何件記録されているかを返す Web アプリ。OCR ベースであり、AI が判定するわけではありません。

- **AIが判定しない** — ユーザーが判断する
- **画像は保存しない** — OCR 後は破棄。プライバシー担保
- **ネットワーク効果** — ユーザーが増えるほど DB が育つ

### 技術スタック

| レイヤー | 技術 |
|----------|------|
| バックエンド | Go (Cloud Run) |
| フロントエンド | React (Vite) |
| DB | PostgreSQL (Cloud SQL) |
| OCR | Google Cloud Vision API |
| デプロイ | GCP |

### フェーズ設計

#### Phase 1 (MVP)
- スクショアップロード → Vision API で OCR
- テキスト正規化 → パターン照合
- 件数表示 → 記録ボタン

#### Phase 2
- LLM で文脈判定（傾向表示、危険度スコアなし）

#### Phase 3
- マネタイズ（求人広告ターゲティング）

### プロジェクト構成

```
scam-alert/
├── backend/          # Go API
│   ├── cmd/api/
│   ├── internal/
│   └── go.mod
├── frontend/         # React (Vite)
│   ├── src/
│   └── package.json
├── db/
│   └── schema.sql
└── docs/
    └── api.md
```

### セットアップ

#### バックエンド

```bash
cd backend
go mod download
go run cmd/api/main.go
```

#### フロントエンド

```bash
cd frontend
npm install
npm run dev
```

#### データベース（ローカル PostgreSQL）

```bash
psql -U postgres -f db/schema.sql
```

### API エンドポイント

| メソッド | エンドポイント | 説明 |
|----------|----------------|------|
| `POST` | `/api/analyze` | スクショアップロード → OCR + 照合 |
| `POST` | `/api/report` | パターンを DB に記録 |
| `GET` | `/api/patterns` | パターン一覧（統計用） |

### ライセンス

MIT
