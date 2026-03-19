# 支払い照合アプリ 機能一覧（テンプレート）

> 形式: カテゴリ別セクション＋表（機能ID / 機能名 / カテゴリ / 優先順位 / ロール）  
> 優先順位: Must have / Should have / Could have（MoSCoW）

---

## データ取り込み・検証

| 機能ID | 機能名 | カテゴリ | 優先順位 | ロール |
|---|---|---|---|---|
| F-001 | 2ファイルアップロード（支払いExcel＋請求書Excel） | データ取り込み・検証 | Must | Reconciliation Operator |
| F-002 | 必須列/型チェック（欠落列、日付/金額型不正） | データ取り込み・検証 | Must | Reconciliation Operator / Admin |
| F-003 | エラー表示（英語） | データ取り込み・検証 | Must | Reconciliation Operator |
| F-004 | 取り込みサマリ表示（件数、合計金額など） | データ取り込み・検証 | Must | Reconciliation Operator / Exception Handler |

---

## 前処理（正規化・フィルタ）

| 機能ID | 機能名 | カテゴリ | 優先順位 | ロール |
|---|---|---|---|---|
| F-101 | 名義正規化（株式会社/(株)/Co., Ltd.等の除去） | 前処理（正規化・フィルタ） | Should | Reconciliation Operator |
| F-102 | 正規化値の可視化（正規化後の比較値を表示） | 前処理（正規化・フィルタ） | Could | Reconciliation Operator / Auditor |
| F-103 | 期限フィルタ（Due Dateが閾値より古い請求書を除外） | 前処理（正規化・フィルタ） | Should | Reconciliation Operator |
| F-104 | 除外理由/件数の表示（Excluded分類、理由文、件数集計） | 前処理（正規化・フィルタ） | Should | Reconciliation Operator / Exception Handler / Auditor |

---

## 照合・充当（マッチングエンジン）

| 機能ID | 機能名 | カテゴリ | 優先順位 | ロール |
|---|---|---|---|---|
| F-201 | 自動照合実行（取り込み後に照合開始） | 照合・充当（マッチングエンジン） | Must | Reconciliation Operator |
| F-202 | FIFO充当ロジック（Due Dateの古い順で充当） | 照合・充当（マッチングエンジン） | Must | Reconciliation Operator |
| F-203 | 同額複数請求書への対応（タイブレーク含む） | 照合・充当（マッチングエンジン） | Should | Reconciliation Operator |
| F-204 | One-to-Many（分割充当：1入金を複数請求書へ） | 照合・充当（マッチングエンジン） | Must | Reconciliation Operator |
| F-205 | 残額計算（Unapplied amount / Outstanding amount） | 照合・充当（マッチングエンジン） | Must | Reconciliation Operator / Exception Handler |
| F-206 | ステータス判定（Matched / Partial / Unmatched / Excluded） | 照合・充当（マッチングエンジン） | Must | Reconciliation Operator / Exception Handler / Auditor |
| F-207 | 根拠情報の保持（充当順、充当額、残額、原因ヒント用データ） | 照合・充当（マッチングエンジン） | Could | Auditor / Accounting Manager / Reconciliation Operator |

---

## 例外管理・レビュー（UI）

| 機能ID | 機能名 | カテゴリ | 優先順位 | ロール |
|---|---|---|---|---|
| F-301 | 結果一覧表示（照合結果を一覧で閲覧） | 例外管理・レビュー（UI） | Must | Reconciliation Operator / Exception Handler / Accounting Manager |
| F-302 | ステータスフィルタ（Matched/Partial/Unmatched/Excluded） | 例外管理・レビュー（UI） | Should | Reconciliation Operator / Exception Handler |
| F-303 | 検索（Customer Number / Invoice No / Payer name / Amount） | 例外管理・レビュー（UI） | Should | Reconciliation Operator / Exception Handler |
| F-304 | 原因ヒント表示（例: "No customer candidate", "Amount remaining"） | 例外管理・レビュー（UI） | Could | Exception Handler / Reconciliation Operator |

---

## 出力（エクスポート）

| 機能ID | 機能名 | カテゴリ | 優先順位 | ロール |
|---|---|---|---|---|
| F-401 | 結果Excelダウンロード（Customer No / Invoice No / Payment ID / Applied Amount / Status） | 出力（エクスポート） | Must | Reconciliation Operator |
| F-402 | 例外一覧の出力（Unmatched/Excluded/Over-Under、別シート可） | 出力（エクスポート） | Should | Reconciliation Operator / Exception Handler / Accounting Manager |
| F-403 | 出力件数の事前表示（ダウンロード前に件数確認） | 出力（エクスポート） | Could | Reconciliation Operator |

---

## 共通（言語・表示）

| 機能ID | 機能名 | カテゴリ | 優先順位 | ロール |
|---|---|---|---|---|
| F-501 | 英語UI/メッセージ（エラー・理由文・ステータス表記） | 共通（言語・表示） | Must | All users |


