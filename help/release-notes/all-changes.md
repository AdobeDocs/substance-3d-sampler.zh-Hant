---
helpx_url: 'https://helpx.adobe.com/substance-3d-sampler/release-notes/all-changes.html'
breadcrumb-title: ''
description: 檢視 Substance 3D Sampler 各版本的所有變更與更新，以追蹤功能隨時間的演進與改進。
helpx_description: Sampler > Release Notes > All Changes
title: 所有變更
user-guide-description: ''
user-guide-title: ''
source-git-commit: 19e596468a9144ad032ba2a488487fd4582ee5e0
workflow-type: tm+mt
source-wordcount: '26210'
ht-degree: 0%
---

# 所有變更

本頁面彙整了 Substance 3D Sampler 的所有變更，從新功能到錯誤修正。

## 版本 6

## V6.1 發行說明

*（發布日期：2026年12月8日）*

## 新增

* &amp;lbrack;3D View&amp;rbrack; 更新內建網格，並細分版本
* &amp;lbrack;應用程式&amp;rbrack; 新增回報最低硬體需求警告的方式
* &amp;lbrack;Captis&amp;rbrack; 新增選項可選擇 4 或 8 種偏振角度
* &amp;lbrack;Captis&amp;rbrack; 偵測已斷線的 Captis 裝置
* &amp;lbrack;Captis&amp;rbrack; 新 Captis 快速動作
* &amp;lbrack;內容&amp;rbrack; 更新刺繡起始資產與網格資產
* &amp;lbrack;匯出&amp;rbrack; 正確向使用者回報匯出失敗
* &amp;lbrack;匯出&amp;rbrack; 更新 Unreal Engine 4 匯出預設（已命名為 Unreal Engine 5）
* &amp;lbrack;效能&amp;rbrack; 從檔案建立資產現在已非同步
* &amp;lbrack;效能&amp;rbrack; 將工作負載從主執行緒移至工作執行緒
* &amp;lbrack;效能&amp;rbrack; 新增效能模式
* &amp;lbrack;專案&amp;rbrack;若專案儲存失敗，提醒使用者
* &amp;lbrack;腳本&amp;rbrack;新增資產generate_thumbnail方法及資源新類型屬性
* &amp;lbrack;腳本&amp;rbrack; 從 Python 模組將 3D 檢視快照渲染到檔案
* &amp;lbrack;UI&amp;rbrack; 點擊放置區的任何位置即可開啟檔案對話框
* &amp;lbrack;UI&amp;rbrack; 左側導覽列捷徑可切換工具（均衡、裁切、平鋪、變形、修復、著色等）
* &amp;lbrack;UI&amp;rbrack; 升級 qt-spectrum 以取得最新圖示

## 已修正

* &amp;lbrack;3D 檢視&amp;rbrack; 修正即時的 UV 偏移與旋轉，移除 OpenPBR 的正常縮放
* &amp;lbrack;3D 檢視&amp;rbrack; 修正 Linux 上 Hydra 視窗渲染問題
* &amp;lbrack;3D View&amp;rbrack; 透過確保在刪除視窗時不會發生舞台編輯，以防止當機
* &amp;lbrack;3D 檢視&amp;rbrack; 在變更顯示資產時正確移除位移（高度）資訊
* &amp;lbrack;3D 檢視&amp;rbrack; 刪除網格時正確更新文件
* &amp;lbrack;分析&amp;rbrack; 防止 Analytics SDK 初始化失敗時發生當機
* &amp;lbrack;應用程式&amp;rbrack; 確保在計算動態篩選器除錯資訊時，表面保持活躍
* &amp;lbrack;應用程式&amp;rbrack; 修正 Scene 退出時當機
* &amp;lbrack;應用程式&amp;rbrack; 修正資產資料庫服務關閉時刪除資產時可能發生的當機問題
* &amp;lbrack;應用程式&amp;rbrack; 修正 Eclair 關機資源與生產者壽命問題
* &amp;lbrack;應用程式&amp;rbrack; 強化 Qt 與應用程式關機路徑
* &amp;lbrack;應用&amp;rbrack; 透過 RAM 與 VRAM 安全餘裕提升低於最低規格的偵測能力
* &amp;lbrack;應用程式&amp;rbrack; 在快取請求完成時保持批次渲染器運作
* &amp;lbrack;應用程式&amp;rbrack; 防止因同時存取 Substance 框架而導致的當機
* &amp;lbrack;應用程式&amp;rbrack; 在存取節點前測試節點非空值以防止當機
* &amp;lbrack;應用程式&amp;rbrack; 防止因存取空向量的第一個元素而導致當機
* &amp;lbrack;應用程式&amp;rbrack; 防止 invalidateVisibleIfs 中的當機
* &amp;lbrack;應用程式&amp;rbrack; 在資料庫服務關閉期間防止建立資產時發生當機
* &amp;lbrack;應用程式&amp;rbrack; 防止退出時的競賽狀態
* &amp;lbrack;應用程式&amp;rbrack; 讓快取除錯資訊執行緒安全以防止當機
* &amp;lbrack;資產&amp;rbrack; 確保資源妥善鎖在正確的鎖後
* &amp;lbrack;Assets&amp;rbrack; 更新主執行緒上的樹狀集合模型
* &amp;lbrack;Captis&amp;rbrack;手動模式下強度值的錯誤
* &amp;lbrack;Captis&amp;rbrack; 防止使用者選擇超出後端允許的區域
* &amp;lbrack;Channel Settings&amp;rbrack; ASM 中 SpecularColor 的重複出現
* &amp;lbrack;頻道設定&amp;rbrack; 修正由字串建立的使用碼 ID
* &amp;lbrack;內容&amp;rbrack; Atlas Scatter 不透明度問題
* &amp;lbrack;內容&amp;rbrack; 刺繡濾鏡缺少金屬特徵
* &amp;lbrack;內容&amp;rbrack; 修正穿孔濾鏡
* &amp;lbrack;內容&amp;rbrack; 修正類別中的樣式化篩選器及資源面板中的少量修正
* &amp;lbrack;內容&amp;rbrack; 更新填充篩選器
* &amp;lbrack;Creative Cloud&amp;rbrack; 修正 Creative Cloud 中 3D 資產的路徑
* &amp;lbrack;引擎&amp;rbrack; 在作業取消時防止存取引擎資料時發生當機
* &amp;lbrack;Export&amp;rbrack; 新增防禦程式碼以檢查結構樹狀結構是否為空
* &amp;lbrack;Export&amp;rbrack; 防禦程式碼以避免 SBS 生成時的當機
* &amp;lbrack;匯出&amp;rbrack; 啟用輸出自訂使用方式，即使引擎已知這些使用情況
* &amp;lbrack;匯出&amp;rbrack; 修正匯出預設
* &amp;lbrack;匯出&amp;rbrack;法線貼圖以美元原始格式匯出
* &amp;lbrack;匯出&amp;rbrack; 在使用預設匯出時使用輸出標籤而非使用量
* &amp;lbrack;Exposed Parameters&amp;rbrack; 修正動態濾鏡上的暴露參數
* &amp;lbrack;Exposed Parameters&amp;rbrack; 修正當名稱變更時已暴露參數更新的問題
* &amp;lbrack;篩選器&amp;rbrack; 確保動態篩選調整 識別碼在每個平台上的每次執行都完全相同
* &amp;lbrack;篩選器&amp;rbrack; 隱藏自動平鋪地圖選取中不支援的使用方式
* &amp;lbrack;圖層&amp;rbrack; 變更圖層可見性總是會重新建立結構
* &amp;lbrack;圖層&amp;rbrack; 將複製印章壓平覆蓋在某物上時當機
* &amp;lbrack;Layers&amp;rbrack; 直接在堆疊上插入產生器，現在可以正確設定調整與節點名稱
* &amp;lbrack;圖層&amp;rbrack; 插入產生器時使用填充功能，會正確顯示紋理在選取器中
* &amp;lbrack;圖層&amp;rbrack; 在繪圖時變更填色目標時防止當機
* &amp;lbrack;圖層&amp;rbrack;在專案中切換材質時重新整理屬性面板
* &amp;lbrack;本地化&amp;rbrack; 修正中文字元對GB18030的符合性
* &amp;lbrack;實體大小&amp;rbrack; 在物理大小被停用時停用實體縮放
* &amp;lbrack;實體大小&amp;rbrack; 在填寫時保持實體大小與輸入大小可編輯
* &amp;lbrack;Project&amp;rbrack; 在複製印章上繪製後儲存時當機
* &amp;lbrack;專案&amp;rbrack; 確保工作階段名稱與專案名稱確實被儲存
* &amp;lbrack;專案&amp;rbrack; 在儲存過程中進行編輯時，保持專案標記為已修改
* &amp;lbrack;Project&amp;rbrack; 在儲存樹狀結構時防止當機
* &amp;lbrack;專案&amp;rbrack; 從資料庫還原損壞專案的功能已回歸
* &amp;lbrack;快速操作&amp;rbrack; 當堆疊中沒有圖片時，顯示圖片選取彈出視窗
* &amp;lbrack;快速動作&amp;rbrack; 修正快速動作問題;取消快速動作不再會關閉快速啟動
* &amp;lbrack;快速操作&amp;rbrack;匯入材質會要求啟用某些頻道，但不應啟用
* &amp;lbrack;快速操作&amp;rbrack;防止快速動作載入失敗時當機
* &amp;lbrack;快速操作&amp;rbrack; 更新快速動作內容
* &amp;lbrack;Rendering&amp;rbrack; 修正 ASM 材質 combineNormalAndHeight
* &amp;lbrack;Rendering&amp;rbrack; 修正 Vulkan 中可顯示材質的使用方式
* &amp;lbrack;渲染&amp;rbrack; 當唯一使用輸出變更時，將樹標記為髒色
* &amp;lbrack;渲染&amp;rbrack; 切換網格時保留材質值與渲染設定
* &amp;lbrack;Rendering&amp;rbrack; 使用正確的參考結構來計算要計算的樹狀節點
* &amp;lbrack;腳本&amp;rbrack; 在 render_scene 中套用紋理平鋪參數
* &amp;lbrack;腳本&amp;rbrack;匯出過程中若發生問題，勿卡頓
* &amp;lbrack;腳本&amp;rbrack; 確保 import_images（） 回傳匯入的圖層
* &amp;lbrack;腳本&amp;rbrack;將影像調整設定為影像資產參照失敗
* &amp;lbrack;腳本&amp;rbrack; 在記錄面板中顯示 Python 腳本錯誤
* &amp;lbrack;腳本&amp;rbrack; get_filters（） 不會回傳動態篩選器
* &amp;lbrack;縮圖&amp;rbrack;修正產生縮圖時可能發生的當機問題
* &amp;lbrack;縮圖&amp;rbrack;當版面配置變更時，重新建立縮圖產生器
* &amp;lbrack;UI&amp;rbrack; 變更資產可將高度縮放設定為滑桿最大值
* &amp;lbrack;UI&amp;rbrack; 在材質中繪製會即時更新材質選擇器
* &amp;lbrack;UI&amp;rbrack; 在未最大化模式下進入全螢幕模式時，現在會填滿整個視窗
* &amp;lbrack;UI&amp;rbrack; 修正 Substance 雜誌連結失效
* &amp;lbrack;UI&amp;rbrack; 修正匯出彈出邊界
* &amp;lbrack;UI&amp;rbrack; 修正區段標題大小
* &amp;lbrack;UI&amp;rbrack; 修正字串中的錯字
* &amp;lbrack;UI&amp;rbrack; 修正面板移動至左側次要畫面的問題
* &amp;lbrack;UI&amp;rbrack; Linux 檔案對話框現在使用 GTK 外掛
* &amp;lbrack;UI&amp;rbrack; 防止點擊透過快速存取器
* &amp;lbrack;UI&amp;rbrack; 防止顯示表情符號時當機
* &amp;lbrack;UI&amp;rbrack; 將 .ssa 檔案重新命名為「Adobe Substance 3D Sampler archive」（不含版本或 Beta 版本）
* &amp;lbrack;UI&amp;rbrack; 使用滑鼠時還原可點擊減速
* &amp;lbrack;UI&amp;rbrack; 「建立新材質」對話框中的小修正

### **6.0.4**

*（發布日期：2026年9月24日）*

**Changed**&amp;lbrack;Engine&amp;rbrack; 更新 Substance Engine 至 9.6.1

**Fixed**&amp;lbrack;Layers&amp;rbrack; 在將圖像加入浮雕遮色片時當機 &amp;lbrack;安全性&amp;rbrack; 一般修正

### **6.0.3**

*（發布日期：2026年8月24日）*

**已修正：**

&amp;lbrack;渲染&amp;rbrack; 還原故障 NVIDIA 驅動程式的臨時變通方法

### **6.0.2**

*（發布日期：2026年6月25日）*

**補充：**

* &amp;lbrack;Assets&amp;rbrack; 檢查 sbsar 版本並提醒使用者引擎是否太舊無法讀取
* &amp;lbrack;Captis&amp;rbrack; 在偏好設定中重新加入儲存 Captis 光度測量的選項

**已修正：**

* &amp;lbrack;2D 檢視&amp;rbrack;若物理尺寸被停用，則不會「以物理比例顯示」
* &amp;lbrack;分析&amp;rbrack; 缺少分析事件
* &amp;lbrack;Analytics&amp;rbrack; 防止 crashpad 回報 vk 裝置遺失的當機
* &amp;lbrack;應用程式&amp;rbrack; 請勿在退出時銷毀 vkdevices 以避免 nvidia 驅動程式當機
* &amp;lbrack;應用程式&amp;rbrack; 修正連結集合監視器退出 + 通道管理器
* &amp;lbrack;應用程式&amp;rbrack; 防止退出時當機
* &amp;lbrack;含量&amp;rbrack;「金屬表面處理」濾網不影響金屬品質
* &amp;lbrack;內容&amp;rbrack; 在動態篩選器缺少實體大小時新增實體大小
* &amp;lbrack;篩選器&amp;rbrack; 從隱藏資產清單中移除內容感知填充
* &amp;lbrack;Layers&amp;rbrack; 點選「重設所有設定」不會重設「套用至」下拉選單
* &amp;lbrack;圖層&amp;rbrack; 修正位置小工具的最小與最大調整
* &amp;lbrack;Layers&amp;rbrack; 正確更新篩選器
* &amp;lbrack;Physical Size&amp;rbrack; 確保物理規模在各處都能運作 + 使 Physicalsize 在動態篩選器下變得合理
* &amp;lbrack;Project&amp;rbrack; 建立新資產時，請確保資產解析度為預設解析度（2k x 2k）
* &amp;lbrack;專案&amp;rbrack; 重新開啟目前用於開啟先前版本的專案
* &amp;lbrack;Project&amp;rbrack; Sampler 不再提供還原損毀專案的備份功能
* &amp;lbrack;渲染&amp;rbrack; 以最高 2k 解析度渲染材質縮圖
* &amp;lbrack;UI&amp;rbrack; 防禦程式碼，避免使用者速度超過介面時當機

### **6.0.1**

*（發布日期：2026年5月21日）*

**補充：**

* &amp;lbrack;應用程式&amp;rbrack; 開啟包含 3D 物件或環境燈的專案時提醒使用者
* &amp;lbrack;Captis&amp;rbrack; 讓使用者介面適配小螢幕
* &amp;lbrack;Captis&amp;rbrack; 更新 Captis UI
* &amp;lbrack;通道設定&amp;rbrack; 在 ASM 中使用 SSS 通道時自動啟用 SSS
* &amp;lbrack;Engine&amp;rbrack; 更新 Substance Engine 至 9.4.3 版本
* &amp;lbrack;預設值&amp;rbrack; 將「套用預設縮圖值」開啟
* &amp;lbrack;資源&amp;rbrack; 預設顯示「所有函式庫」，而非資源面板中的「起始資產」
* &amp;lbrack;腳本&amp;rbrack; 新增 Python 函數以管理圖層的「套用至」
* &amp;lbrack;UI&amp;rbrack; 資產清單現在具備響應式功能：資產大小會隨容器調整
* &amp;lbrack;UI&amp;rbrack; 預設顯示 3D/2D 視圖
* &amp;lbrack;UI&amp;rbrack; 從資源管理器放置材質時顯示材質優化彈出視窗
* &amp;lbrack;UI&amp;rbrack; 啟用翻轉裝置列按鈕工具提示

**已修正：**

* &amp;lbrack;應用程式&amp;rbrack; 修正色彩空間問題
* &amp;lbrack;應用程式&amp;rbrack; 修正設定更新程式
* &amp;lbrack;應用程式&amp;rbrack; 當掃描通道設定為自動時，使之啟用
* &amp;lbrack;應用程式&amp;rbrack;主畫面的新增專案按鈕不再會刪除同名的先前專案
* &amp;lbrack;應用程式&amp;rbrack; 在 macOS 上防止退出時當機
* &amp;lbrack;應用程式&amp;rbrack; 防止存取無效資產參照的資產
* &amp;lbrack;應用程式&amp;rbrack; 在調整中從 VersionedImage 存取 surface 時防止當機
* &amp;lbrack;應用程式&amp;rbrack; 在沒有階段時刪除階段時防止當機
* &amp;lbrack;Captis&amp;rbrack; 請確保 Captis 在關閉 Sampler 前已斷開連線
* &amp;lbrack;Captis&amp;rbrack; 防止 USB-2 警告顯示兩次
* &amp;lbrack;頻道設定&amp;rbrack; 修正 OpenPBR 頻道名稱
* &amp;lbrack;頻道設定&amp;rbrack; 更新 OpenPBR 頻道的長標籤
* &amp;lbrack;內容&amp;rbrack; 將所有網格單位從公尺更新到 Cm，以符合 SSS 值
* &amp;lbrack;匯出&amp;rbrack; 確保預設值已插入動態篩選器
* &amp;lbrack;匯出&amp;rbrack;影像現已儲存在工作執行緒中以提升效能
* &amp;lbrack;篩選器&amp;rbrack; 內容感知填充在開啟縮放時當機
* &amp;lbrack;篩選器&amp;rbrack; 無法從資產面板開啟動態篩選器的位置
* &amp;lbrack;篩選器&amp;rbrack; 修正自動平鋪調整步驟中重置所有問題
* &amp;lbrack;篩選器&amp;rbrack; 還原 在樹狀結構建立中停用使用處理
* &amp;lbrack;Filters&amp;rbrack; 設定升頻參數的正確預設值
* &amp;lbrack;篩選器&amp;rbrack;即使產生器位於填色層中，仍更新它們
* &amp;lbrack;Layers&amp;rbrack; 禁止重新命名輸入圖層標頭或佔位圖層
* &amp;lbrack;圖層&amp;rbrack; 防止因指標懸掛而在圖層插入時當機
* &amp;lbrack;圖層&amp;rbrack;扁平化圖層名稱中圖片數量錯誤
* &amp;lbrack;本地化&amp;rbrack; 確保切換語言時預設名稱會更新
* &amp;lbrack;本地化&amp;rbrack; 資源面板中出現多項翻譯問題
* &amp;lbrack;本地化&amp;rbrack; 快速動作類別在地化問題
* &amp;lbrack;效能&amp;rbrack; 僅在開啟區段進行載入調整
* &amp;lbrack;偏好設定&amp;rbrack; 清除偏好設定快取路徑會重設為先前的值
* &amp;lbrack;渲染&amp;rbrack; 使用 Path Tracer 時的記憶體洩漏
* &amp;lbrack;Rendering&amp;rbrack; 在 Vulkan 仍可存取紋理時，防止刪除這些材質
* &amp;lbrack;渲染&amp;rbrack; 紋理旋轉未從 0-1 轉換為 0-360
* &amp;lbrack;腳本&amp;rbrack; 從 Python 文件中移除不存在的類別
* &amp;lbrack;腳本&amp;rbrack; selectedAsset 若未選取資產，則回傳 None
* &amp;lbrack;工具&amp;rbrack;重設材質值現在會停止繪製並清除補丁檢視
* &amp;lbrack;UI&amp;rbrack; 在調整內容時，不要關閉屬性面板中的區段
* &amp;lbrack;UI&amp;rbrack; 懸停時顯示的顏色調整標籤不可見
* &amp;lbrack;UI&amp;rbrack; 修正資產清單響應式行為
* &amp;lbrack;UI&amp;rbrack; 修正 AssetItem 工具提示中的綁定迴圈
* &amp;lbrack;UI&amp;rbrack; 修正：雙擊所選預設群組
* &amp;lbrack;UI&amp;rbrack; 修正圖片呈現器中放置區域
* &amp;lbrack;UI&amp;rbrack; 修正標籤中包含所有語言按鈕的標籤
* &amp;lbrack;UI&amp;rbrack; 修正頻道列表中日文行高彈出視窗
* &amp;lbrack;UI&amp;rbrack; 修正於長度欄位中已接受的訊號
* &amp;lbrack;UI&amp;rbrack; 修正左側控制項過長時的彈出視窗寬度
* &amp;lbrack;UI&amp;rbrack; 修正資產項目中的預覽彈出視窗
* &amp;lbrack;UI&amp;rbrack; 修正粗糙/反光選擇器
* &amp;lbrack;UI&amp;rbrack; 修正字串省略號
* &amp;lbrack;UI&amp;rbrack; 修正字串截斷問題
* &amp;lbrack;UI&amp;rbrack; 修正切換器調整重設按鈕
* &amp;lbrack;UI&amp;rbrack; 選取自訂匯出預設時隱藏材料模型下拉選單
* &amp;lbrack;UI&amp;rbrack; 在匯出彈出視窗的通道清單中移除解析度
* &amp;lbrack;UI&amp;rbrack; 重設為預設版面會保留投影檢視器的設定
* &amp;lbrack;UI&amp;rbrack; 還原「在 Photoshop 中編輯」與「在 Illustrator 中編輯」選單項目

**已移除：**

* &amp;lbrack;UI&amp;rbrack; 移除影像匯入圖層的「套用至」區段
* &amp;lbrack;UI&amp;rbrack; 首次啟動時移除自動開啟快速動作工具提示

## 版本 5

### **5.1.3 浮島**

*（發布日期：2026年1月6日）*

**補充：**

* &amp;lbrack;Captis&amp;rbrack;若防火牆停用 FTP 協定，則顯示警告

**已修正：**

* &amp;lbrack;Captis&amp;rbrack; 在擷取過程中中止可能導致錯誤
* &amp;lbrack;Captis&amp;rbrack;在擷取結束時下載結果會佔用太多記憶體
* &amp;lbrack;Captis&amp;rbrack; 在自動強度設定後立即執行自動對焦可能導致錯誤
* &amp;lbrack;Captis&amp;rbrack;摘要面板中顯示 HDR 的結果
* &amp;lbrack;UI&amp;rbrack; 在某些情況下，MacOS 上的資料夾對話框無法選取正確的資料夾

### **5.1.2 弗洛坦特島**

*（發布日期：2025年11月20日）*

**補充：**

* &amp;lbrack;應用程式&amp;rbrack; 偵測顯示裝置遺失、警告使用者並優雅退出
* &amp;lbrack;圖層&amp;rbrack;在平面化圖層時，訊息傳遞更為精進
* &amp;lbrack;圖層&amp;rbrack;改進了影像匯入與縮窄圖層圖層的縮圖
* &amp;lbrack;Onboarding&amp;rbrack; 更新主畫面學習內容
* &amp;lbrack;Project&amp;rbrack; 恢復當機前最後儲存的會話狀態
* &amp;lbrack;UI&amp;rbrack; 應用程式圖示更新

**已修正：**

* &amp;lbrack;應用程式&amp;rbrack;在 macOS 上將材質插入圖層堆疊可能會導致當機
* &amp;lbrack;應用程式&amp;rbrack; macOS 重負載時可能當機
* &amp;lbrack;應用程式&amp;rbrack; 當視訊記憶體滿時新增圖層時可能當機
* &amp;lbrack;應用程式&amp;rbrack;開啟專案時可能當機
* &amp;lbrack;Captis&amp;rbrack; 若在自動亮度校正後不久啟動自動對焦，則發生故障
* &amp;lbrack;Captis&amp;rbrack; 首次擷取後的可靠性與效能問題
* &amp;lbrack;Captis&amp;rbrack;擷取結束時複製檔案時的緩慢與錯誤
* &amp;lbrack;Captis&amp;rbrack; 查詢 Captis 裝置資訊時出現輕微記憶體洩漏
* &amp;lbrack;匯出&amp;rbrack; 多滑桿外洩參數會導致 .sbsar 檔案損壞
* &amp;lbrack;圖層&amp;rbrack;切換資產時，自動平鋪模式會重設為預設值
* &amp;lbrack;圖層&amp;rbrack;預設自訂基底顏色顯示為紅色
* &amp;lbrack;圖層&amp;rbrack;克隆印章子圖層部分扁平化，會導致渲染問題
* &amp;lbrack;圖層&amp;rbrack;在渲染過程中調整圖層堆疊時可能當機
* &amp;lbrack;層數&amp;rbrack;切換來源頻道時，自動平鋪感興趣區域步驟出現意外錯誤
* &amp;lbrack;Project&amp;rbrack; 建立新材質時有時縮圖錯誤
* &amp;lbrack;快速動作&amp;rbrack; 某些快速動作輸入次數錯誤
* &amp;lbrack;UI&amp;rbrack; 動作群組按鈕的寬度不同
* &amp;lbrack;UI&amp;rbrack; 文字欄位中的清除按鈕有時會觸發焦點喪失
* &amp;lbrack;UI&amp;rbrack; 組合方塊與文字欄位太大
* &amp;lbrack;UI&amp;rbrack; 圖示與標籤錯位
* &amp;lbrack;UI&amp;rbrack; 名稱欄位標籤放置錯誤
* &amp;lbrack;UI&amp;rbrack; 快速動作按鈕標籤錯位
* &amp;lbrack;UI&amp;rbrack; 滑桿顯示後方 0 的範圍過小

**已移除：**

* &amp;lbrack;生成式 AI&amp;rbrack; 生成式 AI 功能移除。 *此功能已從應用程式中移除，服務將於 3 月 5 日停止在先前版本的 Sampler 中運作。*

### **5.1.1 弗洛坦特島**

*（發布日期：2025年9月18日）*

**補充：**

* &amp;lbrack;2D 檢視&amp;rbrack; 能在 2D 視圖中放大更多，以呈現高解析度材質
* &amp;lbrack;Captis&amp;rbrack; 提醒使用者複製檔案時出現問題
* &amp;lbrack;Layers&amp;rbrack; 在複製圖層時，請在新圖層名稱中使用遞增數字

**已修正：**

* &amp;lbrack;2D 檢視&amp;rbrack;在重設 Clone Stamp 的所有屬性後繪製筆劃時，先前建立的筆劃會重新出現
* &amp;lbrack;應用程式&amp;rbrack;「儲存目前專案？」 彈出視窗使用錯誤的專案名稱
* &amp;lbrack;應用程式&amp;rbrack;退出時當機
* &amp;lbrack;應用程式&amp;rbrack;潛在當機
* &amp;lbrack;應用程式&amp;rbrack;有時會產生縮圖，使用錯誤的材質
* &amp;lbrack;Captis&amp;rbrack; 在某些裝置上，執行高解析度掃描時，高度地圖呈現黑色
* &amp;lbrack;Captis&amp;rbrack;當未設定擷取名稱且校正正在執行時，「開始擷取」按鈕不再被停用
* &amp;lbrack;Export&amp;rbrack; 匯出 .sbsar 檔案時，匯出可能會失敗，而使用者不會收到通知
* &amp;lbrack;濾鏡&amp;rbrack;自動平鋪濾鏡的進階參數畫面在調整參數時有時會閃爍
* &amp;lbrack;篩選器&amp;rbrack; 平鋪濾鏡的預設參數會在輸出中產生灰色雜訊
* &amp;lbrack;Filters&amp;rbrack; 有時在高解析度輸入下，自動平鋪濾鏡進階設定不會顯示個別圖案點
* &amp;lbrack;Filters&amp;rbrack; 自訂大小自動平鋪參數的模式大小預設值不正確
* &amp;lbrack;圖層&amp;rbrack;偶爾出現自動平鋪濾鏡的色彩問題，主要在紅色材質上可見
* &amp;lbrack;圖層&amp;rbrack; 有時新增圖層會將部分調整重設為預設值
* &amp;lbrack;實體尺寸&amp;rbrack; 具有實體尺寸資產縮圖的縮圖高度刻度錯誤
* &amp;lbrack;UI&amp;rbrack; 無法重新命名已暴露的參數
* &amp;lbrack;UI&amp;rbrack; 頻道啟用按鈕不是方形的
* &amp;lbrack;UI&amp;rbrack; 如果滑桿標籤過長，則無法使用重設按鈕
* &amp;lbrack;UI&amp;rbrack; 按下回車鍵或點選退出不會移除文字欄位的焦點
* &amp;lbrack;UI&amp;rbrack; 有時會在實體尺寸面板中出現不想要的工具提示
* &amp;lbrack;UI&amp;rbrack; 在建立空白專案時，3D 檢視會顯示錯誤的網格
* &amp;lbrack;UI&amp;rbrack; 在顯示色彩選擇器輸入時，滑鼠移標時其標籤會消失
* &amp;lbrack;UI&amp;rbrack; 在顯示參數時，色點有時會被錯誤定位

