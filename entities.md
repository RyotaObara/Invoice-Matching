# 支払い照合アプリ エンティティ一覧（ドラフト）

> 種類: **Master**（マスタデータ）、**Transaction**（トランザクションデータ）  
> 主キーは想定例であり、実装時に変更してよい。

---

## マスタデータ（Master）

| エンティティ名 | 種類 | 主キー（例） | 説明 |
|---|---|---|---|
| Customer（顧客） | Master | `customer_id`（内部ID） / `customer_number` | 顧客の基本情報（Customer Number、正式名／略称、名寄せ用の別名・法人格種別など） |
| NormalizationRule（正規化ルール） | Master | `normalization_rule_id` | 名義正規化のルールセット（法人格表記辞書、「株式会社」「(株)」「Co., Ltd.」等、全角半角・記号除去ルール） |
| MatchingRule / AllocationPolicy（照合・充当ルール） | Master | `matching_rule_id` | 照合・充当ロジックの設定（キー優先順位、FIFO設定、許容差・端数処理ルール、One-to-Many可否など） |
| DueDateFilterSetting（期限フィルタ設定） | Master | `due_date_filter_id` | 期限フィルタの設定（対象とする月数の閾値、既定2ヶ月、UIで変更可能かどうか） |
| User（ユーザー） | Master | `user_id` | アプリ利用ユーザーの情報（氏名、メールアドレス、所属など） |
| Role（ロール） | Master | `role_id` | 権限ロール（閲覧/出力/手動補正/Adminなど）。Userとは多対多関係を想定 |
| SystemSetting（システム設定） | Master | `system_setting_id` | システム全体の設定（対応ブラウザ、言語設定、パフォーマンス・閾値など）※1レコードに集約する設計も可 |

---

## トランザクションデータ（Transaction）

| エンティティ名 | 種類 | 主キー（例） | 説明 |
|---|---|---|---|
| Payment（支払い・入金） | Transaction | `payment_id` | 受領した支払い（入金）データ。支払日、支払金額、通貨、Payer Name（名義）、参照番号などを保持 |
| Invoice（請求書） | Transaction | `invoice_id` / `invoice_no` | 請求書データ。Invoice No、Customer Number、Due Date、請求額、通貨、請求ステータスなど |
| MatchResult（照合結果ヘッダ） | Transaction | `match_result_id` | 1回の照合実行単位。実行日時、対象データの範囲、使用したMatchingRule/DueDateFilterのバージョンなどを記録 |
| Allocation（充当明細） | Transaction | `allocation_id` | 入金と請求書の紐付け明細。Payment ID、Invoice No、Applied Amount、割当順（FIFO順）、残額、ステータスなど |
| ExceptionItem（例外レコード） | Transaction | `exception_item_id` | 未一致・部分一致・除外などの例外情報。対象Payment/Invoice、ステータス（Unmatched/Partial/Excluded/Over-Under）、原因コード・メッセージを保持 |
| ExclusionRecord（除外情報） | Transaction | `exclusion_record_id` | 期限超過などにより除外された請求書の記録。除外対象Invoice、除外理由、除外時点のルールや閾値を保持 |
| ManualAdjustment（手動補正履歴） | Transaction | `manual_adjustment_id` | 手動で行った充当変更の履歴。誰が、どのPayment/Invoiceに対して、どのように割当を変更したか（前後差分・日時）を記録 |
| AuditLog（監査ログ） | Transaction | `audit_log_id` | ルール変更、照合実行、エクスポート実行など重要操作のログ。操作ユーザー、操作種別、対象（MatchResultなど）、日時を記録 |


