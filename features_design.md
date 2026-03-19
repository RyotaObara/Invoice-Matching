# 支払い照合アプリ 機能別画面設計

> 画面単位の設計を機能単位にまとめた設計書  
> 各機能に概要、ルーティング、フォーム、テンプレート、実装ファイルを含む

---

## 1. ユーザー認証機能

### 概要

SSO（SAML/OIDC）による認証機能。未認証ユーザーは認証必須ページにアクセスできない。

**関連画面**:
- Sign-in（SSO開始）
- SSO Callback

**関連機能**:
- F-501（英語UI/メッセージ）

---

### ルーティング設計

| ルート | HTTP | ルート名 | ミドルウェア | 説明 |
|---|---|---|---|
| `/auth/sign-in` | GET | `auth.signIn` | `public`（認証済みはリダイレクト） | SSO認証開始画面 |
| `/auth/callback` | GET | `auth.callback` | `public` + `ssoStateGuard` | SSOコールバック処理 |

**リダイレクト**:
- 認証済みユーザーが `/auth/sign-in` にアクセス → `/app/upload` へリダイレクト
- 認証成功後 → `/app/upload` または `returnTo` パラメータで指定されたURLへ

---

### 必要なフォーム

#### Sign-in画面
- **フォーム**: なし（SSOボタンのみ）
- **入力**: なし（SSOプロバイダーへのリダイレクトのみ）
- **バリデーション**: なし

#### SSO Callback
- **フォーム**: なし（自動処理）
- **入力**: `code`, `state`（クエリパラメータ）
- **バリデーション**: 
  - `state` パラメータの検証（CSRF対策）
  - `code` の有効性チェック

---

### テンプレート

#### Sign-in画面 (`/auth/sign-in`)

```typescript
// 主要なUI要素
- アプリロゴ
- タイトル: "Sign in to Payment Reconciliation"
- SSOボタン: "Sign in with SSO"
- ヘルプリンク: "/help"
```

#### SSO Callback (`/auth/callback`)

```typescript
// 処理フロー
1. state/nonce検証
2. code をトークンに交換
3. ユーザー情報取得
4. セッション確立
5. リダイレクト（/app/upload または returnTo）
```

---

### 実装ファイル一覧

**フロントエンド**:
- `frontend/src/pages/auth/SignIn.tsx` - Sign-in画面コンポーネント
- `frontend/src/pages/auth/Callback.tsx` - SSO Callback処理コンポーネント
- `frontend/src/components/auth/SSOButton.tsx` - SSOボタンコンポーネント
- `frontend/src/services/authService.ts` - 認証サービス（SSO処理）
- `frontend/src/middleware/authMiddleware.ts` - 認証ミドルウェア
- `frontend/src/hooks/useAuth.ts` - 認証状態管理フック

**バックエンド**（存在する場合）:
- `backend/app/api/routes/auth.py` - 認証APIエンドポイント
- `backend/app/services/auth_service.py` - 認証ビジネスロジック

---

## 2. データアップロード機能

### 概要

支払いExcelと請求書Excelの2ファイルをアップロードし、データ検証を行う機能。検証成功後、照合実行に進む。

**関連画面**:
- Upload & Validate（データ取込）

**関連機能**:
- F-001（2ファイルアップロード）
- F-002（必須列/型チェック）
- F-003（エラー表示）
- F-004（取り込みサマリ表示）
- F-501（英語UI/メッセージ）

---

### ルーティング設計

| ルート | HTTP | ルート名 | ミドルウェア | 説明 |
|---|---|---|---|
| `/app/upload` | GET | `app.upload` | `authRequired` | アップロード画面 |
| `/api/validate` | POST | `api.validate` | `authRequired` | ファイル検証API |

**画面遷移**:
- 検証成功後 → `/app/matching` へ遷移（またはモーダルで照合設定表示）

---

### 必要なフォーム

#### Upload & Validate画面