### **5.1.0 ÎLE FLOTTANTE**

*（發布日期：2025年8月7日）*

**補充：**

* &amp;lbrack;2D 檢視&amp;rbrack; 筆刷大小現在會根據目前材質解析度自動調整
* &amp;lbrack;3D 檢視&amp;rbrack; 在偏好設定中切換原生顯示縮放以使用 3D 渲染
* &amp;lbrack;應用程式&amp;rbrack; 渲染引擎更新
* &amp;lbrack;Captis&amp;rbrack; 在預覽時新增「make square」功能
* &amp;lbrack;Captis&amp;rbrack; 自動物理尺寸偵測
* 擷取新素材將產生新資產
* &amp;lbrack;Captis&amp;rbrack; 在下拉選單中將解析度選擇從像素面積改為每英吋或每公分像素，而非像素最大面積的解析度
* &amp;lbrack;Captis&amp;rbrack; 對齊校正的情境說明
* &amp;lbrack;Captis&amp;rbrack; 產生粗糙度地圖
* &amp;lbrack;Captis&amp;rbrack;若預設校正檔遺失，會提醒使用者
* &amp;lbrack;篩選器&amp;rbrack; 結構化材料與掃描自動平鋪濾鏡
* &amp;lbrack;濾網&amp;rbrack; 全新摺痕去除濾網
* &amp;lbrack;篩選器&amp;rbrack; 複製印章篩選器中的新功能
* &amp;lbrack;篩選器&amp;rbrack;Equalize 篩選器中的新功能
* &amp;lbrack;Layers&amp;rbrack; 可將圖層攤平化
* &amp;lbrack;圖層&amp;rbrack; 右鍵點擊圖層以重新命名、複製、刪除或扁平化圖層時的右鍵選單
* &amp;lbrack;Onboarding&amp;rbrack; 更新歡迎與新功能畫面內容
* &amp;lbrack;效能&amp;rbrack; 使用裁剪篩選器時的效能提升
* &amp;lbrack;效能&amp;rbrack; 改善 3D 檢視的記憶體使用率
* &amp;lbrack;效能&amp;rbrack; 更新 3D 檢視更快
* &amp;lbrack;實體尺寸&amp;rbrack; 在使用實體尺寸時，啟用「以物理比例顯示」功能，當 Substance 篩選器時使用
* &amp;lbrack;實體尺寸&amp;rbrack;在匯入空堆疊中的影像時，請建議與影像比例更一致的解析度
* &amp;lbrack;快速操作&amp;rbrack; 3 項全新快速掃描操作
* &amp;lbrack;腳本&amp;rbrack; API 以平坦化圖層
* &amp;lbrack;腳本&amp;rbrack; 取得影像匯入圖層中每個影像的檔名
* &amp;lbrack;腳本&amp;rbrack;新增功能以啟用/停用資產的指定通道
* &amp;lbrack;UI&amp;rbrack; 重新設計圖層面板中的圖示與按鈕，以配合新功能
* &amp;lbrack;UI&amp;rbrack; 警告環境光著作已棄用

**已修正：**

* &amp;lbrack;2D 檢視&amp;rbrack;在使用物質篩選器時，選擇「以物理比例顯示」可能無法正常使用
* &amp;lbrack;3D Capture&amp;rbrack; Svg 檔案會列在檔案選擇器中，但不支援
* &amp;lbrack;3D 檢視&amp;rbrack;著色器設定中的發射強度參數無法運作
* &amp;lbrack;3D 檢視&amp;rbrack; 有時建立新資產時網格位置會不正確
* &amp;lbrack;3D 檢視&amp;rbrack; 切換至路徑追蹤渲染在不支援的硬體上當機
* &amp;lbrack;應用程式&amp;rbrack;在未設定尺寸的情況下關閉手動量量彈出視窗時應用程式當機
* &amp;lbrack;應用程式&amp;rbrack; 當機
* &amp;lbrack;應用程式&amp;rbrack; 顯示桌面時（Windows 鍵 + D 鍵盤快速鍵）在 Windows 上凍結
* &amp;lbrack;應用程式&amp;rbrack; 切換語言時可能當機
* &amp;lbrack;Captis&amp;rbrack;預覽資料無效時當機
* &amp;lbrack;Captis&amp;rbrack;放大後無法完全縮小
* &amp;lbrack;Captis&amp;rbrack; 在某些精靈步驟中缺少本地化
* &amp;lbrack;Captis&amp;rbrack; 使用 Captis 時退出時可能發生當機
* &amp;lbrack;Captis&amp;rbrack;若裝置缺少校正檔案，掃描將無法運作
* &amp;lbrack;濾鏡&amp;rbrack; 使用複製印章濾鏡時的筆刷預覽可能會因材質與筆刷大小而錯誤
* &amp;lbrack;篩選器&amp;rbrack; 使用升頻濾鏡後的輸出大小錯誤
* &amp;lbrack;篩選器&amp;rbrack; 環境旋轉與風格化篩選器缺少圖示
* &amp;lbrack;Filters&amp;rbrack; 更新部分篩選器可能導致渲染錯誤
* &amp;lbrack;圖層&amp;rbrack;混合兩個材質時首次渲染錯誤
* &amp;lbrack;Layers&amp;rbrack; 即使只有一次更新，更新圖層按鈕仍顯示「全部更新」
* &amp;lbrack;圖層&amp;rbrack;在匯入圖層堆疊中的影像時進行不必要的計算
* &amp;lbrack;效能&amp;rbrack; 改善法線貼圖格式處理以縮短渲染時間
* &amp;lbrack;實體尺寸&amp;rbrack;手動測量彈出視窗僅在自動測量後有效
* &amp;lbrack;實體尺寸&amp;rbrack;啟用實體尺寸時，匯出彈出視窗中的匯出解析度錯誤
* &amp;lbrack;快速操作&amp;rbrack; 產生的資產名稱缺少本地化
* &amp;lbrack;UI&amp;rbrack; 懸停時的資產預覽可能不會顯示
* &amp;lbrack;UI&amp;rbrack; 點擊「重設為預設值」按鈕可能會破壞部分控制功能
* &amp;lbrack;UI&amp;rbrack; 切換專案時錯誤訊息未被清除
* &amp;lbrack;UI&amp;rbrack; 確保在沒有資產時，視圖口與屬性面板中的材質名稱為空
* &amp;lbrack;UI&amp;rbrack; 視角參數的「重設為預設值」按鈕無法運作
* &amp;lbrack;UI&amp;rbrack; 重設為預設值按鈕重疊
* &amp;lbrack;UI&amp;rbrack; 面板脫離底座時，某些按鈕無法點擊
* &amp;lbrack;UI&amp;rbrack; 紋理傾斜 V 參數在檢視器設定與 3D 檢視中部分隱藏

**已移除：**

* &amp;lbrack;3D 擷取&amp;rbrack; 移除 3D 擷取支援
* &amp;lbrack;應用程式&amp;rbrack; 移除 macOS x86 支援

### **5.0.3 榛果**

*（發布日期：2025年6月3日）*

**補充：**

* &amp;lbrack;Captis&amp;rbrack; 允許將材料命名為與已存在材料相同的名稱
* &amp;lbrack;Captis&amp;rbrack; 將錯誤訊息移至彈出視窗而非吐司
* &amp;lbrack;濾鏡&amp;rbrack; 更新刺繡
* &amp;lbrack;偏好設定&amp;rbrack; 在檢視器設定與著色器設定中新增重置
* &amp;lbrack;UI&amp;rbrack; 不在專案資產上顯示「顯示位置」選單項目

**已修正：**

* &amp;lbrack;3D Capture&amp;rbrack;網格後製濾鏡無法輸出預期的地圖
* &amp;lbrack;3D 檢視&amp;rbrack; 3D 檢視因著色器快取損壞而無法運作
* &amp;lbrack;3D 檢視&amp;rbrack;當場景呈 Z-up 時，地面平面與網格為垂直
* &amp;lbrack;3D 檢視&amp;rbrack;網格有時會消失
* &amp;lbrack;應用程式&amp;rbrack; 在未登入的情況下關閉登入視窗，有時會導致應用程式當機
* &amp;lbrack;應用程式&amp;rbrack; 當外掛設定檔存取被拒絕時當機
* &amp;lbrack;應用程式&amp;rbrack; 儲存專案時，目前材料會取消選取
* &amp;lbrack;應用程式&amp;rbrack; 重設為預設版面配置時，解析度會設定為 64x64
* &amp;lbrack;應用程式&amp;rbrack; 取樣器在渲染圖層堆疊時有時會當機
* &amp;lbrack;匯出&amp;rbrack;匯出解析度有時會重設為 64x64
* &amp;lbrack;匯出&amp;rbrack;有時無法匯出 .sbs/.sbsar 檔案
* &amp;lbrack;圖層&amp;rbrack;新增基材按鈕在材質為空時不會有任何作用
* &amp;lbrack;圖層&amp;rbrack; 在複製材質時，貼圖平鋪會被更改
* &amp;lbrack;實體尺寸&amp;rbrack;若在匯入映像前已將實體尺寸面板停靠，自動測量功能無法運作
* &amp;lbrack;腳本&amp;rbrack;自動儲存外掛程式故障
* &amp;lbrack;UI&amp;rbrack; 匯出對話框中的間距錯誤
* &amp;lbrack;UI&amp;rbrack; 調整的滑桿動畫不再運作
* &amp;lbrack;UI&amp;rbrack; 滑桿在需要時不會吸附成整數值
* &amp;lbrack;UI&amp;rbrack; 部分下拉選單會被裁切

### **5.0.2 榛果**

*（發布日期：2025年4月22日）*

**已修正：**

* &amp;lbrack;應用程式&amp;rbrack; 首頁的返回按鈕壞掉了
* &amp;lbrack;應用程式&amp;rbrack; 若磁碟中存在先前版本的損毀資料，Sampler 有時無法啟動
* &amp;lbrack;應用程式&amp;rbrack; 匯入的影像不會出現在視窗或圖層堆疊中
* &amp;lbrack;Captis&amp;rbrack; Captis IP 位址欄位即使重新啟動 Sampler 後仍為空白
* &amp;lbrack;Captis&amp;rbrack; 即時攝影機預覽僅在應用程式語言設為英文時有效
* &amp;lbrack;匯出&amp;rbrack; 匯出時當機 &amp;lbrack;圖層&amp;rbrack; 在先前儲存的專案中，繪畫有時無法正常運作
* &amp;lbrack;Layers&amp;rbrack; Sampler 有時會在只更新一個通道時更新所有材質
* &amp;lbrack;圖層&amp;rbrack; 升級至 5.0.x 後無法在圖層堆疊中使用材質混合
* &amp;lbrack;圖層&amp;rbrack; 使用先前的影像轉材質（AI）版本更新專案，將材質全黑
* &amp;lbrack;圖層&amp;rbrack;當嘗試匯入不支援的影像時，Sampler 會建立一個損壞的圖層
* &amp;lbrack;腳本&amp;rbrack;Python API 的部分內容無法在空專案中運作
* &amp;lbrack;UI&amp;rbrack; 選單項目有時會溢出檔案選單

### **5.0.1 榛果**

*（發布日期：2025年3月20日）*

**新增**

* &amp;lbrack;應用程式&amp;rbrack; 更新顯示驅動程式相容性清單
* &amp;lbrack;Captis&amp;rbrack; 當作業系統政策阻擋 HP Z Captis 使用時，顯示彈出視窗
* &amp;lbrack;快速動作&amp;rbrack; 說明為何工具提示中快速動作被停用
* &amp;lbrack;UI&amp;rbrack; 當機報告視窗 UI 樣式
* &amp;lbrack;UI&amp;rbrack; 複製到剪貼簿時，顯示一個吐司表示已完成

**已修正：**

* &amp;lbrack;2D 檢視&amp;rbrack; 在球面投影關閉時，曝光滑桿不會生效
* &amp;lbrack;2D 檢視&amp;rbrack; 在紋理外繪製會產生中斷的筆劃
* &amp;lbrack;2D 檢視&amp;rbrack;曝光按鈕沒有工具提示。
* &amp;lbrack;2D 檢視&amp;rbrack;在非方形影像側邊縮放時，滑鼠不會跟著滑鼠移動
* &amp;lbrack;3D Capture &amp;rbrack; 3D Capture 在 Windows 11 24H2 上無法運作
* &amp;lbrack;3D Capture&amp;rbrack;如果在網格重建步驟中退出 Sampler，會當機
* &amp;lbrack;3D 檢視&amp;rbrack; 運算時間有時會顯示為 0ms
* &amp;lbrack;3D 檢視&amp;rbrack;當投影從正投影切換為透視時，視窗會變灰
* &amp;lbrack;應用程式&amp;rbrack; 在檢查 GPU 功能時啟動時當機
* &amp;lbrack;應用程式&amp;rbrack; 安裝過程中當機
* &amp;lbrack;應用程式&amp;rbrack;在右鍵點擊元資料欄位後退出時當機
* 從作業系統檔案總管開啟 SBSAR 時，環境燈消失
* &amp;lbrack;應用程式&amp;rbrack;在執行 Sampler 時開啟 .sbsar 會變更紋理平鋪設定
* &amp;lbrack;Captis&amp;rbrack; 部分元資料可能無法在擷取步驟間傳輸
* &amp;lbrack;Captis&amp;rbrack; 所建立資產的名稱並非元資料欄位中所輸入的名稱
* &amp;lbrack;內容&amp;rbrack;範例專案提示，要求篩選器更新但已更新至最新版本
* &amp;lbrack;Filters&amp;rbrack; Normal/高度調整濾鏡沒有圖示
* &amp;lbrack;圖層&amp;rbrack; 無法變更影像匯入圖層中的影像
* &amp;lbrack;圖層&amp;rbrack;使用升頻篩選器時當機
* &amp;lbrack;圖層&amp;rbrack;將專案中舊影像更新為材質時，材質會變成全黑
* &amp;lbrack;渲染&amp;rbrack; 在建立資產後立即調整圖層堆疊會破壞渲染效果
* &amp;lbrack;腳本&amp;rbrack;當專案中沒有資產時，自動儲存插拔會當機
* &amp;lbrack;工具&amp;rbrack; 筆刷工具列中缺少筆刷大小值
* &amp;lbrack;UI&amp;rbrack; 變更應用程式語言不會更新主畫面中的部分標籤
* &amp;lbrack;UI&amp;rbrack; 在滑桿文字欄位按下 Escape 或 Enter 鍵不會失去焦點
* &amp;lbrack;UI&amp;rbrack; 在「內容」面板中，「全部重設」按鈕與資產名稱標籤重疊
* &amp;lbrack;UI&amp;rbrack; 擴充底座與拆卸面板時的問題
* &amp;lbrack;UI&amp;rbrack; 在覆蓋面板中捲動也會在底層視窗中捲動
* &amp;lbrack;UI&amp;rbrack; 在主畫面的「最近專案」區段切換至清單檢視無法正常運作
* &amp;lbrack;UI&amp;rbrack; 視窗顯示模式按鈕圖示總是顯示 2D/3D

### **5.0.0 榛果**

*（發布日期：2025年2月20日）*

**新增**

* &amp;lbrack;入門&amp;rbrack; 全新首頁，提供快速存取學習內容、範例專案、快速操作及近期專案。
* &amp;lbrack;Onboarding&amp;rbrack; 快速開始使用全新快速操作，可從首頁及專用面板存取
* &amp;lbrack;Onboarding&amp;rbrack; &amp;lbrack;內容&amp;rbrack; 快速動作是預先定義的工作流程，用來填充圖層堆疊中最常用的圖層
* &amp;lbrack;Onboarding&amp;rbrack; 可透過新的快速啟動選單、快速操作或自訂專案建立新專案
* &amp;lbrack;Onboarding&amp;rbrack; 可透過專用按鈕直接從首頁建立空白專案
* &amp;lbrack;3D 檢視&amp;rbrack;全新先進光柵化器與路徑追蹤器，帶來全新的渲染能力（如塗層、光澤、半透明、次表面散射等特性）及整個 Substance 生態系統的視覺一致性
* &amp;lbrack;3D 檢視器&amp;rbrack; 檢視器設定現在可直接在 3D 檢視中存取
* &amp;lbrack;3D 檢視&amp;rbrack;可將渲染快照儲存在剪貼簿或檔案中
* &amp;lbrack;3D 檢視&amp;rbrack; 顯示格線以視覺化場景原點
* &amp;lbrack;3D 檢視&amp;rbrack; 啟用地面平面以捕捉陰影與反射
* &amp;lbrack;3D 檢視&amp;rbrack; 控制您的地面平面的反射與不透明度
* &amp;lbrack;3D 擷取&amp;rbrack;將網格定位於地面
* &amp;lbrack;應用程式&amp;rbrack; 在應用程式啟動時檢查硬體相容性
* &amp;lbrack;應用程式&amp;rbrack; 當機發生後立即開啟當機回報視窗
* &amp;lbrack;內容&amp;rbrack; 開啟範例專案以輕鬆開始
* &amp;lbrack;匯出&amp;rbrack; 以 USD 檔案格式匯出 Adobe Standard 材質著色器
* &amp;lbrack;生成式 AI&amp;rbrack; 在影像到材質工作流程中使用影像作為輸入時，勾選「勿推論」標籤
* &amp;lbrack;專案&amp;rbrack;縮圖儲存在專案檔案中，以加快專案開啟速度
* &amp;lbrack;Project&amp;rbrack; 在偏好設定中設定在專案檔案中儲存快取資料，並提供不同模式（無快取、輕快取、滿快取）
* &amp;lbrack;腳本&amp;rbrack; &amp;lbrack;破壞變更&amp;rbrack; Qt 遷移至 Qt6.15 - 影響現有外掛的相容性
* &amp;lbrack;Scripting&amp;rbrack; 預設外掛與腳本資料夾現已位於 Documents 資料夾
* &amp;lbrack;腳本&amp;rbrack; 新增外掛介面，與主取樣器面板視覺一致
* &amp;lbrack;腳本&amp;rbrack; Access 2 外掛範例以探索 Sampler 外掛功能
* &amp;lbrack;腳本&amp;rbrack;新增 open_3d_catpure（） 函數
* &amp;lbrack;腳本&amp;rbrack;插入圖層時，控制該圖層是插入目標位置的上方還是下方

**已修正：**

* &amp;lbrack;3D Capture&amp;rbrack; 若在 macOS 上無法啟動物件擷取，會當機
* &amp;lbrack;應用程式&amp;rbrack;退出時當機
* &amp;lbrack;應用程式&amp;rbrack; 在將資產加入專案面板時於出口時當機
* &amp;lbrack;應用程式&amp;rbrack; 除非按 Enter 鍵，否則重新命名專案資產無法運作
* &amp;lbrack;應用程式&amp;rbrack;在應停用時，復原與重做選單項目未被停用
* &amp;lbrack;資產&amp;rbrack; 無法從資產面板的「所有資料庫」區段刪除資產
* &amp;lbrack;內容&amp;rbrack; Atlas 建立器 - 如有不透明度地圖，請使用現有的不透明度地圖
* &amp;lbrack;內容&amp;rbrack; 色彩 ID 混合 - 修正基色中選擇顏色的問題
* &amp;lbrack;Layers&amp;rbrack; 避免使用產生器時的無謂計算
* &amp;lbrack;層數&amp;rbrack;調整產生器可能導致觸發過多運算
* &amp;lbrack;效能&amp;rbrack; 改善 GPU 記憶體管理
* &amp;lbrack;效能&amp;rbrack; 重啟應用程式時可能無法使用 Render cache
* &amp;lbrack;資源&amp;rbrack;檔案在資產面板中無法顯示唯讀檔案
* &amp;lbrack;腳本&amp;rbrack; 允許新增另一圖層後重複使用該圖層
* &amp;lbrack;腳本&amp;rbrack; 在同一腳本中多次更改圖層堆疊結構可能會失敗

**已移除：**

* &amp;lbrack;應用程式&amp;rbrack; 移除對 .dng 與 .nef 映像檔的支援

## 版本 4

### **4.5.2 格呂耶爾**

*（發布日期：2024年11月7日）*

**已修正：**

* &amp;lbrack;內容&amp;rbrack;裁切、刺繡與高度混合篩選器

### **4.5.1 格呂耶爾**

*（發布日期：2024年7月30日）*

**已修正：**

* &amp;lbrack;圖層&amp;rbrack; 繪製灰階遮色片無法運作，會影響像是複製印章、繪圖扭曲、內容感知填色等工具

### **4.5.0 格呂耶爾**

*（發布日期：2024年7月18日）*

**新增**

* &amp;lbrack;互通性&amp;rbrack; 將素材傳送至 UE5、Blender、Maya、3DsMax Unity
* &amp;lbrack;內容&amp;rbrack; 全新材質產生器類別 - 漸層
* &amp;lbrack;內容&amp;rbrack; HDRI 工具 - 全新環境旋轉濾鏡

**已修正：**

* &amp;lbrack;Exposed Parameters&amp;rbrack; Exposing .sbsar 輸入值無法正常運作
* &amp;lbrack;圖層&amp;rbrack; 底色在灰階影像下會變紅
* &amp;lbrack;渲染&amp;rbrack; 用於色彩通道的灰階影像色彩空間錯誤
* &amp;lbrack;腳本&amp;rbrack; 使用匯出預設有時無法匯出預期的頻道
* &amp;lbrack;Content&amp;rbrack; Dirt - 在 Image 上套用 Dirt 濾鏡至材質時，會產生黑色法線
* &amp;lbrack;內容&amp;rbrack; 浮雕 - 浮雕濾鏡中圖案的縮放在 0 與 1 之間並非線性
* &amp;lbrack;內容&amp;rbrack; 讓它成為磚塊 - 改善正常與高度一致性

### **4.4.1 火鍋**

*（發布日期：2024年6月6日）*

**已修正：**

* &amp;lbrack;內容&amp;rbrack; 缺少髒污濾波器
* &amp;lbrack;生成式 AI&amp;rbrack; 使用影像到貼圖時有時會發生網路錯誤

### **4.4.0 火鍋**

*（發布日期：2024年5月23日）*

**補充：**

* &amp;lbrack;應用程式&amp;rbrack; 3D 擷取快取現已儲存在獨立的子資料夾中
* &amp;lbrack;生成式 AI&amp;rbrack; 影像到紋理（Beta）
* &amp;lbrack;生成式 AI&amp;rbrack; 文字轉模式（Beta）
* &amp;lbrack;生成式 AI&amp;rbrack; 文字轉質感（Beta版）
* &amp;lbrack;腳本&amp;rbrack; 資產現在擁有「resource」屬性
* &amp;lbrack;腳本&amp;rbrack;圖層現在擁有「output_usages」屬性

**已修正：**

* &amp;lbrack;應用程式&amp;rbrack;開啟損毀專案檔案時當機
* &amp;lbrack;應用程式&amp;rbrack; 當專案包含損毀資產時當機
* &amp;lbrack;應用程式&amp;rbrack; 在 Windows 拔除顯示器時當機
* &amp;lbrack;應用程式&amp;rbrack; Windows 工作列中的應用程式圖示錯誤
* &amp;lbrack;應用程式&amp;rbrack; 主要設定檔損壞可能導致檔案被刪除
* &amp;lbrack;應用程式&amp;rbrack; 面板會出現在彈出視窗前方
* &amp;lbrack;內容&amp;rbrack; 材質產生器的縮圖模糊
* &amp;lbrack;匯出&amp;rbrack;匯入影像產生的不透明度通道在匯出 .sbs/.sbsar 時會中斷
* &amp;lbrack;Filters&amp;rbrack; Upscale 可能會因其輸入層而當機
* &amp;lbrack;生成式 AI&amp;rbrack;在收到服務意外結果時可能發生當機
* &amp;lbrack;腳本&amp;rbrack;從環境變數自動載入外掛時當機
* &amp;lbrack;腳本&amp;rbrack; 在以 API 指派輸出使用量時可能發生當機

### **4.3.3 EMPANADA**

*（發布日期：2024年3月26日）*

**補充：**

* &amp;lbrack;3D 擷取&amp;rbrack; 後製過程中新增進階自動 UV 參數
* &amp;lbrack;濾鏡&amp;rbrack; 穿孔濾鏡：可反轉並變更自訂圖案的大小

**已修正：**

* &amp;lbrack;3D 擷取&amp;rbrack; 在 macOS 上基底顏色可能不正確
* &amp;lbrack;3D 擷取&amp;rbrack;處理新版本時當機
* &amp;lbrack;3D 擷取&amp;rbrack; 後製步驟在 macOS 上可能會當機
* &amp;lbrack;3D 擷取&amp;rbrack;網格變形圖層可能導致渲染錯誤
* &amp;lbrack;應用程式&amp;rbrack; 在先前一個實例仍在匯出時啟動 Sampler 時當機
* &amp;lbrack;應用程式&amp;rbrack; Sampler 首次啟動時會暫時無反應
* &amp;lbrack;匯出&amp;rbrack;各向異性角度圖未匯出
* &amp;lbrack;Filters&amp;rbrack; 將布料織法加入圖層堆疊可能導致當機
* &amp;lbrack;Filters&amp;rbrack; 將 Emboss 加入圖層堆疊可能會導致當機
* &amp;lbrack;Filters&amp;rbrack; 內容感知填充在使用 32 位元影像時會當機
* &amp;lbrack;Filters&amp;rbrack; Emboss：下方圖層的不透明度不會完全覆寫
* &amp;lbrack;Filters&amp;rbrack; Fill：混合模式在 Designer 和 Painter 中無法運作
* &amp;lbrack;濾鏡&amp;rbrack; 刺繡：自動顏色選擇失效
* &amp;lbrack;偏好設定&amp;rbrack; 防止設定不支援的 3D 擷取快取路徑
* &amp;lbrack;偏好設定&amp;rbrack; 「正常格式」偏好設定無法運作
* &amp;lbrack;腳本&amp;rbrack;Asset.export_material 的 channels 參數區分大小寫

### **4.3.2 EMPANADA**

*（發布日期：2024年2月22日）*

**已修正：**

* &amp;lbrack;應用程式&amp;rbrack; 在 Windows 上的網路共用資料夾中儲存專案會損壞專案檔案

### **4.3.1 EMPANADA**

*（發布日期：2024年2月15日）*

**已修正：**

* &amp;lbrack;3D 擷取&amp;rbrack;在批次產生遮罩時影像檔案無法存取時當機
* &amp;lbrack;匯出&amp;rbrack; 將材料輸出為裁切圖層或相對於輸入政策層的材料時，結果無效
* &amp;lbrack;圖層&amp;rbrack;渲染圖層堆疊時罕見當機
* &amp;lbrack;Filters&amp;rbrack; 刺繡 - 修正在 MacOS 上使用材質輸入時的問題
* &amp;lbrack;Filters&amp;rbrack; 風格化 - 支援材質產生器
* &amp;lbrack;Filters&amp;rbrack; 模式 - 修正參數命名
* &amp;lbrack;Localization&amp;rbrack;「另存為...」 在硬體資訊視窗中，說明選單下顯示未本地化

### **4.3.0 EMPANADA**

*（發布日期：2024年1月25日）*

**新增**

