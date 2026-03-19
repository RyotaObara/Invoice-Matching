# 支払い照合アプリ リレーションシップ設計書（ドラフト）

> 関係種別ごとに、外部キーと削除制約、代表的な複合ユニーク制約を整理する。  
> 削除は原則「履歴重視」で **RESTRICT/SET NULL** を基本とし、実行結果ごとの一括削除のみ **CASCADE** を許容。

---

## 1対1（1:1）/ 実質1:1関係

| 親エンティティ | 子エンティティ | 関係種別 | 外部キー（子 → 親） | 削除制約 | 複合ユニーク制約の例 |
|---|---|---|---|---|---|
| MatchingRule | MatchResult | 1 MatchingRule : N MatchResult（論理的には1:1/時点スナップショット） | `match_result.matching_rule_id` → `matching_rule.matching_rule_id` | `ON DELETE RESTRICT`（ルール削除禁止、論理削除推奨） | `UNIQUE(match_result_id, matching_rule_id)`（同一結果に複数ルールを紐づけない） |
| DueDateFilterSetting | MatchResult | 1 DueDateFilterSetting : N MatchResult（同様に実質1:1） | `match_result.due_date_filter_id` → `due_date_filter_setting.due_date_filter_id` | `ON DELETE RESTRICT` or `SET NULL` | `UNIQUE(match_result_id, due_date_filter_id)`（1実行時点で1つのフィルタ設定） |
| SystemSetting | （全体設定としてアプリ） | 1 SystemSetting : 1 システム | 明示FKは持たず、アプリ側で「1レコード」を取得 | - | `UNIQUE(system_setting_id)`（1レコード前提の場合） |

---

## 1対多（1:N）関係

| 親エンティティ | 子エンティティ | 関係種別 | 外部キー（子 → 親） | 削除制約 | 複合ユニーク制約の例 |
|---|---|---|---|---|---|
| Customer | Invoice | 1 Customer : N Invoice | `invoice.customer_id` → `customer.customer_id` | `ON DELETE RESTRICT` | `UNIQUE(customer_id, invoice_no)`（同一顧客内で請求書番号をユニークに） |
| Customer | Payment | 1 Customer : N Payment（任意） | `payment.customer_id` → `customer.customer_id`（NULL許容） | `ON DELETE SET NULL` | `UNIQUE(customer_id, payment_reference)`（必要なら） |
| MatchResult | Allocation | 1 MatchResult : N Allocation | `allocation.match_result_id` → `match_result.match_result_id` | `ON DELETE CASCADE`（実行単位ごとの一括削除を許容） | `UNIQUE(match_result_id, payment_id, invoice_id, allocation_order)`（同一実行内で同一組み合わせ＋順序の重複防止） |
| Payment | Allocation | 1 Payment : N Allocation | `allocation.payment_id` → `payment.payment_id` | `ON DELETE RESTRICT` | `UNIQUE(match_result_id, payment_id, allocation_order)`（1実行内の同一Paymentに対する割当順の一意性） |
| Invoice | Allocation | 1 Invoice : N Allocation | `allocation.invoice_id` → `invoice.invoice_id` | `ON DELETE RESTRICT` | `UNIQUE(match_result_id, invoice_id, allocation_order)`（1実行内の同一Invoiceに対する割当順の一意性） |
| MatchResult | ExceptionItem | 1 MatchResult : N ExceptionItem | `exception_item.match_result_id` → `match_result.match_result_id` | `ON DELETE CASCADE` | `UNIQUE(match_result_id, payment_id, invoice_id, exception_type)`（同一実行内で同種例外の重複防止） |
| Invoice | ExceptionItem | 1 Invoice : N ExceptionItem | `exception_item.invoice_id` → `invoice.invoice_id`（NULL許容） | `ON DELETE SET NULL` | `INDEX(invoice_id, status)`（検索用インデックス想定） |
| Payment | ExceptionItem | 1 Payment : N ExceptionItem | `exception_item.payment_id` → `payment.payment_id`（NULL許容） | `ON DELETE SET NULL` | `INDEX(payment_id, status)` |
| Invoice | ExclusionRecord | 1 Invoice : N ExclusionRecord（もしくは1:0..1に簡略化可） | `exclusion_record.invoice_id` → `invoice.invoice_id` | `ON DELETE RESTRICT` or `SET NULL` | `UNIQUE(invoice_id, excluded_at, rule_version)`（同時刻・同ルールでの重複除外を防止） |
| User | ManualAdjustment | 1 User : N ManualAdjustment | `manual_adjustment.user_id` → `user.user_id` | `ON DELETE SET NULL` | `INDEX(user_id, adjusted_at)` |
| Payment | ManualAdjustment | 1 Payment : N ManualAdjustment | `manual_adjustment.payment_id` → `payment.payment_id` | `ON DELETE RESTRICT` | `INDEX(payment_id, adjusted_at)` |
| Invoice | ManualAdjustment | 1 Invoice : N ManualAdjustment | `manual_adjustment.invoice_id` → `invoice.invoice_id` | `ON DELETE RESTRICT` | `INDEX(invoice_id, adjusted_at)` |
| User | AuditLog | 1 User : N AuditLog | `audit_log.user_id` → `user.user_id`（NULL許容） | `ON DELETE SET NULL` | `INDEX(user_id, created_at)` |
| MatchResult | AuditLog | 1 MatchResult : N AuditLog | `audit_log.match_result_id` → `match_result.match_result_id`（NULL許容） | `ON DELETE SET NULL` or `RESTRICT` | `INDEX(match_result_id, created_at)` |

