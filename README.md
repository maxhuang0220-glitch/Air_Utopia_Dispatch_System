# Air_Utopia_Dispatch_System
# GeoFS 遠端簽派員系統 (Dispatch System)

歡迎使用 **GeoFS 遠端簽派員系統**！本專案專為 GeoFS 虛擬航空公司（Virtual Airline）設計，提供簡單、直覺且貼近真實航空營運的簽派與任務管理平台。

---

## ✈️ 系統功能

* **航班任務發布**：簽派員可建立航班、指定機型與航線，並分配給指定飛行員。
* **電子簽派單 (OFP)**：提供起降機場、巡航高度、預估飛行時間及建議攜帶油量。
* **即時航空天氣 (METAR / TAF)**：支援全球機場即時天氣查詢，方便簽派員評估起降條件。
* **飛行報告 (PIREP) 繳交**：飛行員完成任務後可直接填寫並提交飛行紀錄。

---

## 🛠️ 技術架構

* **前端 (Frontend)**：HTML5, CSS3 (Bootstrap 5), JavaScript (ES6+)
* **託管服務 (Hosting)**：GitHub Pages
* **資料儲存 (Data Store)**：Google Sheets API / JSON 檔
* **外部 API**：[CheckWX API](https://www.checkwx.com/) (航空天氣)

---

## 🚀 快速開始

### 1. 複製專案 (Clone)
```bash
git clone [https://github.com/YOUR-USERNAME/geofs-dispatch.git](https://github.com/YOUR-USERNAME/geofs-dispatch.git)
cd geofs-dispatch