* &amp;lbrack;Assets&amp;rbrack; 新增資產類型：材質產生器
* &amp;lbrack;資產&amp;rbrack; 入門資產中新增的材質
* &amp;lbrack;資產&amp;rbrack; 在屬性面板中新增影像參數的資產選擇器
* &amp;lbrack;Assets&amp;rbrack; 將材質產生器從資產面板拖放到屬性面板中的影像選取器
* &amp;lbrack;資產&amp;rbrack; 從作業系統檔案總管拖放紋理產生器
* &amp;lbrack;Assets&amp;rbrack; 篩選器可透過影像輸入上的使用者標籤建議擬合產生器
* &amp;lbrack;Assets&amp;rbrack; 紋理產生器可以透過使用者標籤定義應該推薦哪些濾鏡
* &amp;lbrack;內容&amp;rbrack; 新透視裁切篩選器
* &amp;lbrack;內容&amp;rbrack; 新增風格化篩選器
* &amp;lbrack;內容&amp;rbrack; 填充篩選器的混合模式
* &amp;lbrack;內容&amp;rbrack; 更新後的刺繡濾鏡
* &amp;lbrack;內容&amp;rbrack;更新的油漆包裹濾鏡
* &amp;lbrack;內容&amp;rbrack; 已更新所有篩選器以支援材質產生器
* &amp;lbrack;圖層&amp;rbrack;在將紋理產生器加入圖層堆疊時，可選擇其輸出通道
* &amp;lbrack;圖層&amp;rbrack; 能輕鬆在材質產生器上列出並套用預設值
* &amp;lbrack;圖層&amp;rbrack; 在影像選取器中顯示紋理產生器預覽
* &amp;lbrack;圖層&amp;rbrack;紋理產生器的參數可以被曝光並匯出
* &amp;lbrack;圖層&amp;rbrack; 在使用紋理匯入建立範本匯入單一影像時，指定基底顏色的使用方式
* &amp;lbrack;圖層&amp;rbrack;在屬性面板中嘗試拖放不相容檔案時的回饋
* &amp;lbrack;圖層&amp;rbrack; 從匯入影像的 alpha 通道產生不透明度通道
* &amp;lbrack;圖層&amp;rbrack; 影像到材質（AI）在變更類別時計算速度更快
* &amp;lbrack;圖層&amp;rbrack; 在使用建立範本後選擇最相關的圖層
* &amp;lbrack;圖層&amp;rbrack; 現在可以在「進階參數」群組中透過滑桿調整位置元件
* &amp;lbrack;匯出&amp;rbrack; 在佇列中顯示百分比，而非原始數字
* &amp;lbrack;互通性&amp;rbrack; 不透明度通道現在在傳送給 Painter 時被識別為 alpha 通道
* &amp;lbrack;應用程式&amp;rbrack; 新增對話框以顯示及儲存硬體資訊
* &amp;lbrack;應用程式&amp;rbrack;新增偏好設定，可變更每個專案的預設高度刻度
* &amp;lbrack;應用程式&amp;rbrack; 改善過時資產的顯示方式
* &amp;lbrack;腳本&amp;rbrack;新增 asset.documentResolution（） 與 asset.setDocumentResolution（） 函數
* &amp;lbrack;腳本&amp;rbrack;新增 select_asset（） 函數
* &amp;lbrack;腳本&amp;rbrack; Python 材質產生元 API
* &amp;lbrack;Scripting&amp;rbrack; get_project_assets（） 現在回傳 3D 物件
* &amp;lbrack;UI&amp;rbrack; 資產縮圖大小可在資產面板中變更
* &amp;lbrack;UI&amp;rbrack; 更新視窗顯示圖示

**已修正：**

* &amp;lbrack;2D 視圖&amp;rbrack;滑鼠滾輪縮放時被阻擋在 244%
* &amp;lbrack;應用程式&amp;rbrack; 初始化圖形 API 時啟動時當機
* &amp;lbrack;應用程式&amp;rbrack;若專案名稱包含 # 字元，則當機
* &amp;lbrack;應用程式&amp;rbrack;開啟舊專案時可能當機
* &amp;lbrack;應用程式&amp;rbrack; 重新開啟目前專案可能導致當機
* &amp;lbrack;應用程式&amp;rbrack;若未儲存，部分專案變更未登錄且關閉專案時會無預警遺失
* &amp;lbrack;Export&amp;rbrack; .sbs/.sbsar 在使用多個相同名稱檔案時匯出問題
* &amp;lbrack;匯出&amp;rbrack;匯出灰階影像的色彩空間錯誤 .sbs/.sbsar 檔案
* &amp;lbrack;Filters&amp;rbrack; 不透明度混合行為問題
* &amp;lbrack;圖層&amp;rbrack;.svg檔案有時未以正確解析度呈現
* &amp;lbrack;效能&amp;rbrack; 部分專案儲存在磁碟上的儲存是不必要的
* &amp;lbrack;Project&amp;rbrack; 匯入舊專案不會載入相關預設
* &amp;lbrack;腳本&amp;rbrack; 無法取得第一個插入圖層的參數
* &amp;lbrack;UI&amp;rbrack; 滑鼠懸停時的預覽彈出視窗可能會出現在錯誤的位置或畫面
* &amp;lbrack;UI&amp;rbrack; 未停靠面板顯示並可於歡迎畫面上方使用

### **4.2.2 DORAYAKI**

*（發布日期：2023年12月5日）*

**補充：**

* &amp;lbrack;3D 擷取 → 3D 擷取現在在 Windows 上速度提升 5% 至 10%
* &amp;lbrack;3D 擷取&amp;rbrack; 改善網格清理，避免大規模破壞
* &amp;lbrack;引擎&amp;rbrack; 將 Substance Engine 更新至 9.0.3 版本
* &amp;lbrack;Layers&amp;rbrack; 內容感知填充：上游更新、各種使用案例修正及 Linux 支援

**已修正：**

* &amp;lbrack;3D 擷取&amp;rbrack;在對齊後點選「返回」再按「下一步」不會更新點雲
* &amp;lbrack;3D 擷取→新增到專案後顯示的網格，並帶有孔洞
* &amp;lbrack;應用程式&amp;rbrack; 在 3D 擷取結束後退出全螢幕模式時當機
* &amp;lbrack;應用程式&amp;rbrack;製作映像檔時當機
* &amp;lbrack;應用程式&amp;rbrack;如果退出 Sampler 時在「所有資料庫」中，資產面板在重新啟動時會變空
* &amp;lbrack;應用程式&amp;rbrack; 匯出材料時的記憶體洩漏
* &amp;lbrack;應用程式&amp;rbrack; 開啟包含先前範例版本的專案儲存可能導致當機
* &amp;lbrack;應用程式&amp;rbrack; 3D 網格轉換失敗時可能的當機
* &amp;lbrack;應用程式&amp;rbrack;在執行 Sampler 時開啟 .sbsar 時發生靜默當機
* &amp;lbrack;匯出&amp;rbrack;匯出具有自訂用法的 .sbs/.sbsar 檔案時當機
* &amp;lbrack;匯出&amp;rbrack;匯出的法線貼圖無論使用者設定為何，皆為 DirectX
* &amp;lbrack;匯出&amp;rbrack; 在 macOS 上將 3D 物件匯出為 FBX 檔案無法運作
* &amp;lbrack;匯出&amp;rbrack;將帶有刺繡濾鏡的圖層堆疊匯出為 .sbs/.sbsar 檔案時的不一致
* &amp;lbrack;匯出&amp;rbrack;有時匯出 .sbs/.sbsar 檔案無法運作
* &amp;lbrack;匯出&amp;rbrack;有時匯出 .sbs/.sbsar 檔案時，影像的位元深度不正確
* &amp;lbrack;圖層&amp;rbrack;將 Splatter 圖層隱藏，會改為顯示其第一個子圖層
* &amp;lbrack;圖層&amp;rbrack; 在亮度/對比圖層載入遮色片時當機
* &amp;lbrack;圖層&amp;rbrack;刪除圖層後會顯示誤導性錯誤訊息
* &amp;lbrack;圖層&amp;rbrack;降級資產時可能當機
* &amp;lbrack;Layers&amp;rbrack; 除非在通道設定面板強制使用，否則部分輸出不會連接到輸入
* &amp;lbrack;實體大小&amp;rbrack;參考層下拉選單可能會誤重置
* &amp;lbrack;UI&amp;rbrack; 匯入範本資訊圖示需要更新
* &amp;lbrack;UI&amp;rbrack; 視圖口捷徑提示，每次視圖埠配置變更時都會出現

### **4.2.1 DORAYAKI**

*（發布日期：2023年9月21日）*

**新增：**

* &amp;lbrack;內容&amp;rbrack; 影像到材質 - 改善法線貼圖中微細節生成
* &amp;lbrack;內容&amp;rbrack; 影像到材質 - 新增愉悅強度參數
* &amp;lbrack;圖層&amp;rbrack; 圖片可以加入到「影像匯入圖層」中
* &amp;lbrack;圖層&amp;rbrack; 圖片可以在「影像匯入圖層」中移除
* &amp;lbrack;圖層&amp;rbrack; 現在可以刪除無效圖層
* &amp;lbrack;2D 檢視&amp;rbrack; Shift+C 快速鍵以循環回轉頻道
* &amp;lbrack;3D Capture&amp;rbrack; 當使用者匯入少於 20 張影像時，顯示警告吐司
* &amp;lbrack;應用程式&amp;rbrack; 新增設定以設定預設材質紋理平鋪值
* &amp;lbrack;Onboarding&amp;rbrack; 更新的影像轉材質（AI）及放大教學介面
* &amp;lbrack;腳本&amp;rbrack; 3D 擷取 API：當 Capture3dState 設定為對齊時，DatasetInfo 擁有更多資料
* &amp;lbrack;Scripting&amp;rbrack;新增create_asset（）的select_asset參數。 新增函數：wait_for_computation（） 與 clear_render_cache（）

**已修正：**

* &amp;lbrack;圖層&amp;rbrack;當裁切區域非常小時當機
* &amp;lbrack;圖層&amp;rbrack;新增或調整裁切濾鏡時當機
* &amp;lbrack;圖層&amp;rbrack;將裁切區域設為方形會導致材料輸出解析度錯誤
* &amp;lbrack;Layers&amp;rbrack; 當多個圖層被停用時，輸出有時會消失
* &amp;lbrack;圖層&amp;rbrack; 渲染快取可能無法正確失效，並使用影像轉材質（AI）及放大濾鏡
* &amp;lbrack;Layers&amp;rbrack; 在警告彈出視窗中選擇「不要再次顯示此訊息」時，無法新增升頻濾鏡
* &amp;lbrack;圖層&amp;rbrack;修改後無法在刺繡篩選器中還原影像
* &amp;lbrack;匯出&amp;rbrack;變更法線格式時匯出的法線貼圖解析度變更
* &amp;lbrack;匯出&amp;rbrack; 在匯出環境時移除「\_environment」檔名後綴
* &amp;lbrack;匯出&amp;rbrack;當圖層堆疊中有 Warp Transform 圖層時，無法匯出 .sbsar 檔案
* &amp;lbrack;2D 檢視&amp;rbrack;「Fit to screen」在解析度變更時無法運作
* &amp;lbrack;應用程式&amp;rbrack; 在計算時關閉應用程式視窗後，應用程式程序仍可能仍在執行
* &amp;lbrack;應用程式&amp;rbrack;退出時當機
* &amp;lbrack;應用程式&amp;rbrack; 切換 GPU 加速神經網路時失效渲染快取
* &amp;lbrack;腳本&amp;rbrack; 將外掛命名為現有面板名稱會導致意外行為
* &amp;lbrack;UI&amp;rbrack; 點擊帶有工具提示的項目，提示會消失直到重新啟動
* &amp;lbrack;UI&amp;rbrack; 切換資產時高度縮放值可能會變更
* &amp;lbrack;UI&amp;rbrack; 組合框中的邊界錯誤

### **4.2 DORAYAKI**

*（發布日期：2023年9月5日）*

**補充：**

* &amp;lbrack;內容&amp;rbrack;大幅改進影像轉材質（AI）及 Delighter 濾鏡
* &amp;lbrack;內容&amp;rbrack; 新增升級濾鏡
* &amp;lbrack;內容&amp;rbrack; 裁剪濾鏡現在具有動態輸出解析度。
* &amp;lbrack;材料建立範本&amp;rbrack; 新增文件大小設定。
* &amp;lbrack;材質建立範本&amp;rbrack; 新增「新增裁切」切換按鈕。
* &amp;lbrack;材質建立範本&amp;rbrack; 新增「Upscale 材質」切換功能
* &amp;lbrack;材質建立範本&amp;rbrack; 顯示匯入影像大小
* &amp;lbrack;材質建立範本&amp;rbrack; 當部分匯入圖片無法使用時提供回饋
* &amp;lbrack;材質建立範本&amp;rbrack; 當影像尺寸不一致時發出警告
* &amp;lbrack;材質建立範本&amp;rbrack;新增警告與工具提示
* &amp;lbrack;圖層&amp;rbrack; 顯示圖層堆疊中圖層的解析度
* &amp;lbrack;圖層&amp;rbrack; 圖層計算解析度現在可設定為文件大小或輸入大小
* &amp;lbrack;圖層&amp;rbrack; 在圖層堆疊中顯示圖層解析度
* &amp;lbrack;圖層&amp;rbrack;在適用時將圖層解析度政策切換為文件或圖層輸入
* &amp;lbrack;Layers&amp;rbrack; 在手動新增升頻濾鏡時提醒使用者並提供相關文件
* &amp;lbrack;Layers&amp;rbrack; 在進行線性放大時警告使用者，並提供改用升頻濾鏡的建議
* &amp;lbrack;圖層&amp;rbrack; 現在可以更快取消「計算影像轉材質（AI）圖層」，以縮短調整圖層堆疊時的渲染時間
* &amp;lbrack;圖層&amp;rbrack; 現在可以更快取消計算升畫圖層，以在調整圖層堆疊時加快渲染時間
* &amp;lbrack;匯出&amp;rbrack; 允許覆蓋匯出材質的解析度
* &amp;lbrack;匯出&amp;rbrack;匯出通道清單現已排序
* &amp;lbrack;匯出&amp;rbrack;在「要匯出的通道」清單中顯示通道解析度
* &amp;lbrack;應用程式&amp;rbrack; 新增啟用或停用 GPU 加速神經網路的偏好設定
* &amp;lbrack;UI&amp;rbrack; 改進的解析度下拉選單
* &amp;lbrack;UI&amp;rbrack; 網格轉換、網格後製處理與織布濾鏡的新圖示
* &amp;lbrack;UI&amp;rbrack; 將「分享」面板重新命名為「匯出」
* &amp;lbrack;腳本&amp;rbrack; 為匯出 API 新增圖層輸出解析度支援
* &amp;lbrack;腳本&amp;rbrack;新增裁切、放大及文件大小功能至影像匯入 API
* &amp;lbrack;Onboarding&amp;rbrack; 新增教學
* &amp;lbrack;Onboarding&amp;rbrack; 更新歡迎與新功能畫面內容
* &amp;lbrack;引擎&amp;rbrack; 將 Substance Engine 更新至版本 9.0.1

**已修正：**

* &amp;lbrack;3D 擷取&amp;rbrack; 改善對齊設定參數中的精度選項命名
* &amp;lbrack;應用程式&amp;rbrack; 匯入非 16 個尺寸的影像可能導致當機
* &amp;lbrack;應用程式&amp;rbrack;在專案面板複製資產時當機
* &amp;lbrack;應用程式&amp;rbrack; 在專案面板切換資產時當機
* &amp;lbrack;內容&amp;rbrack; 為雪濾器繪製自訂遮色片無法正常運作
* &amp;lbrack;Exposed Parameters&amp;rbrack; 在更換材料時，暴露參數變更可能會遺失
* &amp;lbrack;互通性&amp;rbrack;從匯出面板傳送材料可能導致當機
* &amp;lbrack;圖層&amp;rbrack; 內容感知填充在從單一影像輸入切換到材質輸入時停止計算
* &amp;lbrack;圖層&amp;rbrack;複製包含材質的環境燈後當機
* &amp;lbrack;圖層&amp;rbrack;影像匯入圖層，若影像檔已重新命名，會在屬性面板中顯示錯誤的影像名稱
* &amp;lbrack;圖層&amp;rbrack;有時旋轉器會顯示在非啟用圖層上
* &amp;lbrack;圖層&amp;rbrack;有時變更影像匯入圖層中的輸出使用方式無法正常運作
* &amp;lbrack;圖層&amp;rbrack; 建立範本視窗中的錯字
* &amp;lbrack;UI&amp;rbrack; 3D 視窗入門工具提示存在焦點問題
* &amp;lbrack;UI&amp;rbrack; 若檔名過長，影像名稱可能會溢出
* &amp;lbrack;UI&amp;rbrack; 使用橡皮擦時筆刷工具列的輕微配置問題
* &amp;lbrack;UI&amp;rbrack; 在檢視器設定面板中某些語言的字串會被截斷
* &amp;lbrack;UI&amp;rbrack; 當視窗工具提示彈出視窗顯示時，按下「空白」鍵會建立一個新專案

### **4.1.2 CANNOLI**

*（發布日期：2023年6月20日）*

**已修正：**

* &amp;lbrack;層數&amp;rbrack;調整物質材質與濾鏡時記憶體洩漏導致當機

### **4.1.1 CANNOLI**

*（發布日期：2023年6月6日）*

**新增**

* &amp;lbrack;Engine&amp;rbrack; 將 Substance Engine 更新至 9.0 版本
* &amp;lbrack;互通性&amp;rbrack; 將 3D 物件傳送至 Stager 與 Painter

**已修正：**

* &amp;lbrack;3D Capture&amp;rbrack; 應用程式在 3D Capture 渲染器失敗時當機
* &amp;lbrack;3D Capture&amp;rbrack;影像無法載入時當機
* &amp;lbrack;3D 擷取&amp;rbrack;到達網格重建步驟時當機
* &amp;lbrack;3D 擷取&amp;rbrack;調整邊界框大小時當機
* &amp;lbrack;3D Capture&amp;rbrack;依照慣例匯入遮色片時，遮色片無法正確指派
* &amp;lbrack;3D Capture&amp;rbrack;調整邊界框時的渲染異常
* &amp;lbrack;3D 擷取&amp;rbrack;在 3D 擷取後製過程中切換版本及切換渲染選項會很慢
* &amp;lbrack;3D Capture&amp;rbrack; 在 3D Capture 後製步驟中切換版本有時會出問題
* &amp;lbrack;應用程式&amp;rbrack; 啟動時當機
* &amp;lbrack;應用程式&amp;rbrack; 複製重新命名材質時當機
* &amp;lbrack;應用程式&amp;rbrack; 在未包含其依賴資料夾的情況下開啟舊版 .alch 專案時當機
* &amp;lbrack;應用程式&amp;rbrack; 在插拔螢幕、電腦進入睡眠或遠端存取時當機
* &amp;lbrack;應用程式&amp;rbrack; 與非持久性資產管理相關的當機與記憶體洩漏
* &amp;lbrack;匯出&amp;rbrack;選擇嵌入或參考材質的 3D 物件檔案類型材質格式應予停用
* &amp;lbrack;匯出&amp;rbrack;若 3D 物件匯出過程中發生問題，當機
* &amp;lbrack;匯出&amp;rbrack; 匯出 .sbs/.sbsar 檔案時當機
* &amp;lbrack;匯出&amp;rbrack;匯入具有相同標籤但檔案名稱不相同的自訂預設時當機
* &amp;lbrack;匯出&amp;rbrack; 將環境燈匯出為 .sbs/.sbsar 檔案有時無法正常運作
* &amp;lbrack;Export&amp;rbrack; Gltf/Glb 匯出會編碼 base64 中的貼圖
* &amp;lbrack;匯出&amp;rbrack;重新聚焦時名稱文字欄位無法運作
* &amp;lbrack;匯出&amp;rbrack; 將影像匯出為材質（AI 驅動）圖層至 .sbs/.sbsar 檔案時，保留平鋪無法運作
* &amp;lbrack;匯出&amp;rbrack;匯出 gltf 並替換檔案時，要替換的檔案清單不正確
* &amp;lbrack;Exposed Parameters&amp;rbrack; 在匯出的 .sbs/.sbsar 檔案中，隨機種子無法運作
* &amp;lbrack;圖層&amp;rbrack; 內容感知填充在第二次新增時有時會當機
* &amp;lbrack;Layers&amp;rbrack; 計算圖層堆疊時當機
* &amp;lbrack;圖層&amp;rbrack; 影像轉材質（AI）磁碟快取無法運作
* &amp;lbrack;圖層&amp;rbrack;調整圖層時可能發生當機
* &amp;lbrack;效能&amp;rbrack; 記憶體洩漏
* &amp;lbrack;Project&amp;rbrack; 儲存專案時當機
* &amp;lbrack;Project&amp;rbrack; 連續匯入同一個專案兩次會重複資產
* &amp;lbrack;UI&amp;rbrack; 僅有圖示的圓角按鈕無法正確呈現

### 4.1.0 卡諾里

*（發布日期：2023年3月28日）*

**補充：**

* &amp;lbrack;內容&amp;rbrack; 全新刺繡濾鏡
* &amp;lbrack;內容&amp;rbrack; 全新油漆變形濾鏡
* &amp;lbrack;UI&amp;rbrack; 檔案選單中的新增匯出選項
* &amp;lbrack;3D Capture&amp;rbrack;返回按鈕現在可在對齊步驟中使用
* &amp;lbrack;3D 擷取&amp;rbrack; 影像處理 JPEG EXIF 方向
* &amp;lbrack;3D 擷取&amp;rbrack; 腳本 - 全新 dataset_info.camera 屬性
* &amp;lbrack;3D 擷取&amp;rbrack; 新增 Linux 支援（請參閱文件）
* &amp;lbrack;3D 擷取&amp;rbrack; 驗證匯入影像的讀取權限
* &amp;lbrack;入門&amp;rbrack; 學習 - 2 個全新教學（刺繡與油漆扭曲）
* &amp;lbrack;Onboarding&amp;rbrack; 更新內容 新增內容

**已修正：**

* &amp;lbrack;3D 擷取&amp;rbrack; 變更版本時保持相機位置
* &amp;lbrack;3D 擷取&amp;rbrack; 將物件的所有群組合併為一個
* &amp;lbrack;3D 擷取&amp;rbrack; 將生成的網格重新命名為原始
* &amp;lbrack;應用程式&amp;rbrack;嘗試產生不存在影像縮圖時當機
* &amp;lbrack;資產&amp;rbrack;垃圾桶圖示在資產面板中沒有任何作用
* &amp;lbrack;內容&amp;rbrack;更新包含材質槽位的篩選器無法如預期運作
* &amp;lbrack;匯出&amp;rbrack;匯出資產時使用特定篩選條件可能當機
* &amp;lbrack;Export&amp;rbrack; SBS/SBSAR 匯出 - 影像匯入圖層優先於影像參數
* &amp;lbrack;匯出&amp;rbrack; UE4匯出預設不支援PNG
* &amp;lbrack;圖層&amp;rbrack; 從作業系統總管同時丟放材質與濾鏡時當機
* &amp;lbrack;圖層&amp;rbrack; 拖曳任意 SBSAR 檔案與任何影像檔時當機
* &amp;lbrack;圖層&amp;rbrack;刺繡不透明度通道可以完全為白色
* &amp;lbrack;本地化&amp;rbrack; 在 Linux 上可能預設顯示中文
* &amp;lbrack;效能&amp;rbrack; 修正從資產移除圖層時的記憶體問題
* &amp;lbrack;Project&amp;rbrack; 儲存時可能當機
* &amp;lbrack;UI&amp;rbrack; 在版本選單按鈕上新增缺少的間距
* &amp;lbrack;UI&amp;rbrack; 取消按鈕未正確顯示
* &amp;lbrack;UI&amp;rbrack; 停用 3D Capture 後製參數的滑桿動畫
* &amp;lbrack;UI&amp;rbrack; 在點擊外部時，材質建立範本視窗不會自動關閉
* &amp;lbrack;UI&amp;rbrack; 當點擊外部時，篩選器快速存取器會自動關閉

**已知問題：**

* &amp;lbrack;色彩選擇器&amp;rbrack;在解析度不同的第二台螢幕上選擇顏色可能無法運作
* &amp;lbrack;內容&amp;rbrack; 形狀燈光元件在球面投影模式下無法運作
* &amp;lbrack;互通性&amp;rbrack; 送往 Stager 的位移材料將失去位移控制

### 4.0.2 香蕉

*（發布日期：2023年3月9日）*

**補充：**

* &amp;lbrack;3D 擷取&amp;rbrack;磁碟使用量顯示已使用量
* &amp;lbrack;3D Capture&amp;rbrack; 匯入照片可非同步且速度更快
* &amp;lbrack;腳本&amp;rbrack; 用於為 3D 擷取功能撰寫腳本的新類別與函數
* &amp;lbrack;腳本&amp;rbrack; 新增 ExportController 類別，用於在匯出完成、失敗或取消時執行動作
* &amp;lbrack;Scripting&amp;rbrack; 傳入參數 Python 腳本執行時 --run-script
* &amp;lbrack;UI&amp;rbrack; 在拖曳資產到圖層面板時的 UI 回饋
* &amp;lbrack;內容&amp;rbrack; 色溫濾鏡現已適用於材料
* &amp;lbrack;內容&amp;rbrack;「高度法線」篩選器新增了保留平鋪的選項

**已修正：**

* &amp;lbrack;3D 擷取&amp;rbrack; 資料集對齊步驟中校正的影像大小
* &amp;lbrack;3D Capture&amp;rbrack; UV 展開後移除重複頂點
* &amp;lbrack;3D Capture&amp;rbrack; MacOS - 若有 3D Capture 功能，偵測效果更佳
* &amp;lbrack;3D 擷取&amp;rbrack; 匯入影像時關閉 3D 擷取視窗時當機
* &amp;lbrack;3D Capture&amp;rbrack; 產生新版本時當機
* &amp;lbrack;3D Capture&amp;rbrack; 在檢視器中嘗試載入 3D 物件時當機
* &amp;lbrack;3D 擷取&amp;rbrack; 使用非 UTF8 字元的路徑時當機
* &amp;lbrack;3D 擷取&amp;rbrack;點擊與提示錯字
* &amp;lbrack;3D 擷取&amp;rbrack;網格不再縮放以適合單元立方體
* &amp;lbrack;3D 擷取&amp;rbrack; 在渲染時關閉 3D 擷取時防止當機
* &amp;lbrack;3D 擷取&amp;rbrack;移除遮色片會讓影像消失
* &amp;lbrack;應用程式&amp;rbrack; 同時匯入兩次資產時當機
* &amp;lbrack;應用程式&amp;rbrack;若資產從未備份，開啟專案時備份先前版本的資產
* &amp;lbrack;應用程式&amp;rbrack; 在並非所有地圖都已烘焙時，正確快取已烘焙的地圖
* &amp;lbrack;應用程式&amp;rbrack; 顯示 3D 物件時全螢幕當機。
* &amp;lbrack;應用程式&amp;rbrack; 儲存專案時最後重複的材料
* &amp;lbrack;應用程式&amp;rbrack; 在烘焙步驟中取消網狀後處理運算時防止當機
* &amp;lbrack;應用程式&amp;rbrack;重新開啟目前專案不會丟棄變更
* &amp;lbrack;應用程式&amp;rbrack; 停止為 3D 物件產生縮圖
* &amp;lbrack;2D 檢視&amp;rbrack; 使用筆刷工具時當機
* &amp;lbrack;內容&amp;rbrack; 內容感知填充 - 計算可能卡住
* &amp;lbrack;內容&amp;rbrack; Atlas Creator 濾鏡正在將不透明度通道降頻
* &amp;lbrack;匯出&amp;rbrack; 修正清除匯出失敗佇列
* &amp;lbrack;Export&amp;rbrack; OBJ export 建立的物件體積是預期的 100 倍
* &amp;lbrack;圖層&amp;rbrack; 匯入為灰階通道的彩色影像現在被視為灰階
* &amp;lbrack;匯出&amp;rbrack; FBX 檔案無法在第三方應用程式中匯入
* &amp;lbrack;匯出&amp;rbrack; USD 檔案中的著色器輸出名稱不正確
* &amp;lbrack;圖層&amp;rbrack;在作業系統總管更改影像名稱時不會更新
* &amp;lbrack;腳本&amp;rbrack;重新載入無效指令碼時顯示錯誤訊息
* &amp;lbrack;UI&amp;rbrack; 基材按鈕在不可用時已停用
* &amp;lbrack;UI&amp;rbrack; 在材質建立範本視窗中存取檔案對話框時當機
* &amp;lbrack;UI&amp;rbrack; 快速存取器即使圖層面板關閉時仍可存取
* &amp;lbrack;UI&amp;rbrack; 傳送至圖示排列不正確
* &amp;lbrack;UI&amp;rbrack; 點擊混合圖示時圖示會改變

