# 支払い照合アプリ ER図

```mermaid
erDiagram

  %% ================
  %% Master entities
  %% ================

  CUSTOMER {
    string  customer_id PK
    string  customer_number
    string  name_full
    string  name_short
    string  legal_form
    string  normalized_name
    string  country
    string  currency
    string  created_at
    string  updated_at
  }

  NORMALIZATION_RULE {
    string  normalization_rule_id PK
    string  name
    string  description
    string  legal_suffix_patterns
    string  replace_rules
    boolean is_active
    string  effective_from
    string  effective_to
    string  created_at
    string  updated_at
  }

  MATCHING_RULE {
    string  matching_rule_id PK
    string  normalization_rule_id FK
    string  name
    string  description
    string  key_priority
    boolean enable_fifo
    float   amount_tolerance
    string  rounding_rule
    boolean allow_one_to_many
    boolean is_active
    string  effective_from
    string  effective_to
    string  created_at
    string  updated_at
  }

  DUE_DATE_FILTER_SETTING {
    string  due_date_filter_id PK
    string  name
    string  description
    int     months_threshold
    boolean editable_on_ui
    boolean is_active
    string  effective_from
    string  effective_to
    string  created_at
    string  updated_at
  }

  APP_USER {
    string  user_id PK
    string  email
    string  display_name
    string  locale
    boolean is_active
    string  created_at
    string  updated_at
  }

  ROLE {
    string  role_id PK
    string  code
    string  name
    string  description
    string  created_at
    string  updated_at
  }

  SYSTEM_SETTING {
    string  system_setting_id PK
    string  default_locale
    string  supported_browsers
    int     default_due_months
    string  security_policy_note
    string  created_at
    string  updated_at
  }

  USER_ROLES {
    string  user_id PK_FK
    string  role_id PK_FK
    string  assigned_at
  }

  %% =====================
  %% Transaction entities
  %% =====================

  PAYMENT {
    string  payment_id PK
    string  customer_id FK
    string  payment_date
    float   amount
    string  currency
    string  payer_name
    string  normalized_payer_name
    string  reference_number
    string  source_file_name
    string  status
    string  created_at
    string  updated_at
  }

  INVOICE {
    string  invoice_id PK
    string  invoice_no
    string  customer_id FK
    string  invoice_date
    string  due_date
    float   amount
    string  currency
    string  status
    string  created_at
    string  updated_at
  }

  MATCH_RESULT {
    string  match_result_id PK
    string  matching_rule_id FK
    string  due_date_filter_id FK
    string  executed_by_user_id FK
    string  executed_at
    int     payments_count
    int     invoices_count
    float   total_payment_amount
    float   total_invoice_amount
    string  status
    string  notes
  }

  ALLOCATION {
    string  allocation_id PK
    string  match_result_id FK
    string  payment_id FK
    string  invoice_id FK
    int     allocation_order
    float   applied_amount
    float   payment_remaining_after
    float   invoice_remaining_after
    string  status
    string  created_at
  }

  EXCEPTION_ITEM {
    string  exception_item_id PK
    string  match_result_id FK
    string  payment_id FK
    string  invoice_id FK
    string  exception_type
    string  reason_code
    string  reason_message
    string  created_at
  }

  EXCLUSION_RECORD {
    string  exclusion_record_id PK
    string  invoice_id FK
    string  match_result_id FK
    string  rule_version
    string  reason_code
    string  reason_message
    string  excluded_at
  }

  MANUAL_ADJUSTMENT {
    string  manual_adjustment_id PK
    string  match_result_id FK
    string  payment_id FK
    string  invoice_id FK
    string  user_id FK
    float   applied_amount_before
    float   applied_amount_after
    string  comment
    string  adjusted_at
  }

  AUDIT_LOG {
    string  audit_log_id PK
    string  user_id FK
    string  match_result_id FK
    string  entity_type
    string  entity_id
    string  action
    string  detail
    string  created_at
  }

  %% =====================
  %% Relationships
  %% =====================

  %% 顧客と請求・入金
  CUSTOMER ||--o{ INVOICE : has
  CUSTOMER ||--o| PAYMENT : has

  %% マッチング実行と充当
  MATCH_RESULT ||--o{ ALLOCATION : produces
  PAYMENT      ||--o{ ALLOCATION : applies_to
  INVOICE      ||--o{ ALLOCATION : allocated_to

  %% 例外・除外
  MATCH_RESULT ||--o{ EXCEPTION_ITEM : produces
  PAYMENT      ||--o{ EXCEPTION_ITEM : may_have
  INVOICE      ||--o{ EXCEPTION_ITEM : may_have

  MATCH_RESULT ||--o{ EXCLUSION_RECORD : produces
  INVOICE      ||--o{ EXCLUSION_RECORD : may_have

  %% 手動補正
  APP_USER     ||--o{ MANUAL_ADJUSTMENT : performs
  MATCH_RESULT ||--o{ MANUAL_ADJUSTMENT : context
  PAYMENT      ||--o{ MANUAL_ADJUSTMENT : target
  INVOICE      ||--o{ MANUAL_ADJUSTMENT : target

  %% 監査ログ
  APP_USER     ||--o{ AUDIT_LOG : generates
  MATCH_RESULT ||--o{ AUDIT_LOG : logged_for

  %% ユーザーと照合実行
  APP_USER ||--o{ MATCH_RESULT : executes

  %% ルール・設定と照合実行
  MATCHING_RULE           ||--o{ MATCH_RESULT : used_by
  DUE_DATE_FILTER_SETTING ||--o{ MATCH_RESULT : used_by
  NORMALIZATION_RULE      ||--o{ MATCHING_RULE : referenced_by

  %% ユーザーとロール（多対多）
  APP_USER ||--o{ USER_ROLES : assigned
  ROLE     ||--o{ USER_ROLES : has
```


