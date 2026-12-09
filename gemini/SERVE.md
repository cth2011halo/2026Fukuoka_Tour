# 區域網路臨時網站：啟動教學

讓同一個 Wi-Fi 下的手機、平板、其他電腦，都能開啟本資料夾裡的 HTML 行程檔。

## 前置條件

- 電腦已安裝 Python 3（命令列輸入 `python --version` 能顯示版本）。
- 電腦與要看的裝置連到**同一個 Wi-Fi／路由器**。

## 啟動步驟

1. 開啟 PowerShell，切換到專案資料夾：

   ```powershell
   cd "d:\家庭旅遊\日本\2026日本\20261226-20270104"
   ```

2. 啟動服務（`0.0.0.0` 代表允許區網其他裝置連入）：

   ```powershell
   python -m http.server 8000 --bind 0.0.0.0
   ```

   看到 `Serving HTTP on 0.0.0.0 port 8000` 就是成功了。視窗要保持開著。

3. 查這台電腦的區網 IP：

   ```powershell
   ipconfig
   ```

   找到使用中的網卡（例如 `Wi-Fi`）的 `IPv4 位址`，例如 `10.0.0.8`。IP 可能會因為換網路或重開機而改變，每次啟動前建議重查。

4. 在手機或其他電腦的瀏覽器輸入（把 `10.0.0.8` 換成你查到的 IP）：

   | 內容 | 網址 |
   |---|---|
   | 總覽 | `http://10.0.0.8:8000/index.html` |
   | Gemini 查核表 | `http://10.0.0.8:8000/gemini/itinerary-check.html` |
   | Claude 美食優先版 | `http://10.0.0.8:8000/claude/itinerary-food.html` |

5. 在這台電腦本機也可以用 `http://localhost:8000/` 測試。

## 停止服務

在執行服務的 PowerShell 視窗按 `Ctrl + C`。

## 連不上時的檢查

- **防火牆**：第一次執行 Windows 可能跳出提示，請勾選允許「私人網路」。若沒跳出，可用系統管理員身分開 PowerShell 執行：

  ```powershell
  New-NetFirewallRule -DisplayName "Temp HTTP 8000" -Direction Inbound -Protocol TCP -LocalPort 8000 -Action Allow -Profile Private
  ```

  用完要移除：

  ```powershell
  Remove-NetFirewallRule -DisplayName "Temp HTTP 8000"
  ```

- **網路類型**：Wi-Fi 若被設成「公用網路」，防火牆會擋入站連線，改成「私人網路」。
- **不同網段**：訪客 Wi-Fi 或有「裝置隔離」的路由器，裝置之間無法互連。
- **埠被占用**：改用其他埠，例如 `python -m http.server 8080 --bind 0.0.0.0`，網址的 `8000` 同步改成 `8080`。
- **IP 打錯／已變動**：重新執行 `ipconfig` 確認。

## 安全提醒

- 網站根目錄是目前所在資料夾，**同一個網路的人都能看到該資料夾內所有檔案**。不要在含有私人資料的資料夾啟動。
- 這個服務只適合臨時使用，用完請按 `Ctrl + C` 停止。
- 它沒有加密也沒有密碼，不要放到公開網路。

## 只分享單一資料夾（選用）

若只想分享 `gemini` 資料夾：

```powershell
cd "d:\家庭旅遊\日本\2026日本\20261226-20270104\gemini"
python -m http.server 8000 --bind 0.0.0.0
```

網址就變成 `http://10.0.0.8:8000/itinerary-check.html`。