**已知問題：**

* &amp;lbrack;色彩選擇器&amp;rbrack;在解析度不同的第二台螢幕上選擇顏色可能無法運作
* &amp;lbrack;內容&amp;rbrack; 形狀燈光元件在球面投影模式下無法運作
* &amp;lbrack;互通性&amp;rbrack; 送往 Stager 的位移材料將失去位移控制

### 4.0.1 香蕉

*（發布日期：2023年2月7日）*

**已修正：**

* &amp;lbrack;3D Capture&amp;rbrack; 使用遮色片時，貼圖投影可能會中斷
* &amp;lbrack;3D 擷取&amp;rbrack; 工件可能會出現在您的物件上
* &amp;lbrack;3D 擷取&amp;rbrack;匯出的網格可能非常小

**已知問題：**

* &amp;lbrack;3D 擷取&amp;rbrack;FBX 與 OBJ 匯出結果時會進行縮小
* &amp;lbrack;3D Capture&amp;rbrack; 即使您的硬體不相容，MacOS 上仍可使用 3D Capture。 請查看相關文件。
* &amp;lbrack;3D Capture&amp;rbrack;網格重建完成時當機。
* &amp;lbrack;圖層&amp;rbrack;內容感知填充可能會卡住，若您調整下方圖層
* &amp;lbrack;色彩選擇器&amp;rbrack;在解析度不同的第二台螢幕上選擇顏色可能無法運作
* &amp;lbrack;內容&amp;rbrack; 形狀燈光元件在球面投影模式下無法運作
* &amp;lbrack;互通性&amp;rbrack; 送往 Stager 的位移材料將失去位移控制

### 4.0.0 香蕉

*（發布日期：2023年1月31日）*

**補充：**

* &amp;lbrack;3D 擷取&amp;rbrack; 從影像建立 3D 物件
* &amp;lbrack;3D 擷取&amp;rbrack; 專用 3D 擷取精靈
* &amp;lbrack;3D 擷取&amp;rbrack; 匯入或產生黑白遮色片於資料集上
* &amp;lbrack;3D 擷取&amp;rbrack; 對齊結果 - 以點雲方式檢視所有匹配特徵
* &amp;lbrack;3D Capture&amp;rbrack; 對齊結果 - 檢視並操作與每張對齊照片相關的相機
* &amp;lbrack;3D 擷取&amp;rbrack; 使用邊界框小工具定義重建區域
* &amp;lbrack;3D 擷取&amp;rbrack;在所有軸上縮放、平移與旋轉邊界框小工具
* &amp;lbrack;3D 擷取&amp;rbrack; 定義重建網格的幾何精度
* &amp;lbrack;3D 擷取&amp;rbrack; 透過建立新版本來優化您的網格與材質
* &amp;lbrack;3D 擷取&amp;rbrack;每個版本都會自動減至設定的目標面數
* &amp;lbrack;3D Capture&amp;rbrack;後製步驟會自動展開、重新投影貼圖，然後烘焙高多邊形網格的法線高度與 AO 資訊
* &amp;lbrack;3D 擷取&amp;rbrack; 將原始結果或版本新增至取樣器專案
* &amp;lbrack;3D Capture&amp;rbrack; 新的網格後製圖層，可自動分割、展開、重新投影貼圖，並烘焙底層網格圖層的細節
* &amp;lbrack;3D Capture&amp;rbrack; 新增網格變形圖層，用以縮放、旋轉或平移底層網格圖層
* &amp;lbrack;匯出&amp;rbrack; 新匯出視窗
* &amp;lbrack;匯出&amp;rbrack;依資產類型（材質、環境光、網格）提供專用設定與介面
* &amp;lbrack;匯出&amp;rbrack;匯出網格為 USD、USDA、USDZ、glTF、glb、obj、fbx、stl
* &amp;lbrack;匯出&amp;rbrack; 在匯出 Substance 檔案時定義材料類型（SBSAR、SBS）
* &amp;lbrack;UI&amp;rbrack; 將快取設定移至偏好設定快取視窗中的新分頁
* &amp;lbrack;應用程式&amp;rbrack; 2D 與 3D 視窗現在可以調整大小、替換，並垂直堆疊
* &amp;lbrack;應用程式&amp;rbrack;新增SAMPLER_RESOURCES_PATH環境變數以新增額外入門資產
* &amp;lbrack;腳本&amp;rbrack;新增SAMPLER_PLUGIN_PATH與SAMPLER_SCRIPT_PATH環境變數，可在啟動時匯入外掛與腳本
* &amp;lbrack;腳本設計&amp;rbrack; 新增材質、環境燈及 3D 物件的匯出功能
* &amp;lbrack;腳本&amp;rbrack;在參數中新增識別碼、預設值、最小值與最大值、標籤及枚舉值
* &amp;lbrack;腳本&amp;rbrack;新增import_textures功能，可在匯入影像時輸入自訂使用方式

**已修正：**

* &amp;lbrack;應用程式&amp;rbrack;開啟最近專案並儲存確認對話框時當機
* &amp;lbrack;應用程式&amp;rbrack;檔案對話框阻止開啟 .ssa 檔案
* &amp;lbrack;應用程式&amp;rbrack; 檔案對話框可能會出現在 macOS 的背景視窗上
* &amp;lbrack;應用程式&amp;rbrack; 開啟 3.2 專案時可能當機
* &amp;lbrack;應用程式&amp;rbrack; 選取檔案會在顯示警告前關閉檔案對話框
* &amp;lbrack;Exposed Parameters&amp;rbrack; 匯出參數化環境燈無法運作
* &amp;lbrack;圖層&amp;rbrack;圖層堆疊中的「點此瀏覽」連結已無法使用。
* &amp;lbrack;圖層&amp;rbrack;在同一圖層內繪製多張影像有時無法正常運作
* &amp;lbrack;圖層&amp;rbrack;在圖層屬性中設定影像不會更新影像選擇器的縮圖
* &amp;lbrack;圖層&amp;rbrack; 調整新增為圖層的取樣器資產無法運作
* &amp;lbrack;專案&amp;rbrack;開啟專案時不想要的資產更新
* &amp;lbrack;腳本&amp;rbrack;瀏覽至外掛資料夾有時在 Windows 上失敗
* &amp;lbrack;腳本&amp;rbrack; 在 Python 腳本中使用 &#39;open_project（）&#39; 時當機
* &amp;lbrack;腳本&amp;rbrack; API 中缺少 JPEG 匯出功能
* &amp;lbrack;腳本&amp;rbrack;日誌面板並非唯讀
* &amp;lbrack;腳本&amp;rbrack;image_picker參數值無法運作
* &amp;lbrack;UI&amp;rbrack; 專案面板中缺少環境燈的資產圖示
* &amp;lbrack;UI&amp;rbrack; 偏好設定彈出視窗中的「傳送至設計師格式」下拉選單可以為空
* &amp;lbrack;UI&amp;rbrack; 部分按鈕樣式不正確
* &amp;lbrack;UI&amp;rbrack; 標籤會重疊按鈕群組元件中的按鈕
* &amp;lbrack;UI&amp;rbrack; 在設定實體尺寸選單中「工具」工具提示位置錯誤
* &amp;lbrack;UI&amp;rbrack; 變更語言時，檔案選單錯位

**已知問題：**

* &amp;lbrack;3D Capture&amp;rbrack; 使用遮色片時，貼圖投影可能會中斷
* &amp;lbrack;3D Capture&amp;rbrack;如果你在網格轉換中的縮放太小，物件上可能會出現小小的瑕疵
* &amp;lbrack;3D 擷取&amp;rbrack;匯出的網格可能非常小。 重設網格變換的縮放並重新匯出
* &amp;lbrack;色彩選擇器&amp;rbrack;在解析度不同的第二台螢幕上選擇顏色可能無法運作
* &amp;lbrack;內容&amp;rbrack; 形狀燈光元件在球面投影模式下無法運作
* &amp;lbrack;互通性&amp;rbrack; 送往 Stager 的位移材料將失去位移控制

## 版本 3

### 3.4.1 阿蘭奇尼

*（發布日期：2022年10月6日）*

**補充：**

* &amp;lbrack;新入職流程&amp;rbrack; 全新歡迎與最新資訊畫面
* &amp;lbrack;Onboarding&amp;rbrack; 更新後的主畫面介面
* &amp;lbrack;Onboarding&amp;rbrack; 首頁新增學習內容
* &amp;lbrack;腳本&amp;rbrack;當某方法無法辨識時，在記錄面板中記錄錯誤
* &amp;lbrack;腳本&amp;rbrack;新增 ssa.helpers 模組以啟用列印至日誌面板
* &amp;lbrack;應用程式&amp;rbrack; 支援 Substance 3D Designer 新增的並排按鈕小工具

**已修正：**

* &amp;lbrack;匯出&amp;rbrack;匯出引用遺失影像的 .sbsar 檔案時當機
* &amp;lbrack;匯出&amp;rbrack;匯出參考損毀影像檔案的資產時當機
* &amp;lbrack;匯出&amp;rbrack; 匯出帶有刺繡圖層的 .sbsar 檔案時，會產生灰色材質
* &amp;lbrack;匯出&amp;rbrack; 將材質匯出為 .sbs/sbsar 檔案可產生完全透明材質
* &amp;lbrack;Export&amp;rbrack; Normal Format 參數在 .sbs/.sbsar 檔案中未正確顯示
* &amp;lbrack;匯出&amp;rbrack; 參照.svg檔案的圖層堆疊匯出 Sbs/sbsar 功能失效
* &amp;lbrack;匯出&amp;rbrack; 變形圖層未正確匯出 / 更新 Enscape - Revit 匯出預設
* &amp;lbrack;Exposed Parameters&amp;rbrack; 刪除包含已暴露參數的圖層時當機
* &amp;lbrack;Exposed Parameters&amp;rbrack; 更新圖層堆疊中的過時圖層可能導致暴露參數清單損壞
* &amp;lbrack;Exposed Parameters&amp;rbrack; 不應該匯出的參數仍會被匯出
* &amp;lbrack;Exposed Parameters&amp;rbrack; 刪除圖層時移除混合濾鏡並不會解除其參數曝光
* &amp;lbrack;Exposed Parameters&amp;rbrack; 文字參數會破壞 .sbs/.sbsar 匯出
* &amp;lbrack;Layers&amp;rbrack; 在將圖層堆疊放入另一個圖層堆疊時當機
* &amp;lbrack;Layers&amp;rbrack; 載入篩選器失敗時當機
* &amp;lbrack;圖層&amp;rbrack;重設影像欄位時無法重新載入先前的影像
* &amp;lbrack;圖層&amp;rbrack; 無法復原/重做工具變更
* &amp;lbrack;圖層&amp;rbrack; 克隆印章圖層在點擊「重設所有設定」後卡住
* &amp;lbrack;圖層&amp;rbrack;使用任一重設按鈕，都會阻止在影像欄位中繪製
* &amp;lbrack;圖層&amp;rbrack;重設按鈕不會清除影像欄位中的繪圖遮色片
* &amp;lbrack;圖層&amp;rbrack;如果使用者已繪製某物，影像欄位中的「重設」按鈕將不會有任何動作
* &amp;lbrack;圖層&amp;rbrack; 使用筆刷工具時渲染快取無法運作
* &amp;lbrack;圖層&amp;rbrack;刪除的圖層仍可能顯示在屬性面板中
* &amp;lbrack;圖層&amp;rbrack; 圖層計算在切換專案資產時可能會停滯
* &amp;lbrack;Project&amp;rbrack; 有時 Sampler 無法從磁碟開啟專案
* &amp;lbrack;2D 檢視 &amp;rbrack; 2D 視圖預設永遠回到「材料輸出」

**已知問題：**

* &amp;lbrack;色彩選擇器&amp;rbrack;在解析度不同的第二台螢幕上選擇顏色可能無法運作
* &amp;lbrack;內容&amp;rbrack; 形狀燈光元件在球面投影模式下無法運作
* &amp;lbrack;互通性&amp;rbrack; 送往 Stager 的位移材料將失去位移控制

### 3.4.0 Arancini

*（發布日期：2022年9月6日）*

**補充：**

* &amp;lbrack;Exposed Parameters&amp;rbrack; 新增 Exposed Parameters 面板
* &amp;lbrack;Exposed Parameters&amp;rbrack; 參數上的新增按鈕，可從屬性面板中顯示或取消曝光參數
* &amp;lbrack;Exposed Parameters&amp;rbrack; 新增參數右鍵選單，可從屬性面板中顯示與取消曝光參數
* &amp;lbrack;Exposed Parameters&amp;rbrack; Exposed 參數會列在「Exposed Parameters」面板中
* &amp;lbrack;Exposed Parameters&amp;rbrack; 會在多個位置加入色點與色盤，以便輕鬆辨識已曝光參數
* &amp;lbrack;Exposed Parameters&amp;rbrack; 參數標籤可在「Exposed Parameters」面板中編輯
* &amp;lbrack;Exposed Parameters&amp;rbrack; 顯示不可匯出參數的警告
* &amp;lbrack;Exposed Parameters&amp;rbrack; 如果將帶有裸露混合參數的圖層移至隱藏位置，會顯示警告
* &amp;lbrack;Exposed Parameters&amp;rbrack; Exposed 參數會以 SBS 和 SBSAR 格式匯出
* &amp;lbrack;Metadata&amp;rbrack; 支援自訂中繼資料範本
* &amp;lbrack;Metadata&amp;rbrack; 新的 CLO 物理屬性中繼資料範本
* &amp;lbrack;Metadata&amp;rbrack; 在滑鼠懸停時新增圖示以新增或移除自訂中繼資料
* &amp;lbrack;Python API&amp;rbrack; 新 Python API
* &amp;lbrack;Python API&amp;rbrack; 資產創作API
* &amp;lbrack;Python API&amp;rbrack; 用於層管理的 API
* &amp;lbrack;Python API&amp;rbrack; 參數管理API
* &amp;lbrack;Python API&amp;rbrack; API 用於專案管理
* &amp;lbrack;Python API&amp;rbrack; 外掛可以啟用或停用
* &amp;lbrack;Python API&amp;rbrack; Python API 文件，可於說明選單中取得
* &amp;lbrack;指令碼&amp;rbrack;偏好設定彈出視窗中的新插件與指令碼區段
* &amp;lbrack;腳本&amp;rbrack; 建立並匯入外掛，以自訂自訂 Sampler 介面，搭配您自己的面板
* &amp;lbrack;腳本&amp;rbrack; 外掛會成為 Sampler 介面的一部分，可以像標準 Sampler 面板一樣停靠與移動
* &amp;lbrack;腳本&amp;rbrack;取樣器右側工具列上的專用外掛按鈕列
* &amp;lbrack;腳本&amp;rbrack; 建立並匯入腳本以執行指定任務清單
* &amp;lbrack;腳本&amp;rbrack; 透過腳本選單啟動 Python 腳本
* &amp;lbrack;腳本&amp;rbrack; 外掛與腳本可從偏好設定視窗刪除、重新排序及重新載入
* &amp;lbrack;腳本&amp;rbrack; 新增 --run-script 命令列參數
* &amp;lbrack;Logs&amp;rbrack;新增Logs面板
* &amp;lbrack;Logs&amp;rbrack; 從偏好設定視窗中的「啟用日誌」面板
* &amp;lbrack;Logs&amp;rbrack; 新增動作列以清除、複製/貼上、匯出日誌
* &amp;lbrack;屬性&amp;rbrack; 參數上的新增按鈕懸停以重設參數值
* &amp;lbrack;屬性&amp;rbrack; 新增參數右鍵右鍵選單以重設參數值
* &amp;lbrack;內容&amp;rbrack; 影像轉材質（AI 驅動）現已在 MacOS 上運作
* &amp;lbrack;引擎&amp;rbrack; 更新 Substance 引擎至 v8.6.0

**已修正：**

* &amp;lbrack;應用程式&amp;rbrack;在縮圖產生過程中，應用程式可能會在出口時當機
* &amp;lbrack;應用程式&amp;rbrack; 在退出時使用「另存新檔」時應用程式可能會當機
* &amp;lbrack;應用程式&amp;rbrack; 應用程式在 MacOS 關機時可能會當機
* &amp;lbrack;應用程式&amp;rbrack;開啟色彩對話框儲存時，變更不會被儲存
* &amp;lbrack;匯出&amp;rbrack;匯出時的命名規則不正確
* &amp;lbrack;Layers&amp;rbrack; 將材料掉落在濾鏡上可能會崩潰
* &amp;lbrack;Layers&amp;rbrack; 更新過時的圖層堆疊可能會更新無關的圖層堆疊
* &amp;lbrack;Metadata&amp;rbrack; 空欄位會匯出
* &amp;lbrack;Metadata&amp;rbrack; 當只有一個中繼資料項目時，介面允許您嘗試重新排序它
* &amp;lbrack;專案&amp;rbrack;複製材料後，計算永遠不會結束
* &amp;lbrack;專案&amp;rbrack;專案資產在初始專案儲存後會被複製
* &amp;lbrack;專案&amp;rbrack; 切換資產時的不必要計算
* &amp;lbrack;渲染&amp;rbrack; 某些圖層堆疊在刪除圖層後無法正確渲染
* &amp;lbrack;安全性&amp;rbrack; 修正 CVE-2015-20107
* &amp;lbrack;UI&amp;rbrack; 2D 輸出可能會因視窗大小而模糊
* &amp;lbrack;UI&amp;rbrack; 當應用程式失去焦點時，資產預覽可持續開啟於頂端
* &amp;lbrack;UI&amp;rbrack; 啟動畫面的圓角具有方形不透明背景

**已知問題：**

* &amp;lbrack;色彩選擇器&amp;rbrack;在解析度不同的第二台螢幕上選擇顏色可能無法運作
* &amp;lbrack;內容&amp;rbrack; 形狀燈光元件在球面投影模式下無法運作
* &amp;lbrack;互通性&amp;rbrack; 送往 Stager 的位移材料將失去位移控制

### 3.3.2 櫛瓜

*（發布日期：2022年6月28日）*

**已修正：**

* &amp;lbrack;應用程式&amp;rbrack; 修正開啟專案時可能發生的當機
* &amp;lbrack;匯出&amp;rbrack;重新啟動取樣器會破壞匯入的自訂匯出預設清單
* &amp;lbrack;互通性&amp;rbrack; 修正從 Designer 傳送的材質被刪除後再從 Designer 重新傳送時的當機
* &amp;lbrack;專案&amp;rbrack;如果最後一個材質或環境燈是專案中的最後一個資產，則無法刪除它
* &amp;lbrack;Project&amp;rbrack; 在環境燈上按右鍵，會顯示「未儲存修改」星號

**已知問題：**

* &amp;lbrack;色彩選擇器&amp;rbrack;在解析度不同的第二台螢幕上選擇顏色可能無法運作
* &amp;lbrack;內容&amp;rbrack; 形狀燈光元件在球面投影模式下無法運作
* &amp;lbrack;互通性&amp;rbrack; 送往 Stager 的位移材料將失去位移控制

### 3.3.1 櫛瓜

*（發布日期：2022年6月7日）*

**補充：**

* &amp;lbrack;應用程式&amp;rbrack; 原生 Apple 晶片（M1）支援
* &amp;lbrack;UI&amp;rbrack; 新增快速鍵「C」鍵，可在 2D 視圖中循環切換頻道
* &amp;lbrack;工具&amp;rbrack;數值欄位用於編輯筆刷工具列中的灰階色彩值

**已修正：**

* &amp;lbrack;工具&amp;rbrack; 在 Windows 上使用帶有分數 UI 縮放（150%）的筆刷工具，會偏移筆觸
* &amp;lbrack;效能&amp;rbrack; 改善記憶體消耗
* &amp;lbrack;實體尺寸&amp;rbrack;啟用此功能時，實體尺寸資訊可能遺失
* &amp;lbrack;UI&amp;rbrack; 按住 Alt 鍵時，滑鼠捲動有時無法如預期運作
* &amp;lbrack;應用程式&amp;rbrack; 在開啟已儲存專案時應用程式可能會當機
* &amp;lbrack;應用程式&amp;rbrack; 在材質建立範本視窗中拖放多張影像並使用材質匯入時當機
* &amp;lbrack;應用程式&amp;rbrack;儲存包含自訂篩選器的專案時可能發生當機
* &amp;lbrack;應用程式&amp;rbrack;有時切換應用程式時控制鍵狀態會遺失
* &amp;lbrack;Assets&amp;rbrack; 重新命名本機資料夾時當機

**已知問題：**

* &amp;lbrack;色彩選擇器&amp;rbrack;在解析度不同的第二台螢幕上選擇顏色可能無法運作
* &amp;lbrack;內容&amp;rbrack; 形狀燈光元件在球面投影模式下無法運作
* &amp;lbrack;互通性&amp;rbrack; 送往 Stager 的位移材料將失去位移控制

### 3.3.0 櫛瓜

*（發布日期：2022年5月17日）*

**補充：**

* &amp;lbrack;內容&amp;rbrack; 全新內容感知填充篩選器（Windows 與 Mac）
* &amp;lbrack;內容&amp;rbrack; 內容感知填充正在處理影像、PBR 材質與環境燈
* &amp;lbrack;內容&amp;rbrack; 將「保留平鋪」參數新增至影像到材質（AI 驅動）
* &amp;lbrack;內容&amp;rbrack;透視轉換篩選器可以在四個點之間顯示格線
* &amp;lbrack;互通性&amp;rbrack; 將素材傳送至 Adobe Substance 3D Stager
* &amp;lbrack;工具&amp;rbrack; 在調整變形或裁切工具時按 Ctrl 鍵將變形置中
* &amp;lbrack;工具&amp;rbrack; 在調整變形或裁切工具時按 Shift 鍵鎖定比例至正方形
* &amp;lbrack;工具&amp;rbrack; 複製印章游標可預覽將要蓋印的項目
* &amp;lbrack;工具&amp;rbrack; 使用複製印章時，預覽橡皮擦游標中的原始內容
* &amp;lbrack;工具&amp;rbrack; Ctrl+點擊會在複製圖層中建立新印章
* &amp;lbrack;工具&amp;rbrack; 連續的複製印章現在會被歸類在同一層中
* &amp;lbrack;工具&amp;rbrack; 筆刷工具列 UI 改版
* &amp;lbrack;工具&amp;rbrack; 筆刷工具列的位置在工作階段中持續存在
* &amp;lbrack;工具&amp;rbrack;按軸線新增筆刷平鋪選項
* &amp;lbrack;工具&amp;rbrack; 在繪製時隱藏/顯示覆蓋層覆蓋在 2D 視圖上
* &amp;lbrack;工具&amp;rbrack; 新增快速鍵「X」鍵，可在筆刷與橡皮擦間切換
* &amp;lbrack;工具&amp;rbrack;新增快捷鍵「&amp;lbrack;」「&amp;rbrack;」以變更筆刷大小
* &amp;lbrack;工具&amp;rbrack;新增快捷鍵「E」鍵，可切換橡皮擦
* &amp;lbrack;2D 檢視&amp;rbrack;建立環境光時新增的球面投影模式
* &amp;lbrack;2D 檢視&amp;rbrack; 筆刷工具支援球面投影模式
* &amp;lbrack;2D 檢視&amp;rbrack; 定位工具支援球面投影模式
* &amp;lbrack;2D 檢視&amp;rbrack;球面投影模式支援復原/重做
* &amp;lbrack;2D 檢視&amp;rbrack; 在球面投影中，設定預設位置為觀察環境中心
* &amp;lbrack;2D 檢視&amp;rbrack;全新曝光控制
* &amp;lbrack;UI&amp;rbrack; 在屬性面板中，Image tweak 會顯示內容來源（Image 或圖層）
* &amp;lbrack;UI&amp;rbrack; 改善圖層/材質輸出下拉選單背景
* &amp;lbrack;UI&amp;rbrack; 2D 檢視中解析度資訊的新位置
* &amp;lbrack;UI&amp;rbrack; 新增工具提示，包含 3D 檢視導覽控制快捷鍵
* &amp;lbrack;UI&amp;rbrack; 新增含筆刷控制的工具提示
* &amp;lbrack;UI&amp;rbrack; 新增工具提示，包含投影導覽控制快捷鍵
* &amp;lbrack;複合濾鏡&amp;rbrack; 複合濾鏡處理各種變化，以適用於影像、PBR 材質及環境燈
* &amp;lbrack;複合篩選器&amp;rbrack; 調整順序與複合篩選器中節點的清單順序相符
* &amp;lbrack;複合篩選器&amp;rbrack; 同一群組的不同節點的調整會在屬性面板中合併成單一群組
* &amp;lbrack;應用程式&amp;rbrack;為每個資產類型提供專屬檢視器設定

**已修正：**

* &amp;lbrack;應用程式&amp;rbrack; 切換至 2D 檢視時應用程式可能會當機
* &amp;lbrack;應用程式&amp;rbrack; 修正匯出多次時可能出現的死機或當機
* &amp;lbrack;應用程式&amp;rbrack; 將通道設定為與 Substance 3D Designer 一致的預設值
* &amp;lbrack;應用程式&amp;rbrack; 載入專案不會觸發材料重新計算
* &amp;lbrack;應用程式&amp;rbrack; 已更新 URL 以符合材質匯入文件
* &amp;lbrack;內容&amp;rbrack; 使用複合篩選器時，重新載入時會要求更新，但不該更新
* &amp;lbrack;內容&amp;rbrack; 使用不透明度混合時高度地圖中的細節會消失
* &amp;lbrack;UI&amp;rbrack; 在色彩對話框中，可以透過滑桿的文字欄位將範圍移出
* &amp;lbrack;UI&amp;rbrack; 使用清單有一個沒用的垂直捲軸

**已知問題：**

* &amp;lbrack;色彩選擇器&amp;rbrack;在解析度不同的第二台螢幕上選擇顏色可能無法運作
* &amp;lbrack;內容&amp;rbrack; 形狀燈光元件在球面投影模式下無法運作
* &amp;lbrack;互通性&amp;rbrack; 送往 Stager 的位移材料將失去位移控制

### 3.2.1 燒鳥

*（發布日期：2022年3月8日）*

**補充：**

* &amp;lbrack;匯出&amp;rbrack; 匯出影像檔案中的 dpi 元資料
* &amp;lbrack;實體尺寸&amp;rbrack; 編輯物理尺寸時，與非正方形材質保持比例
* &amp;lbrack;實體大小&amp;rbrack;當實體大小變更時，會立即套用實體大小的中繼資料
* &amp;lbrack;UI&amp;rbrack; 調整高度縮放最大滑桿，使其在啟用實體尺寸時影響任何材質
* &amp;lbrack;UI&amp;rbrack; 資產面板中搜尋篩選器的新增工具提示
* &amp;lbrack;UI&amp;rbrack; 使用工具說明說明資產面板中按鈕何時被停用
* &amp;lbrack;內容&amp;rbrack; 亮度對比度濾鏡更新

**已修正：**