**ファイルアップロードフォーム**:
- **フィールド1**: Payment File（支払いExcel）
  - タイプ: `file`
  - 必須: Yes
  - 受け入れ形式: `.xlsx`, `.xls`
  - バリデーション: ファイルサイズ制限（例: 10MB）

- **フィールド2**: Invoice File（請求書Excel）
  - タイプ: `file`
  - 必須: Yes
  - 受け入れ形式: `.xlsx`, `.xls`
  - バリデーション: ファイルサイズ制限（例: 10MB）

**検証結果表示エリア**:
- エラーメッセージ（英語）
- サマリ情報（件数、合計金額）

---

### テンプレート

#### Upload & Validate画面 (`/app/upload`)

```typescript
// 主要なUI要素
- ページタイトル: "Upload Files"
- ファイルアップロードエリア（ドラッグ&ドロップ対応）
  - Payment File アップロード
  - Invoice File アップロード
- 検証ボタン: "Validate Files"
- 検証結果表示エリア
  - エラーメッセージ（必須列不足、型不正等）
  - サマリ情報（件数、合計金額）
- 次へ進むボタン: "Start Matching"（検証成功時のみ表示）
- ヘルプリンク: "/help"
```

**検証エラー表示例**:
```
Error: Missing required column 'Amount' in Payment file
Error: Invalid date format in Invoice file (row 5, column 'Due Date')
```

**サマリ表示例**:
```
Payment File: 1,234 records, Total: $123,456.78
Invoice File: 987 records, Total: $98,765.43
```

---

### 実装ファイル一覧

**フロントエンド**:
- `frontend/src/pages/app/Upload.tsx` - アップロード画面コンポーネント
- `frontend/src/components/Upload/UploadForm.tsx` - ファイルアップロードフォーム
- `frontend/src/components/Upload/FileDropZone.tsx` - ドラッグ&ドロップエリア
- `frontend/src/components/Upload/ValidationResult.tsx` - 検証結果表示
- `frontend/src/components/Upload/SummaryDisplay.tsx` - サマリ表示
- `frontend/src/services/excelService.ts` - Excel読み込みサービス
- `frontend/src/services/validationService.ts` - バリデーションサービス
- `frontend/src/utils/validators.ts` - バリデーション関数
- `frontend/src/types/excel.ts` - Excelデータ型定義
- `frontend/src/hooks/useFileUpload.ts` - ファイルアップロードフック

**バックエンド**（存在する場合）:
- `backend/app/api/routes/upload.py` - アップロードAPI
- `backend/app/services/validation_service.py` - バリデーションロジック

---

## 3. 照合実行機能

### 概要

アップロードされたデータを照合し、支払いと請求書を自動でマッチングする機能。FIFOロジックとOne-to-Many分割充当を実行。

**関連画面**:
- Matching Run（照合実行/進捗）

**関連機能**:
- F-101（名義正規化）
- F-103（期限フィルタ）
- F-201（自動照合実行）
- F-202（FIFO充当ロジック）
- F-203（同額複数請求書への対応）
- F-204（One-to-Many分割充当）
- F-205（残額計算）
- F-206（ステータス判定）
- F-207（根拠情報の保持）

---

### ルーティング設計

| ルート | HTTP | ルート名 | ミドルウェア | 説明 |
|---|---|---|---|
| `/app/matching` | GET | `app.matching` | `authRequired` | 照合実行画面 |
| `/api/matching/run` | POST | `api.matching.run` | `authRequired` | 照合実行開始API |
| `/api/matching/cancel` | POST | `api.matching.cancel` | `authRequired` | 照合実行キャンセルAPI |
| `/api/matching/status` | GET | `api.matching.status` | `authRequired` | 照合進捗取得API（ポーリング用） |

**画面遷移**:
- 照合完了後 → `/app/results` へ自動遷移

---

### 必要なフォーム

#### Matching Run画面

**照合設定フォーム**（オプション）:
- **フィールド1**: Due Date Filter Threshold
  - タイプ: `number`
  - デフォルト: 2（ヶ月）
  - 範囲: 0-120
  - 説明: "Exclude invoices older than X months"

