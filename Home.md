# EzOracle v3.0.0

EzOracle 是一套可以連線到Oracle Database，執行SQL指令的軟體。 除了查詢資料，它更具備了管理使用者的Table Schema document、個人化介面、和極佳的使用者體驗。 

## 環境需求

- Windows
- .NET Framework 4 以上

## 安裝

1. 安裝前，請先確認本機已安裝Oracle Client，以及設定好Oracle連線的組態。
2. 下載EzOracle後，請編譯後執行 `JB_EzOracleSQL_Setup.msi`，系統便會開始安裝。 


## 開始執行 EzOracle

### 主視窗

![](https://github.com/KarateJB/EzOracle/blob/master/assets/001.jpg)

## 登入 Oracle Database

可直接由 「Quick Load」 選擇已經紀錄的Oracle instance/帳號/密碼，或手動輸入Host Name、Owner、Password。 
輸入完畢後，點選【連線】

![](https://github.com/KarateJB/EzOracle/blob/master/assets/002.jpg)

連線成功，會在訊息列顯示訊息：

![](https://github.com/KarateJB/EzOracle/blob/master/assets/003.jpg)

連線失敗，會顯示相關失敗訊息：

![](https://github.com/KarateJB/EzOracle/blob/master/assets/003.jpg)


### 查詢 SQL

可從「表格名稱」下拉式選單選擇要查詢的表格，再點選【加入】。

![](https://github.com/KarateJB/EzOracle/blob/master/assets/004.jpg)


可看到SQL指令區已自動加入SQL，點選【查詢】(F5)，即可顯示查詢結果。

![](https://github.com/KarateJB/EzOracle/blob/master/assets/005.jpg)

![](https://github.com/KarateJB/EzOracle/blob/master/assets/006.jpg)

查詢出來的資料可另存成Excel或是圖檔。


### 啟用「資料還原」

預設的查詢無法做rollback， 如果需要啟用rollback (備註1.)功能， 請勾選「資料還原」後再進行查詢。

![](https://github.com/KarateJB/EzOracle/blob/master/assets/007.jpg)

執行更新SQL後，如要rollback，請從主選單選擇【編輯】→【資料還原】→【Rollback】

![](https://github.com/KarateJB/EzOracle/blob/master/assets/008.jpg)

Rollback的訊息：

![](https://github.com/KarateJB/EzOracle/blob/master/assets/009.jpg)

如果是要Commit，請從主選單選擇【編輯】→【資料還原】→【Commit】

如果在關閉程式前，仍有未Commit/Rollback的SQL，系統會顯示警告訊息。

![](https://github.com/KarateJB/EzOracle/blob/master/assets/010.jpg)


## 個人化介面

選擇【檔案】→【詳細設定】

![](https://github.com/KarateJB/EzOracle/blob/master/assets/011.jpg)

可對音效及背景色、圖片進行設定。

![](https://github.com/KarateJB/EzOracle/blob/master/assets/012.jpg)



## Table Schema管理

進入【檔案】→【詳細設定】

![](https://github.com/KarateJB/EzOracle/blob/master/assets/013.jpg)

可開啟本機上的 Table Schema 或相關文件做管理。 設定完成後，未來可直接從此處開啟文件閱讀。