* 〈2D 檢視〉&amp;rbrack; 裁剪與變形工具中的 90 度旋轉按鈕無法如預期運作
* &amp;lbrack;2D 檢視&amp;rbrack; 裁剪小工具有時會遺失
* &amp;lbrack;應用程式&amp;rbrack; 清除影像參數不會重新連接底層圖層
* &amp;lbrack;應用程式&amp;rbrack;儲存專案後退出時當機
* &amp;lbrack;應用程式&amp;rbrack;將目前材質拖放到資產面板集合時當機
* &amp;lbrack;應用程式&amp;rbrack; 在視埠中拖放資產可能會當機
* &amp;lbrack;Content&amp;rbrack; Normal 混合有隨機種子調整
* &amp;lbrack;內容&amp;rbrack;雪濾器根據新鮮與融雪參數值的正常輸出不正確
* &amp;lbrack;內容物&amp;rbrack; 拼花濾網：修正意外接縫
* &amp;lbrack;內容&amp;rbrack; 刺繡篩選器：去除金屬地圖中的線頭
* &amp;lbrack;內容&amp;rbrack; 地板磁磚篩選器：固定 x 與 y 磁磚數量
* &amp;lbrack;內容&amp;rbrack; 磚牆濾波器：輸出正常，輸出高度為 16 位元
* &amp;lbrack;匯出&amp;rbrack;匯出快顯視窗中的預設檔名並非目前的材料名稱
* &amp;lbrack;匯出&amp;rbrack;以物理比例搭配匯出預設會導致尺寸錯誤
* &amp;lbrack;Export&amp;rbrack; CLO 匯出預設中缺少金屬色
* &amp;lbrack;匯出&amp;rbrack;在替換匯出自訂預設時，顯示名稱不會更新
* &amp;lbrack;圖層&amp;rbrack;第一個插入圖層的自訂通道不會被發現
* &amp;lbrack;圖層&amp;rbrack; 在變更隱藏圖層的調整時，會重新評估材質
* &amp;lbrack;本地化&amp;rbrack; 工具提示不會在匯出面板中本地化
* &amp;lbrack;實體尺寸&amp;rbrack;停用資產的實體尺寸不會移除實體尺寸
* &amp;lbrack;實體尺寸&amp;rbrack;高度縮放值第一次無法設定超出滑桿範圍
* &amp;lbrack;實體尺寸&amp;rbrack; 匯入無實體尺寸的影像會阻止開啟專案
* &amp;lbrack;實體大小&amp;rbrack;當缺少時，實體大小錯誤地設為零
* &amp;lbrack;實體大小&amp;rbrack; 物理大小物理縮放核取方塊狀態在首次顯示時未更新
* &amp;lbrack;UI&amp;rbrack; 基礎材質與法線高度沒有分類
* &amp;lbrack;UI&amp;rbrack; 游標在繪製影像時有時會隱形
* &amp;lbrack;UI&amp;rbrack; 若文字欄位為空，請在編輯選單中停用「全部複製」與「全部剪下」選項
* &amp;lbrack;UI&amp;rbrack; 篩選器名稱包含錯誤的字元
* &amp;lbrack;UI&amp;rbrack; 實體大小鎖定按鈕樣式不正確
* &amp;lbrack;UI&amp;rbrack; 資產面板搜尋列中的關閉按鈕不會清除搜尋字串

**已知問題：**

* &amp;lbrack;色彩選擇器&amp;rbrack;在解析度不同的第二台螢幕上選擇顏色可能無法運作

### 3.2.0 燒鳥

*（發布日期：2022年1月25日）*

**補充：**

* &amp;lbrack;實體尺寸&amp;rbrack; 新增實體尺寸面板
* &amp;lbrack;實體尺寸&amp;rbrack; 在材料建立範本視窗中新增實體尺寸選項
* &amp;lbrack;實體尺寸&amp;rbrack; 新增實體尺寸測量工具
* &amp;lbrack;實體尺寸&amp;rbrack; 新增實體尺寸自動測量工具
* &amp;lbrack;實體尺寸&amp;rbrack; 新增實體尺寸診斷工具
* &amp;lbrack;實體尺寸&amp;rbrack; 允許設定實體尺寸的 z 值
* &amp;lbrack;實體尺寸&amp;rbrack;下拉式小工具，用以設定 2D 視圖縮放等級
* &amp;lbrack;實體尺寸&amp;rbrack;在縮放層級下拉選單中新增「以實體比例顯示」選項
* &amp;lbrack;實體尺寸&amp;rbrack;縮放層級下拉選單中的新增「Fit to Physical size」選項
* &amp;lbrack;實體尺寸&amp;rbrack; 在 2D 檢視中顯示實體尺寸
* &amp;lbrack;實體大小&amp;rbrack; 在 3D 視窗中顯示實體尺寸
* &amp;lbrack;實體尺寸&amp;rbrack;在影像匯入對話框中，若有匯入高度圖，則顯示實體尺寸深度
* &amp;lbrack;實體尺寸&amp;rbrack; 在資產快顯選單中顯示實體尺寸
* &amp;lbrack;實體尺寸&amp;rbrack; 在偏好設定中設定長度單位
* &amp;lbrack;實體尺寸&amp;rbrack; 匯出符合物理比例的材質
* &amp;lbrack;元資料&amp;rbrack;能為使用者撰寫的資產新增自訂元資料
* &amp;lbrack;匯出&amp;rbrack; 將自訂中繼資料匯出至 .sbs（ar） 檔案
* &amp;lbrack;匯出&amp;rbrack; 將描述、類別、作者及標籤元資料匯出至 .sbs（ar） 檔案
* &amp;lbrack;匯出&amp;rbrack; 將實體大小匯出為 .sbs（ar） 檔案
* &amp;lbrack;匯出&amp;rbrack; 設定 .sbsar 檔案壓縮設定
* &amp;lbrack;匯出&amp;rbrack; 將資產縮圖匯出為 .sbs（ar） 檔案
* &amp;lbrack;匯出&amp;rbrack; 匯出 .sbs（ar） 檔案時設定圖表類型
* &amp;lbrack;應用程式&amp;rbrack; Realtime Engine 2021 已不再提供
* &amp;lbrack;應用程式&amp;rbrack; 復原/重做現在支援平鋪（U，V）及高度縮放滑桿變更
* &amp;lbrack;渲染&amp;rbrack; 在儲存所撰寫資產時產生磁碟快取
* &amp;lbrack;資產&amp;rbrack; 使用 Ctrl+點擊在資源面板中啟用多種資產類型篩選器
* &amp;lbrack;UI&amp;rbrack; 鎖定平鋪（U，V）滑桿的功能
* &amp;lbrack;UI&amp;rbrack; 在文字欄位新增包含「複製」、「剪下」、「貼上」、「全部複製」及「全部剪下」的情境選單
* &amp;lbrack;UI&amp;rbrack; 長度單位（公尺、英吋、秒差距等） 在標籤與文字欄位中的支援
* &amp;lbrack;UI&amp;rbrack; 使用者可以設定用於顯示數字的十進位精度
* &amp;lbrack;UI&amp;rbrack; 在所有相關的度量彈出視窗中使用單位
* &amp;lbrack;本地化&amp;rbrack; 預設的新資產名稱現已本地化
* &amp;lbrack;內容&amp;rbrack; 新布料織布產生器
* &amp;lbrack;內容&amp;rbrack; 新頻道切換器過濾器
* &amp;lbrack;內容&amp;rbrack;所有相關篩選器現在都已知實體大小
* &amp;lbrack;內容&amp;rbrack; 全新木質塗裝圖示
* &amp;lbrack;內容&amp;rbrack; 所有濾鏡現在都與 Adobe 標準材質（ASM）通道相容
* &amp;lbrack;內容&amp;rbrack;篩選器現在可以有「環境」變體

**已修正：**

* &amp;lbrack;2D 檢視→移除時通道仍保留在清單中
* &amp;lbrack;應用程式&amp;rbrack; 無法複製從作業系統檔案總管載入的資產
* &amp;lbrack;應用程式&amp;rbrack;退出時當機
* &amp;lbrack;應用程式&amp;rbrack; 在資產面板中點選「Starting Assets」時有時會當機
* &amp;lbrack;應用程式&amp;rbrack;刪除材質時當機
* &amp;lbrack;應用程式&amp;rbrack;環境變數「SUBSTANCE_DISABLE_SPECIFIC_FEATURES」在設定為「0」或「」時仍有效。
* &amp;lbrack;應用程式&amp;rbrack; 儲存包含多種材料的專案時凍結
* &amp;lbrack;應用程式&amp;rbrack; 匯入映像檔可能導致當機
* &amp;lbrack;應用程式&amp;rbrack;首次啟動時缺少部分起始資產
* &amp;lbrack;匯出&amp;rbrack; 匯出資產有時會導致當機
* &amp;lbrack;圖層&amp;rbrack;當圖層面板關閉或不可見時，無法匯入影像
* &amp;lbrack;Layers&amp;rbrack; 變更語言會使目前資產重新計算
* &amp;lbrack;圖層&amp;rbrack;變更匯入影像的使用方式不會更新應使用的濾鏡變體
* &amp;lbrack;圖層&amp;rbrack; 在調整其下方圖層時，有時無法計算影像到材質（AI）
* &amp;lbrack;圖層&amp;rbrack;影像轉材質（AI）有時會在不需要時重新計算
* &amp;lbrack;Layers&amp;rbrack; 在磁碟上更新自訂篩選器時，不建議更新
* &amp;lbrack;圖層&amp;rbrack;正常通道有時會顯示錯誤的像素格式
* &amp;lbrack;圖層&amp;rbrack;即使不可見，某些圖層仍會被計算
* &amp;lbrack;圖層&amp;rbrack; 切換圖層可見性時，2D 檢視工具可能會失效
* &amp;lbrack;圖層&amp;rbrack; 使用影像轉材質（AI）時，介面會凍結
* &amp;lbrack;圖層&amp;rbrack; 切換變形濾鏡圖層的可見性會破壞 2D 檢視工具，可能導致當機
* &amp;lbrack;圖層&amp;rbrack;從圖層堆疊移除圖層時需重複計算過多
* &amp;lbrack;Layers&amp;rbrack; 當複合濾鏡包含不尋常或自訂的輸入/輸出時，Sampler 不會計算該輸入/輸出
* &amp;lbrack;效能&amp;rbrack; 資產面板開啟緩慢
* &amp;lbrack;效能&amp;rbrack; 避免對層堆疊進行某些不必要的重新計算
* &amp;lbrack;效能&amp;rbrack; 載入專案資產耗時過長
* &amp;lbrack;效能&amp;rbrack; 磁碟上的渲染快取可能無法使用
* &amp;lbrack;效能&amp;rbrack; 在層間切換速度緩慢
* &amp;lbrack;效能&amp;rbrack; 調整材料或濾鏡的速度很慢
* &amp;lbrack;專案&amp;rbrack;退出時儲存專案可能導致當機
* &amp;lbrack;渲染&amp;rbrack; 移除影像可能會移除所有輸出
* &amp;lbrack;渲染&amp;rbrack;調整時視窗中顯示的渲染時間錯誤
* &amp;lbrack;UI&amp;rbrack; 在匯出彈出視窗中無法在需要時垂直捲動
* &amp;lbrack;UI&amp;rbrack;當沒有可匯出項目時，可以開啟匯出彈出視窗
* &amp;lbrack;UI&amp;rbrack; 若內容溢出，部分彈出視窗不會捲動
* &amp;lbrack;UI&amp;rbrack; 點擊文字欄位或開啟選單時，文字欄位不會被選取
* &amp;lbrack;UI&amp;rbrack; 屬性面板中混合模式的名稱有時不正確
* &amp;lbrack;UI&amp;rbrack; 檔案選單中的儲存選項有時會呈灰色無法顯示
* &amp;lbrack;UI&amp;rbrack; 在重新命名兩個材質後，文字欄位不會消失
* &amp;lbrack;UI&amp;rbrack; 偏好設定彈出視窗中的錯字

**已知問題：**

* &amp;lbrack;色彩選擇器&amp;rbrack;在解析度不同的第二台螢幕上選擇顏色可能無法運作

### 3.1.2 索科亞特爾

*（發布日期：2021年12月14日）*

**已修正：**

* &amp;lbrack;互通性&amp;rbrack; 使用 Bridge 開啟 Substance 3D Sampler 的 .sbsar 檔案在 Windows 上可能會失敗
* &amp;lbrack;圖層&amp;rbrack;將唯一圖層移至自身下方會當機
* &amp;lbrack;UI&amp;rbrack; 變更語言時頻道設定按鈕會消失
* &amp;lbrack;UI&amp;rbrack; 儲存專案後，屬性面板中的材料名稱會消失
* &amp;lbrack;Assets&amp;rbrack; 點擊「所有資料庫」可能會導致當機

**已知問題：**

* &amp;lbrack;Realtime Engine 2021&amp;rbrack; 大量運算可能導致應用程式當機
* &amp;lbrack;Realtime Engine 2021&amp;rbrack; Realtime Engine 2021 會在同時安裝 AMD CPU 與 Nvidia GPU 的 Windows 電腦上當機
* &amp;lbrack;色彩選擇器&amp;rbrack;在解析度不同的第二台螢幕上選擇顏色可能無法運作

### 3.1.1 Xocoatl

*（發布日期：2021年11月24日）*

**補充：**

* &amp;lbrack;互通性&amp;rbrack; 將資產（SBS 或 SBSAR）傳送至 Substance 3D Designer
* &amp;lbrack;互通性&amp;rbrack; 在偏好設定中設定與 Substance 3D Designer 互通性的預設格式
* &amp;lbrack;互通性&amp;rbrack; 從 Adobe Bridge 接收多個資產
* &amp;lbrack;UI&amp;rbrack; 全新隨機種子小工具
* &amp;lbrack;UI&amp;rbrack; 內容選單更新
* &amp;lbrack;資產&amp;rbrack; 將影像從資產面板拖曳到屬性面板
* &amp;lbrack;Project&amp;rbrack; 資產名稱會被淨化以避免某些特定字元。
* &amp;lbrack;品牌設定&amp;rbrack; 更新 SBSAR 檔案圖示
* &amp;lbrack;引擎&amp;rbrack; 更新 Substance Engine 版本 8.3.0

**已修正：**

* &amp;lbrack;內容&amp;rbrack; 裁切 - 裁切非方形影像時的保留比例
* &amp;lbrack;內容&amp;rbrack; 變形 - 使用小工具時水平轉換不會被反轉
* &amp;lbrack;Content&amp;rbrack; Gravel - 修正所有通道上的自訂遮罩繪製問題
* &amp;lbrack;內容&amp;rbrack; 地板磚 - 修正圖案平鋪與重複的問題
* &amp;lbrack;資產&amp;rbrack;若未安裝 Adobe Bridge 選項將之變灰
* &amp;lbrack;色彩選擇器&amp;rbrack; Esc鍵關閉色彩選擇器
* &amp;lbrack;Rendering&amp;rbrack; 修正使用灰階輸入時散射距離縮放問題
* &amp;lbrack;分享&amp;rbrack;「傳送至」選項僅適用於 Adobe 授權
* &amp;lbrack;Project&amp;rbrack; 修正記憶體效能問題

**已知問題：**

* &amp;lbrack;Realtime Engine 2021&amp;rbrack; 大量運算可能導致應用程式當機
* &amp;lbrack;Realtime Engine 2021&amp;rbrack; Realtime Engine 2021 會在同時安裝 AMD CPU 與 Nvidia GPU 的 Windows 電腦上當機
* &amp;lbrack;色彩選擇器&amp;rbrack;在解析度不同的第二台螢幕上選擇顏色可能無法運作

### 3.1.0 Xocoatl

*（發布日期：2021年9月28日）*

**補充：**

* &amp;lbrack;色彩選擇器&amp;rbrack; 全新色彩選擇器使用者介面
* &amp;lbrack;色彩選擇器&amp;rbrack;並排預覽目前與先前的顏色
* &amp;lbrack;色彩選擇器&amp;rbrack; 以十六進位輸入您的顏色
* &amp;lbrack;色彩選擇器&amp;rbrack;全新吸管，具色彩預覽功能
* &amp;lbrack;色彩選擇器&amp;rbrack; 吸管可在取樣器之外選取顏色
* &amp;lbrack;色彩選擇器&amp;rbrack; 在 RGB 或 HSV 色彩空間中調整您的顏色
* &amp;lbrack;色彩選擇器&amp;rbrack; 儲存與管理色票
* &amp;lbrack;互通性&amp;rbrack; 從影像匯入圖層或影像參數編輯 Illustrator 中的影像
* &amp;lbrack;互通性&amp;rbrack; 從 Photoshop 中的影像匯入圖層或影像參數編輯影像
* &amp;lbrack;Widget&amp;rbrack; 新增裁切小工具
* &amp;lbrack;Widget&amp;rbrack; 按 Enter 以驗證你的裁切
* &amp;lbrack;Widget&amp;rbrack; 裁切小工具會讀取影像大小以符合小工具，並在調整尺寸時保持比例
* &amp;lbrack;UI&amp;rbrack; 新的灰階滑桿 UI
* &amp;lbrack;應用程式&amp;rbrack; 在偏好設定中新增一般格式選擇
* &amp;lbrack;應用程式&amp;rbrack; 影像匯入圖層中的標準格式會遵循偏好設定中預設的標準格式
* &amp;lbrack;應用程式&amp;rbrack;在 2D 檢視中，normal 會依照偏好設定中設定的 normal 格式顯示
* &amp;lbrack;應用程式&amp;rbrack;標準檔案會以偏好設定中設定的標準格式匯出
* &amp;lbrack;匯出&amp;rbrack; 為 SBS 和 SBSAR 檔案匯出新增一般格式參數
* &amp;lbrack;匯出&amp;rbrack; 為 SBS 和 SBSAR 檔案匯出新增著色器設定
* &amp;lbrack;匯出&amp;rbrack; 設定匯出 SBS 圖表的預設解析度
* &amp;lbrack;複合濾網&amp;rbrack; 與 7z 一起封裝 SSA 濾網
* &amp;lbrack;複合篩選器&amp;rbrack; 在複合篩選器中新增類別元資料
* &amp;lbrack;複合濾鏡&amp;rbrack; 複合濾鏡可以嵌入縮圖
* &amp;lbrack;複合篩選器&amp;rbrack; 在取得內容的檔案對話框中新增複合篩選器副檔名 （.ssafilter）
* &amp;lbrack;複合篩選器&amp;rbrack; 在資產面板匯入複合篩選器 （.ssafilter）
* &amp;lbrack;引擎&amp;rbrack; 更新 substance 引擎至 v8.2.0

**已修正：**

* &amp;lbrack;應用程式&amp;rbrack; 連接的本機資料夾可能會當機
* &amp;lbrack;應用程式&amp;rbrack;退出時當機
* &amp;lbrack;應用程式&amp;rbrack; 啟動兩個 Sampler 實例時當機
* &amp;lbrack;內容&amp;rbrack; 裁剪篩選器有隨機種子調整
* &amp;lbrack;內容&amp;rbrack; 某些物質材料有時不會升級
* &amp;lbrack;匯出&amp;rbrack;匯出新新增自訂預設時當機
* &amp;lbrack;Export&amp;rbrack; 匯出彈出視窗中缺少估計的套件大小
* &amp;lbrack;匯出&amp;rbrack; 修正匯出 SBS 與 SBSAR 檔案時的記憶體洩漏問題
* &amp;lbrack;複合濾波器&amp;rbrack; 複合濾波器可能有重複輸入
* &amp;lbrack;複合篩選器&amp;rbrack; 若濾鏡有未被滿足的參考，則當機
* &amp;lbrack;複合濾鏡&amp;rbrack; 在重新排序包含複合濾鏡的圖層堆疊時當機
* &amp;lbrack;複合濾鏡&amp;rbrack; 渲染有時會卡住
* &amp;lbrack;影像匯入&amp;rbrack;匯入影像會觸發多重渲染
* &amp;lbrack;圖層&amp;rbrack;復原/重做時當機
* &amp;lbrack;圖層&amp;rbrack;新增基底材質時當機
* &amp;lbrack;圖層&amp;rbrack;使用無效影像作為環境燈時當機
* &amp;lbrack;圖層&amp;rbrack; 修正插入含多個圖表的篩選器時重複匯入的問題
* &amp;lbrack;Layers&amp;rbrack; 重新排序圖層並不總是有效
* &amp;lbrack;Project&amp;rbrack; 載入不完整專案檔案時當機
* &amp;lbrack;Project&amp;rbrack; 開啟損毀專案時當機
* &amp;lbrack;Project&amp;rbrack; 部分資產可能會從專案中消失
* &amp;lbrack;屬性&amp;rbrack; 修正缺少篩選條件預設
* &amp;lbrack;UI&amp;rbrack; 無法設定角度參數
* &amp;lbrack;UI&amp;rbrack; 在資產面板中顯示篩選中繼資料
* &amp;lbrack;UI&amp;rbrack; 依類別分組可隱藏篩選條件
* &amp;lbrack;UI&amp;rbrack; 資產面板捲動問題
* &amp;lbrack;UI&amp;rbrack; 匯出面板現在有滾動條
* &amp;lbrack;UI&amp;rbrack; 在影像選擇器中，某些影像格式不會顯示縮圖

**已知問題：**

* &amp;lbrack;Realtime Engine 2021&amp;rbrack; 大量運算可能導致應用程式當機
* &amp;lbrack;Realtime Engine 2021&amp;rbrack; Realtime Engine 2021 會在同時安裝 AMD CPU 與 Nvidia GPU 的 Windows 電腦上當機
* &amp;lbrack;色彩選擇器&amp;rbrack;在解析度不同的第二台螢幕上選擇顏色可能無法運作

### 3.0.1 鬆餅

*（發布日期：2021年7月27日）*

**補充：**

* &amp;lbrack;畫筆&amp;rbrack;啟用筆刷工具中的顏色，前提是影像輸入支援
* &amp;lbrack;Brush&amp;rbrack; 按住筆刷工具中的 Shift 鍵可繪製直線
* &amp;lbrack;Brush&amp;rbrack; 在筆刷工具中按住 Shift 鍵時顯示線條預覽
* &amp;lbrack;畫筆&amp;rbrack;畫筆工具現支援復原與重做
* &amp;lbrack;2D 檢視&amp;rbrack; 圖像輸入預設顏色用於繪製
* &amp;lbrack;層數&amp;rbrack; 讀取 SBSAR 檔案中的 Substance 輸入預設值
* &amp;lbrack;渲染&amp;rbrack;允許將高度與法線合併
* &amp;lbrack;渲染&amp;rbrack;次表面散射支援（MacOS上不支援）
* &amp;lbrack;資產&amp;rbrack; 使用 SBSAR 圖形類型來判斷資產類型
* &amp;lbrack;資產&amp;rbrack; 在資產面板中提升搜尋效能與資產可搜尋性
* &amp;lbrack;Assets&amp;rbrack; 在資產面板中新增「所有資料庫」項目，顯示您所有資料庫的所有資產
* &amp;lbrack;資產&amp;rbrack; 使用者現在可以選擇依類別或類型來分組資產
* &amp;lbrack;匯入&amp;rbrack; 匯入時自動偵測各向異性、塗層、光澤及鏡面邊緣顏色紋理
* &amp;lbrack;UI&amp;rbrack; 將省略面板標題替換為圖示
* &amp;lbrack;UI&amp;rbrack; 文字欄位樣式更新
* &amp;lbrack;UI&amp;rbrack; 環境燈模板建立視窗中的新增描述文字
* &amp;lbrack;應用程式&amp;rbrack; 在傳送至外部應用程式時，以目前解析度匯出資產
* &amp;lbrack;應用程式&amp;rbrack; Material 預設解析度現在為 2048\*2048（macOS 為 1024\*1024）
* &amp;lbrack;內容&amp;rbrack;地板磁磚篩選器中的新圖案
* &amp;lbrack;內容&amp;rbrack; 在「顏色替換」篩選器中新增雙色模式

**已修正：**

* &amp;lbrack;2D 檢視&amp;rbrack;筆刷工具中的第一個筆劃有時會壞掉
* &amp;lbrack;2D 檢視&amp;rbrack; 畫筆工具不可見時的免費資源
* &amp;lbrack;2D 檢視&amp;rbrack; 在變形元件中使用右側調整大小游標
* &amp;lbrack;2D 檢視&amp;rbrack; 若使用者先前曾在 2D 檢視中平移過，則不會顯示小工具
* &amp;lbrack;應用程式&amp;rbrack; 開啟工作流程故障專案時當機
* &amp;lbrack;應用程式&amp;rbrack; 修正應用程式關機，以防止日誌被無用錯誤淹沒
* &amp;lbrack;應用程式&amp;rbrack; 重做、刪除及儲存鍵盤快速鍵在某些作業系統上無法運作
* &amp;lbrack;應用程式&amp;rbrack; 復原/重做匯入圖層中變更影像使用功能失效
* &amp;lbrack;匯出&amp;rbrack;匯出的發射顏色影像名稱錯誤
* &amp;lbrack;匯出&amp;rbrack;使用 SBSAR 匯出時的環境為 8 位元
* &amp;lbrack;匯出&amp;rbrack; 移除匯出影像檔名中的多餘空格
* &amp;lbrack;匯出&amp;rbrack; 替換或刪除自訂匯出預設會當機
* &amp;lbrack;層數&amp;rbrack;在輸入計數不符時避免當機
* &amp;lbrack;圖層&amp;rbrack; 插入基底材質圖層時當機
* &amp;lbrack;圖層&amp;rbrack; 篩選器輸入數量被限制為預設值
* &amp;lbrack;圖層&amp;rbrack;重做會錯誤地將混合類型更改為高度混合
* &amp;lbrack;圖層&amp;rbrack; 移除輸入標頭上方的投放區
* &amp;lbrack;圖層&amp;rbrack; 圖層入錯誤位置，圍繞輸入標頭
* &amp;lbrack;圖層&amp;rbrack; 「重設所有設定」按鈕不會重設下拉式小工具的值
* &amp;lbrack;圖層&amp;rbrack;在影像匯入圖層變更影像時，復原/重做會將專案標記為已修改，因此要儲存
* &amp;lbrack;圖層&amp;rbrack;使用可能會被混合圖層停止
* &amp;lbrack;Project&amp;rbrack; 載入缺少相依資料夾的舊專案時當機
* &amp;lbrack;Project&amp;rbrack; 儲存後使用復原/重做時當機
* &amp;lbrack;Project&amp;rbrack; 開啟包含環境燈的 SBSAR 檔案會建立一個材質資產
* &amp;lbrack;Project&amp;rbrack; 重新命名材質可能會觸發縮圖生成
* &amp;lbrack;專案&amp;rbrack;重新命名材質後儲存會將專案標記為未修改
* &amp;lbrack;Project&amp;rbrack;重新命名材質後的部分變更不會被儲存
* &amp;lbrack;渲染&amp;rbrack; 2020 即時引擎在環境中可見亮點
* &amp;lbrack;渲染&amp;rbrack; 使用 Real Time Engine 2021 調整大小時當機
* &amp;lbrack;渲染&amp;rbrack;在高度層級變更時重新計算陰影
* &amp;lbrack;資產&amp;rbrack; 已連接資料夾在新增無效檔案時停止索引新資產
* &amp;lbrack;資產&amp;rbrack;連接含有大量材質的本機資料夾時當機
* &amp;lbrack;UI&amp;rbrack; 2D/3D 檢視按鈕缺少工具提示
* &amp;lbrack;UI&amp;rbrack; 資產面板中的所有資產在啟動時都會被高亮顯示
* &amp;lbrack;UI&amp;rbrack; 匯入材質時，有時「資產」面板中的麵包屑會消失
* &amp;lbrack;UI&amp;rbrack; 變更語言不會影響專案面板
* &amp;lbrack;UI&amp;rbrack; 頻道設定面板顯示舊有工作流程資訊
* &amp;lbrack;UI&amp;rbrack; 在屬性面板中正確對齊「此項目無設定」文字，適用於未調整的篩選條件
* &amp;lbrack;UI&amp;rbrack; 元素在歡迎畫面與偏好設定彈出視窗中錯位
* &amp;lbrack;UI&amp;rbrack; 面板標題寬度不正確
* &amp;lbrack;UI&amp;rbrack; 在屬性面板中捲動有時會出問題
* &amp;lbrack;UI&amp;rbrack; 啟動畫面比例錯誤且模糊
* &amp;lbrack;UI&amp;rbrack; 全螢幕模式並非全螢幕
* &amp;lbrack;UI&amp;rbrack; 即使應用程式在 MacOS 上未啟用，未停靠面板仍始終位於最上方
* &amp;lbrack;UI&amp;rbrack; 更新歡迎畫面橫幅圖片
* &amp;lbrack;內容&amp;rbrack;平鋪濾鏡不會處理環境遮蔽通道
* &amp;lbrack;內容&amp;rbrack;縫線組合縫線選擇與菱形圖案的縫線問題
* &amp;lbrack;內容&amp;rbrack; Emboss 濾鏡支援 256px x 256px
* &amp;lbrack;內容&amp;rbrack; 修正偏移大於 0 時地板磁磚的平鋪問題

**已知問題：**

* &amp;lbrack;Realtime Engine 2021&amp;rbrack; 大量運算，導致應用程式當機
* &amp;lbrack;Realtime Engine 2021&amp;rbrack; Realtime Engine 2021 會在同時搭載 AMD CPU 與 Nvidia GPU 的 Windows 電腦上當機

### 3.0.0 鬆餅

*（發布日期：2021年6月23日）*

**補充：**