- **フィールド2**: Enable Normalization
  - タイプ: `checkbox`
  - デフォルト: checked
  - 説明: "Normalize company names (remove legal suffixes)"

**照合実行ボタン**:
- ラベル: "Start Matching"
- アクション: 照合実行開始

**キャンセルボタン**:
- ラベル: "Cancel"
- アクション: 照合実行キャンセル（実行中の場合のみ表示）

---

### テンプレート

#### Matching Run画面 (`/app/matching`)

```typescript
// 主要なUI要素
- ページタイトル: "Run Matching"
- 照合設定パネル（折りたたみ可能）
  - Due Date Filter Threshold 入力
  - Enable Normalization チェックボックス
- 照合実行ボタン: "Start Matching"
- 進捗表示エリア
  - プログレスバー
  - 現在の処理ステップ表示
    - "Normalizing names..."
    - "Filtering invoices..."
    - "Matching payments to invoices..."
    - "Calculating allocations..."
  - 処理件数表示（例: "Processing 500 / 1,234 payments"）
- キャンセルボタン（実行中のみ表示）
- 完了メッセージ（照合完了時）
  - "Matching completed successfully"
  - "X payments matched, Y exceptions found"
  - "View Results" ボタン
```

**進捗表示例**:
```
Step 1/4: Normalizing names... [████████░░] 80%
Step 2/4: Filtering invoices... [██████████] 100%
Step 3/4: Matching payments... [██████░░░░] 60%
Step 4/4: Calculating allocations... [░░░░░░░░░░] 0%
```

---

### 実装ファイル一覧

**フロントエンド**:
- `frontend/src/pages/app/Matching.tsx` - 照合実行画面コンポーネント
- `frontend/src/components/Matching/MatchingRunner.tsx` - 照合実行コンポーネント
- `frontend/src/components/Matching/ProgressIndicator.tsx` - 進捗表示コンポーネント
- `frontend/src/components/Matching/MatchingSettings.tsx` - 照合設定パネル
- `frontend/src/services/matchingService.ts` - 照合サービス（ブラウザ内処理）
- `frontend/src/utils/matchingEngine.ts` - 照合エンジン（FIFO、One-to-Many等）
- `frontend/src/utils/normalization.ts` - 名義正規化ロジック
- `frontend/src/utils/dateFilter.ts` - 期限フィルタロジック
- `frontend/src/types/matching.ts` - 照合関連型定義
- `frontend/src/hooks/useMatching.ts` - 照合実行フック

**バックエンド**（存在する場合）:
- `backend/app/api/routes/matching.py` - 照合API
- `backend/app/services/matching_service.py` - 照合ビジネスロジック
- `backend/app/services/normalization_service.py` - 正規化ロジック

---

## 4. 照合結果表示・レビュー機能

### 概要

照合結果を一覧表示し、フィルタ・検索・詳細確認ができる機能。例外（未一致・部分一致）の確認と分析に使用。

**関連画面**:
- Results（結果一覧・レビュー）

**関連機能**:
- F-301（結果一覧表示）
- F-302（ステータスフィルタ）
- F-303（検索）
- F-304（原因ヒント表示）
- F-102（正規化値の可視化）
- F-104（除外理由/件数の表示）

---

### ルーティング設計

| ルート | HTTP | ルート名 | ミドルウェア | 説明 |
|---|---|---|---|
| `/app/results` | GET | `app.results` | `authRequired` | 結果一覧画面 |
| `/api/results` | GET | `api.results.list` | `authRequired` | 結果取得API（ページング対応） |
| `/api/results/:id` | GET | `api.results.detail` | `authRequired` | 結果詳細取得API |

**クエリパラメータ**（`/api/results`）:
- `status`: ステータスフィルタ（Matched/Partial/Unmatched/Excluded）
- `search`: 検索キーワード
- `page`: ページ番号
- `limit`: 1ページあたりの件数

---

### 必要なフォーム

#### Results画面

