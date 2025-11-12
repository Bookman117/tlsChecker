# SSL Certificate Check Tool (tlsChecker)

## 簡介

`tlsChecker` 是一個輕量但功能強大的 Bash Script 工具，用於高效檢查 SSL/TLS 憑證的有效期限。它能夠從自定義的 `hosts` 檔案中讀取主機列表進行**平行化**批量檢查，或針對單一 IP/Hostname 進行即時檢查。工具會報告憑證的生效與失效日期，並特別標示出在三個月內即將到期的憑證，幫助您及早發現並處理憑證過期問題。

## 功能特色

*   **高效平行檢查 (High-Performance Parallel Checks)**：在檔案模式下，自動以平行方式同時檢查多個主機，大幅縮短大規模掃描的時間。
*   **強健的逾時機制 (Robust Timeouts)**：所有網路操作（DNS 查詢、TCP 連線、SSL 讀取）皆有嚴格的 5 秒逾時控制，避免單一主機無回應而導致腳本長時間卡住。
*   **依賴項自動檢查 (Automatic Dependency Checks)**：腳本啟動時會自動檢查所需指令 (`openssl`, `dig`, `nc`, `perl`) 是否存在，提升可靠性。
*   **可自訂 `hosts` 檔案**：可透過 `-f` 參數指定任意路徑的 `hosts` 檔案，增加使用彈性。
*   **多模式檢查**：支援從 `hosts` 檔案讀取主機列表進行檢查，或直接指定單一主機進行檢查。
*   **憑證有效期監控**：自動計算憑證的剩餘有效期，並對三個月內即將到期的憑證發出警告。
*   **DNS 解析比對**：顯示 `hosts` 檔案中配置的 IP 與即時 DNS 解析到的 IP，便於診斷潛在的 DNS 問題。
*   **跨平台相容**：自動適應 macOS (BSD `date`) 和 Linux (GNU `date`) 的日期指令差異。
*   **專業輸出**：提供清晰、對齊且帶有顏色標示的輸出格式，提升可讀性和專業感。
*   **SNI 支援**：正確使用 Server Name Indication (SNI) 進行檢查，確保在共享 IP 環境下也能正確獲取憑證。

## 前置條件

本工具依賴以下系統指令，請確保您的系統已安裝。腳本在啟動時會自動檢查這些依賴是否存在。

*   `openssl`：用於獲取和解析 SSL 憑證資訊。
*   `dig`：用於執行 DNS 查詢。
*   `nc` (netcat)：用於測試 TCP 連線。
*   `perl`：用於所有網路指令的逾時控制。

## 安裝

只需下載 `tlsChecker` 腳本並賦予執行權限即可：

```bash
# 假設您已將腳本下載到當前目錄
chmod +x tlsChecker
```

## 使用方式

`tlsChecker` 支援多種操作模式與選項。

```bash
./tlsChecker [options] <command> [args]
```

### 選項 (Options)

*   `-f <file>`：指定一個自訂的 `hosts` 檔案路徑（預設為當前目錄的 `hosts`）。

### 指令 (Commands)

#### 1. 檔案模式 (File Mode)

從 `hosts` 檔案中讀取 IP 與主機名稱，並根據提供的過濾條件進行平行化檢查。

```bash
./tlsChecker [options] <domain_to_filter>
```

*   `<domain_to_filter>`：用於過濾 `hosts` 檔案中的條目。腳本會檢查包含此字串的行。

**範例：**

```bash
# 使用預設的 hosts 檔案
./tlsChecker google.com

# 使用自訂的 hosts 檔案
./tlsChecker -f /path/to/my_hosts.txt google.com
```

#### 2. 直接模式 (Direct Mode)

直接指定一個主機名稱和其對應的 IP 位址進行檢查。

```bash
./tlsChecker <hostname> <ip_address>
```

*   `<hostname>`：要檢查的目標主機名稱。
*   `<ip_address>`：要連線的目標 IP 位址。

**範例：**

```bash
./tlsChecker google.com 142.250.204.36
```

#### 3. 列表模式 (List Mode)

列出 `hosts` 檔案中所有定義的網域類別。

```bash
./tlsChecker [options] list
# 或
./tlsChecker [options] --list
```

### `hosts` 檔案格式

`hosts` 檔案應遵循以下格式：

*   每行包含 `IP_ADDRESS HOSTNAME # COMMENT`。
*   以 `# === DOMAIN_CATEGORY ===` 開頭的行會被視為網域類別標籤。
*   以 `#` 開頭的行會被視為註解並被忽略。

**範例 `hosts` 檔案：**

```
# === cloudflare.com ===
# [ Cloudflare ]
# Cloudflare｜main page
104.16.132.229  cloudflare.com

# === google.com ===
# [ Google ]
# Google｜main page
142.250.204.36  google.com
# Google｜Keep
142.250.198.78  keep.google.com
```

## 輸出說明

腳本的輸出經過精心設計，提供清晰的層次結構和顏色標示：

*   `[>>] Checking:`：表示正在檢查的主機。
*   `├─ Configured IP:` / `Live DNS:`：顯示配置的 IP 和即時 DNS 解析的 IP。
*   `├─ Valid From:` / `Valid Until:`：顯示憑證的生效日期和失效日期。
*   `└─ [STATUS] OK`：憑證有效且未在三個月內到期。
*   `└─ [STATUS] WARNING:`：憑證有效但將在三個月內到期。
*   `└─ [ERROR] Connection failed.`：無法建立 TCP 連線。
*   `└─ [ERROR] Could not retrieve certificate.`：無法獲取或解析憑證。
*   **總結報告**：掃描結束後，會提供總計、有效、失敗和即將到期憑證的數量統計。

## Future Enhancements

*   **還經相依檢查**：自動檢查相依指令，自動補全執行時所需資源。
*   **可配置的平行任務數**：目前平行執行的最大任務數是寫死在腳本中的。未來可以考慮增加一個參數（例如 `-j <num_jobs>`），讓使用者可以根據自己的機器效能動態調整。
*   **更詳細的錯誤報告**：針對 `openssl` 的錯誤，嘗試解析更具體的錯誤原因（例如：憑證簽發機構不受信任、協定版本不支援等），提供更精確的診斷資訊。
*   **多樣化輸出格式**：增加例如 JSON 或 CSV 的輸出格式選項，方便與其他自動化工具或監控系統整合。
