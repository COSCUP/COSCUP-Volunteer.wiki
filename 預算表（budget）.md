# 預算表
各屆活動經費需要申請前都需要建立預算表。

## 建立預算表
在總召於預算表大表（尚未自動化）核准後，建立各項目的預算。

```
https://volunteer.coscup.org/budget/{year}
```

於右上方點擊「`建立已核准的預算項目`」

<img src="https://s3.toomore.net/coscup/volunteer/wiki_budget_1.png" width="800px">

| 欄位名稱 | 說明 |
| ------- | ----- |
| 編號 | 預算表上的流水號 |
| 組別 | 由哪一個組提出的項目 |
| 申請人 | 暱稱，目前不會與志工平台的 User 連結 |
| 項目名稱 | 預算項目名稱 |
| 核定金額 | 幣別與金額 |
| 預定支出日期 | 預計付款的日期 |
| 項目說明 | 預算大表的內容 |
| 估算方式 | 預算大表的內容 |
| 項目狀態 | （在建立後編輯才會出現）可以設定預算棄用 |

## 大量匯入預算項目格式表
透過 CSV 檔案格式將已核定的預算項目一次匯入或多項目更新。

### 欄位格式

| 匯入行為(add/update) | 編號（預算表編號） | 組別（依組別代碼） | 申請人(str) | 項目名稱(str) | 核定金額(int) | 核定貨幣(ISO4217) | 預定支出日期(YYYY-MM-DD) | 項目說明(text) | 估算方式(text) |
| ------ | ---- | ---- | ----- | ------- | ------ | ------- | --------- | ------- | ------ |
| action | bid | tid | uid | name | total | currency | paydate | desc | estimate |

檔案的前兩欄位為系統讀取區域，請從第３列開始放入資料。

<details><summary>複製 CSV 範本格式</summary>
<p>複製到空白的純文字檔案，副檔名存成 .csv 結尾，檔案的前兩欄位為系統讀取區域，請從第３列開始放入資料。

    "匯入行為(add/update)","編號（預算表編號）","組別（依組別代碼）","申請人(str)","項目名稱(str)","核定金額(int)","核定貨幣(ISO4217)","預定支出日期(YYYY-MM-DD)","項目說明(text)","估算方式(str)"
    "action","bid","tid","uid","name","total","currency","paydate","desc","estimate"

</p>
</details>

<details><summary>下載 CSV 範本格式</summary>
<p>下載檔案如在 Windows 用 Excel 開啟時，記得字碼編碼使用 UTF-8 開啟匯入，建議直接上傳到 Google Sheets 中使用。檔案的前兩欄位為系統讀取區域，請從第３列開始放入資料。

[下載 CSV 檔案](./docs/batch_budget.csv)

</p>
</detail>