**フィルタフォーム**:
- **フィールド1**: Status Filter
  - タイプ: `select`（複数選択可）
  - オプション: Matched, Partial, Unmatched, Excluded
  - デフォルト: すべて選択

**検索フォーム**:
- **フィールド1**: Search Keyword
  - タイプ: `text`
  - プレースホルダー: "Search by Customer Number, Invoice No, Payer name, or Amount"
  - 検索対象: Customer Number, Invoice No, Payer name, Amount

**ソート設定**:
- **フィールド1**: Sort By
  - タイプ: `select`
  - オプション: Customer Number, Invoice No, Payment Date, Due Date, Amount, Status
- **フィールド2**: Sort Order
  - タイプ: `select`
  - オプション: Ascending, Descending

---

### テンプレート

#### Results画面 (`/app/results`)

```typescript
// 主要なUI要素
- ページタイトル: "Matching Results"
- サマリバー
  - 総件数: "Total: 1,234 records"
  - ステータス別件数: "Matched: 1,000 | Partial: 100 | Unmatched: 100 | Excluded: 34"
- フィルタ・検索パネル
  - Status Filter（チェックボックス）
  - Search Keyword（テキスト入力）
  - Sort By / Sort Order（セレクト）
  - "Apply Filters" ボタン
  - "Clear Filters" ボタン
- 結果テーブル
  - カラム: Customer Number, Invoice No, Payment ID, Applied Amount, Status, Reason
  - 各行に詳細表示ボタン
  - ページネーション
- 詳細モーダル（行クリック時）
  - 正規化後の名義表示
  - 充当順、充当額、残額
  - 原因ヒント（例外の場合）
  - 除外理由（Excludedの場合）
- アクションボタン
  - "Export to Excel" ボタン
  - "Back to Upload" ボタン
```

**結果テーブル例**:
```
| Customer No | Invoice No | Payment ID | Applied Amount | Status    | Reason              |
|-------------|------------|------------|----------------|-----------|---------------------|
| CUST001     | INV001     | PAY001     | $10,000.00     | Matched   | -                   |
| CUST002     | INV002     | PAY002     | $5,000.00      | Partial   | Amount remaining    |
| -           | -          | PAY003     | $0.00          | Unmatched | No customer candidate|
| CUST004     | INV004     | -          | $0.00          | Excluded  | Due date too old    |
```

---

### 実装ファイル一覧

**フロントエンド**:
- `frontend/src/pages/app/Results.tsx` - 結果一覧画面コンポーネント
- `frontend/src/components/Results/ResultsTable.tsx` - 結果テーブルコンポーネント
- `frontend/src/components/Results/FilterPanel.tsx` - フィルタパネル
- `frontend/src/components/Results/SearchBar.tsx` - 検索バー
- `frontend/src/components/Results/SummaryBar.tsx` - サマリバー
- `frontend/src/components/Results/ResultDetailModal.tsx` - 詳細モーダル
- `frontend/src/components/Results/StatusBadge.tsx` - ステータスバッジ
- `frontend/src/services/resultsService.ts` - 結果取得サービス
- `frontend/src/types/results.ts` - 結果データ型定義
- `frontend/src/hooks/useResults.ts` - 結果表示フック
- `frontend/src/hooks/useFilter.ts` - フィルタフック

**バックエンド**（存在する場合）:
- `backend/app/api/routes/results.py` - 結果取得API
- `backend/app/services/results_service.py` - 結果取得ロジック

---

## 5. エクスポート機能

### 概要

照合結果をExcel形式でダウンロードする機能。主要な照合結果と例外一覧を別シートで出力。

**関連画面**:
- Export（出力）

**関連機能**:
- F-401（結果Excelダウンロード）
- F-402（例外一覧の出力）
- F-403（出力件数の事前表示）

---

### ルーティング設計

| ルート | HTTP | ルート名 | ミドルウェア | 説明 |
|---|---|---|---|
| `/app/export` | GET | `app.export` | `authRequired` | エクスポート画面 |
| `/api/export` | POST | `api.export.create` | `authRequired` | エクスポート生成API |
| `/api/export/:id` | GET | `api.export.download` | `authRequired` | エクスポートダウンロードAPI |