* &amp;lbrack;品牌&amp;rbrack; Substance Alchemist 改名為 Adobe Substance 3D Sampler
* &amp;lbrack;品牌設計&amp;rbrack; 新增應用程式圖示
* &amp;lbrack;UI&amp;rbrack; 全新使用者體驗與使用者介面
* &amp;lbrack;UI&amp;rbrack; 全新啟動畫面
* &amp;lbrack;UI&amp;rbrack; 面板在介面中既不可停靠，也可停靠
* &amp;lbrack;UI&amp;rbrack; 在同一欄位最多停靠 3 個面板
* &amp;lbrack;UI&amp;rbrack; 在同一面板中最多停靠 3 個面板（分頁）
* &amp;lbrack;UI&amp;rbrack; 解除面板以在同一或不同畫面中建立獨立視窗
* &amp;lbrack;UI&amp;rbrack; 點擊其圖示時，已關閉面板會彈出視窗
* &amp;lbrack;UI&amp;rbrack; 透過移動面板圖示重新排列左右列
* &amp;lbrack;UI&amp;rbrack; 新增工具列，可直接存取特定篩選條件（裁切、變形、透視變形、複製印章）
* &amp;lbrack;UI&amp;rbrack; 左側列新增「取得內容」按鈕
* &amp;lbrack;UI&amp;rbrack; 使用「取得內容」按鈕直接匯入檔案到資產中
* &amp;lbrack;UI&amp;rbrack; 使用「取得內容」按鈕直接匯入檔案至圖層
* &amp;lbrack;UI&amp;rbrack; 使用「取得內容」按鈕直接存取 Adobe Substance 3D 資產網站
* &amp;lbrack;UI&amp;rbrack; 解析度小工具現在可直接在視窗中存取
* &amp;lbrack;UI&amp;rbrack; 所有 UI 元素現在都會動態載入
* &amp;lbrack;UI&amp;rbrack; 捷徑 - 使用「2」切換 2D 視圖的可見性
* &amp;lbrack;UI&amp;rbrack; 快速鍵 - 使用「3」切換 3D 視圖的可見性
* &amp;lbrack;歡迎畫面&amp;rbrack; 使用「新增」按鈕一鍵建立專案
* &amp;lbrack;歡迎螢幕&amp;rbrack;全新藝術作品橫幅
* &amp;lbrack;Project&amp;rbrack; 所有專案現在都關聯到一個唯一的檔案
* &amp;lbrack;Project&amp;rbrack;新專案檔案副檔名 .ssa
* &amp;lbrack;專案&amp;rbrack; 「另存為專案」會要求您選擇要儲存專案的位置
* &amp;lbrack;專案&amp;rbrack;關閉範例器會要求您儲存專案（若未儲存）
* &amp;lbrack;專案&amp;rbrack;關閉範例器會要求您在上次儲存後有修改時儲存專案
* &amp;lbrack;專案&amp;rbrack; 您的專案名稱會顯示在視窗上方
* &amp;lbrack;Project&amp;rbrack;若專案名稱未儲存或包含自上次儲存以來的修改，則以斜體並加星號表示
* &amp;lbrack;Project&amp;rbrack; 直接從作業系統總管開啟 .ssa 專案檔案
* &amp;lbrack;Project&amp;rbrack; 從作業系統總管開啟 .sbsar 檔案，將以新專案啟動 Sampler，並此 .sbsar 檔案隨時可用
* &amp;lbrack;Project&amp;rbrack; 從您的作業系統總管開啟 .alch（舊版 Substance Alchemist 檔案）
* &amp;lbrack;專案面板&amp;rbrack;新增面板，將包含專案內建立的所有資產
* &amp;lbrack;專案面板&amp;rbrack; 使用「+」圖示建立資產（材質或環境光源）
* &amp;lbrack;專案面板&amp;rbrack;在資產上按右鍵，會開啟一個快顯選單
* &amp;lbrack;專案面板&amp;rbrack;從右鍵右鍵選單中，您可以刪除資產
* &amp;lbrack;專案面板&amp;rbrack; 從滑鼠右鍵快顯選單中，您可以複製資產
* &amp;lbrack;專案面板&amp;rbrack; 從右鍵快顯選單中，您可以重新命名資產
* &amp;lbrack;專案面板&amp;rbrack; 在資產間切換不會失去修改
* &amp;lbrack;解析度&amp;rbrack; 您現在可以為所有資產設定非方形解析度
* &amp;lbrack;解析度&amp;rbrack; 解析度值會依專案中的資產儲存
* &amp;lbrack;環境燈&amp;rbrack; 在 Substance 3D 取樣器中建立環境光
* &amp;lbrack;環境燈&amp;rbrack; 建立環境燈時，拖放影像會顯示環境燈建立範本視窗
* &amp;lbrack;環境光&amp;rbrack; 在環境光源建立範本中，選擇「環境匯入」以將您的影像指派至3D檢視中的環境
* &amp;lbrack;環境光線&amp;rbrack; 在環境光源建立範本中，選擇 HDR 合併，從多個不同曝光的 360 度影像中建立環境光
* &amp;lbrack;環境燈&amp;rbrack; 在環境燈建立範本中，選擇「作為點陣圖使用」以編輯影像，然後再建立環境燈
* &amp;lbrack;環境光&amp;rbrack; 在影像匯入圖層中指派環境使用量，以直接將影像指派至3D檢視中的環境
* &amp;lbrack;環境光線&amp;rbrack;在環境通道的 2D 視圖中，有自動色彩校正功能，使渲染效果與 3D 視圖相同
* &amp;lbrack;環境燈&amp;rbrack; 全新專為環境光創建而設的內容
* &amp;lbrack;資產面板&amp;rbrack; 資源面板與篩選面板合併為新的資產面板
* &amp;lbrack;資產面板&amp;rbrack; 資產面板現支援以下資產類型：材質、濾鏡與影像
* &amp;lbrack;資產面板&amp;rbrack; 所有入門資產皆可在「入門資產」區段存取
* &amp;lbrack;資產面板&amp;rbrack; 入門資產區段為唯讀
* &amp;lbrack;資產面板&amp;rbrack;新增「您的資產」區塊
* &amp;lbrack;資產面板&amp;rbrack;「您的資產」區塊是您可以匯入所有資源的地方
* &amp;lbrack;資產面板&amp;rbrack; 「您的資產」中的所有資產都會被加入文件中特定資料夾
* &amp;lbrack;資產面板&amp;rbrack; 連接資產面板中的本機資料夾以新增新區段
* &amp;lbrack;資產面板&amp;rbrack; 搜尋將搜尋目前資料夾及其子資料夾
* &amp;lbrack;資產面板&amp;rbrack; 在資料夾與子資料夾間以麵包屑瀏覽
* &amp;lbrack;資產面板&amp;rbrack; 依材質、篩選器或圖片篩選目前資料夾
* &amp;lbrack;資產面板&amp;rbrack; 結合多個篩選條件，只取得材質與影像
* &amp;lbrack;資產面板&amp;rbrack; 透過切換網格或清單來變更顯示方式
* &amp;lbrack;資產面板&amp;rbrack; 篩選器以其圖示表示
* &amp;lbrack;資產面板&amp;rbrack; 圖片會以預覽方式呈現
* &amp;lbrack;資產面板&amp;rbrack;增加寬度會改變面板的版面配置，並以特定視圖在資料夾間導航
* &amp;lbrack;資產面板&amp;rbrack;在非唯讀區段，透過拖曳並放放到垃圾桶圖示上刪除資產
* &amp;lbrack;資產面板&amp;rbrack;在資產上按右鍵，會開啟一個快顯選單
* &amp;lbrack;資產面板&amp;rbrack; 從右鍵右鍵選單中，存取資產的中繼資料（名稱、類別、位置）
* &amp;lbrack;資產面板&amp;rbrack;從右鍵快顯選單中刪除該資產（僅在非唯讀區段可用）
* &amp;lbrack;資產面板&amp;rbrack; 從右鍵右鍵選單中瀏覽您的資產
* &amp;lbrack;圖層面板&amp;rbrack;新增圖示，可直接在您的圖層上方新增基底材質
* &amp;lbrack;圖層面板&amp;rbrack; 快速鍵 - Shift + B 會在圖層上方新增基底材質
* &amp;lbrack;圖層面板&amp;rbrack; 圖層現在有縮圖預覽功能（材質縮圖、濾鏡圖示或影像預覽）
* &amp;lbrack;屬性面板&amp;rbrack;屬性面板標題的新設計，包含資產名稱與縮圖
* &amp;lbrack;屬性面板&amp;rbrack; 篩選圖層現支援預設值
* &amp;lbrack;屬性面板&amp;rbrack;在影像匯入圖層上，對影像預覽按右鍵以在 Photoshop 中編輯該影像
* &amp;lbrack;Adobe Bridge&amp;rbrack; 在 Adobe Bridge 中瀏覽您的資產，就會在資產所在位置啟動 Bridge。
* &amp;lbrack;Adobe Photoshop&amp;rbrack; 在 Adobe Photoshop 中編輯會開啟該影像，準備進行編輯
* &amp;lbrack;Adobe Photoshop&amp;rbrack; 每次在 Adobe Photoshop 儲存時，編輯後的影像都會重新載入 Sampler
* 從 Adobe Substance 3D Designer 傳送的資產將直接出現在資產面板的「您的資產」區塊中
* &amp;lbrack;匯出&amp;rbrack; 直接將素材傳送至 Adobe Substance 3D Painter 與 Adobe Substance 3D Stager
* &amp;lbrack;匯出&amp;rbrack; 將材質與環境燈光傳送至 Adobe Substance 3D Painter
* &amp;lbrack;匯出&amp;rbrack; 將環境燈傳送至 Adobe Substance 3D Stager
* &amp;lbrack;渲染&amp;rbrack; 新增材質屬性現已支援並以 3D 呈現
* &amp;lbrack;渲染&amp;rbrack; 新增光澤支援（光澤顏色、光澤不透明度與光澤粗糙度）
* &amp;lbrack;渲染&amp;rbrack; 新增塗層支援（塗層顏色、塗層粗糙度、塗層法線、塗層鏡面水平及塗層 IOR）
* &amp;lbrack;渲染&amp;rbrack; 新增各向異性支援（各向異性水準與各向異性角度）
* &amp;lbrack;渲染&amp;rbrack; 新增高光邊緣色彩支援
* &amp;lbrack;Rendering&amp;rbrack; 在通道設定面板中啟用這些新屬性
* &amp;lbrack;Rendering&amp;rbrack; 推出全新 Realtime Engine （2021） 渲染器於 Beta 階段
* &amp;lbrack;渲染&amp;rbrack; 在檢視器設定面板中切換兩個渲染器版本
* &amp;lbrack;渲染&amp;rbrack; Realtime Engine （2021） 渲染器支援半透明、吸收與散射材質屬性
* &amp;lbrack;渲染&amp;rbrack; Realtime Engine （2021） 渲染器引入了一種從環境光線計算陰影的新方法
* &amp;lbrack;渲染&amp;rbrack; Realtime Engine （2021） 渲染器會即時計算環境光的輻照度
* &amp;lbrack;著色器設定面板&amp;rbrack;新增著色器設定面板以調整特定材質著色器參數
* &amp;lbrack;著色器設定面板&amp;rbrack;新增參數（標準比例、高度比例、高度等級、發射強度、IOR、塗層正常強度及塗層 IOR）
* &amp;lbrack;著色器設定面板&amp;rbrack;Realtime Engine 2021 的具體參數（次表面散射、散射距離、紅移與 Rayleigh 散射）
* &amp;lbrack;著色器設定面板&amp;rbrack;設定值會儲存在每個資產上
* &amp;lbrack;檢視器設定面板&amp;rbrack; 新增預設環境燈的預覽
* &amp;lbrack;檢視器設定面板&amp;rbrack; 新增預設網格預覽
* &amp;lbrack;檢視器設定面板&amp;rbrack;新增環境不透明度參數
* &amp;lbrack;檢視器設定面板&amp;rbrack;新增環境模糊參數（專為 Realtime Engine 2021 渲染器設計）
* &amp;lbrack;本地化&amp;rbrack; 新增德文與法文翻譯
* &amp;lbrack;內容&amp;rbrack;新增預設起始材質
* &amp;lbrack;內容&amp;rbrack;新增預設環境燈
* &amp;lbrack;內容&amp;rbrack; 所有篩選器均已更新、清理並優化
* &amp;lbrack;內容&amp;rbrack; 調整篩選器已被拆分成多個篩選器
* &amp;lbrack;內容&amp;rbrack; 新增亮度/對比度濾鏡
* &amp;lbrack;內容&amp;rbrack;全新色相/飽和度濾鏡
* &amp;lbrack;內容&amp;rbrack; 新增鮮豔濾鏡
* &amp;lbrack;內容&amp;rbrack; 全新銳化濾鏡
* &amp;lbrack;內容&amp;rbrack; 新標準/高度調整
* &amp;lbrack;內容&amp;rbrack; 新面板篩選器
* &amp;lbrack;內容&amp;rbrack; 新增污漬濾鏡
* &amp;lbrack;內容&amp;rbrack; 新織布篩選器
* &amp;lbrack;內容&amp;rbrack; 新增變形變形濾鏡
* &amp;lbrack;內容&amp;rbrack; 新增 AO 篩選器的高度
* &amp;lbrack;內容&amp;rbrack; 新增高度為正常篩選器
* &amp;lbrack;內容&amp;rbrack; 顏色替換 - 在新支援的通道中替換（光澤、塗層、各向異性,...）
* &amp;lbrack;內容&amp;rbrack; 顏色變化 - 手動模式，精確選擇要更改的顏色
* &amp;lbrack;內容&amp;rbrack; 平鋪 - 可視覺化接縫切割的選項
* &amp;lbrack;內容&amp;rbrack; 磁磚 - 可選擇將切割好的接縫上色以達到完美磁磚效果
* &amp;lbrack;Content&amp;rbrack; Match - 新增材質以匹配其顏色與粗糙度的選項
* &amp;lbrack;Content&amp;rbrack; Match - 現在它會讓圖片顏色與另一張圖片相匹配
* &amp;lbrack;內容&amp;rbrack; 環境光度 - 全新色溫濾鏡
* &amp;lbrack;Content&amp;rbrack; 環境光度 - 全新曝光濾鏡
* &amp;lbrack;Content&amp;rbrack; 環境光度 - 新增曝光預覽篩選器
* &amp;lbrack;Content&amp;rbrack; 環境 輕度 - 全新 Nadir Patch 濾鏡
* &amp;lbrack;內容&amp;rbrack; 環境光度 - 全新 Nadir 萃取濾鏡
* &amp;lbrack;Content&amp;rbrack; 環境光 - 新增燈光濾鏡（球體、線條、形狀、平面）
* &amp;lbrack;內容&amp;rbrack; 環境 光度 - 全新全景補丁濾鏡
* &amp;lbrack;Content&amp;rbrack; 環境輕度 - 全新 Straighten Horizon 濾鏡
* &amp;lbrack;內容&amp;rbrack; 環境光度 - 全新 HDR 合併濾鏡

**已知問題：**

* &amp;lbrack;Realtime Engine 2021&amp;rbrack; 變更版面配置，應用程式當機
* &amp;lbrack;Realtime Engine 2021&amp;rbrack; 大量運算，導致應用程式當機
* &amp;lbrack;面板&amp;rbrack; MacOS - 未停靠面板位於所有應用程式前方
* &amp;lbrack;Widgets&amp;rbrack; 變形與位置小工具可能會消失。 隱藏與取消隱藏圖層以讓它們顯示。
* &amp;lbrack;匯出&amp;rbrack; 環境燈的 SBSAR 匯出會失去 32 位元深度的精度
* &amp;lbrack;資產面板&amp;rbrack; 在開啟資料夾時可以將資產標示出來
* &amp;lbrack;屬性面板&amp;rbrack; 重設參數不會重設組合框介面
* &amp;lbrack;Localization&amp;rbrack; 變更語言不會影響專案面板，直到重新建立

## 版本 2

### 2.3.2 （2020.3.2） Vermicelli

*（發布日期：2021年2月23日）*

**補充：**

* &amp;lbrack;在地化&amp;rbrack; 日文支援

**已修正：**

* &amp;lbrack;圖層&amp;rbrack; 在刺繡濾鏡中調整材質會失去刺繡圖像

**已知問題：**

* 在高解析度影像上的影像轉材質（AI 驅動）使用速度可能較慢
* 內容感知填充濾鏡在高解析度下速度較慢
* 在滑桿中輸入特定 evalue 時，可以忽略逗號或點
* 不可能儲存兩次完全相同的材質層堆疊

### 2.3.1 （2020.3.1） Vermicelli

*（發布日期：2020年12月17日）*

**補充：**

* &amp;lbrack;引擎&amp;rbrack; Substance Engine 更新
* &amp;lbrack;應用程式&amp;rbrack; 環境變數以停用特定功能
* &amp;lbrack;內容&amp;rbrack; 替換顏色 - 新增進階分割選項
* &amp;lbrack;內容&amp;rbrack; 地板磚 - 提供新圖案與選項
* &amp;lbrack;內容&amp;rbrack; 刺繡 - 濾鏡全面改版
* &amp;lbrack;內容&amp;rbrack; 調整 - 新增金屬參數 + 不透明度安全變形校正

**已修正：**

* &amp;lbrack;圖層&amp;rbrack;無法匯入兩次相同的自訂篩選器
* &amp;lbrack;圖層&amp;rbrack;無法將影像輸入用於筆刷工具
* &amp;lbrack;Export&amp;rbrack; 以 Export .jpg 取代 .jpeg
* &amp;lbrack;UI&amp;rbrack; 更新歡迎畫面圖片製作人員名單
* &amp;lbrack;UI&amp;rbrack; 修正選單中的隱形分隔符
* &amp;lbrack;UI&amp;rbrack; 單選按鈕在被截斷時會顯示工具提示
* &amp;lbrack;UI&amp;rbrack; Typo： Starter Materials
* &amp;lbrack;應用程式&amp;rbrack;資產名稱中的 UTF-8 字元無法使用
* &amp;lbrack;Localization&amp;rbrack; 停用中文語系的斜體字型樣式
* &amp;lbrack;Localization&amp;rbrack; 將本地化字串拆分為兩行
* &amp;lbrack;Localization&amp;rbrack; 調整資料夾名稱，若資料夾名稱過長則以省略號取代
* &amp;lbrack;Localization&amp;rbrack; 以千分隔符格式化數字
* &amp;lbrack;本地化&amp;rbrack; 本地化日期與時間顯示
* &amp;lbrack;Localization&amp;rbrack; 在 Windows 上的本地化色彩選擇器
* &amp;lbrack;內容&amp;rbrack; 變形 - 在安全變形啟用時，法線會每 45° 正確旋轉一次
* &amp;lbrack;Content&amp;rbrack; 表面浮雕 - 修正珍珠分形雜訊（進階雜訊）平鋪問題
* &amp;lbrack;內容&amp;rbrack; 磚牆模式 - 16位元高度輸入
* &amp;lbrack;內容&amp;rbrack; 材質圖示渲染 - 鏡面反射問題
* &amp;lbrack;內容&amp;rbrack; 色彩變化 - 色彩輸入與結果間無色彩偏移
* &amp;lbrack;內容&amp;rbrack; 色彩變化 - 效能更新

**已知問題：**

* 在高解析度影像上的影像轉材質（AI 驅動）使用速度可能較慢
* 內容感知填充濾鏡在高解析度下速度較慢
* 在滑桿中輸入特定 evalue 時，可以忽略逗號或點
* 不可能儲存兩次完全相同的材質層堆疊

### 2.3.0 （2020.3.0） Vermicelli

*（發布日期：2020年10月26日）*

**補充：**

* &amp;lbrack;映像轉材質&amp;rbrack; 支援 NVIDIA RTX 3000 系列
* &amp;lbrack;影像到材質&amp;rbrack;新增參數以控制幾何細節
* &amp;lbrack;影像到材料&amp;rbrack;新增參數以控制粗糙度
* &amp;lbrack;影像到材質&amp;rbrack;新增參數以控制愉悅強度
* &amp;lbrack;縮圖&amp;rbrack;基於 Substance Designer PBR 渲染器的全新縮圖產生器
* &amp;lbrack;縮圖&amp;rbrack;更新基礎材質與圖集以嵌入縮圖
* &amp;lbrack;縮圖&amp;rbrack;如果存在縮圖，請從 .sbsar 檔案中擷取
* &amp;lbrack;縮圖&amp;rbrack;在偏好設定中變更縮圖品質
* &amp;lbrack;Engine&amp;rbrack; 已更新至 Substance Engine 版本 8
* &amp;lbrack;本地化&amp;rbrack; 中文本地化
* &amp;lbrack;UI&amp;rbrack; 實驗性專色選擇器
* &amp;lbrack;內容&amp;rbrack; 新環境地圖 - Studio 06
* &amp;lbrack;內容&amp;rbrack; 新增 Atlas Generator 篩選器
* &amp;lbrack;內容&amp;rbrack; 新增 Atlas Splitter 篩選器
* &amp;lbrack;內容&amp;rbrack; 新增已棄膠過濾器
* &amp;lbrack;內容&amp;rbrack; 新增指紋篩選器
* &amp;lbrack;內容&amp;rbrack; 新增刮痕篩選器
* &amp;lbrack;內容&amp;rbrack; 新增表面凸起濾鏡（取代高度調變濾鏡）
* &amp;lbrack;內容&amp;rbrack; 新增變形濾鏡
* &amp;lbrack;內容&amp;rbrack; 新增反轉篩選器
* &amp;lbrack;內容&amp;rbrack; 新增著色篩選器
* &amp;lbrack;內容&amp;rbrack; 新增 取代 顏色調整器
* &amp;lbrack;內容&amp;rbrack; 轉換 - 新增在特定通道上停用轉換的功能
* &amp;lbrack;內容&amp;rbrack; 變形 - 在安全變換啟用時新增旋轉
* &amp;lbrack;內容&amp;rbrack; 色彩變化 - 新增分段選項以選擇顏色分布方式

**已修正：**

* &amp;lbrack;Layers&amp;rbrack; 在執行多次復原/重做動作時正確更新 UI
* &amp;lbrack;圖層&amp;rbrack; 在執行多次復原/重做動作時防止當機
* &amp;lbrack;Layers&amp;rbrack; 使用 Image to Material（AI 驅動）時當機，log：裝置序數無效
* &amp;lbrack;篩選器&amp;rbrack; 提升 NVIDIA 顯示卡對 NVidia 專屬功能的偵測
* &amp;lbrack;應用程式&amp;rbrack;關閉應用程式時當機
* &amp;lbrack;應用程式&amp;rbrack; 修正 macOS 上 VRAM 數量偵測問題
* &amp;lbrack;匯出&amp;rbrack;有時會缺少部分匯出預設
* &amp;lbrack;內容&amp;rbrack; 油畫顏料效果 - 固定高高度範圍與高位移振幅
* &amp;lbrack;內容&amp;rbrack; 讓它進階平鋪 - 匯出時不會褪色底色
* &amp;lbrack;內容&amp;rbrack; 讓它進階平鋪 - 當 AO 過強時，基底色上出現白色遮色片
* &amp;lbrack;內容&amp;rbrack; 調整 - 現在可適用於影像（掃描1、...）

**已知問題：**

* 在高解析度影像上的影像轉材質（AI 驅動）使用速度可能較慢
* 內容感知填充濾鏡在高解析度下速度較慢
* 在滑桿中輸入特定 evalue 時，可以忽略逗號或點
* 不可能儲存兩次完全相同的材質層堆疊

### 2.2.1 （2020.2.1） 烏冬

*（發布日期：2020年7月21日）*

**補充：**

* &amp;lbrack;圖層&amp;rbrack; 當 Image to Material（AI 驅動）記憶體不足時，App 內出現錯誤訊息

**已修正：**

* &amp;lbrack;圖層&amp;rbrack;影像轉材質（AI 驅動）無法與 Specular/Glossiness 工作流程搭配
* &amp;lbrack;Layers&amp;rbrack; 在使用 Image to Material（AI 驅動）時，視訊記憶體不足時會當機
* &amp;lbrack;層數&amp;rbrack;磁碟快取不會用於開啟堆疊時的顯示
* &amp;lbrack;層數&amp;rbrack; Nvidia RTX 8000 偵測
* &amp;lbrack;Layers&amp;rbrack; 有時無法將圖層移出 Splatter 輸入
* &amp;lbrack;層數&amp;rbrack; 磁碟快取在插入堆疊時不會被使用
* &amp;lbrack;Layers&amp;rbrack; 雖然未被使用，但會計算部分通道使用量
* &amp;lbrack;圖層&amp;rbrack; 匯入影像時有時會產生空白輸出
* &amp;lbrack;2D 檢視&amp;rbrack;切換至另一個具有「繪製模式」啟用區塊的圖層，平移與縮放
* &amp;lbrack;內容&amp;rbrack; 雪 - 法線貼圖上的 8 位元問題
* &amp;lbrack;內容&amp;rbrack; 路面圖案 - 法線貼圖上的 8 位元問題
* &amp;lbrack;內容&amp;rbrack; 等化器 - 法線貼圖出現 8 位元問題
* &amp;lbrack;Content&amp;rbrack; Gravel Generator - 法線貼圖上的 8 位元問題
* &amp;lbrack;內容&amp;rbrack; 地板磚 - 處理不透明度與鏡面層
* &amp;lbrack;內容&amp;rbrack; Blender 循環 從匯出預設中反轉法線貼圖
* &amp;lbrack;內容&amp;rbrack; 修正使用圖像轉材質（AI 驅動）處理巨幅圖片的問題
* &amp;lbrack;應用程式&amp;rbrack;在資料庫錯誤時選擇「備份並重新啟動」時當機
* &amp;lbrack;應用程式&amp;rbrack;在同一資產快速點擊時當機
* &amp;lbrack;應用程式&amp;rbrack;退出時罕見當機
* &amp;lbrack;應用程式&amp;rbrack;在歡迎畫面丟棄檔案時當機
* &amp;lbrack;應用程式&amp;rbrack; 載入損毀環境檔案時當機
* &amp;lbrack;應用程式&amp;rbrack; 快速切換渲染資產時罕見當機
* &amp;lbrack;應用程式&amp;rbrack; 在資產運算時退出時會凍結
* &amp;lbrack;應用程式&amp;rbrack;macOS啟動時罕見當機
* &amp;lbrack;應用程式&amp;rbrack;啟動後不久關閉應用程式時出現死鎖
* &amp;lbrack;渲染&amp;rbrack; 3D 檢視有時會閃爍
* &amp;lbrack;UI&amp;rbrack; 色彩選擇器與隨機種子元件未與其他調整對齊
* &amp;lbrack;渲染&amp;rbrack;顯示錯誤的計算時間
* &amp;lbrack;匯出&amp;rbrack;有時會缺少部分匯出預設

**已知問題：**

* 在高解析度影像上的影像轉材質（AI 驅動）使用速度可能較慢
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* 內容感知填充濾鏡在高解析度下速度較慢
* 在滑桿中輸入特定 evalue 時，可以忽略逗號或點
* 不可能儲存兩次完全相同的材質層堆疊

### 2.2.0 （2020.2.0） 烏冬

*（發布日期：2020年6月15日）*

**補充：**

