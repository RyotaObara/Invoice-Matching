# 支払い照合アプリ プロジェクト基本情報

> **プロジェクト名**: Payment Reconciliation Application  
> **言語**: 英語（UI/システム言語）  
> **最終更新**: 2024年

---

## プロジェクト概要

### 目的

受領した支払い（入金データ）と発行済み請求書リストの照合作業を自動化し、突合ミスを削減して業務効率を改善する。

### 主要機能

- **データのインメモリ・アップロード**: 支払い情報と未払請求書リストの2つのExcelデータを読み込む。セキュリティ保護のためサーバーに保存せず、ブラウザを閉じるとデータは消去される。
- **高度な照合ロジック（正規化・期限フィルタ）**: 「株式会社」等の法人格表記を除去して名義を比較。さらに、支払期限（Due Date）が2ヶ月以上前の古い請求書を自動除外する。
- **自動FIFO（先入れ先出し）充当**: 同額の請求書や、1つの支払いで複数の請求書を賄うパターン（One-to-Many）が存在する場合、期限の古い順から優先的に自動であてがう。
- **照合結果の出力**: 照合された顧客番号（Customer Number）と請求書番号を紐付けた結果を画面表示し、Excel形式でダウンロードできる。

### 対象ユーザー

- **自社社員**: 日本語話者ではないグローバルチームの担当者（そのためUI・システム言語は全て英語）
- **経理・財務担当者**: 膨大な入金リストと請求書を、手動で1件ずつ照合している実務担当者

### 主要な特徴

- **セキュリティ**: データはサーバーに保存せず、ブラウザ内（インメモリ）で処理
- **自動化**: 手動照合作業を大幅に削減
- **正確性**: 正規化ロジックとFIFO充当により、突合ミスを削減
- **多言語対応**: 英語UI（非日本語話者向け）

---

## 技術スタック

### バックエンド

- **言語**: Python 3.x
- **ORM**: PeeWee
- **データベース**: 
  - 開発環境: SQLite
  - 本番環境: PostgreSQL / MySQL（想定）
- **フレームワーク**: 
  - FastAPI / Flask（想定）
  - またはサーバーレス（ブラウザ内処理のため、バックエンドが最小限の可能性）

### フロントエンド

- **フレームワーク**: React / Vue.js / Svelte（想定）
- **言語**: TypeScript / JavaScript
- **UIライブラリ**: 
  - Material-UI / Ant Design / Tailwind CSS（想定）
- **ファイル処理**: 
  - Excel読み込み: SheetJS (xlsx) / ExcelJS
  - Excel出力: SheetJS (xlsx) / ExcelJS

### データ処理

- **Excel処理**: 
  - 読み込み: pandas / openpyxl / xlrd
  - 出力: pandas / openpyxl
- **データ正規化**: 
  - 文字列処理: Python標準ライブラリ（re, unicodedata等）
  - 名義正規化: カスタムロジック

### 開発ツール

- **バージョン管理**: Git
- **パッケージ管理**: 
  - Python: pip / poetry
  - Node.js: npm / yarn / pnpm
- **テスト**: 
  - Python: pytest / unittest
  - フロントエンド: Jest / Vitest

### インフラ（想定）

- **ホスティング**: 
  - フロントエンド: Vercel / Netlify / AWS S3 + CloudFront
  - バックエンド: AWS Lambda / Azure Functions / Heroku
- **認証**: SSO（SAML/OIDC）

---

## ディレクトリ構造