**画面遷移**:
- エクスポート画面は `/app/results` から遷移、または結果画面内のモーダルとして表示

---

### 必要なフォーム

#### Export画面

**エクスポート設定フォーム**:
- **フィールド1**: Include Matched Records
  - タイプ: `checkbox`
  - デフォルト: checked

- **フィールド2**: Include Partial Records
  - タイプ: `checkbox`
  - デフォルト: checked

- **フィールド3**: Include Unmatched Records
  - タイプ: `checkbox`
  - デフォルト: checked

- **フィールド4**: Include Excluded Records
  - タイプ: `checkbox`
  - デフォルト: checked

- **フィールド5**: Export Format
  - タイプ: `select`
  - オプション: Single Sheet, Multiple Sheets
  - デフォルト: Multiple Sheets

**出力件数表示**:
- 選択されたレコード件数を事前表示

---

### テンプレート

#### Export画面 (`/app/export`)

```typescript
// 主要なUI要素
- ページタイトル: "Export Results"
- エクスポート設定フォーム
  - ステータス別のチェックボックス
  - Export Format 選択
- 出力件数表示
  - "Total records to export: 1,234"
  - ステータス別件数内訳
- エクスポートボタン: "Generate Excel File"
- 進捗表示（生成中）
  - "Generating Excel file... [████████░░] 80%"
- ダウンロードボタン（生成完了後）
  - "Download Excel File"
- 戻るボタン: "Back to Results"
```

**Excel出力形式**:
- **Sheet 1: Matched Results**
  - Customer Number, Invoice No, Payment ID, Applied Amount, Status
- **Sheet 2: Partial Results**
  - Customer Number, Invoice No, Payment ID, Applied Amount, Unapplied Amount, Outstanding Amount, Status
- **Sheet 3: Unmatched Records**
  - Payment ID or Invoice No, Payer Name, Amount, Reason Code, Reason Message
- **Sheet 4: Excluded Records**
  - Invoice No, Customer Number, Due Date, Reason Code, Reason Message

---

### 実装ファイル一覧

**フロントエンド**:
- `frontend/src/pages/app/Export.tsx` - エクスポート画面コンポーネント
- `frontend/src/components/Export/ExportButton.tsx` - エクスポートボタン（結果画面用）
- `frontend/src/components/Export/ExportSettings.tsx` - エクスポート設定フォーム
- `frontend/src/components/Export/ExportProgress.tsx` - エクスポート進捗表示
- `frontend/src/services/exportService.ts` - エクスポートサービス
- `frontend/src/utils/excelExporter.ts` - Excel出力ユーティリティ
- `frontend/src/types/export.ts` - エクスポート関連型定義
- `frontend/src/hooks/useExport.ts` - エクスポートフック

**バックエンド**（存在する場合）:
- `backend/app/api/routes/export.py` - エクスポートAPI
- `backend/app/services/export_service.py` - エクスポートロジック

---

## 6. セッション管理機能

### 概要

ブラウザ内のセッションデータを管理する機能。データのクリア、セッション情報の表示を行う。

**関連画面**:
- Session Management（セッション/データ消去）

**関連機能**:
- F-501（英語UI/メッセージ）

---

### ルーティング設計

| ルート | HTTP | ルート名 | ミドルウェア | 説明 |
|---|---|---|---|
| `/app/session` | GET | `app.session` | `authRequired` | セッション管理画面 |
| `/api/session/clear` | POST | `api.session.clear` | `authRequired` | セッションデータ消去API |
| `/api/session/info` | GET | `api.session.info` | `authRequired` | セッション情報取得API |

---

### 必要なフォーム

#### Session Management画面

**データ消去フォーム**:
- **確認メッセージ**: "Are you sure you want to clear all session data?"
- **消去ボタン**: "Clear All Data"
- **キャンセルボタン**: "Cancel"