---

## 多対多（N:M）関係

| エンティティA | エンティティB | 中間テーブル | 関係種別 | 外部キー（中間 → 親） | 削除制約 | 複合ユニーク制約の例 |
|---|---|---|---|---|---|---|
| User | Role | `user_roles` | 多対多（User N : M Role） | `user_roles.user_id` → `user.user_id` / `user_roles.role_id` → `role.role_id` | `user_id`: `ON DELETE CASCADE` / `role_id`: `ON DELETE RESTRICT` | `UNIQUE(user_id, role_id)`（同一ユーザーに同じロールを重複付与しない） |
| MatchingRule | User（任意：ルール作成者履歴など） | `matching_rule_owners` | 多対多（任意） | `matching_rule_owners.matching_rule_id` → `matching_rule.matching_rule_id` / `matching_rule_owners.user_id` → `user.user_id` | 双方とも `ON DELETE CASCADE` or `RESTRICT`（運用方針次第） | `UNIQUE(matching_rule_id, user_id)` |

---

## 削除ポリシーまとめ（ガイドライン）

- **マスタ系（Customer, MatchingRule, DueDateFilterSetting, Role など）**
  - 原則: 物理削除せず、`is_active` 等で論理削除。
  - FK制約: 物理削除を許す場合でも `ON DELETE RESTRICT` を基本とし、事前に関連トランザクションをアーカイブまたは禁止。

- **トランザクション系（Payment, Invoice, MatchResult, Allocation, ExceptionItem など）**
  - MatchResult単位でやり直しができるように **MatchResult → Allocation/ExceptionItem は `ON DELETE CASCADE`** を許可。
  - Payment/Invoice → Allocation/ManualAdjustment/ExceptionItem は **`ON DELETE RESTRICT`** で履歴保全を優先。

- **ログ/履歴系（ManualAdjustment, AuditLog, ExclusionRecord）**
  - できるだけ**残し続ける**設計を基本とし、親削除時は `SET NULL` または削除自体を禁止する（RESTRICT）方針が安全。  
  - パフォーマンスやストレージ要件に応じて、別DB/アーカイブテーブルへの移送を検討する。