* &amp;lbrack;Create&amp;rbrack; 全新影像轉材質（AI 驅動）濾鏡，適用於 Windows 與 Linux
* &amp;lbrack;Create&amp;rbrack; 將 Bitmap 重新命名為材質 → 影像 → 材質 （B2M）
* &amp;lbrack;影像匯入&amp;rbrack;新材質建立範本彈出視窗
* &amp;lbrack;影像匯入&amp;rbrack; 新增「新增基材」選項
* &amp;lbrack;影像匯入&amp;rbrack;能夠拖放其他影像到材質建立範本中
* &amp;lbrack;影像匯入&amp;rbrack; 能夠移除材質建立範本中的影像
* &amp;lbrack;影像匯入&amp;rbrack; 根據檔名自動為匯入的點陣圖指派通道
* &amp;lbrack;影像匯入&amp;rbrack;能夠反轉法線貼圖
* &amp;lbrack;2D 檢視&amp;rbrack; 引入繪畫模式
* &amp;lbrack;2D 視圖&amp;rbrack; 繪畫磚塊
* &amp;lbrack;2D 檢視&amp;rbrack; 設定筆刷顏色的灰階值
* &amp;lbrack;2D 視圖&amp;rbrack;繪製時平移與縮放
* &amp;lbrack;2D 檢視&amp;rbrack; X 快速鍵反轉筆刷灰階值
* &amp;lbrack;2D 檢視&amp;rbrack; &amp;lbrack; 及 &amp;rbrack; 快速鍵以變更筆刷大小
* &amp;lbrack;2D 檢視 &amp;rbrack; Ctrl（或 Cmd）+ 滑鼠滾輪 變更筆刷大小
* &amp;lbrack;2D 檢視&amp;rbrack; 現在可以在使用 Clone Patch 時修改來源位置
* &amp;lbrack;圖層&amp;rbrack; Shift + 拖放至自動散佈圖集
* &amp;lbrack;圖層&amp;rbrack;Alt + 拖放 將材質插入為貼紙
* &amp;lbrack;圖層&amp;rbrack; 從 Substance Designer 輕鬆展開變換矩陣
* &amp;lbrack;圖層&amp;rbrack; 在非空堆疊中丟棄材質會自動指派到正確的通道
* &amp;lbrack;圖層&amp;rbrack; 新圖層類型：複合濾波器
* &amp;lbrack;參數&amp;rbrack; 支援 Substance 字串輸入
* &amp;lbrack;UI&amp;rbrack; 新增彈出視窗與選單的投影效果
* &amp;lbrack;UI&amp;rbrack; 新增色彩小工具，含右鍵選項（清除、複製、貼上）
* &amp;lbrack;UI&amp;rbrack; 新增具繪圖工具選項的影像小工具
* &amp;lbrack;UI&amp;rbrack; 能夠在影像小工具中覆蓋匯入的影像
* &amp;lbrack;渲染&amp;rbrack;新的預設攝影機位置
* &amp;lbrack;匯出&amp;rbrack; Substance 檔案會匯出至 Substance Designer 2020.1.2（10.1.2）
* &amp;lbrack;效能&amp;rbrack; 更佳的應用程式啟動時間
* &amp;lbrack;效能&amp;rbrack; 改善非同步任務處理
* &amp;lbrack;效能&amp;rbrack; 在新增、移除或移動圖層時，提升圖層堆疊效能
* &amp;lbrack;效能&amp;rbrack; 影像轉材質（AI 驅動）在 RTX GPU 上運行更快
* &amp;amprack;內容&amp;rbrack;新網眼：女性T恤、男性T恤、鞋子
* &amp;lbrack;內容&amp;rbrack; 新增混合模式 - 每個通道混合
* &amp;lbrack;內容&amp;rbrack;不透明度混合高度校正，新增兩個參數（高度位置與高度縮放）
* &amp;lbrack;內容&amp;rbrack; 在高度混合模式中新增高度調整
* &amp;lbrack;內容&amp;rbrack; 在自訂遮色片混合中使用高度資訊選項
* &amp;lbrack;內容&amp;rbrack; 新透視校正工具
* &amp;lbrack;Content&amp;rbrack; 圖案產生器 - 新增參數以反轉圖案
* &amp;lbrack;Content&amp;rbrack; 圖案產生器 - 新增參數覆寫材質細節
* &amp;lbrack;內容&amp;rbrack; 新貼花濾鏡
* &amp;lbrack;內容&amp;rbrack; 新苔蘚濾鏡
* &amp;lbrack;內容&amp;rbrack; 新增裂縫濾鏡
* &amp;lbrack;內容&amp;rbrack; 新增 PBR 驗證篩選器
* &amp;lbrack;內容&amp;rbrack; 新地板磚篩選器
* &amp;lbrack;內容&amp;rbrack; 全新拼布縫紉濾鏡
* &amp;lbrack;內容&amp;rbrack; Atlas Scatter - 新增自訂遮色片輸入以啟用繪畫選項
* &amp;lbrack;內容&amp;rbrack; Dirt - 新增自訂遮色片輸入以啟用繪製選項
* &amp;lbrack;內容&amp;rbrack; CLO 匯出預設
* &amp;lbrack;內容&amp;rbrack; VStitcher 匯出預設
* &amp;lbrack;內容&amp;rbrack; Unity HDRP 預設匯出 detailMap

**已修正：**

* &amp;lbrack;圖層&amp;rbrack;匯入影像載入次數過多
* &amp;lbrack;圖層&amp;rbrack;在堆疊底部建立複製補丁時當機
* &amp;lbrack;Layers&amp;rbrack; 在堆疊底部加入材質會使其不穩定
* &amp;lbrack;圖層&amp;rbrack; 影像匯入後的篩選功能異常
* &amp;lbrack;圖層&amp;rbrack;在使用自訂篩選器切換專案工作流程時，workflow_type值不會更新
* &amp;lbrack;圖層&amp;rbrack; 當未選取圖層時停用「移除圖層」按鈕
* &amp;lbrack;圖層&amp;rbrack;載入包含複製補丁的資產時當機
* &amp;lbrack;圖層&amp;rbrack; 在 MacOS 上「法線高度」篩選器當機
* &amp;lbrack;應用程式&amp;rbrack; 在往返載入環境地圖時當機
* &amp;lbrack;應用程式&amp;rbrack; 安裝某些繪圖板驅動程式時的效能問題
* &amp;lbrack;應用程式&amp;rbrack; EXR 32 位元匯入檔案為黑色
* &amp;lbrack;應用程式&amp;rbrack;載入與卸載資產時當機
* &amp;lbrack;應用程式&amp;rbrack; 從探索切換到建立時當機
* &amp;lbrack;應用程式&amp;rbrack; 儲存材料非來自目前專案時的目標集合
* &amp;lbrack;應用程式&amp;rbrack; 修正備份與重新啟動
* &amp;lbrack;影像匯入&amp;rbrack; 正確匯入灰階影像
* &amp;lbrack;內容&amp;rbrack;新增矩陣處理篩選器
* &amp;lbrack;內容&amp;rbrack;匯入的自訂篩選器會在快速存取列中顯示
* &amp;lbrack;內容&amp;rbrack; 使用「讓它平鋪進階」篩選器修正色彩偏移
* &amp;lbrack;效能&amp;rbrack; 開啟色彩對話框速度緩慢，且會重新計算目前的圖層
* &amp;lbrack;UI&amp;rbrack; 鍵盤快速鍵有時無法使用
* &amp;lbrack;2D 檢視&amp;rbrack; 內容感知填充只需一次無用的第一次點擊即可運作
* &amp;lbrack;資源&amp;rbrack; 移除本機磁碟中的資料夾後，仍會被監控更新
* &amp;lbrack;資源&amp;rbrack; 從檔案系統刪除連結資料夾並不會將其移除
* &amp;lbrack;匯出&amp;rbrack;自訂匯出預設中的自訂使用方式不會匯出
* &amp;lbrack;Export&amp;rbrack; 匯出路徑中特殊字元的 .sbsar 檔案失敗

**已知問題：**

* 重複性地將影像轉為材質（由 AI 驅動）可能會引發當機（記憶體不足）
* 重複計算 Delighter 可能會導致當機（記憶體不足）
* 在高解析度影像上的影像轉材質（AI 驅動）使用速度可能較慢
* 在低 VRAM 的 GPU 上使用圖像轉材質（AI 驅動）可能會引發當機（記憶體不足）
* PBR Specular/Glossiness 上無法支援影像轉材質（AI 驅動）。
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* 內容感知填充濾鏡在高解析度下速度較慢
* 在滑桿中輸入特定 evalue 時，可以忽略逗號或點
* 不可能儲存兩次完全相同的材質層堆疊

### 2.1.1 （2020.1.1） Tiramisu

*（發布日期：2020年4月1日）*

**補充：**

* &amp;lbrack;Project&amp;rbrack; 匯出與匯入中繼資料
* &amp;lbrack;應用程式&amp;rbrack; Ctrl+S 現在可在 Explore 中儲存預設值
* &amp;lbrack;效能&amp;rbrack; 使用渲染快取，而非重新計算儲存的素材，以支援最高 2k 解析度

**已修正：**

* &amp;lbrack;UI&amp;rbrack; 固定視窗中的計算指標
* &amp;lbrack;UI&amp;rbrack; 在滑桿中輸入負值已修正
* &amp;lbrack;UI&amp;rbrack; 組合方塊：鍵盤箭頭與捲軸現在可用
* &amp;lbrack;UI&amp;rbrack; 在 2D 視圖中切換「材質輸出」與「圖層輸入」時，保持所選通道
* &amp;lbrack;圖層&amp;rbrack;修正在基礎材質中新增自訂通道時的當機問題
* &amp;lbrack;圖層&amp;rbrack;操作圖層時當機
* &amp;lbrack;圖層&amp;rbrack;儲存材質時不會顯示自訂通道
* &amp;lbrack;應用程式&amp;rbrack; 修正匯入資產時罕見當機的問題
* &amp;lbrack;應用程式&amp;rbrack;退出時當機
* &amp;lbrack;應用程式&amp;rbrack;組合方塊現在在切換預設時顯示正確值
* &amp;lbrack;匯出&amp;rbrack;將 Enscape 預設重新命名為 Enscape Revit。
* &amp;lbrack;匯出&amp;rbrack; 移除匯出預設後匯入即可
* &amp;lbrack;Export&amp;rbrack; 出口時崩潰
* &amp;lbrack;渲染&amp;rbrack;修正基底顏色為 16 位元半浮點格式時的渲染問題
* &amp;lbrack;Project&amp;rbrack; 匯入損毀套件時不會當機
* &amp;lbrack;Project&amp;rbrack; 在建立從未開啟時處理 2019.1.4 到 2.x.x 的遷移
* &amp;lbrack;Project&amp;rbrack; 修正匯入同一專案兩次時的當機問題
* &amp;lbrack;Project&amp;rbrack; 修正匯入專案時的當機問題
* &amp;lbrack;資源&amp;rbrack;先前版本匯入的自訂篩選器有效
* &amp;lbrack;資源&amp;rbrack;同名材質不再互相抹除
* &amp;lbrack;資源&amp;rbrack;連結本機資料夾時當機
* &amp;lbrack;資源&amp;rbrack; 使用者建立的入門材料資料夾在重新啟動後不會再被移除
* &amp;lbrack;Inspire&amp;rbrack; 修正材料/集合投放區域，並在使用未儲存材質時新增警告訊息

**已知問題：**

* 內容感知填充濾鏡在高解析度下速度較慢
* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* 在滑桿中輸入特定 evalue 時，可以忽略逗號或點

### 2.1.0 （2020.1.0） Tiramisu

*（發布日期：2020年3月12日）*

**補充：**

* &amp;lbrack;匯出&amp;rbrack; 匯出預設選擇，以打包渲染器與遊戲引擎所需的材質
* &amp;lbrack;匯出&amp;rbrack; 匯出預設為 Unreal Engine 4
* &amp;lbrack;匯出&amp;rbrack; 匯出預設值至 Unity Standard
* &amp;lbrack;匯出&amp;rbrack; 匯出預設為 Unity HDRP
* &amp;lbrack;匯出&amp;rbrack; 匯出預設為 Blender Cycles/Eevee
* &amp;lbrack;匯出&amp;rbrack; 匯出預設為 Arnold 5
* &amp;lbrack;匯出&amp;rbrack; 匯出預設至 Corona Renderer
* &amp;lbrack;匯出&amp;rbrack; 匯出預設為 Enscape
* &amp;lbrack;匯出&amp;rbrack; 匯出預設為 Keyshot 9
* &amp;lbrack;匯出&amp;rbrack; 匯出預設為 Redshift
* &amp;lbrack;匯出&amp;rbrack;匯出預設為 Vray 下一步
* &amp;lbrack;匯出&amp;rbrack; 匯出預設至 Lens Studio
* &amp;lbrack;匯出&amp;rbrack; 匯出預設至 Spark AR Studio
* &amp;lbrack;匯出&amp;rbrack; 匯出預設為PBR金屬粗糙度的PBR鏡面光澤
* &amp;lbrack;匯出&amp;rbrack;全新匯出介面
* &amp;lbrack;匯出&amp;rbrack; 記住匯出設定
* &amp;lbrack;匯出&amp;rbrack; 匯入並管理您的自訂匯出預設
* &amp;lbrack;匯出&amp;rbrack; 刪除並取代您的自訂匯出預設
* &amp;lbrack;匯出&amp;rbrack; 重新命名您的自訂匯出預設
* &amp;lbrack;匯出&amp;rbrack; 將預設匯出解析度設定為目前解析度
* &amp;lbrack;匯出&amp;rbrack; 在匯出位置新增建立子資料夾的選項
* &amp;lbrack;匯出&amp;rbrack;在替換現有檔案前出現警告訊息
* &amp;lbrack;應用程式&amp;rbrack; 新版本編號方案
* &amp;lbrack;應用程式&amp;rbrack; 在啟動時開啟建立，並變更實驗室順序
* &amp;lbrack;歡迎畫面&amp;rbrack;全新歡迎橫幅
* &amp;lbrack;專案&amp;rbrack; 開啟最後一個專案於啟動時
* &amp;lbrack;UI&amp;rbrack; 全新組合盒樣式
* &amp;lbrack;2D 視圖&amp;rbrack; F 快速鍵用於在 2D 視圖中聚焦
* &amp;lbrack;Filters&amp;rbrack; 新增對 alchemist：:p arameterVisibility 標籤於 Substance 圖表中的支援
* &amp;lbrack;篩選器&amp;rbrack; 根據您的工作流程管理參數可見性，提供全域調整
* &amp;lbrack;資源&amp;rbrack;新增命令列選項，可使用設定檔設定資源與連結資料夾
* &amp;lbrack;版本檢查器&amp;rbrack;版本檢查的設定
* &amp;lbrack;內容&amp;rbrack; 全新入門材料
* &amp;lbrack;內容&amp;rbrack; 點陣圖到材質 - 新增定義金屬通道的功能（統一、自訂影像匯入、色彩選擇）
* &amp;lbrack;內容&amp;rbrack; 調整 - 新增 PBR 鏡面/光澤度工作流程的支援
* &amp;lbrack;內容&amp;rbrack; Atlas Scatter - 新增參數

**已修正：**

* &amp;lbrack;Project&amp;rbrack; 匯入同一專案兩次時當機
* &amp;lbrack;Project&amp;rbrack; 修正多次匯入與開啟專案時的當機問題
* &amp;lbrack;應用程式&amp;rbrack; 載入未命名材料時當機
* &amp;lbrack;應用程式&amp;rbrack;重新匯入檔案時辨識遺失檔案
* &amp;lbrack;應用程式&amp;rbrack; 修正關機時的隨機當機
* &amp;lbrack;應用程式&amp;rbrack; 修正在建立中卸載材料時罕見的當機問題
* &amp;lbrack;應用程式&amp;rbrack; 修正使用介面控制項時的隨機當機問題
* &amp;lbrack;應用程式&amp;rbrack; 修正了 Windows 10 上日誌檔案匯出至桌面的問題
* &amp;lbrack;UI&amp;rbrack; 在建立中開啟匯出面板時，大小不正確
* &amp;lbrack;UI&amp;rbrack; 單擊開啟專案
* &amp;lbrack;UI&amp;rbrack; 正確設定最小與最大滑桿值
* &amp;lbrack;UI&amp;rbrack; 顯示頻道使用量的標籤，而非 IDS
* &amp;lbrack;UI&amp;rbrack; 點擊材質時，總是會開啟或關閉調整面板
* &amp;lbrack;UI&amp;rbrack; 修正隱藏圖層顏色
* &amp;amprack;UI&amp;rbrack; 歡迎畫面按鈕的改進
* &amp;lbrack;層數&amp;rbrack;減少不必要的重新計算
* &amp;lbrack;Layers&amp;rbrack; 使用 Clone Patch 時當機
* &amp;lbrack;圖層&amp;rbrack;選取影像匯入圖層不再觸發運算
* &amp;lbrack;圖層&amp;rbrack; Clone Patch 與 Content Aware Fill 圖層在選取時不再重新計算
* &amp;lbrack;頻道設定&amp;rbrack; 啟用或停用使用現會觸發渲染
* &amp;lbrack;資源&amp;rbrack; 在資料庫中大量點擊堆疊時防止凍結
* &amp;lbrack;資源&amp;rbrack;重新新增先前連結資料夾時效能下降
* &amp;lbrack;Resources&amp;rbrack; 修正了嘗試開啟已刪除 .sbsar 檔案時的當機問題
* &amp;lbrack;效能&amp;rbrack; 避免載入材料以存取其參數
* &amp;lbrack;效能&amp;rbrack; 僅在專案或撰寫材料中使用時備份資產
* &amp;lbrack;Export&amp;rbrack; 修正匯出佇列中的材料有時會跳過或匯出時參數錯誤
* &amp;lbrack;2D 檢視&amp;rbrack; 已恢復平移與縮放
* &amp;lbrack;內容&amp;rbrack; Parquet 圖案會考慮環境遮蔽通道
* &amp;lbrack;內容&amp;rbrack; 繪圖 - 啟用自訂遮色片時顯示遮色片輸入
* &amp;lbrack;內容&amp;rbrack; 石牆圖案 - 移除法線貼圖中可能出現的條紋效果
* &amp;lbrack;內容&amp;rbrack; 高度調變 - 在 2D 視圖中正確雙底色條目

**已知問題：**

* 內容感知填充濾鏡在高解析度下速度較慢
* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* 在滑桿中輸入特定 evalue 時，可以忽略逗號或點

## 版本 1

### 1.1.4（2019.1.4）芝麻

*（發布日期：2020年1月30日）*

**補充：**

* &amp;lbrack;資源&amp;rbrack;清除資源資料夾時出現確認提示

**已修正：**

* &amp;lbrack;圖層&amp;rbrack; 將圖層移動到兩個以上圖層，位於下方或以上
* &amp;lbrack;建立&amp;brack; 配置足夠的 VRAM 預算以維持良好效能

**已知問題：**

* 匯入大量資源會大幅拖慢《物質鍊金術師》
* 內容感知填充濾鏡在高解析度下速度較慢
* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* 在滑桿中輸入特定 evalue 時，可以忽略逗號或點
* MacOS 上的「法線高度」濾鏡可能會當機

### 1.1.3 （2019.1.3） 芝麻

*（發布日期：2020年1月28日）*

**補充：**

* &amp;lbrack;工作流程&amp;rbrack; 支援多種工作流程
* &amp;lbrack;工作流程&amp;rbrack; 支援 PBR 鏡面光澤工作流程
* &amp;lbrack;工作流程&amp;rbrack; 新通道設定面板
* &amp;lbrack;工作流程&amp;rbrack;專案建立時的工作流程選擇
* &amp;lbrack;頻道設定&amp;rbrack; 啟用/停用特定頻道計算
* &amp;lbrack;通道設定&amp;rbrack; 顯示目前材質中可用的自訂通道清單
* &amp;lbrack;頻道設定&amp;rbrack;必要時自動計算自訂頻道
* &amp;lbrack;頻道設定&amp;rbrack; 強制/封鎖自訂頻道的計算
* &amp;lbrack;圖層&amp;rbrack; Atlas Scatter 與 Splatter 濾鏡中材質輸入佔位符的新介面
* &amp;lbrack;圖層&amp;rbrack; 濾鏡的影像輸入參數可由底層圖層輸入
* &amp;lbrack;圖層&amp;rbrack;當部分圖層過時顯示通知
* &amp;lbrack;圖層&amp;rbrack;可透過通知更新至最新版本的舊圖層
* &amp;lbrack;專案&amp;rbrack;建立專案時新增的元資料欄位
* &amp;lbrack;Inspire&amp;rbrack;產生的變體是針對特定專案的
* &amp;lbrack;2D 檢視&amp;rbrack; 切換圖層輸入、圖層輸出與材質輸出
* &amp;lbrack;歡迎畫面&amp;rbrack; 新增匯入專案（.alch）選項
* &amp;lbrack;偏好設定&amp;rbrack; 新增偏好設定視窗，用於設定快取位置及分析隱私設定
* &amp;lbrack;UI&amp;rbrack; 新增 UI 按鈕
* &amp;lbrack;效能&amp;rbrack; 平行化系統的整體改進
* &amp;lbrack;效能&amp;rbrack; 材料計算數量的最佳化
* &amp;lbrack;引擎&amp;rbrack; Substance Engine 更新
* &amp;lbrack;Framework&amp;rbrack; 升級至 Qt 5.13
* &amp;lbrack;MacOS&amp;rbrack; macOS Catalina 支援的全球改進
* &amp;lbrack;內容&amp;rbrack; 調整濾鏡 - 正常強度與反轉參數

**已修正：**

* &amp;lbrack;圖層&amp;rbrack; 刪除圖層時取消設定影像輸入參數
* &amp;lbrack;圖層&amp;rbrack; 修正新增複本補丁圖層時的當機問題
* &amp;lbrack;圖層&amp;rbrack; 修正混合圖層時將材質堆疊到其他圖層堆疊材質時的部分當機
* &amp;lbrack;匯出&amp;rbrack; 匯出通道選擇現已尊重
* &amp;lbrack;資源&amp;rbrack;在資源面板中導覽時不會當機
* &amp;lbrack;資源&amp;rbrack; 修正匯入損毀 Substance 檔案時的當機
* &amp;lbrack;資源&amp;rbrack; 減少載入大型資料夾時的當機次數
* &amp;lbrack;縮圖&amp;rbrack;縮圖計算不會凍結介面
* &amp;lbrack;影像匯入&amp;rbrack;支援整個應用程式的影像類型統一化
* &amp;lbrack;Preset&amp;rbrack; 從 SBSAR 建立預設時，請儲存描述
* &amp;lbrack;Inspire&amp;rbrack; 修正圖片拖放問題
* &amp;lbrack;應用程式&amp;rbrack; 修正退出時當機
* &amp;lbrack;應用程式&amp;rbrack; 修正匯出材料時出口時當機的問題
* &amp;lbrack;UI&amp;rbrack; 修正與改進
* &amp;lbrack;UI&amp;rbrack; 將暫存資產重新命名為「未儲存素材」
* &amp;lbrack;內容&amp;rbrack; 全域更新與清理所有過濾器

**已知問題：**

* 匯入大量資源會大幅拖慢《物質鍊金術師》
* 內容感知填充濾鏡在高解析度下速度較慢
* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* 在滑桿中輸入特定 evalue 時，可以忽略逗號或點
* MacOS 上的「法線高度」濾鏡可能會當機

### 1.1.2 （2019.1.2） 芝麻

*（發布日期：2019年12月11日）*

**補充：**

* &amp;lbrack;圖層&amp;rbrack;儲存與另存新檔選項可透過圖層堆疊工具列的介面存取
* &amp;lbrack;資源&amp;rbrack;在資源面板中更清晰地顯示麵包屑以瀏覽資料夾
* &amp;lbrack;資源&amp;rbrack; 按住返回鍵以存取所有上方資料夾
* &amp;lbrack;資源&amp;rbrack; 新增匯入材料的重新載入選項以更新至最新版本
* &amp;lbrack;圖層&amp;rbrack;可在影像匯入圖層中變更影像
* &amp;lbrack;圖層&amp;rbrack;可將影像定義為通道（基色、法線、高度,...） 在影像匯入圖層中
* &amp;lbrack;內容&amp;rbrack; 新增 Atlas Scatter 篩選器，從 Substance Source 中散佈新的 Atlas 元素
* &amp;lbrack;內容&amp;rbrack; 全新油畫效果濾鏡
* &amp;lbrack;內容&amp;rbrack; 新增通道生成濾鏡，可從基底色彩與法線貼圖產生高度、環境遮蔽與粗糙度

**已修正：**

* &amp;lbrack;UI&amp;rbrack; 在圖層堆疊工具列上重新啟用工具提示
* &amp;lbrack;UI&amp;rbrack; 修正在滑桿值中輸入兩個小數點時出現的問題
* &amp;lbrack;效能&amp;rbrack; 修正快速切換材質時的當機
* &amp;lbrack;匯出&amp;rbrack;在匯出結束前切換至其他材質時，不再當機
* &amp;lbrack;資源&amp;rbrack;當你在材料上按右鍵時，內容選單會顯示在該材質上方
* &amp;lbrack;圖層&amp;rbrack;當圖層堆疊為空時，「點此」連結仍有效
* &amp;lbrack;Presets&amp;rbrack; 在 Alchemist 中建立材質時，移除調整面板中的儲存按鈕
* &amp;lbrack;Tweak&amp;rbrack; 在 Alchemist 中建立的材質時顯示的資訊訊息
* &amp;lbrack;Viewport&amp;rbrack; Specular Level 紋理的預設值已修正為 0.04
* &amp;lbrack;檔案選單&amp;rbrack; 修正並重新命名「儲存」與「另存為」選項
* &amp;lbrack;引擎&amp;rbrack;更新Substance引擎版本，以避免匯入過程中部分SBSAR檔案當機。
* &amp;lbrack;內容&amp;rbrack;平鋪濾波器正在環境遮蔽通道上運作
* &amp;lbrack;內容&amp;rbrack; 裁剪濾鏡正在環境遮蔽通道上運作
* &amp;lbrack;內容&amp;rbrack; 水過濾器修改增益高度地圖
* &amp;lbrack;內容&amp;rbrack;在不透明度混合模式下正確平鋪頂層材質
* &amp;lbrack;內容&amp;rbrack;在不透明度混合模式下，頂端材質的高度會被保留
* &amp;lbrack;內容&amp;rbrack; 可在穿孔篩選器中新增自訂遮色片、自訂圖案或縮放映射
* &amp;lbrack;內容&amp;rbrack; 高度調變濾鏡強制以 16 位元格式對高度與法線貼圖進行調整
* &amp;lbrack;內容&amp;rbrack; 調整濾鏡以 16 位元強制高度與法線貼圖

**已知問題：**

* 匯入大量資源會大幅拖慢《物質鍊金術師》
* 內容感知填充濾鏡在高解析度下速度較慢
* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* 在滑桿中輸入特定 evalue 時，可以忽略逗號或點
* MacOS 上的「法線高度」濾鏡可能會當機

### 1.1.1 （2019.1.1） 芝麻

*（發行日期：2019年11月26日）*

**補充：**

* &amp;lbrack;Blend&amp;rbrack; 新增不透明度混合模式
* &amp;lbrack;引擎&amp;rbrack; 新物質引擎版本

**已修正：**

* &amp;lbrack;Layers&amp;rbrack; 修正刪除仍在計算的圖層時當機
* &amp;lbrack;Layers&amp;rbrack; 修復移除底層時的當機
* &amp;lbrack;Layers&amp;rbrack; 修正材質名稱包含特殊字元時當機
* &amp;lbrack;圖層&amp;rbrack; 停止計算所有使用元件的篩選條件
* &amp;lbrack;圖層&amp;rbrack; 使用複製補丁與內容感知填充篩選器時避免當機
* &amp;lbrack;圖層&amp;rbrack; 修正在拖曳濾鏡進入濺血輸入槽時當機
* &amp;lbrack;資源&amp;rbrack; 修正在 Substance Alchemist 中連結本機資料夾或匯入資源時當機
* &amp;lbrack;Collection&amp;rbrack; 修正快速切換材質時的當機問題
* &amp;lbrack;UI&amp;rbrack; 修正視圖視窗平鋪時值為空或無效時當機，移位滑桿
* &amp;lbrack;Inspire&amp;rbrack; 修正存取 Inspire 分頁時當機
* &amp;lbrack;Inspire&amp;rbrack; 修正剛儲存圖層堆疊材質靈感時的當機
* &amp;lbrack;效能&amp;rbrack; 重物質材料與濾芯（平鋪）計算速度更快
* &amp;lbrack;說明&amp;rbrack; 修正匯出記錄檔
* &amp;lbrack;內容&amp;rbrack; 隨機器濾鏡可在所有頻道運作
* &amp;lbrack;內容&amp;rbrack; 多角度工作流程會考慮所有掃描
* &amp;lbrack;內容&amp;rbrack; AO 混合正確混合
* &amp;lbrack;內容&amp;rbrack; 曲率混合正確混合
* &amp;lbrack;內容&amp;rbrack; 色彩識別碼 混合正確混合
* &amp;lbrack;內容&amp;rbrack; 自訂遮色片混合正確混合
* &amp;lbrack;內容&amp;rbrack; 修正粗糙度調整濾鏡
* &amp;lbrack;內容&amp;rbrack; 修正基礎材質過濾器，用於自訂正常頻道上傳
* &amp;lbrack;內容&amp;rbrack; 修正壓紋濾鏡的自訂匯入模式