---

### テンプレート

#### Session Management画面 (`/app/session`)

```typescript
// 主要なUI要素
- ページタイトル: "Session Management"
- セッション情報表示
  - "Current session data:"
  - "Payment records: 1,234"
  - "Invoice records: 987"
  - "Match results: 1"
  - "Last updated: 2024-01-15 10:30:00"
- 注意事項
  - "⚠️ All data is processed in-memory only."
  - "⚠️ No data is stored on the server."
  - "⚠️ Data will be cleared when the browser is closed."
- データ消去セクション
  - 確認メッセージ
  - "Clear All Data" ボタン
  - "Cancel" ボタン
- 戻るボタン: "Back to Results"
```

---

### 実装ファイル一覧

**フロントエンド**:
- `frontend/src/pages/app/Session.tsx` - セッション管理画面コンポーネント
- `frontend/src/components/Session/SessionInfo.tsx` - セッション情報表示
- `frontend/src/components/Session/ClearDataButton.tsx` - データ消去ボタン
- `frontend/src/services/sessionService.ts` - セッション管理サービス
- `frontend/src/store/sessionStore.ts` - セッション状態管理（Zustand/Redux等）
- `frontend/src/hooks/useSession.ts` - セッション管理フック

**バックエンド**（存在する場合）:
- `backend/app/api/routes/session.py` - セッションAPI

---

## 7. 管理機能（任意）

### 概要

システム設定やルール設定を管理する機能。管理者のみがアクセス可能。

**関連画面**:
- Admin / Settings

**関連機能**:
- F-103（期限フィルタ設定）
- F-501（英語UI/メッセージ）

---

### ルーティング設計

| ルート | HTTP | ルート名 | ミドルウェア | 説明 |
|---|---|---|---|
| `/app/admin/settings` | GET | `app.admin.settings` | `authRequired` + `adminOnly` | 管理設定画面 |
| `/api/admin/settings` | GET | `api.admin.settings` | `authRequired` + `adminOnly` | 設定取得API |
| `/api/admin/settings` | PUT | `api.admin.settings` | `authRequired` + `adminOnly` | 設定更新API |

---

### 必要なフォーム

#### Admin / Settings画面

**システム設定フォーム**:
- **フィールド1**: Default Due Date Filter Threshold
  - タイプ: `number`
  - デフォルト: 2（ヶ月）
  - 範囲: 0-120
  - 説明: "Default threshold for excluding old invoices"

- **フィールド2**: Default Locale
  - タイプ: `select`
  - オプション: en, ja, en-US
  - デフォルト: en

- **フィールド3**: Supported Browsers
  - タイプ: `text`
  - プレースホルダー: "Chrome, Edge, Safari"

**ルール設定フォーム**（オプション）:
- **フィールド1**: Matching Rule Name
  - タイプ: `text`
  - 必須: Yes

- **フィールド2**: Enable FIFO
  - タイプ: `checkbox`
  - デフォルト: checked

- **フィールド3**: Amount Tolerance
  - タイプ: `number`
  - デフォルト: 0.00
  - 範囲: >= 0

---

### テンプレート

#### Admin / Settings画面 (`/app/admin/settings`)

```typescript
// 主要なUI要素
- ページタイトル: "System Settings"
- タブまたはセクション
  - "System Settings"
  - "Matching Rules"
  - "Normalization Rules"
- システム設定フォーム
  - Default Due Date Filter Threshold
  - Default Locale
  - Supported Browsers
- 保存ボタン: "Save Settings"
- キャンセルボタン: "Cancel"
- 戻るボタン: "Back to Results"
```

---

### 実装ファイル一覧

**フロントエンド**:
- `frontend/src/pages/app/admin/Settings.tsx` - 管理設定画面コンポーネント
- `frontend/src/components/Admin/SettingsForm.tsx` - 設定フォーム
- `frontend/src/components/Admin/MatchingRuleForm.tsx` - 照合ルール設定フォーム
- `frontend/src/components/Admin/NormalizationRuleForm.tsx` - 正規化ルール設定フォーム
- `frontend/src/services/adminService.ts` - 管理サービス
- `frontend/src/hooks/useAdmin.ts` - 管理機能フック

