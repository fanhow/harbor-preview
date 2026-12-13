# Harbor｜Mac 預覽版

Harbor 是 AISR 做給影片工作者的 Mac 工具。想記下訪談中值得再聽的一句話，不用先下載整支影片。

**[下載 Harbor 0.4.9 研究預覽版](https://github.com/fanhow/harbor-preview/releases/tag/v0.4.9-preview)** · [開發紀錄影片](https://youtu.be/37ImdbMhJ3E) · [回報問題](https://github.com/fanhow/harbor-preview/issues/new)

## 從一個時間點開始

1. 在「研究」貼上公開 YouTube 影片網址，按「讀取公開資訊」。可查看影片標題、音訊語言與字幕選項，不必勾選下載授權。
2. 貼入的連結若從 01:21 開始，按「在 YouTube 看原片與逐字稿」就會從這個時間開啟官方頁。若影片有提供逐字稿，可在說明裡展開。
3. 寫下時間與想法，按「新增註記」。有帶時間碼的 TXT 時，也可以匯入或貼上、搜尋，直接點時間回原片。
4. 離開前按「儲存筆記」，另存自己的註記與定位連結。檔案不含逐字稿全文。

**看得到字幕選項，不代表能匯出檔案，也不代表可以公開引用。** 只有自己擁有或已取得許可、且來源允許下載的內容，才使用下載及匯出功能。網站拒絕或要求登入就停止。不同影片的字幕與格式供應情況可能不同。

## 怎麼選版本

- [0.4.9 研究預覽](https://github.com/fanhow/harbor-preview/releases/tag/v0.4.9-preview)：整理時間筆記、查看公開資訊、匯入逐字稿。下載 `Harbor-0.4.9-preview-macOS-arm64.zip`，不是 GitHub 自動產生的 Source code。
- [0.4.6 本機找片](https://github.com/fanhow/harbor-preview/releases/tag/v0.4.6-preview)：在本機資料夾比對檔名、整理影片和同名字幕。這項找片流程請繼續使用 0.4.6。
- [0.4.2 build 10 字幕功能預覽](https://github.com/fanhow/harbor-preview/releases/tag/v0.4.2-build10-subtitle-preview)：先前的獨立字幕測試版。

各版本解壓後都叫 `Harbor.app`，請分開放在不同資料夾，保留舊版。

## 安裝前請留意

限 Apple Silicon（M 系列）Mac。建置目標為 macOS 13 以上，最低版本與另一台 Mac 的首次安裝尚未實測。不支援 Intel Mac 或 Windows。**僅使用 ad-hoc 簽章，未經 Apple 公證。** 若 macOS 阻擋開啟，先不要安裝，不必關閉 Gatekeeper 或更改全系統安全設定。

這個倉庫提供預覽版說明與下載，不是完整原始碼庫。回報時只需附上 macOS 版本及移除個資後的錯誤訊息，不要附上帳號、私人影片或逐字稿。