**已知問題：**

* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* 在滑桿中輸入特定值時，可以忽略逗號或點
* MacOS 上的「法線高度」濾鏡可能會當機

### 1.1.0（2019.1.0）芝麻

*（發行日期：2019年11月4日）*

**補充：**

* &amp;lbrack;專案&amp;rbrack; 建立專案
* &amp;lbrack;Project&amp;rbrack; 引入包含專案資料的 .alch 檔案格式
* &amp;lbrack;Project&amp;rbrack; 匯出包含集合及其材料的 .alch 專案
* &amp;lbrack;Project&amp;rbrack; 匯入 .alch 專案
* &amp;lbrack;專案&amp;rbrack; 開啟近期專案
* &amp;lbrack;歡迎畫面&amp;rbrack; 在啟動時會顯示歡迎畫面
* &amp;lbrack;歡迎畫面&amp;rbrack; 從歡迎畫面建立專案
* &amp;lbrack;歡迎畫面&amp;rbrack; 在歡迎畫面中存取您所有專案的清單
* &amp;lbrack;歡迎畫面&amp;rbrack;快速連結以存取文件、關於彈出視窗及授權管理
* &amp;lbrack;檔案選單&amp;rbrack; 檔案選單整合
* &amp;lbrack;檔案選單&amp;rbrack; 從「檔案」標籤及圖層堆疊的儲存中存取專案指令
* &amp;lbrack;檔案選單&amp;rbrack; 從編輯標籤存取復原與重做指令
* &amp;lbrack;檔案選單&amp;rbrack;先前的說明選單移至「說明」標籤下的檔案選單
* &amp;lbrack;Layers&amp;rbrack; 新的層堆疊架構
* &amp;lbrack;圖層&amp;rbrack;圖層堆疊的新介面
* &amp;lbrack;圖層&amp;rbrack; 直接在工具列上選擇混合模式
* &amp;lbrack;圖層&amp;rbrack; 分別存取混合參數與材質參數
* &amp;lbrack;Layers&amp;rbrack; 直接在圖層堆疊中 Splatter 濾鏡的專用輸入處新增材質
* &amp;lbrack;圖層&amp;rbrack; 直接在影像匯入圖層中變更掃描順序
* &amp;lbrack;視窗&amp;rbrack;控制相機視野
* &amp;lbrack;視窗&amp;rbrack;可切換正投影相機或透視相機
* &amp;lbrack;視窗&amp;rbrack;顯示每個通道的解析度與位元深度資訊
* &amp;lbrack;資源&amp;rbrack;預設情況下會開啟基礎材料
* &amp;lbrack;快取&amp;rbrack; 尋找您的縮圖快取資料夾
* &amp;lbrack;快取&amp;rbrack; 定位您的渲染快取資料夾
* &amp;lbrack;面板&amp;rbrack;材料設定面板暫時隱藏
* &amp;lbrack;工作流程&amp;rbrack;顯光/光澤功能暫時停用
* &amp;lbrack;MacOS&amp;rbrack; Catalina OS 版本公證
* &amp;lbrack;內容&amp;rbrack;Delighter 濾鏡的新版本
* &amp;lbrack;內容&amp;rbrack; 新增影像內容感知填充篩選器
* &amp;lbrack;內容&amp;rbrack; 新素材內容感知填充篩選器
* &amp;lbrack;內容&amp;rbrack; 轉換篩選器有安全轉換選項

**已修正：**

* 所有先前與 Create 相關的錯誤，隨著新 UI 與架構的釋出，今天都已失效
* 工具提示不會隱藏頂端列中的圖示（3D、2D、2D/3D）
* &amp;lbrack;內容&amp;rbrack; 濺射濾鏡接受具備完整高度地圖的 Atlas
* &amp;lbrack;內容&amp;rbrack; 轉換濾鏡適用於影像（scan1、scan2,...）

**已知問題：**

* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* 在滑桿中輸入特定值時，可以忽略逗號或點
* MacOS 上的「法線高度」濾鏡可能會當機

## Beta

### 0.8.1-beta 藜麥

*（發布日期：2019年8月19日）*

**補充：**

* 能將 Substance Source 資產從啟動器傳送到 Project Substance Alchemist

**已修正：**

* &amp;lbrack;建立&amp;rbrack; 有些篩選器在快速存取器中列出，但在篩選面板中卻沒有
* &amp;lbrack;MacOS&amp;rbrack; 修正了退出時的一些當機問題

**已知問題：**

* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* 不建議對 Delighter 階段進行快速可見性切換
* Tif 影像在「影像匯入」圖層的屬性面板中沒有顯示
* 在滑桿中輸入特定值時，可以忽略逗號或點
* 在 MacOS 上，法線高度篩選器可能會當機
* 在 MacOS 上退出時仍可能隨機當機

### 0.8.0-beta 藜麥

*（發布日期：2019年8月8日）*

**補充：**

* &amp;lbrack;資源&amp;rbrack; 將材料資料夾連接並鏡像到本機磁碟
* &amp;lbrack;資源&amp;rbrack; 瀏覽您的材料資料夾及其子資料夾
* &amp;lbrack;資源&amp;rbrack; 在獨立視窗中分離您的材料資源面板，以全螢幕查看您的資源
* &amp;lbrack;資源&amp;rbrack; 新增資源面板版面配置以支援資料夾及子資料夾導覽
* &amp;lbrack;資源&amp;rbrack; 使用麵包區瀏覽您的資料夾
* &amp;lbrack;資源&amp;rbrack; 強制同步您的本機資料夾，並透過右鍵點擊可開啟同步選項
* &amp;lbrack;資源&amp;rbrack; 使用「斷開」選項，透過右鍵點擊斷開您的本機資料夾
* &amp;lbrack;管理&amp;rbrack; 顯示 Substance 檔案的嵌入標籤
* &amp;lbrack;管理&amp;rbrack; 新增、編輯及刪除材料標籤
* &amp;lbrack;管理&amp;rbrack; 評分您的材料
* &amp;lbrack;圖層&amp;rbrack; 支援全景輸出
* &amp;lbrack;圖層&amp;rbrack;您可以刪除影像匯入圖層中的影像輸入
* &amp;lbrack;圖層&amp;rbrack;自動選取新增圖層
* &amp;lbrack;圖層&amp;rbrack;在圖層刪除後自動選取下方圖層
* &amp;lbrack;UX&amp;rbrack; 切換至其他實驗室時保持左側面板可見性
* &amp;lbrack;UX&amp;rbrack; 在匯入非空圖層堆疊中的影像時，請不要建立基底圖層或開啟材質工作流程彈出視窗
* &amp;lbrack;UI&amp;rbrack; 新文字欄位樣式
* &amp;lbrack;UI&amp;rbrack; 新增搜尋框樣式
* &amp;lbrack;UI&amp;rbrack; 新面板頁首樣式
* &amp;lbrack;UI&amp;rbrack; 新增忙碌指示器樣式
* &amp;lbrack;UI&amp;rbrack; 新增圖層堆疊背景樣式
* &amp;lbrack;UI&amp;rbrack; 使用 Adobe Clean 字型
* &amp;lbrack;UI&amp;rbrack; 移除吸管圖示佔位符的顏色輸入參數
* &amp;amprack;效能&amp;rbrack; 忙碌指標優化
* &amp;lbrack;內容&amp;rbrack; 新模式產生器篩選器
* &amp;lbrack;內容&amp;rbrack; 新增模糊濾鏡

**已修正：**

* &amp;lbrack;Inspire&amp;rbrack; 修正使用超過 10 種顏色時的當機
* &amp;lbrack;2D 檢視 &amp;rbrack; 修正 2D 視圖通道清單上的捲軸
* &amp;lbrack;檢視器&amp;rbrack; 修正匯入非 2 冪環境地圖時當機
* &amp;lbrack;內容&amp;rbrack; 修正 PNG 匯入時用於壓印與穿孔濾鏡的自訂圖案
* &amp;lbrack;Export&amp;rbrack; 修正每個通道匯出的標準與高度 16 位元
* 在匯入包含兩個同名預設的材質時，修正無限迴圈的問題
* 修正基底材質圖層中過長的檔案路徑顯示問題

**已知問題：**

* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* 不建議對 Delighter 階段進行快速可見性切換
* Tif 影像在「影像匯入」圖層的屬性面板中沒有顯示
* 在滑桿中輸入特定值時，可以忽略逗號或點
* 在 MacOS 上，法線高度篩選器可能會當機
* 在 MacOS 上退出時可能會隨機當機

### 0.7.0-beta Pepper

*（發布日期：2019年6月13日）*

**補充：**

* &amp;lbrack;篩選器&amp;rbrack; 按空白鍵即可快速存取您的篩選器
* &amp;lbrack;篩選器&amp;rbrack; 全新專用面板用於管理、瀏覽及匯入您的篩選條件
* &amp;lbrack;Metadata&amp;rbrack; 對材質按右鍵以查看其中繼資料
* &amp;lbrack;Metadata&amp;rbrack; 對素材按右鍵以查看其在磁碟上的位置
* &amp;lbrack;滑桿&amp;rbrack;按住 Ctrl 滑鼠懸停時，為滑桿動畫化
* &amp;lbrack;滑桿&amp;rbrack; 按 P 停止並重新啟動滑桿動畫
* &amp;lbrack;Export&amp;rbrack; SBSAR 匯出遵循 Substance Source 指引
* &amp;lbrack;License&amp;rbrack; 使用環境變數啟用 Substance Alchemist
* &amp;lbrack;UX&amp;rbrack; 檔案對話框會記住最後選擇的檔案路徑
* &amp;lbrack;UX&amp;rbrack; 資料夾對話方塊會記住最後選擇的資料夾路徑
* &amp;lbrack;UI&amp;rbrack; 更新資源面板 UI
* &amp;lbrack;UI&amp;rbrack; 更新搜尋列 UI
* &amp;lbrack;UI&amp;rbrack; 建立新材質圖示已更新
* &amp;lbrack;Help&amp;rbrack; URL 會更新為 substance3d.com 網域
* &amp;lbrack;網布&amp;rbrack; 現已提供布網
* &amp;lbrack;內容物&amp;rbrack; 新腐蝕過濾器
* &amp;lbrack;內容&amp;rbrack; 新氧化過濾器
* &amp;lbrack;內容&amp;rbrack; 新苔蘚濾網
* &amp;lbrack;內容物&amp;rbrack; 新除塵濾網
* &amp;lbrack;內容&amp;rbrack; 全新磚牆模式篩選器
* &amp;lbrack;內容&amp;rbrack; 全新 Stonewall 圖案濾鏡
* &amp;amprack;內容物&amp;rbrack; 全新木質飾面過濾器
* &amp;amprack;內容物&amp;rbrack; 全新金屬表面處理濾網
* &amp;lbrack;內容&amp;rbrack; 新雪濾
* &amp;lbrack;內容&amp;rbrack; 新隨機化器篩選器
* &amp;lbrack;內容&amp;rbrack; 您現在可以直接在基礎材質篩選器中匯入材質

**已修正：**

* 修正儲存圖層堆疊時的當機問題
* 可以在環境旋轉滑桿中新增大於 1 的數值
* 當混合圖層在混合圖層與材質圖層之間來回轉換時，不要遺失混合參數
* 修正在同一圖層堆疊多次產生變化時的重複問題
* 重新開啟材質時，Alchemist 會記住你滑桿的修改範圍（最小與最大）

**已知問題：**

* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* 不建議對 Delighter 階段進行快速可見性切換
* 自訂環境匯入可能會變黑
* Tif 影像在「影像匯入」圖層的屬性面板中沒有顯示
* 在滑桿中輸入特定值時，可以忽略逗號或點
* 在 MacOS 上，法線高度篩選器可能會當機

### 0.6.1-beta 橘色

*（發布日期：2019年6月13日）*

**補充：**

* &amp;lbrack;引擎&amp;rbrack; Substance Engine 更新，以相容最新 Substance Designer 版本
* &amp;lbrack;License&amp;rbrack; 更新授權資料夾以進行首次安裝
* &amp;lbrack;Layers&amp;rbrack; 隨時重新載入您的圖層堆疊以更新自訂篩選器

**已修正：**

* &amp;lbrack;資料相容性&amp;rbrack; 預防性修正，以在升級時限制資料損壞

**已知問題：**

* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* 不建議對 Delighter 階段進行快速可見性切換
* 自訂環境匯入可能會變黑
* Tif 影像在「影像匯入」圖層的屬性面板中沒有顯示
* 在滑桿中輸入特定值時，可以忽略逗號或點

### 0.6.0-beta 橘色

*（發行日期：2019年4月18日）*

**補充：**

* &amp;lbrack;Metadata&amp;rbrack; 在專用分頁中檢視並填寫材料中繼資料
* &amp;lbrack;集合&amp;rbrack; 直接從搜尋結果建立集合
* &amp;lbrack;媒體出版&amp;rbrack; 匯出收藏的板
* &amp;lbrack;UX&amp;rbrack; 按 Ctrl+Z 還原調整變更或影像匯入
* &amp;lbrack;UX&amp;rbrack; 按 Ctrl+Shift+Z 重新進行調整變更或影像匯入
* &amp;lbrack;UI&amp;rbrack; 新圖示與新風格
* &amp;lbrack;效能&amp;rbrack; 新增工作階段管理器以更好地處理分頁切換
* &amp;lbrack;效能&amp;rbrack; 影像匯入圖層開啟速度加快
* &amp;lbrack;內容物&amp;rbrack; 新金屬 通用材料
* &amp;lbrack;內容&amp;rbrack; 新鏽材質
* &amp;lbrack;內容&amp;rbrack; 新石材 通用材料
* &amp;lbrack;內容&amp;rbrack; 壓紋篩選器更新
* &amp;lbrack;內容&amp;rbrack; 刺繡篩選器更新
* &amp;lbrack;內容&amp;rbrack; 繪圖篩選器更新
* &amp;lbrack;內容&amp;rbrack; Delighter 篩選器更新

**已修正：**

* &amp;lbrack;內容&amp;rbrack; 水過濾器正在 Specular/Glossiness 工作流程中運作
* 修正啟用彈出視窗中的灰階單選按鈕
* 接受包含逗號字元的檔案
* 修正彈出視窗中小字型問題
* 修正因部分 NVIDIA 顯示卡 FXAA 參數衝突而導致的透明介面問題
* 在將值嵌入滑桿後移除欄位焦點
* 為 Delighter 分配最低 VRAM 以減少當機
* 修正調整應用程式視窗大小時的視窗凍結問題
* 修正了在評估時刪除圖層堆疊時發生的當機問題

**已知問題：**

* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* 不建議對 Delighter 階段進行快速可見性切換
* 自訂環境匯入可能會變黑
* Tif 影像在「影像匯入」圖層的屬性面板中沒有顯示
* 在滑桿中輸入特定值時，可以忽略逗號或點

### 0.5.4-beta Nacho

*（發布日期：2019年3月26日）*

**已修正：**

* &amp;lbrack;Stack&amp;rbrack; 移除濺射圖層時當機
* &amp;lbrack;資料&amp;rbrack; 應用程式當機時資產資料庫損壞
* &amp;lbrack;資料&amp;rbrack; 當資產資料庫損壞時，物質鍊金術師無法啟動
* 匯入物質材質時隨機當機

**已知問題：**

* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* Delighter 階段的快速可見度切換會影響效能
* 自訂環境匯入可能會變黑
* Tif 影像在「影像匯入」圖層的屬性面板中沒有顯示
* 在滑桿中輸入特定值時，可以忽略逗號或點
* 預設儲存的集合可以為空

### 0.5.3-beta Nacho

*（發布日期：2019年3月19日）*

**補充：**

* 在資源面板中依材料名稱搜尋
* &amp;lbrack;UI&amp;rbrack; 複製工具 新增 UI 並具備筆刷大小視覺化
* &amp;lbrack;UI&amp;rbrack; 選取並刪除隱藏階段
* &amp;lbrack;UI&amp;rbrack; 新文字欄位介面
* &amp;lbrack;說明&amp;rbrack; 存取 Substance Source、Substance Share 及 Substance Academy 網站
* &amp;lbrack;內容&amp;rbrack;新增預設材質，包含產生器與地圖集
* &amp;lbrack;內容&amp;rbrack; 點陣圖至素材更新
* &amp;lbrack;內容&amp;rbrack; Dirt 更新
* &amp;lbrack;內容&amp;rbrack; Rust 更新
* &amp;lbrack;內容&amp;rbrack; 全新壓紋濾鏡
* &amp;lbrack;內容&amp;rbrack; 全新刺繡濾鏡
* &amp;lbrack;內容&amp;rbrack; 新 Erode 濾鏡
* &amp;lbrack;內容&amp;rbrack; 新碎石發生器
* &amp;lbrack;內容&amp;rbrack; 新的繪圖濾鏡
* &amp;lbrack;內容&amp;rbrack; 全新 Parquet 圖案篩選器
* &amp;lbrack;內容&amp;rbrack; 新鋪面圖案篩選器
* &amp;lbrack;內容&amp;rbrack;新增穿孔濾鏡
* &amp;lbrack;內容&amp;rbrack; 全新濺射濾鏡
* &amp;lbrack;內容&amp;rbrack; 全新紡織品耐磨濾網
* &amp;lbrack;內容&amp;rbrack; 新增轉換篩選器

**已修正：**

* &amp;lbrack;Viewport&amp;rbrack; 帶有平鋪的球體網格 x2 在 X 上
* &amp;lbrack;Viewport&amp;rbrack; 載入自家環境時當機
* &amp;lbrack;Viewport&amp;rbrack; 環境地圖現在也使用曝光值
* &amp;lbrack;視窗&amp;rbrack;F 快速鍵不會重設相機角度
* &amp;lbrack;Export&amp;rbrack; SBS export 可搭配最新的 Substance Designer 2018.3.3 運作
* &amp;lbrack;出口&amp;rbrack; SBSAR 出口遵循與 Substance Source 材料相同的準則
* &amp;lbrack;UI&amp;rbrack; 捲軸可拖曳
* 支援在資料夾與檔案路徑上使用特殊字元
* 當你儲存素材時，縮圖會重新生成

**已知問題：**

* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* Delighter 階段的快速可見度切換會影響效能
* 自訂環境匯入可能會變黑
* Tif 影像在「影像匯入」圖層的屬性面板中沒有顯示
* 在滑桿中輸入特定值時，可以忽略逗號或點
* 預設儲存的集合可以為空

### 0.5.2-beta Nacho

*（發布日期：2019年3月7日）*

**補充：**

* 偵測與使用高規格 GPU

**已修正：**

* 旋轉參數有適當的滑桿小工具
* 修正拖放材質時藍色線條可見度
* 修正將材質下放至第一層以下時的材質混合問題
* 僅在未設定自訂影像路徑時插入影像輸入

**已知問題：**

* 檔案路徑中的特殊字元防止材質儲存
* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* Delighter 階段的快速可見度切換會影響效能
* 載入自家環境時當機

### 0.5.1-beta Nacho

*（發布日期：2019年3月4日）*

**已修正：**

* 修正當機報告、錯誤回報及授權彈出視窗

**已知問題：**

* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* Delighter 階段的快速可見度切換會影響效能
* 載入自家環境時當機

### 0.5.0-beta Nacho

*（發布日期：2019年2月28日）*

**補充：**

* &amp;lbrack;層堆疊&amp;rbrack; 層重新排序
* &amp;lbrack;圖層堆疊&amp;rbrack; 刪除隱藏圖層
* &amp;lbrack;層疊&amp;rbrack; 直接匯入您選擇的位置的材料
* &amp;lbrack;層堆疊&amp;rbrack; 材料輸入作為新的濾鏡參數類型
* &amp;lbrack;效能&amp;rbrack; Substance Engine 預算為動態，以提升效能
* &amp;lbrack;效能&amp;rbrack; 更佳的 OpenGL 效能，特別是在 MacOS 上
* &amp;lbrack;資料&amp;rbrack; 新版本釋出後更快速的資料升級
* &amp;lbrack;內容&amp;rbrack; AI Delighter 適用於 Windows 7 與 Windows 8
* &amp;lbrack;內容&amp;rbrack; AI Delighter 可搭載於 RTX GPU

**已修正：**

* 修正關閉應用程式時可能發生的當機問題
* 匯出彈出視窗在匯出大型集合時開啟速度更快

**已知問題：**

* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* Delighter 階段的快速可見度切換會影響效能
* 載入自家環境時當機

### 0.4.0-beta Muffin

*（發布日期：2019年1月17日）*

**補充：**

* &amp;lbrack;匯出&amp;rbrack; Substance archive （sbsar） 匯出您的收藏
* &amp;lbrack;匯出&amp;rbrack; Substance 檔案（sbs）匯出您的收藏
* &amp;lbrack;匯出&amp;rbrack;匯出佇列顯示於匯出面板中
* &amp;lbrack;出口&amp;rbrack; 出口前為您的收藏或材料命名
* &amp;lbrack;資料&amp;rbrack; 按 Ctrl+Shift+S 儲存為你的素材
* &amp;lbrack;Data&amp;rbrack; 按 Ctrl+S 儲存你的素材
* &amp;lbrack;資料&amp;rbrack; 集合與資料在不同版本間相容
* &amp;lbrack;資料&amp;rbrack; 更新您的材質層堆疊並使用最新的濾鏡
* &amp;lbrack;資料&amp;rbrack;匯入自訂篩選器的熱重新載入
* &amp;lbrack;UI&amp;rbrack; 在視窗運算時的視覺回饋
* &amp;lbrack;UI&amp;rbrack; 新增按鈕樣式
* &amp;lbrack;UI&amp;rbrack; 儲存彈出視窗會顯示目前活動集合的名稱
* &amp;lbrack;UI&amp;rbrack; 修改影像匯入圖層的來源映像
* &amp;lbrack;內容&amp;rbrack;現已支援自訂使用方式
* &amp;lbrack;內容&amp;rbrack;在影像輸入參數中支援更多影像格式
* &amp;lbrack;內容&amp;rbrack;新增名為「Make It Tile Advanced」的平鋪篩選器
* &amp;lbrack;內容&amp;rbrack; 水過濾器更新

**已修正：**

* 「點陣圖到材質」負責處理鏡面/光澤度工作流程

**已知問題：**

* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* Delighter 不支援 RTX GPU 顯示卡
* Delighter 階段的快速可見度切換會影響效能

### 0.3.1-beta 千層麵

*（發布日期：2018年12月17日）*

**已修正：**

* 產生包含 10 種顏色擷取當機的色彩變化
* 用剛儲存的圖層產生顏色變化時，堆疊會當機
* Substance Alchemist 版本更新彈出視窗上的連結錯誤

**已知問題：**

* 「點陣圖到材質」無法處理鏡面/粗糙度工作流程
* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* Delighter 階段的快速可見度切換會影響效能

### 0.3.0-beta 千層麵

*（發布日期：2018年12月12日）*

**補充：**

* &amp;lbrack;Export&amp;rbrack; 新匯出彈出視窗
* &amp;lbrack;匯出&amp;rbrack; 匯出整個集合
* &amp;lbrack;匯出&amp;rbrack;以您選擇的格式匯出點陣圖
* &amp;lbrack;匯出&amp;rbrack; 以您選擇的解析度匯出點陣圖
* &amp;lbrack;匯出&amp;rbrack; 僅匯出您選擇的頻道
* &amp;lbrack;Export&amp;rbrack; 預覽匯出的估計大小
* &amp;lbrack;匯出&amp;rbrack; 在匯出前預覽磁碟上的可用大小
* &amp;lbrack;UX&amp;rbrack; 透過滑鼠右鍵存取的集合操作
* &amp;lbrack;UX&amp;rbrack; 允許在 Inspire 中取消設定影像或資產
* 〈UX〉並以極致方式推出
* &amp;lbrack;資產&amp;rbrack; 全新儲存素材的方法，以讓它們在下一版本中保持永久性
* &amp;lbrack;說明&amp;rbrack; 透過說明選單存取線上文件
* &amp;lbrack;性能&amp;rbrack; 使用 Substance Alchemist 製作的複雜材料，顏色變化更快速
* &amp;lbrack;效能&amp;rbrack; 切換實驗室時減少記憶體洩漏
* &amp;lbrack;Content&amp;rbrack; 比例檢查器，用以診斷材料的物理尺寸
* &amp;lbrack;內容&amp;rbrack; 更新義大利威尼斯馬賽克瓷磚材質
* &amp;lbrack;內容&amp;rbrack; 更新苔蘚濺射

**已修正：**

* 儲存材料時不再使用預設名稱
* 儲存材質並重新開啟 Substance Alchemist 後，濾鏡參數會遺失
* &amp;lbrack;內容&amp;rbrack; 從下方與頂部修正邏輯，用於 AO 與曲率混合

**已知問題：**

* 使用先前版本建立的材質將無法在新版本中使用。
* 「點陣圖到材質」無法處理鏡面/粗糙度工作流程
* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* Delighter 階段的快速可見度切換會影響效能

### 0.2.0-beta Kiwi

*（發行日期：2018年11月9日）*

**補充：**

* 檢視器設定會從一個工作階段儲存到另一個工作階段
* 材料設定會從一個工作階段儲存到另一個工作階段
* 屬性面板快速載入
* &amp;lbrack;記錄&amp;rbrack; 透過說明選單匯出日誌檔
* &amp;lbrack;UI&amp;rbrack;新增滑桿樣式
* &amp;lbrack;UI&amp;rbrack;預設與 Tweak 面板已合併
* &amp;lbrack;UI&amp;rbrack;全新縮圖樣式
* 位移、平鋪與陰影設定可直接在視窗中存取
* &amp;lbrack;內容&amp;rbrack; 新增預設材質
* &amp;lbrack;內容&amp;rbrack; 苔蘚濺灑更新
* &amp;lbrack;框架&amp;rbrack; 更新 Substance Engine Framework

**已修正：**

* 透過切換實驗室刪除圖層堆疊的問題已修正
* 視窗中顯示的載入時間值正確
* 材料工作流程預設通道已正確初始化
* 停用自訂網格匯入
* 點陣圖匯出
* &amp;lbrack;MacOS&amp;rbrack; 關閉物質鍊金術師可能需要「強制退出」

**已知問題：**

* 使用先前版本建立的材質將無法在新版本中使用。
* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* Delighter 階段的快速可見度切換會影響效能

### 0.1.1-beta Jam

*（發行日期：2018年10月24日）*

**補充：**

* BaseColor Delighter 現已推出
* 透過說明選單存取《物質鍊金術士》相關資訊
* 當《物質鍊金術師》新版本推出時，立即收到通知
* 主控台在 Windows 上已不再可見
* 全新縮圖樣式
* &amp;lbrack;MacOS&amp;rbrack; Substance Alchemist 可設定為全螢幕
* &amp;lbrack;Filter&amp;rbrack; 匯入自訂遮色片以管理兩個材質之間的混合
* &amp;lbrack;過濾器&amp;rbrack; 控制苔蘚比例
* &amp;lbrack;Filter&amp;rbrack; 複製補丁更新

**已修正：**

* 在參數清單的影像輸入中新增影像，更新輸出
* 匯入自訂濾鏡不會新增黑色環境遮蔽和黑色不透明度

**已知問題：**

* 使用先前版本建立的材質將無法在新版本中使用。
* &amp;lbrack;MacOS&amp;rbrack; 關閉物質鍊金術師可能需要「強制退出」
* 不建議在同一材質中使用多種 delighters
* Delighter 在較舊的 NVIDIA 驅動程式（低於 400.x）時會當機
* Delighter 階段的快速可見度切換會影響效能
* 材料匯出可能會當機

### 0.1.0-beta 冰淇淋

*（發行日期：2018年10月17日）*

**補充：**

* 材質混合，包含 4 種混合類型（高度混合、樣本混合、曲率混合、AO 混合）
* 引入快取機制以優化層疊重新計算
* 如果 Inspire 中呈現於視戶中的材質，則自動選取該材質
* 標準格式集中於材質設定面板
* 裁切與平鋪小工具控制項（-90xB0，+90xB0，請,...方形） 清潔
* 新增雪過濾器

**已修正：**

* 面板 UI 清理
* 調整視窗大小及面板時視窗閃爍
* 儲存時圖層堆疊未重新計算
* 介面中的資產命名會使用標籤而非圖形名稱

**已知問題：**

* 透過快速切換圖層可見性來拉伸 liure（拉伸 liure）
* 對焦重置相機角度