**バックエンド**（存在する場合）:
- `backend/app/api/routes/admin.py` - 管理API
- `backend/app/services/admin_service.py` - 管理ロジック

---

## 8. 公開ページ機能

### 概要

認証不要でアクセス可能な公開ページ。アプリの概要、利用手順、ヘルプ情報を提供。

**関連画面**:
- Landing / Overview
- Help / Data format guide

**関連機能**:
- F-501（英語UI/メッセージ）

---

### ルーティング設計

| ルート | HTTP | ルート名 | ミドルウェア | 説明 |
|---|---|---|---|
| `/` | GET | `public.landing` | `public` | ランディングページ |
| `/help` | GET | `public.help` | `public` | ヘルプ・データ形式ガイド |

---

### 必要なフォーム

#### Landing / Overview画面
- **フォーム**: なし

#### Help / Data format guide画面
- **フォーム**: なし

---

### テンプレート

#### Landing / Overview画面 (`/`)

```typescript
// 主要なUI要素
- アプリロゴ
- タイトル: "Payment Reconciliation Application"
- 概要説明
  - "Automate payment reconciliation with intelligent matching"
  - "Process data securely in your browser"
- 主要機能の説明
  - "Upload Excel files"
  - "Automatic matching with FIFO logic"
  - "Export results"
- "Get Started" ボタン → `/auth/sign-in`
- "Learn More" リンク → `/help`
```

#### Help / Data format guide画面 (`/help`)

```typescript
// 主要なUI要素
- ページタイトル: "Help & Data Format Guide"
- セクション1: "Required Excel Columns"
  - Payment File 必須列一覧
  - Invoice File 必須列一覧
- セクション2: "Data Format Examples"
  - Payment File サンプル
  - Invoice File サンプル
- セクション3: "Common Errors"
  - エラーメッセージと解決方法
- セクション4: "How to Use"
  - 利用手順（ステップバイステップ）
- 戻るリンク: "Back to Home"
```

---

### 実装ファイル一覧

**フロントエンド**:
- `frontend/src/pages/public/Landing.tsx` - ランディングページコンポーネント
- `frontend/src/pages/public/Help.tsx` - ヘルプページコンポーネント
- `frontend/src/components/public/FeatureCard.tsx` - 機能カードコンポーネント
- `frontend/src/components/public/DataFormatTable.tsx` - データ形式テーブル
- `frontend/src/components/public/ErrorGuide.tsx` - エラーガイド

---

## 機能間の画面遷移フロー

```
[公開ページ]
  Landing → Sign-in → [認証必須ページ]
  Help

[認証必須ページ]
  Upload & Validate → Matching Run → Results → Export
                      ↓              ↓
                  Session Management
                      ↓
                  Admin / Settings (管理者のみ)
```

---

## 共通コンポーネント

### レイアウトコンポーネント

- `frontend/src/components/layout/Header.tsx` - ヘッダー（ナビゲーション）
- `frontend/src/components/layout/Sidebar.tsx` - サイドバー（認証必須ページ用）
- `frontend/src/components/layout/Footer.tsx` - フッター
- `frontend/src/components/layout/ErrorBoundary.tsx` - エラーバウンダリ

### 共通UIコンポーネント

- `frontend/src/components/common/Button.tsx` - ボタンコンポーネント
- `frontend/src/components/common/Modal.tsx` - モーダルコンポーネント
- `frontend/src/components/common/Table.tsx` - テーブルコンポーネント
- `frontend/src/components/common/Spinner.tsx` - ローディングスピナー
- `frontend/src/components/common/ErrorMessage.tsx` - エラーメッセージ表示

---

## 関連ドキュメント

- [要件定義書](requirements.md)
- [機能一覧](features.md)
- [ユーザーストーリー](user_stories.md)
- [データベース設計書](database_design.md)

