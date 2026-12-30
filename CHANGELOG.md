# 更新日誌 Changelog

完整四語版本請見官方網站 [更新日誌](https://notes.nannancat.tw/changelog)。
Full changelog in four languages: [notes.nannancat.tw/changelog](https://notes.nannancat.tw/changelog).

## 27.1.0

版本號改為「年.月.流水號」風格的新編號，最低系統需求提高為 iOS / iPadOS 26.7.5。
New version numbering, and the minimum system requirement is now iOS / iPadOS 26.7.5.

### 新功能 / New features
- 新增「支持楠楠筆記」：可選的單次贊助，不會解鎖任何功能。
  - New "Support NanNan Notes": an optional one-time tip. It unlocks nothing.
- 無限大白板：白板可選「無限畫布」，縮放到 500%，也能隨時轉回固定大小。
  - Infinite whiteboard: choose an infinite canvas for whiteboards, zoom to 500%, and convert back to a fixed size any time.
- 190 多款外觀主題（手繪風景與貓咪）、250 多款 App 圖示（含淺色、深色與染色版，可跟隨主題），新增台大、日本、韓國、美國地標主題。
  - 190+ themes (hand-illustrated scenes and cats) and 250+ app icons with light, dark and tinted looks that can follow your theme, plus new National Taiwan University, Japan, Korea and USA landmark themes.
- 1 萬張手繪貼紙、近 5,000 款紙張範本（含 300 款插畫範本），並有「範本庫」。
  - 10,000 hand-drawn stickers and nearly 5,000 paper templates (300 of them illustrated), plus a Template Library.
- 首頁改版：今日課表、今日行程、本月行事曆小卡，番茄鐘搬到首頁；側邊欄可自訂；新增「行事曆」頁面，可新增、修改行程。
  - A redesigned Home: Today's classes, Today's events and a Month calendar card, with the Pomodoro timer on Home; a customisable sidebar; and a Calendar page where you can add and edit events.
- 「我的課表」：支援臺大、北醫等多所學校的節次與常用教室，可跨校選課、設定寒暑假；國立臺灣大學（NTU）同學可連結 NTU Bike Notify 同步課表。
  - My Timetable: period schedules and common rooms for NTU, Taipei Medical University and more schools, cross-school courses and holiday breaks; National Taiwan University students can link the timetable with NTU Bike Notify.
- 鎖定畫面與主畫面小工具重做：本月日曆、今天有課、快速新增筆記。
  - Rebuilt Lock Screen and Home Screen widgets: Month calendar, Today's classes and Quick new notebook.
- 可移動的工具列：iPad 上可停靠在上、下、左、右；每支筆各自記住顏色與粗細，長按自動變直線或形狀。
  - A movable toolbar: dock it to any edge on iPad; each pen remembers its colour and width, and holding a stroke snaps it to a line or shape.
- 形狀工具與紙帶式計算機（可手寫算式）。
  - A shape tool and a paper-tape calculator that takes handwritten sums.
- 深色頁面：頁面變黑底、黑字顯示成白色，不改動你寫的內容。
  - Dark pages: pages turn black and black ink shows as white; what you wrote is never changed.
- 跨頁拖移：文字框、圖片、貼紙、便利貼、膠帶可直接拖到別頁；分頁群組與版本記錄。
  - Drag across pages: text boxes, images, stickers, sticky notes and tape can be dragged onto another page; tab groups and version history.
- 圖片可從「檔案」或網址插入，圖片集支援 GIF 動畫；筆記可匯出成 PDF、JPEG、PNG，也能一次匯出全部成 ZIP。
  - Insert images from Files or a web address; albums play GIF animations; export notes as PDF, JPEG or PNG, or everything as one ZIP.
- PowerPoint 匯入重寫，簡報可直接標註；Word、Excel 也能匯入。
  - PowerPoint import rebuilt so slides can be annotated directly; Word and Excel files import too.
- 備份：iCloud、Google 雲端硬碟、WebDAV 可任意組合；筆記本可單獨上鎖。
  - Back up to iCloud, Google Drive and WebDAV in any combination; lock a single notebook.
- 在地化：日本和曆與直式文字、各地區節日；介面支援 24 種語言。
  - Localisation: Japanese era years and vertical text, regional holidays; the interface is available in 24 languages.
- 裝置端小模型（選用）：下載後沒有網路也能在裝置上問答。
  - An on-device small model (optional): once downloaded it answers with no connection.
- 支援 iOS 27.3 的新版 Siri：可用語音新增、搜尋、開啟筆記並追加內容；上鎖與垃圾桶的筆記不會提供，讀取內容需解鎖裝置，可在「設定 → 一般 → Siri」關閉。
  - Support for the new Siri in iOS 27.3: create, search and open notes, and append text, by voice. Locked notes and the Trash are never offered, the device must be unlocked, and you can turn it off in Settings → General → Siri.
- 資料夾外觀更像真的資料夾，「最愛」可收藏資料夾與頁面；設定頁改為左右兩欄；暱稱與在其他裝置寫下的筆跡透過 iCloud 同步並即時顯示。
  - Folders look like real folders and Favourites can hold folders and pages; Settings is now two columns; your nickname and ink written on another device sync through iCloud and appear right away.
- 支援 iPhone Duo 版面，iPhone 版面全面重新調整。
  - Layouts for iPhone Duo, and the iPhone layout has been reworked throughout.

### 已修復的問題 / Fixed issues
- 修正放大到很高倍率時，筆跡與紙張線條變模糊的問題，現在任何倍率都清晰。
  - Fixed ink and paper lines turning blurry at high zoom. They now stay sharp at any magnification.
- 修正錄音回放時，頁面上原有的筆跡會先消失、等到第一筆才一起出現的問題。
  - Fixed recording playback hiding the ink already on the page until the first new stroke appeared.
- 修正以 WebDAV 或雲端硬碟同步時，已刪除的筆記本又被另一台裝置傳回來，以及丟進垃圾桶的筆記本被較舊的雲端副本還原的問題。
  - Fixed a notebook deleted on one device being sent back by another when syncing through WebDAV or a cloud drive, and a notebook put in the Trash being restored by an older cloud copy.
- 修正匯入大型 PDF 時記憶體用量過高、橫式或尺寸不一的頁面比例不對，以及從分享選單匯入時檔名遺失的問題；清空垃圾桶與關閉超大筆記本也不再卡頓。
  - Fixed large PDFs using too much memory on import, landscape and odd-sized pages coming in with the wrong proportions, and the file name being lost when importing from the share sheet. Emptying the Trash and closing very large notebooks no longer stall.
- 修正簡報與各種工具下，頁面偶爾卡住、滑不動或縮放卡頓的問題。
  - Fixed pages occasionally freezing, refusing to scroll or zooming sluggishly in presentations and with various tools.
- 修正在設定裡切換淺色／深色後，已經打開的視窗仍停在舊顏色的問題。
  - Fixed windows that were already open staying in the old colours after switching between light and dark in Settings.
- 修正用 Apple Pencil 連續快速寫兩筆被當成雙擊而突然縮放，以及雙指縮放後留在螢幕上的手指讓頁面滑走的問題。
  - Fixed two quick Apple Pencil strokes being read as a double tap and suddenly zooming, and a finger left on the screen after a pinch making the page slide away.
- 修正從螢幕邊緣滑動想翻頁時，卻變成返回上一層或打開側邊欄的問題。
  - Fixed swiping from the screen edge to turn a page going back a level or opening the sidebar instead.
- 修正手掌停放在螢幕上時，工具列吃掉點擊的問題。
  - Fixed the toolbar swallowing taps while a palm rests on the screen.
- 修正「關於」頁一個失效的 GitHub 連結。
  - Fixed a dead GitHub link on the About page.

### 調整 / Changed
- OneDrive 同步暫時移除，已選擇的使用者會改回「不同步」。
  - OneDrive sync is paused for now; anyone who had picked it is switched back to "No sync".

## 1.3 — 2026-12-08

### 重要預告 / Heads-up
- 【重要預告】1.3 是最後一個支援 iOS / iPadOS 18 的版本。下一個版本起，最低系統需求將提高；仍在 iOS 18 的裝置可繼續使用 1.3，不會受影響。
  - Version 1.3 is the last release that supports iOS / iPadOS 18. The minimum system requirement will be raised from the next version; devices still on iOS 18 can keep using 1.3 and are not affected.

### 修正 / Fixes
- 修正筆記本改名後，「檔案」App 裡仍殘留舊檔名 PDF 的問題。
  - Fixed stale PDFs with the old name remaining in the Files app after renaming a notebook.
- 修正透過雲端硬碟／檔案同步時，巢狀資料夾被攤平到最上層的問題。
  - Fixed nested folders being flattened to the top level when syncing through a cloud drive / file sync.
- 修正「檢視」模式下用 Apple Pencil 仍會觸發套索選取的問題。
  - Fixed Apple Pencil still triggering lasso selection in View mode.
- 其他穩定性改善。
  - Other stability improvements.

## 1.2 — 2026-09-19

### 新功能 / What's new
- 任何動作都能復原／重做：套索移動、文字框、貼紙、便利貼、膠帶、照片、新增／刪除／複製頁面……不再只限於手寫筆跡。
  - Undo and redo now cover every action: lasso moves, text boxes, stickers, sticky notes, tape, photos, adding/deleting/duplicating pages — not just handwriting.
- 滑動換頁全新手感：拖曳時看得到下一頁、快甩即翻頁、灰色邊緣也能滑；底部頁碼列改為左下角小標籤，書寫空間更大。
  - Page turning feels new: see the next page as you drag, flick to turn, swipe from the grey margin too; the bottom page bar is now a small corner label, giving you more room to write.
- 「新增頁面」選單：可插入在目前頁之前／之後／最後一頁，每一頁可選不同紙張範本，也能從影像、掃描文件、拍照或匯入 PDF／圖片新增頁面。
  - New "Add Page" menu: insert before/after the current page or at the end, pick a different paper template per page, or add pages from an image, a document scan, the camera, or an imported PDF/image.
- 新增「鉛筆」筆型。
  - New Pencil pen style.
- iPad 導覽列與工具列合併為更精簡的兩列，分頁列獨立顯示。
  - On iPad, the navigation bar and tool row are merged into two compact rows, with the tabs on their own row.

### 修正 / Fixes
- 修正用細筆寫字、放開後筆跡變粗的問題。
  - Fixed thin handwriting turning thicker the moment you lift the pen.
- 修正 iPad 上復原／重做按鈕一直是灰色的問題。
  - Fixed the Undo/Redo buttons staying greyed out on iPad.
- 修正拖曳照片角落調整大小或旋轉時照片亂跳的問題。
  - Fixed photos jumping around while resizing from a corner or rotating.
- 修正 iPhone 上新增頁面、匯出、錄音、AI 助手按鈕被系統收進選單後消失的問題。
  - Fixed the Add Page, Export, Recording and AI buttons disappearing into an overflow menu on iPhone.
- 修正從頁面清單刪除前面的頁面時畫面跳到其他頁的問題。
  - Fixed the editor jumping to a different page after deleting an earlier page from the page list.
- 修正深色模式下匯出 PDF 與縮圖裡螢光筆顏色反白的問題。
  - Fixed highlighter colours appearing inverted in exported PDFs and thumbnails in Dark Mode.
- 其他多項穩定性、記憶體與效能改善。
  - Many other stability, memory and performance improvements.

## 1.1 — 2026-09-17

- 手寫筆跡在放大畫面時更清晰銳利。 / Handwriting stays crisp when zoomed in.
- 修正 iPadOS 18 上匯入 PDF／PowerPoint／Excel／Word 時檔案選擇視窗有時不會出現、PDF 匯入有時失敗。 / Fixed the file picker sometimes not appearing and PDF import sometimes failing on iPadOS 18.
- 修正筆跡畫在畫面頂端會透到工具列底下、切換聚焦模式時短暫跑版。 / Fixed ink showing through the toolbar and a glitch when toggling Focus Mode.
- 縮放最大倍率 6x → 10x。 / Maximum pinch-zoom raised from 6x to 10x.

## 1.0 — 2026-09-07

- 楠楠筆記正式上線。 / First release.