```
payment-reconciliation-app/
├── .cursor/
│   └── rules/
│       └── database.mdc          # データベース設計ルール
├── backend/                      # バックエンド（APIサーバー、存在する場合）
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py              # FastAPI/Flaskアプリケーション
│   │   ├── models/              # PeeWeeモデル
│   │   │   ├── __init__.py
│   │   │   ├── customer.py
│   │   │   ├── payment.py
│   │   │   ├── invoice.py
│   │   │   └── ...
│   │   ├── services/            # ビジネスロジック
│   │   │   ├── __init__.py
│   │   │   ├── matching_service.py
│   │   │   ├── normalization_service.py
│   │   │   └── ...
│   │   ├── api/                 # APIエンドポイント
│   │   │   ├── __init__.py
│   │   │   ├── routes/
│   │   │   └── ...
│   │   └── utils/               # ユーティリティ
│   │       ├── __init__.py
│   │       └── validators.py
│   ├── database/
│   │   ├── __init__.py
│   │   ├── db.py                # データベース接続
│   │   └── migrations/         # マイグレーション
│   ├── tests/
│   │   ├── __init__.py
│   │   ├── test_models.py
│   │   └── test_services.py
│   ├── requirements.txt
│   └── README.md
├── frontend/                     # フロントエンド
│   ├── public/
│   ├── src/
│   │   ├── components/          # React/Vueコンポーネント
│   │   │   ├── Upload/
│   │   │   │   ├── UploadForm.tsx
│   │   │   │   └── FileValidator.tsx
│   │   │   ├── Matching/
│   │   │   │   ├── MatchingRunner.tsx
│   │   │   │   └── ProgressIndicator.tsx
│   │   │   ├── Results/
│   │   │   │   ├── ResultsTable.tsx
│   │   │   │   ├── FilterPanel.tsx
│   │   │   │   └── ExportButton.tsx
│   │   │   └── ...
│   │   ├── services/            # API通信・ビジネスロジック
│   │   │   ├── api.ts
│   │   │   ├── matchingService.ts
│   │   │   └── excelService.ts
│   │   ├── utils/               # ユーティリティ
│   │   │   ├── normalization.ts
│   │   │   ├── validators.ts
│   │   │   └── dateUtils.ts
│   │   ├── types/               # TypeScript型定義
│   │   │   ├── payment.ts
│   │   │   ├── invoice.ts
│   │   │   └── matching.ts
│   │   ├── hooks/               # カスタムフック（Reactの場合）
│   │   │   ├── useMatching.ts
│   │   │   └── useFileUpload.ts
│   │   ├── store/               # 状態管理（Redux/Zustand等）
│   │   │   ├── slices/
│   │   │   └── ...
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── package.json
│   ├── tsconfig.json
│   └── vite.config.ts / webpack.config.js
├── docs/                         # ドキュメント
│   ├── requirements.md           # 要件定義書
│   ├── database_design.md        # データベース設計書
│   ├── er_diagram.md             # ER図
│   ├── entities.md               # エンティティ一覧
│   ├── relationships.md          # リレーションシップ設計
│   ├── features.md               # 機能一覧
│   ├── user_stories.md           # ユーザーストーリー
│   ├── screens.md                # 画面設計書
│   └── project_overview.md       # プロジェクト基本情報（本ファイル）
├── scripts/                      # スクリプト
│   ├── seed_data.py              # シーダーデータ投入
│   └── migrate_db.py             # データベースマイグレーション
├── .gitignore
├── README.md
└── LICENSE
```

### ディレクトリ説明

#### バックエンド（存在する場合）

- **`app/models/`**: PeeWee ORMモデル定義
- **`app/services/`**: 照合ロジック、正規化ロジック等のビジネスロジック
- **`app/api/`**: REST APIエンドポイント
- **`database/`**: データベース接続設定とマイグレーション

#### フロントエンド

- **`src/components/`**: UIコンポーネント（アップロード、照合実行、結果表示等）
- **`src/services/`**: API通信、Excel処理、照合エンジン（ブラウザ内処理の場合）
- **`src/utils/`**: 正規化、バリデーション、日付処理等のユーティリティ
- **`src/types/`**: TypeScript型定義
- **`src/store/`**: グローバル状態管理（必要に応じて）

#### ドキュメント

- **`docs/`**: プロジェクト関連の全ドキュメント

---

## 補足

### アーキテクチャの特徴

- **ブラウザ内処理**: データはサーバーに送信せず、クライアント側で処理（セキュリティ重視）
- **軽量バックエンド**: 認証・設定管理のみ（または完全にフロントエンドのみ）
- **インメモリデータベース**: ブラウザ内でSQLiteを使用する場合、SQL.js等を検討

### 開発環境セットアップ

```bash
# バックエンド（存在する場合）
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

# フロントエンド
cd frontend
npm install
npm run dev
```

---

## 関連ドキュメント

- [要件定義書](requirements.md)
- [データベース設計書](database_design.md)
- [機能一覧](features.md)
- [ユーザーストーリー](user_stories.md)
- [画面設計書](screens.md)

