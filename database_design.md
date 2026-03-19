# 支払い照合アプリ データベース設計書

> データベース: PostgreSQL / MySQL 等のRDBMSを想定  
> 日付型: TIMESTAMP / DATETIME を使用  
> 言語: 英語（UI/システム言語）

---

## 目次

1. [テーブル一覧](#テーブル一覧)
2. [マスタデータ](#マスタデータ)
3. [トランザクションデータ](#トランザクションデータ)
4. [インデックス一覧](#インデックス一覧)
5. [バリデーションルール](#バリデーションルール)
6. [外部キー制約](#外部キー制約)
7. [シーダーデータ](#シーダーデータ)

---

## テーブル一覧

### マスタデータ（8テーブル）

- CUSTOMER（顧客マスタ）
- NORMALIZATION_RULE（正規化ルール）
- MATCHING_RULE（照合ルール）
- DUE_DATE_FILTER_SETTING（期限フィルタ設定）
- APP_USER（ユーザー）
- ROLE（ロール）
- SYSTEM_SETTING（システム設定）
- USER_ROLES（ユーザー・ロール中間テーブル）

### トランザクションデータ（8テーブル）

- PAYMENT（支払い・入金データ）
- INVOICE（請求書）
- MATCH_RESULT（照合結果ヘッダ）
- ALLOCATION（充当明細）
- EXCEPTION_ITEM（例外・未一致/部分一致レコード）
- EXCLUSION_RECORD（除外情報）
- MANUAL_ADJUSTMENT（手動補正履歴）
- AUDIT_LOG（監査ログ）

---

## マスタデータ

### CUSTOMER（顧客マスタ）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| customer_id | VARCHAR(36) / UUID | NO | UUID生成 | PRIMARY KEY | 顧客ID（UUID） |
| customer_number | VARCHAR(50) | NO | - | UNIQUE, NOT NULL | 顧客番号（ビジネスキー） |
| name_full | VARCHAR(200) | NO | - | NOT NULL | 正式名称 |
| name_short | VARCHAR(100) | YES | NULL | - | 略称 |
| legal_form | VARCHAR(50) | YES | NULL | - | 法人格種別（株式会社、Co., Ltd. 等） |
| normalized_name | VARCHAR(200) | NO | - | NOT NULL, INDEX | 正規化済み名義（照合用） |
| country | VARCHAR(2) | YES | NULL | - | 国コード（ISO 3166-1 alpha-2） |
| currency | VARCHAR(3) | NO | 'JPY' | NOT NULL | 通貨コード（ISO 4217） |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NO | CURRENT_TIMESTAMP ON UPDATE | NOT NULL | 更新日時 |

**インデックス**:
- `customer_number` (UNIQUE)
- `normalized_name` (INDEX)
- `created_at` (INDEX)

---

### NORMALIZATION_RULE（正規化ルール）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| normalization_rule_id | VARCHAR(36) / UUID | NO | UUID生成 | PRIMARY KEY | 正規化ルールID |
| name | VARCHAR(100) | NO | - | NOT NULL, UNIQUE | ルール名 |
| description | TEXT | YES | NULL | - | 説明 |
| legal_suffix_patterns | JSON / TEXT | NO | '[]' | NOT NULL | 法人格表記パターン（JSON配列） |
| replace_rules | JSON / TEXT | NO | '[]' | NOT NULL | 置換ルール（全角半角・記号除去等、JSON） |
| is_active | BOOLEAN | NO | TRUE | NOT NULL | 有効フラグ |
| effective_from | DATE | NO | CURRENT_DATE | NOT NULL | 適用開始日 |
| effective_to | DATE | YES | NULL | - | 適用終了日（NULL=無期限） |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NO | CURRENT_TIMESTAMP ON UPDATE | NOT NULL | 更新日時 |

**インデックス**:
- `name` (UNIQUE)
- `is_active`, `effective_from`, `effective_to` (複合INDEX)

---

### MATCHING_RULE（照合ルール）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| matching_rule_id | VARCHAR(36) / UUID | NO | UUID生成 | PRIMARY KEY | 照合ルールID |
| normalization_rule_id | VARCHAR(36) / UUID | YES | NULL | FOREIGN KEY → NORMALIZATION_RULE | 参照する正規化ルールID |
| name | VARCHAR(100) | NO | - | NOT NULL, UNIQUE | ルール名 |
| description | TEXT | YES | NULL | - | 説明 |
| key_priority | VARCHAR(200) | NO | 'CustomerNumber, NormalizedName, RefNo' | NOT NULL | キー優先順位（カンマ区切り） |
| enable_fifo | BOOLEAN | NO | TRUE | NOT NULL | FIFO有効フラグ |
| amount_tolerance | DECIMAL(10,2) | NO | 0.00 | NOT NULL, CHECK (>= 0) | 金額許容差 |
| rounding_rule | VARCHAR(20) | NO | 'ROUND' | NOT NULL, CHECK (IN ('ROUND', 'FLOOR', 'CEIL')) | 端数処理ルール |
| allow_one_to_many | BOOLEAN | NO | TRUE | NOT NULL | One-to-Many分割充当許可 |
| is_active | BOOLEAN | NO | TRUE | NOT NULL | 有効フラグ |
| effective_from | DATE | NO | CURRENT_DATE | NOT NULL | 適用開始日 |
| effective_to | DATE | YES | NULL | - | 適用終了日 |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NO | CURRENT_TIMESTAMP ON UPDATE | NOT NULL | 更新日時 |

**インデックス**:
- `name` (UNIQUE)
- `normalization_rule_id` (INDEX)
- `is_active`, `effective_from` (複合INDEX)

---

### DUE_DATE_FILTER_SETTING（期限フィルタ設定）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| due_date_filter_id | VARCHAR(36) / UUID | NO | UUID生成 | PRIMARY KEY | 期限フィルタ設定ID |
| name | VARCHAR(100) | NO | - | NOT NULL, UNIQUE | 設定名 |
| description | TEXT | YES | NULL | - | 説明 |
| months_threshold | INTEGER | NO | 2 | NOT NULL, CHECK (>= 0) | 除外閾値（何ヶ月前まで対象か） |
| editable_on_ui | BOOLEAN | NO | TRUE | NOT NULL | UIで編集可能フラグ |
| is_active | BOOLEAN | NO | TRUE | NOT NULL | 有効フラグ |
| effective_from | DATE | NO | CURRENT_DATE | NOT NULL | 適用開始日 |
| effective_to | DATE | YES | NULL | - | 適用終了日 |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NO | CURRENT_TIMESTAMP ON UPDATE | NOT NULL | 更新日時 |

**インデックス**:
- `name` (UNIQUE)
- `is_active` (INDEX)

---

### APP_USER（ユーザー）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| user_id | VARCHAR(36) / UUID | NO | UUID生成 | PRIMARY KEY | ユーザーID |
| email | VARCHAR(255) | NO | - | NOT NULL, UNIQUE | メールアドレス |
| display_name | VARCHAR(100) | NO | - | NOT NULL | 表示名 |
| locale | VARCHAR(10) | NO | 'en' | NOT NULL | ロケール（en, ja 等） |
| is_active | BOOLEAN | NO | TRUE | NOT NULL | 有効フラグ |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NO | CURRENT_TIMESTAMP ON UPDATE | NOT NULL | 更新日時 |

**インデックス**:
- `email` (UNIQUE)
- `is_active` (INDEX)

---

### ROLE（ロール）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| role_id | VARCHAR(36) / UUID | NO | UUID生成 | PRIMARY KEY | ロールID |
| code | VARCHAR(50) | NO | - | NOT NULL, UNIQUE | ロールコード（例: OPERATOR, ADMIN） |
| name | VARCHAR(100) | NO | - | NOT NULL | ロール名 |
| description | TEXT | YES | NULL | - | 説明 |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NO | CURRENT_TIMESTAMP ON UPDATE | NOT NULL | 更新日時 |

**インデックス**:
- `code` (UNIQUE)

---

### SYSTEM_SETTING（システム設定）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| system_setting_id | VARCHAR(36) / UUID | NO | UUID生成 | PRIMARY KEY | システム設定ID |
| default_locale | VARCHAR(10) | NO | 'en' | NOT NULL | デフォルトロケール |
| supported_browsers | VARCHAR(200) | YES | NULL | - | 対応ブラウザ（カンマ区切り） |
| default_due_months | INTEGER | NO | 2 | NOT NULL | デフォルト期限除外閾値（月） |
| security_policy_note | TEXT | YES | NULL | - | セキュリティポリシー注意事項 |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NO | CURRENT_TIMESTAMP ON UPDATE | NOT NULL | 更新日時 |

**制約**: システム全体で1レコードのみ（アプリケーション側で制御、またはCHECK制約）

---

### USER_ROLES（ユーザー・ロール中間テーブル）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| user_id | VARCHAR(36) / UUID | NO | - | PRIMARY KEY, FOREIGN KEY → APP_USER | ユーザーID |
| role_id | VARCHAR(36) / UUID | NO | - | PRIMARY KEY, FOREIGN KEY → ROLE | ロールID |
| assigned_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL | 割当日時 |

**インデックス**:
- `(user_id, role_id)` (PRIMARY KEY)
- `user_id` (INDEX)
- `role_id` (INDEX)

---

## トランザクションデータ

### PAYMENT（支払い・入金データ）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| payment_id | VARCHAR(36) / UUID | NO | UUID生成 | PRIMARY KEY | 支払いID |
| customer_id | VARCHAR(36) / UUID | YES | NULL | FOREIGN KEY → CUSTOMER | 顧客ID（名義確定後） |
| payment_date | DATE | NO | - | NOT NULL | 支払日 |
| amount | DECIMAL(15,2) | NO | - | NOT NULL, CHECK (> 0) | 支払金額 |
| currency | VARCHAR(3) | NO | 'JPY' | NOT NULL | 通貨コード |
| payer_name | VARCHAR(200) | NO | - | NOT NULL | 支払人名義（生データ） |
| normalized_payer_name | VARCHAR(200) | NO | - | NOT NULL, INDEX | 正規化済み支払人名義 |
| reference_number | VARCHAR(100) | YES | NULL | - | 参照番号 |
| source_file_name | VARCHAR(255) | YES | NULL | - | 元ファイル名 |
| status | VARCHAR(20) | NO | 'raw' | NOT NULL, CHECK (IN ('raw', 'processed', 'matched', 'exception')) | ステータス |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NO | CURRENT_TIMESTAMP ON UPDATE | NOT NULL | 更新日時 |

**インデックス**:
- `customer_id` (INDEX)
- `normalized_payer_name` (INDEX)
- `payment_date` (INDEX)
- `status` (INDEX)
- `customer_id`, `payment_date` (複合INDEX)
- `status`, `payment_date` (複合INDEX)

---

### INVOICE（請求書）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| invoice_id | VARCHAR(36) / UUID | NO | UUID生成 | PRIMARY KEY | 請求書ID |
| invoice_no | VARCHAR(100) | NO | - | NOT NULL, UNIQUE | 請求書番号（ビジネスキー） |
| customer_id | VARCHAR(36) / UUID | NO | - | NOT NULL, FOREIGN KEY → CUSTOMER | 顧客ID |
| invoice_date | DATE | NO | - | NOT NULL | 請求日 |
| due_date | DATE | NO | - | NOT NULL, INDEX | 支払期限 |
| amount | DECIMAL(15,2) | NO | - | NOT NULL, CHECK (> 0) | 請求金額 |
| currency | VARCHAR(3) | NO | 'JPY' | NOT NULL | 通貨コード |
| status | VARCHAR(20) | NO | 'open' | NOT NULL, CHECK (IN ('open', 'paid', 'partial', 'overdue', 'excluded')) | ステータス |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NO | CURRENT_TIMESTAMP ON UPDATE | NOT NULL | 更新日時 |

**インデックス**:
- `invoice_no` (UNIQUE)
- `customer_id` (INDEX)
- `due_date` (INDEX)
- `status` (INDEX)
- `customer_id`, `due_date` (複合INDEX)
- `status`, `due_date` (複合INDEX)

---

### MATCH_RESULT（照合結果ヘッダ）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| match_result_id | VARCHAR(36) / UUID | NO | UUID生成 | PRIMARY KEY | 照合結果ID |
| matching_rule_id | VARCHAR(36) / UUID | NO | - | NOT NULL, FOREIGN KEY → MATCHING_RULE | 使用した照合ルールID |
| due_date_filter_id | VARCHAR(36) / UUID | NO | - | NOT NULL, FOREIGN KEY → DUE_DATE_FILTER_SETTING | 使用した期限フィルタID |
| executed_by_user_id | VARCHAR(36) / UUID | NO | - | NOT NULL, FOREIGN KEY → APP_USER | 実行ユーザーID |
| executed_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL, INDEX | 実行日時 |
| payments_count | INTEGER | NO | 0 | NOT NULL, CHECK (>= 0) | 処理支払い件数 |
| invoices_count | INTEGER | NO | 0 | NOT NULL, CHECK (>= 0) | 処理請求書件数 |
| total_payment_amount | DECIMAL(15,2) | NO | 0.00 | NOT NULL | 合計支払金額 |
| total_invoice_amount | DECIMAL(15,2) | NO | 0.00 | NOT NULL | 合計請求金額 |
| status | VARCHAR(20) | NO | 'pending' | NOT NULL, CHECK (IN ('pending', 'running', 'success', 'failed', 'partial')) | ステータス |
| notes | TEXT | YES | NULL | - | 備考 |

**インデックス**:
- `executed_by_user_id` (INDEX)
- `executed_at` (INDEX)
- `status` (INDEX)
- `matching_rule_id` (INDEX)
- `due_date_filter_id` (INDEX)
- `executed_by_user_id`, `executed_at` (複合INDEX)
- `status`, `executed_at` (複合INDEX)

---

### ALLOCATION（充当明細）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| allocation_id | VARCHAR(36) / UUID | NO | UUID生成 | PRIMARY KEY | 充当ID |
| match_result_id | VARCHAR(36) / UUID | NO | - | NOT NULL, FOREIGN KEY → MATCH_RESULT | 照合結果ID |
| payment_id | VARCHAR(36) / UUID | NO | - | NOT NULL, FOREIGN KEY → PAYMENT | 支払いID |
| invoice_id | VARCHAR(36) / UUID | NO | - | NOT NULL, FOREIGN KEY → INVOICE | 請求書ID |
| allocation_order | INTEGER | NO | - | NOT NULL | 充当順序（FIFO順） |
| applied_amount | DECIMAL(15,2) | NO | - | NOT NULL, CHECK (> 0) | 充当金額 |
| payment_remaining_after | DECIMAL(15,2) | NO | 0.00 | NOT NULL, CHECK (>= 0) | 充当後の支払い残額 |
| invoice_remaining_after | DECIMAL(15,2) | NO | 0.00 | NOT NULL, CHECK (>= 0) | 充当後の請求書残額 |
| status | VARCHAR(20) | NO | 'matched' | NOT NULL, CHECK (IN ('matched', 'partial')) | ステータス |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL | 作成日時 |

**インデックス**:
- `match_result_id` (INDEX)
- `payment_id` (INDEX)
- `invoice_id` (INDEX)
- `status` (INDEX)
- `match_result_id`, `allocation_order` (複合INDEX)
- `payment_id`, `invoice_id` (複合INDEX)

**ユニーク制約**: `(payment_id, invoice_id, match_result_id)` は実務上重複しない想定（必要ならUNIQUE制約）

---

### EXCEPTION_ITEM（例外・未一致/部分一致レコード）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| exception_item_id | VARCHAR(36) / UUID | NO | UUID生成 | PRIMARY KEY | 例外ID |
| match_result_id | VARCHAR(36) / UUID | NO | - | NOT NULL, FOREIGN KEY → MATCH_RESULT | 照合結果ID |
| payment_id | VARCHAR(36) / UUID | YES | NULL | FOREIGN KEY → PAYMENT | 支払いID（NULL可） |
| invoice_id | VARCHAR(36) / UUID | YES | NULL | FOREIGN KEY → INVOICE | 請求書ID（NULL可） |
| exception_type | VARCHAR(20) | NO | - | NOT NULL, CHECK (IN ('Unmatched', 'Partial', 'Excluded', 'OverUnder')) | 例外種別 |
| reason_code | VARCHAR(50) | NO | - | NOT NULL | 原因コード |
| reason_message | VARCHAR(500) | YES | NULL | - | 原因メッセージ |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL | 作成日時 |

**インデックス**:
- `match_result_id` (INDEX)
- `payment_id` (INDEX)
- `invoice_id` (INDEX)
- `exception_type` (INDEX)
- `reason_code` (INDEX)
- `exception_type`, `match_result_id` (複合INDEX)

**制約**: `payment_id` と `invoice_id` の少なくとも一方は NOT NULL

---

### EXCLUSION_RECORD（除外情報）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| exclusion_record_id | VARCHAR(36) / UUID | NO | UUID生成 | PRIMARY KEY | 除外レコードID |
| invoice_id | VARCHAR(36) / UUID | NO | - | NOT NULL, FOREIGN KEY → INVOICE | 請求書ID |
| match_result_id | VARCHAR(36) / UUID | NO | - | NOT NULL, FOREIGN KEY → MATCH_RESULT | 照合結果ID |
| rule_version | VARCHAR(50) | YES | NULL | - | ルールバージョン（スナップショット） |
| reason_code | VARCHAR(50) | NO | - | NOT NULL | 除外理由コード（例: DueDateTooOld） |
| reason_message | VARCHAR(500) | YES | NULL | - | 除外理由メッセージ |
| excluded_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL | 除外日時 |

**インデックス**:
- `invoice_id` (INDEX)
- `match_result_id` (INDEX)
- `reason_code` (INDEX)

---

### MANUAL_ADJUSTMENT（手動補正履歴）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| manual_adjustment_id | VARCHAR(36) / UUID | NO | UUID生成 | PRIMARY KEY | 手動補正ID |
| match_result_id | VARCHAR(36) / UUID | NO | - | NOT NULL, FOREIGN KEY → MATCH_RESULT | 照合結果ID |
| payment_id | VARCHAR(36) / UUID | NO | - | NOT NULL, FOREIGN KEY → PAYMENT | 支払いID |
| invoice_id | VARCHAR(36) / UUID | NO | - | NOT NULL, FOREIGN KEY → INVOICE | 請求書ID |
| user_id | VARCHAR(36) / UUID | NO | - | NOT NULL, FOREIGN KEY → APP_USER | 補正ユーザーID |
| applied_amount_before | DECIMAL(15,2) | NO | - | NOT NULL, CHECK (>= 0) | 補正前充当額 |
| applied_amount_after | DECIMAL(15,2) | NO | - | NOT NULL, CHECK (>= 0) | 補正後充当額 |
| comment | TEXT | YES | NULL | - | 補正コメント |
| adjusted_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL, INDEX | 補正日時 |

**インデックス**:
- `match_result_id` (INDEX)
- `payment_id` (INDEX)
- `invoice_id` (INDEX)
- `user_id` (INDEX)
- `adjusted_at` (INDEX)
- `match_result_id`, `adjusted_at` (複合INDEX)

---

### AUDIT_LOG（監査ログ）

| カラム名 | データ型 | NULL | デフォルト | 制約 | 説明 |
|---|---|:---:|:---:|---|:---|
| audit_log_id | VARCHAR(36) / UUID | NO | UUID生成 | PRIMARY KEY | 監査ログID |
| user_id | VARCHAR(36) / UUID | YES | NULL | FOREIGN KEY → APP_USER | ユーザーID（NULL=システム） |
| match_result_id | VARCHAR(36) / UUID | YES | NULL | FOREIGN KEY → MATCH_RESULT | 照合結果ID（該当時） |
| entity_type | VARCHAR(50) | NO | - | NOT NULL | 対象エンティティ種別 |
| entity_id | VARCHAR(36) | YES | NULL | - | 対象エンティティID |
| action | VARCHAR(50) | NO | - | NOT NULL, CHECK (IN ('CREATE', 'UPDATE', 'DELETE', 'EXPORT', 'RUN_MATCHING', 'CLEAR_SESSION')) | アクション種別 |
| detail | JSON / TEXT | YES | NULL | - | 詳細情報（JSON） |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | NOT NULL, INDEX | 作成日時 |

**インデックス**:
- `user_id` (INDEX)
- `match_result_id` (INDEX)
- `entity_type`, `entity_id` (複合INDEX)
- `action` (INDEX)
- `created_at` (INDEX)
- `user_id`, `created_at` (複合INDEX)
- `action`, `created_at` (複合INDEX)

**パーティション**: 大量データ想定時は `created_at` で月次パーティションを検討

---

## インデックス一覧

### 優先度別インデックス

#### 必須（PRIMARY KEY, UNIQUE, 外部キー）

すべてのテーブルで PRIMARY KEY と UNIQUE 制約、外部キー（FK）は自動的にインデックスが作成される。

#### 高優先度（WHERE句で頻繁に使用、JOINで使用）

- CUSTOMER: `normalized_name`
- PAYMENT: `customer_id`, `normalized_payer_name`, `payment_date`, `status`
- INVOICE: `customer_id`, `due_date`, `status`
- MATCH_RESULT: `executed_by_user_id`, `executed_at`, `status`
- ALLOCATION: `match_result_id`, `payment_id`, `invoice_id`
- EXCEPTION_ITEM: `match_result_id`, `exception_type`
- MANUAL_ADJUSTMENT: `match_result_id`, `user_id`
- AUDIT_LOG: `user_id`, `created_at`

#### 中優先度（ORDER BY / GROUP BYで使用、複合インデックス）

- PAYMENT: `(customer_id, payment_date)`, `(status, payment_date)`
- INVOICE: `(customer_id, due_date)`, `(status, due_date)`
- MATCH_RESULT: `(executed_by_user_id, executed_at)`, `(status, executed_at)`
- ALLOCATION: `(match_result_id, allocation_order)`
- EXCEPTION_ITEM: `(exception_type, match_result_id)`
- MANUAL_ADJUSTMENT: `(match_result_id, adjusted_at)`
- AUDIT_LOG: `(user_id, created_at)`, `(action, created_at)`

#### 低優先度（任意、クエリパターン次第）

- PAYMENT: `reference_number`, `created_at`
- INVOICE: `invoice_date`
- EXCEPTION_ITEM: `created_at`
- EXCLUSION_RECORD: `excluded_at`

---

## バリデーションルール

### 共通ルール

- **UUID形式**: 36文字、ハイフン含む（例: `550e8400-e29b-41d4-a716-446655440000`）
- **日付形式**: `YYYY-MM-DD`（DATE型）
- **タイムスタンプ形式**: `YYYY-MM-DD HH:MM:SS`（TIMESTAMP型）
- **メール形式**: RFC 5322準拠
- **通貨コード**: ISO 4217（3文字、大文字、例: JPY, USD, EUR）
- **国コード**: ISO 3166-1 alpha-2（2文字、大文字、例: JP, US）

### テーブル別バリデーション

#### CUSTOMER

| カラム名 | バリデーションルール | 理由 |
|---|---|---|
| customer_number | - 必須、1-50文字<br>- 英数字・ハイフン・アンダースコアのみ<br>- 先頭・末尾に空白不可 | ビジネスキーの一意性・検索性 |
| name_full | - 必須、1-200文字<br>- 先頭・末尾の空白をトリム | 正式名称の必須性・表示品質 |
| normalized_name | - 必須、1-200文字<br>- 自動生成（name_fullから正規化） | 照合用の正規化名義の一貫性 |
| currency | - ISO 4217形式<br>- 定義済み値（JPY, USD, EUR等） | 通貨コードの標準化 |

#### PAYMENT

| カラム名 | バリデーションルール | 理由 |
|---|---|---|
| payment_date | - 必須、有効なDATE<br>- 過去日可（履歴データ）<br>- 未来日は警告（任意） | 支払日の必須性・妥当性 |
| amount | - 必須、DECIMAL(15,2)<br>- > 0<br>- 最大9999999999999.99 | 金額の正値・範囲 |
| payer_name | - 必須、1-200文字<br>- 先頭・末尾の空白をトリム | 支払人名義の必須性 |
| normalized_payer_name | - 必須、1-200文字<br>- 自動生成（payer_nameから正規化） | 照合用の正規化名義の一貫性 |
| status | - 'raw', 'processed', 'matched', 'exception' のいずれか | ステータスの定義済み値 |

#### INVOICE

| カラム名 | バリデーションルール | 理由 |
|---|---|---|
| invoice_no | - 必須、1-100文字<br>- UNIQUE<br>- 先頭・末尾の空白をトリム | 請求書番号の一意性・識別性 |
| invoice_date | - 必須、有効なDATE<br>- 過去日可（履歴データ） | 請求日の必須性 |
| due_date | - 必須、有効なDATE<br>- `invoice_date` <= `due_date` | 期限の必須性・論理整合性 |
| amount | - 必須、DECIMAL(15,2)<br>- > 0 | 金額の正値 |
| status | - 'open', 'paid', 'partial', 'overdue', 'excluded' のいずれか | ステータスの定義済み値 |

#### MATCH_RESULT

| カラム名 | バリデーションルール | 理由 |
|---|---|---|
| payments_count | - 必須、INTEGER<br>- >= 0 | 件数の非負 |
| invoices_count | - 必須、INTEGER<br>- >= 0 | 件数の非負 |
| total_payment_amount | - 必須、DECIMAL(15,2)<br>- >= 0 | 合計金額の非負 |
| status | - 'pending', 'running', 'success', 'failed', 'partial' のいずれか | ステータスの定義済み値 |

#### ALLOCATION

| カラム名 | バリデーションルール | 理由 |
|---|---|---|
| allocation_order | - 必須、INTEGER<br>- >= 1 | 充当順序の正値 |
| applied_amount | - 必須、DECIMAL(15,2)<br>- > 0 | 充当金額の正値 |
| payment_remaining_after | - 必須、DECIMAL(15,2)<br>- >= 0 | 残額の非負 |
| status | - 'matched', 'partial' のいずれか | ステータスの定義済み値 |

#### EXCEPTION_ITEM

| カラム名 | バリデーションルール | 理由 |
|---|---|---|
| payment_id, invoice_id | - 少なくとも一方は NOT NULL | 例外レコードの必須性 |
| exception_type | - 'Unmatched', 'Partial', 'Excluded', 'OverUnder' のいずれか | 例外種別の定義済み値 |
| reason_code | - 必須、1-50文字<br>- 定義済み値（例: NoCustomerCandidate, AmountRemaining） | 原因コードの標準化 |

#### NORMALIZATION_RULE

| カラム名 | バリデーションルール | 理由 |
|---|---|---|
| legal_suffix_patterns | - 必須、有効なJSON配列<br>- 各要素は文字列（1-50文字） | 法人格パターンの構造保証 |
| replace_rules | - 必須、有効なJSONオブジェクト | 置換ルールの構造保証 |
| effective_from, effective_to | - `effective_from` <= `effective_to`（NULL除く） | 適用期間の論理整合性 |

#### MATCHING_RULE

| カラム名 | バリデーションルール | 理由 |
|---|---|---|
| key_priority | - 必須、1-200文字<br>- カンマ区切り（例: CustomerNumber, NormalizedName, RefNo）<br>- 定義済みキー名のみ | キー優先順位の形式・妥当性 |
| amount_tolerance | - 必須、DECIMAL(10,2)<br>- >= 0 | 許容差の非負 |
| rounding_rule | - 'ROUND', 'FLOOR', 'CEIL' のいずれか | 端数処理ルールの定義済み値 |

#### APP_USER

| カラム名 | バリデーションルール | 理由 |
|---|---|---|
| email | - 必須、1-255文字<br>- 有効なメール形式（RFC 5322準拠）<br>- UNIQUE<br>- 大文字小文字を区別しない比較 | メールアドレスの形式・一意性 |
| locale | - 必須、2-10文字<br>- 定義済み値（en, ja, en-US等） | ロケールの標準化 |

---

## 外部キー制約

| 親テーブル | 子テーブル | 外部キー | 削除制約 | 理由 |
|---|---|---|---|---|
| CUSTOMER | INVOICE | invoice.customer_id | ON DELETE RESTRICT | 顧客削除で請求履歴が消えるのを防止 |
| CUSTOMER | PAYMENT | payment.customer_id | ON DELETE SET NULL | 顧客削除時も支払い履歴は保持 |
| MATCHING_RULE | MATCH_RESULT | match_result.matching_rule_id | ON DELETE RESTRICT | ルール削除で照合履歴が消えるのを防止 |
| DUE_DATE_FILTER_SETTING | MATCH_RESULT | match_result.due_date_filter_id | ON DELETE RESTRICT | 設定削除で照合履歴が消えるのを防止 |
| APP_USER | MATCH_RESULT | match_result.executed_by_user_id | ON DELETE RESTRICT | ユーザー削除で照合履歴が消えるのを防止 |
| MATCH_RESULT | ALLOCATION | allocation.match_result_id | ON DELETE CASCADE | 照合結果削除時は充当明細も削除 |
| PAYMENT | ALLOCATION | allocation.payment_id | ON DELETE RESTRICT | 支払い削除で充当履歴が消えるのを防止 |
| INVOICE | ALLOCATION | allocation.invoice_id | ON DELETE RESTRICT | 請求書削除で充当履歴が消えるのを防止 |
| MATCH_RESULT | EXCEPTION_ITEM | exception_item.match_result_id | ON DELETE CASCADE | 照合結果削除時は例外レコードも削除 |
| PAYMENT | EXCEPTION_ITEM | exception_item.payment_id | ON DELETE SET NULL | 支払い削除時も例外ログは保持 |
| INVOICE | EXCEPTION_ITEM | exception_item.invoice_id | ON DELETE SET NULL | 請求書削除時も例外ログは保持 |
| MATCH_RESULT | EXCLUSION_RECORD | exclusion_record.match_result_id | ON DELETE CASCADE | 照合結果削除時は除外レコードも削除 |
| INVOICE | EXCLUSION_RECORD | exclusion_record.invoice_id | ON DELETE RESTRICT | 請求書削除で除外履歴が消えるのを防止 |
| MATCH_RESULT | MANUAL_ADJUSTMENT | manual_adjustment.match_result_id | ON DELETE CASCADE | 照合結果削除時は補正履歴も削除 |
| PAYMENT | MANUAL_ADJUSTMENT | manual_adjustment.payment_id | ON DELETE RESTRICT | 支払い削除で補正履歴が消えるのを防止 |
| INVOICE | MANUAL_ADJUSTMENT | manual_adjustment.invoice_id | ON DELETE RESTRICT | 請求書削除で補正履歴が消えるのを防止 |
| APP_USER | MANUAL_ADJUSTMENT | manual_adjustment.user_id | ON DELETE SET NULL | ユーザー削除時も補正履歴は保持 |
| APP_USER | AUDIT_LOG | audit_log.user_id | ON DELETE SET NULL | ユーザー削除時も監査ログは保持 |
| MATCH_RESULT | AUDIT_LOG | audit_log.match_result_id | ON DELETE SET NULL | 照合結果削除時も監査ログは保持 |
| APP_USER | USER_ROLES | user_roles.user_id | ON DELETE CASCADE | ユーザー削除時はロール割当も削除 |
| ROLE | USER_ROLES | user_roles.role_id | ON DELETE RESTRICT | ロール削除で割当履歴が消えるのを防止 |
| NORMALIZATION_RULE | MATCHING_RULE | matching_rule.normalization_rule_id | ON DELETE SET NULL | 正規化ルール削除時も照合ルールは保持 |

---

## シーダーデータ

### 初期マスタデータ

以下のマスタデータは、システム初期化時に投入する必要があります。

#### ROLE（ロール）

| role_id | code | name | description |
|---|---|---|---|
| (UUID) | OPERATOR | Reconciliation Operator | 照合オペレーター（照合実行・結果確認・出力） |
| (UUID) | EXCEPTION_HANDLER | Exception Handler | 例外処理担当（未一致・部分一致の調査・対応） |
| (UUID) | ACCOUNTING_MANAGER | Accounting Manager | 経理マネージャー（承認・レビュー） |
| (UUID) | ADMIN | System Administrator | システム管理者（設定管理・ユーザー管理） |
| (UUID) | AUDITOR | Auditor | 監査担当（閲覧専用） |

#### NORMALIZATION_RULE（正規化ルール）

| normalization_rule_id | name | description | legal_suffix_patterns | replace_rules | is_active | effective_from |
|---|---|---|---|---|---|---|
| (UUID) | Default Normalization Rule | デフォルト正規化ルール（日本語・英語法人格対応） | `["株式会社", "(株)", "Co., Ltd.", "Ltd.", "Inc.", "Corp."]` | `{"fullwidth_to_halfwidth": true, "remove_spaces": true, "to_uppercase": false}` | TRUE | CURRENT_DATE |

#### MATCHING_RULE（照合ルール）

| matching_rule_id | normalization_rule_id | name | description | key_priority | enable_fifo | amount_tolerance | rounding_rule | allow_one_to_many | is_active | effective_from |
|---|---|---|---|---|---|---|---|---|---|---|
| (UUID) | (上記のUUID) | Default Matching Rule | デフォルト照合ルール（FIFO、One-to-Many対応） | `CustomerNumber, NormalizedName, RefNo` | TRUE | 0.00 | ROUND | TRUE | TRUE | CURRENT_DATE |

#### DUE_DATE_FILTER_SETTING（期限フィルタ設定）

| due_date_filter_id | name | description | months_threshold | editable_on_ui | is_active | effective_from |
|---|---|---|---|---|---|---|
| (UUID) | Default Due Date Filter | デフォルト期限フィルタ（2ヶ月前まで対象） | 2 | TRUE | TRUE | CURRENT_DATE |

#### SYSTEM_SETTING（システム設定）

| system_setting_id | default_locale | supported_browsers | default_due_months | security_policy_note |
|---|---|---|---|---|
| (UUID) | en | Chrome, Edge, Safari | 2 | All data is processed in-memory only. No data is stored on the server. Data is cleared when the browser is closed. |

#### APP_USER（ユーザー）

初期ユーザーは、SSO連携または手動登録で作成します。シーダーには含めません。

---

### シーダーデータ投入順序

1. **ROLE** → ロール定義
2. **NORMALIZATION_RULE** → 正規化ルール定義
3. **MATCHING_RULE** → 照合ルール定義（NORMALIZATION_RULEを参照）
4. **DUE_DATE_FILTER_SETTING** → 期限フィルタ設定
5. **SYSTEM_SETTING** → システム設定（1レコードのみ）

---

### シーダーデータの更新

- **ROLE**: 新規ロール追加時のみ更新
- **NORMALIZATION_RULE**: 法人格パターン追加・変更時に更新
- **MATCHING_RULE**: 照合ロジック変更時に更新
- **DUE_DATE_FILTER_SETTING**: 閾値変更時に更新
- **SYSTEM_SETTING**: システム設定変更時に更新（UPDATEのみ、INSERT不可）

---

## 補足

### データ型の注意事項

- **UUID vs VARCHAR**: UUID型が使えない場合は VARCHAR(36) を使用
- **JSON型**: PostgreSQL は JSONB、MySQL 5.7+ は JSON、それ以前は TEXT
- **TIMESTAMP**: タイムゾーン考慮が必要な場合は TIMESTAMPTZ（PostgreSQL）を使用
- **CHECK制約**: データベースによっては ENUM 型の使用も検討

### パフォーマンス考慮

- インデックスは更新コストがかかるため、過剰な追加は避ける
- 実際のクエリパターンに基づいて調整
- EXPLAIN / クエリプランで効果を確認

### セキュリティ考慮

- 個人情報（PII）を含むデータは暗号化を検討
- 監査ログは改ざん防止のため、別ストレージへの保存を検討
- データベースアクセスは最小権限の原則に従う

---

## 関連ドキュメント

- [ER図](er_diagram.md)
- [リレーションシップ設計](relationships.md)
- [エンティティ一覧](entities.md)

