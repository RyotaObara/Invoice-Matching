# 支払い照合アプリ ユーザーストーリー一覧

> 対象: 主に経理/財務の実務担当者・例外処理担当者（非日本語話者を含む）  
> 形式: User Story（As a / I want / so that）＋受け入れ基準

---

## US-01: Excelをアップロードして照合を開始したい

As a **Reconciliation Operator**, I want to **upload payment and open-invoice Excel files**, so that **I can start automated matching**.

### 受け入れ基準
- 支払い/請求書の**2ファイル**をアップロードできる（ドラッグ&ドロップ/選択）
- 必須列不足・型不正がある場合、**英語**でエラー表示し照合を開始しない
- 読み込み完了後、**件数/合計金額**などサマリが表示される

---

## US-02: 名義の表記ゆれを気にせず照合したい

As a **Reconciliation Operator**, I want to **match payers to customers using normalized names**, so that **corporate suffix variations don’t cause mismatches**.

### 受け入れ基準
- 「株式会社 / (株) / Co., Ltd.」等を除去した**正規化名**で照合される
- 照合結果の各行で、比較に使った**正規化後の値**を確認できる
- 正規化しても候補が複数ある場合、**候補**として扱い未確定になる（誤確定しない）

---

## US-03: 古い請求書を自動で除外したい

As a **Reconciliation Operator**, I want to **exclude invoices older than a due-date threshold**, so that **matching focuses on relevant items**.

### 受け入れ基準
- Due Dateが**2ヶ月以上前**の請求書が自動で除外される（既定値）
- 除外された請求書は結果で**Excluded**として区別表示される
- 除外件数と除外理由（例: "Due date older than threshold"）が表示される

---

## US-04: FIFOで自動充当してほしい

As a **Reconciliation Operator**, I want the system to **allocate payments to invoices using FIFO**, so that **older invoices are settled first**.

### 受け入れ基準
- 同一顧客内で、Due Dateの**古い順**に充当される
- 同額請求書が複数でも、FIFO順序が一貫して適用される
- 各充当行に「充当順」「充当額」「残額」が表示される

---

## US-05: 1件の入金を複数請求書に分割充当したい

As a **Reconciliation Operator**, I want to **apply one payment across multiple invoices**, so that **one-to-many settlements are handled automatically**.

### 受け入れ基準
- 1つの支払いが複数請求書に**自動で分割充当**される
- 充当後に支払い残額が残る場合、**Unapplied amount**として表示される
- 請求書側が未充当で残る場合、**Outstanding amount**として表示される

---

## US-06: 未一致/部分一致を素早く確認して対応したい

As an **Exception Handler**, I want to **filter and review unmatched or partially matched items**, so that **I can resolve exceptions efficiently**.

### 受け入れ基準
- ステータス（Matched / Partial / Unmatched / Excluded）でフィルタできる
- Unmatched/Partialの行には、原因のヒント（例: "No customer candidate", "Amount remaining"）が表示される
- 検索（Customer Number / Invoice No / Payer name / Amount）ができる

---

## US-07: 照合結果をExcelで出力して後工程に渡したい

As a **Reconciliation Operator**, I want to **download the matching results as an Excel file**, so that **I can use it for downstream processing**.

### 受け入れ基準
- 出力に **Customer Number / Invoice No / Payment ID / Applied Amount / Status** が含まれる
- 例外（Unmatched/Excluded/Over-Under）一覧も出力に含まれる（別シート可）
- ダウンロード前に、出力件数が画面で確認できる


