# Project 99 Stars

> 你堅持了這麼多年，值得有人回應。

有些工具只有幾十顆星，卻年年有人修正錯誤、更新文件、回答使用者的問題。Project 99 Stars 想為這些維護者分擔一點工作。我們優先尋找在 GitHub 上**未滿 100 顆星、持續維護多年的開源專案**，從一個還沒解決的 issue 開始，試著交出一份容易重現、容易審查的修正。

[投稿進度](#投稿進度) · [已合併的改動](#已合併的改動) · [本輪投稿](#本輪投稿) · [前輪投稿](#前輪投稿)

## 投稿進度

**本輪已送出 71 / 100 份 PR**，其中 3 份已合併。兩輪合計向 **61 個專案**送出 149 份 PR。

| 範圍 | 專案數 | 已投稿 | 已合併 | 開放中 | 關閉未合併 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 本輪 | 40 | 71 | 3 | 67 | 1 |
| 前輪 | 22 | 78 | 11 | 67 | 0 |
| **兩輪合計** | **61** | **149** | **14** | **134** | **1** |

截至 **2026-12-29 22:50（台灣時間）**。本輪從 2026-12-28 13:49 重新起算，前輪另列。每個上游 PR 網址只計一次，關閉的 PR 仍列入投稿數。兩輪都投稿過的專案在合計欄只算一次。這份紀錄不會自動更新，最新狀態請點進各 PR 查看。

## 已合併的改動

例如，過去 `sqltree` 會在讀到 `_events` 的第一個底線時報錯，也無法解析 Redshift 的 `ILIKE`。兩份修正合併後，這兩種常見寫法都能直接解析。

| 合併日期（台灣） | 上游 PR | 使用者得到的改善 |
| --- | --- | --- |
| 2026-12-29 | [gwmod/nlmod #632](https://github.com/gwmod/nlmod/pull/632) | 輸出時間與模型一致時保留時間座標屬性 |
| 2026-12-29 | [gwmod/nlmod #631](https://github.com/gwmod/nlmod/pull/631) | 允許 gdf_to_grid 將格位輸出為整數欄位 |
| 2026-12-29 | [gwmod/nlmod #630](https://github.com/gwmod/nlmod/pull/630) | 以布林遮罩重新取樣時保留模型層索引 |
| 2026-12-29 | [gwmod/nlmod #629](https://github.com/gwmod/nlmod/pull/629) | 篩選後沒有資料時略過 CNC 與 WEL 套件 |
| 2026-12-29 | [gwmod/nlmod #628](https://github.com/gwmod/nlmod/pull/628) | 說明大型模型如何停用季節性流量觀測 |
| 2026-12-29 | [gwmod/nlmod #627](https://github.com/gwmod/nlmod/pull/627) | 加權平均前先對齊推算出的來源層頂面 |
| 2026-12-29 | [snorwin/jsonpatch #154](https://github.com/snorwin/jsonpatch/pull/154) | 比較不同型別的值時，可以選擇直接替換，例如把陣列改為物件 |
| 2026-12-29 | [haxqer/vast #17](https://github.com/haxqer/vast/pull/17) | 解碼時提早辨識 VMAP 和 HTML 回應，避免誤當成 VAST。維護者[確認既有範例輸出不變](https://github.com/haxqer/vast/pull/17#issuecomment-8180250684) |
| 2026-12-29 | [snorwin/jsonpatch #155](https://github.com/snorwin/jsonpatch/pull/155) | 讓維護者能以 Ginkgo v2 和 gmeasure 執行模糊比對的效能測試 |
| 2026-12-29 | [JelleZijlstra/sqltree #99](https://github.com/JelleZijlstra/sqltree/pull/99) | 讓 Redshift 查詢能解析不分大小寫的 `ILIKE` 和 `NOT ILIKE` |
| 2026-12-29 | [JelleZijlstra/sqltree #100](https://github.com/JelleZijlstra/sqltree/pull/100) | 允許直接讀取以底線開頭的資料表名稱，例如 `_events` |
| 2026-12-28 | [osgeonepal/osmsg #61](https://github.com/osgeonepal/osmsg/pull/61) | 在使用者統計中顯示最近一筆符合條件的 OpenStreetMap 變更集時間 |
| 2026-12-27 | [novoid/orgformat #6](https://github.com/novoid/orgformat/pull/6) | 讓 Org 時間戳記接受不同語系的星期縮寫 |
| 2026-12-27 | [bubblesub/ass_tag_parser #20](https://github.com/bubblesub/ass_tag_parser/pull/20) | 在寬鬆模式下把無法辨識的 ASS 字幕標籤保留為註解 |

## 如何參與

- **先讀討論。** 查看專案的貢獻指南和相關 PR，確認維護者希望解決的問題，也避免重複別人正在做的工作。
- **讓修正容易驗證。** 附上最小重現範例、修改前後的差異和測試結果。遇到無法測試的平台或環境，寫清楚限制。
- **尊重維護者的選擇。** 收到意見就回到原 PR 討論。維護者決定不採用時，尊重決定，不重複投稿。

本頁記錄 [z22115554](https://github.com/z22115554) 參與這項活動的公開投稿。活動使用 OpenAI Codex 協助分析問題、撰寫修改、測試及整理投稿紀錄。每個專案都有自己的貢獻規範，參與前請先確認是否接受 AI 協作。

## 本輪投稿

依投稿時間排列。星數取自選案時的紀錄，之後可能變動。

| 序號 | 上游 PR | 選案時 ★ | 改動 | 狀態 |
| ---: | --- | ---: | --- | --- |
| 1 | [jonathaneunice/ansiwrap #27](https://github.com/jonathaneunice/ansiwrap/pull/27) | 22 | 依顯示文字寬度換行，避免切斷終端機超連結 | 開放中 |
| 2 | [mivek/python-metar-taf-parser #189](https://github.com/mivek/python-metar-taf-parser/pull/189) | 68 | 航空氣象報文缺少露點時仍保留氣溫 | 開放中 |
| 3 | [nginxinc/nginx-go-crossplane #180](https://github.com/nginxinc/nginx-go-crossplane/pull/180) | 99 | 允許 volatile 和 hostnames 作為一般對照鍵名 | 開放中 |
| 4 | [sivukhin/godjot #41](https://github.com/sivukhin/godjot/pull/41) | 57 | 正確區分清單或標題後方的水平分隔線 | 開放中 |
| 5 | [codecobblers/dirtyjson #13](https://github.com/codecobblers/dirtyjson/pull/13) | 49 | 回傳解析結束位置，方便接續讀取下一段 JSON | 開放中 |
| 6 | [albertyw/csv-ical #33](https://github.com/albertyw/csv-ical/pull/33) | 63 | 允許 CSV 匯出時選擇加入 UTF-8 BOM，匯入時也能辨識 | 關閉未合併 |
| 7 | [anttiviljami/mock-json-schema #29](https://github.com/anttiviljami/mock-json-schema/pull/29) | 26 | 產生模擬資料時保留同層限制及數值零邊界 | 開放中 |
| 8 | [priv-kweihmann/systemdlint #86](https://github.com/priv-kweihmann/systemdlint/pull/86) | 54 | 檢查 SuccessExitStatus 清單中的狀態碼和訊號 | 開放中 |
| 9 | [DanielNoord/pydocstringformatter #619](https://github.com/DanielNoord/pydocstringformatter/pull/619) | 91 | 搜尋並格式化 Python 的 .pyi 型別檔 | 開放中 |
| 10 | [shubham16g/multi_image_picker_view #58](https://github.com/shubham16g/multi_image_picker_view/pull/58) | 28 | 修正選圖範例，傳入剩餘可選數量 | 開放中 |
| 11 | [RegioHelden/django-kafka #433](https://github.com/RegioHelden/django-kafka/pull/433) | 20 | 將結構登錄檔範例連到現行 AvroTopic 類別 | 開放中 |
| 12 | [sivukhin/godjot #42](https://github.com/sivukhin/godjot/pull/42) | 57 | 依內容辨認獨立的表格標題範例 | 開放中 |
| 13 | [DanielNoord/pydocstringformatter #620](https://github.com/DanielNoord/pydocstringformatter/pull/620) | 91 | 支援 D213 規則，讓多行文件字串的摘要從第二行開始 | 開放中 |
| 14 | [anttiviljami/mock-json-schema #30](https://github.com/anttiviljami/mock-json-schema/pull/30) | 26 | 解析本地 JSON 參照並為遞迴資料設定終止條件 | 開放中 |
| 15 | [nginxinc/nginx-go-crossplane #181](https://github.com/nginxinc/nginx-go-crossplane/pull/181) | 99 | 區塊參數數量錯誤時仍能繼續解析子項目 | 開放中 |
| 16 | [RegioHelden/django-kafka #434](https://github.com/RegioHelden/django-kafka/pull/434) | 20 | 允許設定消費者的預設重試策略，個別主題可覆寫 | 開放中 |
| 17 | [priv-kweihmann/systemdlint #87](https://github.com/priv-kweihmann/systemdlint/pull/87) | 54 | 從工作目錄解析相對根路徑，避免誤報找不到執行檔 | 開放中 |
| 18 | [sivukhin/godjot #43](https://github.com/sivukhin/godjot/pull/43) | 57 | 避免把後續段落或另一張表格併入前一張表格 | 開放中 |
| 19 | [schigh/health #37](https://github.com/schigh/health/pull/37) | 12 | 用 Go 的 log/slog 記錄各項健康檢查的最新狀態 | 開放中 |
| 20 | [novoid/appendfilename #32](https://github.com/novoid/appendfilename/pull/32) | 66 | 重新命名檔案時逐層更新同名的符號連結 | 開放中 |
| 21 | [symfony-cli/console #41](https://github.com/symfony-cli/console/pull/41) | 35 | 打錯命令列旗標時建議相近的可見選項 | 開放中 |
| 22 | [joajfreitas/fcp-core #290](https://github.com/joajfreitas/fcp-core/pull/290) | 6 | 拒絕結構欄位標籤中 @ 與編號之間的空白 | 開放中 |
| 23 | [JelleZijlstra/sqltree #99](https://github.com/JelleZijlstra/sqltree/pull/99) | 64 | 讓 Redshift 查詢能解析不分大小寫的 `ILIKE` 和 `NOT ILIKE` | **已合併** |
| 24 | [JelleZijlstra/sqltree #100](https://github.com/JelleZijlstra/sqltree/pull/100) | 64 | 允許直接讀取以底線開頭的資料表名稱，例如 `_events` | **已合併** |
| 25 | [choria-io/fisk #91](https://github.com/choria-io/fisk/pull/91) | 24 | 避免把 --b=false 中的 false 當成檔名 | 開放中 |
| 26 | [rafaelcaricio/gradient-parser #58](https://github.com/rafaelcaricio/gradient-parser/pull/58) | 70 | 支援 CSS 漸層的色彩插值方式與色相方向 | 開放中 |
| 27 | [aredwood/zonefile-parser #66](https://github.com/aredwood/zonefile-parser/pull/66) | 14 | 修正跨行 SOA 紀錄把序號和更新間隔讀成同一個數字 | 開放中 |
| 28 | [JannisX11/MolangJS #13](https://github.com/JannisX11/MolangJS/pull/13) | 28 | 修正 `copy_sign` 遇到正負零及 `inverse_lerp` 上下限相同時的運算結果 | 開放中 |
| 29 | [moneals/addresser #53](https://github.com/moneals/addresser/pull/53) | 41 | 避免未標示街道類型的地址在遇到重音字母或連字號時被截斷 | 開放中 |
| 30 | [teekennedy/goldmark-markdown #38](https://github.com/teekennedy/goldmark-markdown/pull/38) | 22 | 允許選用底線標示 Markdown 強調文字，保留單字內必要的星號 | 開放中 |
| 31 | [gb-libs/pydantic-geojson #166](https://github.com/gb-libs/pydantic-geojson/pull/166) | 39 | 輸出 GeoJSON 二維座標時省略不存在的高度，並保留數值為零的高度 | 開放中 |
| 32 | [at-wat/ebml-go #242](https://github.com/at-wat/ebml-go/pull/242) | 95 | 修正寫入回呼回報的巢狀 EBML 元素位置 | 開放中 |
| 33 | [python-tap/pytest-tap #147](https://github.com/python-tap/pytest-tap/pull/147) | 46 | 在 TAP 串流中保留 pytest 收集測試失敗時的錯誤訊息 | 開放中 |
| 34 | [closeio/quotequail #103](https://github.com/closeio/quotequail/pull/103) | 71 | 保留轉寄郵件本文開頭含冒號的欄位，例如 `Timezone: UTC` | 開放中 |
| 35 | [haxqer/vast #17](https://github.com/haxqer/vast/pull/17) | 57 | 解碼時檢查 XML 根元素，避免把 VMAP 文件誤讀為 VAST | **已合併** |
| 36 | [Colin-b/keepachangelog #66](https://github.com/Colin-b/keepachangelog/pull/66) | 52 | 保留版本標題與連結標籤的大小寫，避免更動預發行版和建置識別碼 | 開放中 |
| 37 | [pamoller/xmlformatter #23](https://github.com/pamoller/xmlformatter/pull/23) | 37 | 從標準輸入讀取原始位元組，避免 XML 中的西里爾字母和變音字母出現亂碼 | 開放中 |
| 38 | [JelleZijlstra/sqltree #101](https://github.com/JelleZijlstra/sqltree/pull/101) | 64 | 支援省略 `AS` 的欄位別名，例如 `SELECT COUNT(*) c FROM t`，並保留 `LIMIT` 子句 | 開放中 |
| 39 | [joajfreitas/fcp-core #291](https://github.com/joajfreitas/fcp-core/pull/291) | 6 | 補上內建型別、陣列和選用欄位的說明，附可解析的完整結構範例 | 開放中 |
| 40 | [at-wat/ebml-go #243](https://github.com/at-wat/ebml-go/pull/243) | 95 | 支援用 `overwrite` 標籤保留最後一組子元素清單，預設仍累加 | 開放中 |
| 41 | [choria-io/fisk #92](https://github.com/choria-io/fisk/pull/92) | 24 | 重複註冊子命令時，顯示完整命令路徑，避免輸出使用說明時崩潰 | 開放中 |
| 42 | [symfony-cli/console #42](https://github.com/symfony-cli/console/pull/42) | 35 | 修正 Bash 按 Tab 補全 `auth:check` 時重複插入 `auth:` 的問題 | 開放中 |
| 43 | [Colin-b/keepachangelog #67](https://github.com/Colin-b/keepachangelog/pull/67) | 52 | 示範用 `from_dict` 把新版本放在待發布項目下方，保留舊版本順序 | 開放中 |
| 44 | [teekennedy/goldmark-markdown #39](https://github.com/teekennedy/goldmark-markdown/pull/39) | 22 | 將表格輸出為 Markdown，保留欄位對齊與行內程式碼中的直線符號 | 開放中 |
| 45 | [moneals/addresser #54](https://github.com/moneals/addresser/pull/54) | 41 | 有加拿大省區及郵遞區號時，將地址末尾的 `CA` 識別為加拿大，避免誤判為加州 | 開放中 |
| 46 | [closeio/quotequail #104](https://github.com/closeio/quotequail/pull/104) | 71 | 辨識捷克文轉寄郵件的分隔線、寄件者、收件者及主旨 | 開放中 |
| 47 | [aredwood/zonefile-parser #67](https://github.com/aredwood/zonefile-parser/pull/67) | 14 | 保留 DS、NSEC、DNSKEY 和 RRSIG 記錄的所有文字欄位，支援跨行與省略名稱的寫法 | 開放中 |
| 48 | [JelleZijlstra/sqltree #102](https://github.com/JelleZijlstra/sqltree/pull/102) | 64 | 依 SQL 方言判斷雙直線是字串串接還是邏輯運算，修正比較式的解析順序與換行 | 開放中 |
| 49 | [priv-kweihmann/systemdlint #88](https://github.com/priv-kweihmann/systemdlint/pull/88) | 54 | 修正 UMask 權限判斷，避免將嚴格的遮罩誤報為任何人都能寫入 | 開放中 |
| 50 | [DanielNoord/pydocstringformatter #621](https://github.com/DanielNoord/pydocstringformatter/pull/621) | 91 | 保留以 Python 互動範例開頭的說明文字，避免加句點或換行破壞程式碼 | 開放中 |
| 51 | [at-wat/ebml-go #244](https://github.com/at-wat/ebml-go/pull/244) | 95 | 讓解碼器在已知長度的 Segment 內讀取未標明長度的 Cluster | 開放中 |
| 52 | [closeio/quotequail #105](https://github.com/closeio/quotequail/pull/105) | 71 | 辨識德文 Outlook 的代寄格式，從轉寄信中取出被代理人的寄件地址 | 開放中 |
| 53 | [symfony-cli/console #43](https://github.com/symfony-cli/console/pull/43) | 35 | 新增可執行的 Go 入門範例，用 café 示範如何分別計算 Unicode 碼位與位元組 | 開放中 |
| 54 | [moneals/addresser #55](https://github.com/moneals/addresser/pull/55) | 41 | 保留魁北克街名前的 Avenue 或 Boul，避免將部分街名誤當成第二行地址 | 開放中 |
| 55 | [joajfreitas/fcp-core #292](https://github.com/joajfreitas/fcp-core/pull/292) | 6 | 將重複定義的錯誤標在再次宣告的那一行，並區分列舉名稱與數值重複 | 開放中 |
| 56 | [Colin-b/keepachangelog #68](https://github.com/Colin-b/keepachangelog/pull/68) | 52 | 讓使用者自訂哪些變更分類要升主版、次版或修補版，並在設定衝突時保留原檔 | 開放中 |
| 57 | [JelleZijlstra/sqltree #103](https://github.com/JelleZijlstra/sqltree/pull/103) | 64 | 支援解析與格式化 SQL 視窗函數，保留分組、排序、命名視窗和滑動範圍 | 開放中 |
| 58 | [RegioHelden/django-kafka #435](https://github.com/RegioHelden/django-kafka/pull/435) | 20 | 讓單一來源主題的模型能依主題暫停發送事件，恢復寫入後自動清除旗標 | 開放中 |
| 59 | [teekennedy/goldmark-markdown #40](https://github.com/teekennedy/goldmark-markdown/pull/40) | 22 | 隔離同時轉換的 Markdown 文件，避免引文多出空行、另一份文件遺失內容 | 開放中 |
| 60 | [nginxinc/nginx-go-crossplane #182](https://github.com/nginxinc/nginx-go-crossplane/pull/182) | 99 | 允許第三方模組自訂區塊內的參數規則，避免把鍵名誤判成未知指令 | 開放中 |
| 61 | [kensnyder/any-date-parser #55](https://github.com/kensnyder/any-date-parser/pull/55) | 55 | 保留非 ISO 日期與 24 小時制時間的時區偏移，避免把 `+0900` 誤認為年份 | 開放中 |
| 62 | [inukshuk/edtf.js #60](https://github.com/inukshuk/edtf.js/pull/60) | 78 | 啟用季節區間功能時，讓起始日期未知的區間也能正常解析 | 開放中 |
| 63 | [qunitjs/eslint-plugin-qunit #699](https://github.com/qunitjs/eslint-plugin-qunit/pull/699) | 33 | 避免把迴圈或回呼中的一般函式呼叫誤認為斷言，導致 `require-expect` 誤報 | 開放中 |
| 64 | [subeshb1/Nepali-Date #81](https://github.com/subeshb1/Nepali-Date/pull/81) | 68 | 依尼泊爾曆的實際月份天數驗證字串，避免將錯誤日期自動進位 | 開放中 |
| 65 | [perliedman/ocad2geojson #39](https://github.com/perliedman/ocad2geojson/pull/39) | 47 | 轉換地圖座標時依磁北與方格北的夾角旋轉，並保留 `TdPoly` 旗標 | 開放中 |
| 66 | [roskakori/cutplace #180](https://github.com/roskakori/cutplace/pull/180) | 20 | 改用 Python 標準函式庫查詢版本，避免未安裝 `setuptools` 時載入失敗 | 開放中 |
| 67 | [LaunchPlatform/beancount-black #32](https://github.com/LaunchPlatform/beancount-black/pull/32) | 53 | 用中日韓與全形字元的顯示寬度對齊帳戶名稱後的金額 | 開放中 |
| 68 | [jugmac00/flask-reuploaded #190](https://github.com/jugmac00/flask-reuploaded/pull/190) | 67 | 讓上傳測試保留自訂 HTTP 標頭，包括同名標頭的多個值 | 開放中 |
| 69 | [stenciljs/eslint-plugin #241](https://github.com/stenciljs/eslint-plugin/pull/241) | 72 | 讓 ESLint 遇到不帶括號的自訂裝飾器時仍能檢查同一方法上的 Stencil 裝飾器 | 開放中 |
| 70 | [weirongxu/lrc-kit #41](https://github.com/weirongxu/lrc-kit/pull/41) | 33 | 修正時間的小數補零與跨分鐘進位，並保留手動建立的文字 | 開放中 |
| 71 | [breml/logstash-config #39](https://github.com/breml/logstash-config/pull/39) | 48 | 略過內容沒有改變的 Logstash 設定檔，保留修改時間並繼續格式化其他檔案 | 開放中 |

## 前輪投稿

<details>
<summary>展開 78 份投稿，包含 11 份已合併的改動</summary>

| 序號 | 上游 PR | 改動 | 狀態 |
| ---: | --- | --- | --- |
| 1 | [novoid/orgformat #6](https://github.com/novoid/orgformat/pull/6) | 讓 Org 時間戳記接受不同語系的星期縮寫 | **已合併** |
| 2 | [bsoyka/advent-of-code-ocr #51](https://github.com/bsoyka/advent-of-code-ocr/pull/51) | 把 Click 移到可選的命令列工具依賴 | 開放中 |
| 3 | [snorwin/jsonpatch #154](https://github.com/snorwin/jsonpatch/pull/154) | 讓呼叫者選擇在值的種類不同時直接替換 | **已合併** |
| 4 | [egberts/bind9_parser #71](https://github.com/egberts/bind9_parser/pull/71) | 解析路徑中相鄰的引號與非引號片段 | 開放中 |
| 5 | [yukinarit/envclasses #42](https://github.com/yukinarit/envclasses/pull/42) | 從環境變數讀取 Decimal 時保留精度 | 開放中 |
| 6 | [fedora-python/tox-current-env #93](https://github.com/fedora-python/tox-current-env/pull/93) | 補測未設定依賴或額外套件時的輸出 | 開放中 |
| 7 | [sloria/sphinx-issues #227](https://github.com/sloria/sphinx-issues/pull/227) | 支援直接連向 issue 或 PR 的特定留言 | 開放中 |
| 8 | [posva/markdown-it-custom-block #228](https://github.com/posva/markdown-it-custom-block/pull/228) | 相鄰的自訂區塊之間沒有空白行也能正確顯示 | 開放中 |
| 9 | [ubersan/pylic #138](https://github.com/ubersan/pylic/pull/138) | 說明找不到 pyproject.toml 時如何設定 pylic | 開放中 |
| 10 | [sphinx-contrib/autoprogram #83](https://github.com/sphinx-contrib/autoprogram/pull/83) | 新增 no_sorting 選項以保留子命令順序 | 開放中 |
| 11 | [bubblesub/ass_tag_parser #20](https://github.com/bubblesub/ass_tag_parser/pull/20) | 在寬鬆模式下把無法辨識的 ASS 字幕標籤保留為註解 | **已合併** |
| 12 | [fedora-python/tox-current-env #94](https://github.com/fedora-python/tox-current-env/pull/94) | 說明 --print-deps-to 如何處理依賴與限制檔 | 開放中 |
| 13 | [egberts/bind9_parser #72](https://github.com/egberts/bind9_parser/pull/72) | 接受只有一個字元的二級網域標籤 | 開放中 |
| 14 | [yukinarit/envclasses #43](https://github.com/yukinarit/envclasses/pull/43) | 依元素型別讀取不定長度的 tuple | 開放中 |
| 15 | [snorwin/jsonpatch #155](https://github.com/snorwin/jsonpatch/pull/155) | 以 Ginkgo v2 和 gmeasure 執行模糊比對的效能測試 | **已合併** |
| 16 | [sloria/sphinx-issues #228](https://github.com/sloria/sphinx-issues/pull/228) | 在使用者名稱前接受數字 GitHub ID | 開放中 |
| 17 | [ubersan/pylic #139](https://github.com/ubersan/pylic/pull/139) | 指出 pylic 設定表中無法辨識的鍵 | 開放中 |
| 18 | [sphinx-contrib/autoprogram #84](https://github.com/sphinx-contrib/autoprogram/pull/84) | 說明解析器工廠回傳已解析參數時的處理方式 | 開放中 |
| 19 | [manaakiwhenua/rhealpixdggs-py #235](https://github.com/manaakiwhenua/rhealpixdggs-py/pull/235) | 限制四捨五入後的行列索引，避免超出選定網格面 | 開放中 |
| 20 | [NHFLO/tools #74](https://github.com/NHFLO/tools/pull/74) | 將實數海水位視為定水頭 | 開放中 |
| 21 | [NHFLO/tools #75](https://github.com/NHFLO/tools/pull/75) | 儲存結果地圖後關閉圖表以釋放資源 | 開放中 |
| 22 | [Deltares/HYDROLIB-core #1346](https://github.com/Deltares/HYDROLIB-core/pull/1346) | 標註 mesh1d_add_branch 回傳的分支名稱型別 | 開放中 |
| 23 | [manaakiwhenua/rhealpixdggs-py #236](https://github.com/manaakiwhenua/rhealpixdggs-py/pull/236) | 高扁率時以數值方法反推等積緯度 | 開放中 |
| 24 | [Deltares/HYDROLIB-core #1347](https://github.com/Deltares/HYDROLIB-core/pull/1347) | 讓網格與連結的陣列型別標註反映資料型別 | 開放中 |
| 25 | [gwmod/nlmod #625](https://github.com/gwmod/nlmod/pull/625) | 將地表水紀錄分配到模型層時要求提供 rbot | [維護者認為可合併](https://github.com/gwmod/nlmod/pull/625#issuecomment-8151443993)，尚未合併 |
| 26 | [opera-adt/opera-utils #234](https://github.com/opera-adt/opera-utils/pull/234) | 下載第二級資料產品前先列出缺少的 burst ID | 開放中 |
| 27 | [osgeonepal/osmsg #61](https://github.com/osgeonepal/osmsg/pull/61) | 在使用者統計中顯示最近一筆符合條件的 OpenStreetMap 變更集時間 | **已合併** |
| 28 | [jonathaneunice/ansiwrap #25](https://github.com/jonathaneunice/ansiwrap/pull/25) | 依可見字元邊界拆分帶有 ANSI 色碼的長字串 | 開放中 |
| 29 | [opera-adt/opera-utils #235](https://github.com/opera-adt/opera-utils/pull/235) | 計算 DISP 品質平均值時排除遮罩中的無資料像元 | 開放中 |
| 30 | [gwmod/nlmod #626](https://github.com/gwmod/nlmod/pull/626) | 讓同一網格內的不同地理要素可分組彙整 | 已同步上游的 PyShp 修正，[Python 3.11、3.12 各通過 256 項測試](https://github.com/gwmod/nlmod/actions/runs/52510482069)，文件建置也已通過，待審查 |
| 31 | [ManimCommunity/ManimPango #135](https://github.com/ManimCommunity/ManimPango/pull/135) | 避免 pytest 收集測試時掃描系統字型 | 開放中 |
| 32 | [egberts/bind9_parser #73](https://github.com/egberts/bind9_parser/pull/73) | 允許引號內的 RFC 2317 區域名稱包含斜線 | 開放中 |
| 33 | [ubersan/pylic #140](https://github.com/ubersan/pylic/pull/140) | 檢查舊版套件中繼資料的所有授權分類 | 開放中 |
| 34 | [sphinx-contrib/autoprogram #85](https://github.com/sphinx-contrib/autoprogram/pull/85) | 嵌入說明文字時可用 notitle 省略標題 | 開放中 |
| 35 | [NHFLO/tools #76](https://github.com/NHFLO/tools/pull/76) | 安全檢查 REGIS 地層名稱並重用既有網格面積 | 開放中 |
| 36 | [fedora-python/tox-current-env #95](https://github.com/fedora-python/tox-current-env/pull/95) | 在 tox 4 的目前環境中展開依賴清單指令 | 開放中 |
| 37 | [snorwin/jsonpatch #156](https://github.com/snorwin/jsonpatch/pull/156) | 讓自訂 JSON 結構可當作單一值更新 | 開放中 |
| 38 | [NHFLO/tools #77](https://github.com/NHFLO/tools/pull/77) | 檢查 MODFLOW 累計和逐期的水量平衡誤差 | 開放中 |
| 39 | [Deltares/HYDROLIB-core #1348](https://github.com/Deltares/HYDROLIB-core/pull/1348) | 保留堰頂範圍以外的閘門開口寬度 | 開放中 |
| 40 | [levchak0910/css-media-splitter #10](https://github.com/levchak0910/css-media-splitter/pull/10) | 把 CSS 載入器放進 Nuxt 4 含頁首的程式區塊 | 開放中 |
| 41 | [NHFLO/tools #78](https://github.com/NHFLO/tools/pull/78) | 排除北海網格，避免錯誤建立排水邊界 | 開放中 |
| 42 | [gwmod/nlmod #627](https://github.com/gwmod/nlmod/pull/627) | 加權平均前先對齊推算出的來源層頂面 | **已合併** |
| 43 | [Deltares/HYDROLIB-core #1349](https://github.com/Deltares/HYDROLIB-core/pull/1349) | 拒絕 XYN 和 INI 檔中的空白與重複測站名稱 | 開放中 |
| 44 | [egberts/bind9_parser #74](https://github.com/egberts/bind9_parser/pull/74) | 示範如何解析 named.conf 註解及處理引用檔案 | 開放中 |
| 45 | [ubersan/pylic #141](https://github.com/ubersan/pylic/pull/141) | 新增依授權分組列出已安裝套件的選項 | 開放中 |
| 46 | [manaakiwhenua/rhealpixdggs-py #237](https://github.com/manaakiwhenua/rhealpixdggs-py/pull/237) | 從 DGGRS 定義文件重建 rHEALPix 網格 | 開放中 |
| 47 | [usb-tools/python-hid-parser #33](https://github.com/usb-tools/python-hid-parser/pull/33) | 加入 UPS 電池系統的 HID 用途定義 | 開放中 |
| 48 | [manaakiwhenua/rhealpixdggs-py #238](https://github.com/manaakiwhenua/rhealpixdggs-py/pull/238) | 跨解析度與網格面接縫計算 ZoneSet 外露邊長 | 開放中 |
| 49 | [sphinx-contrib/autoprogram #86](https://github.com/sphinx-contrib/autoprogram/pull/86) | 產生說明文件時可模擬匯入選用的命令列依賴 | 開放中 |
| 50 | [jonathaneunice/ansiwrap #26](https://github.com/jonathaneunice/ansiwrap/pull/26) | 示範如何在明確換行後保留 ANSI 樣式 | 開放中 |
| 51 | [gwmod/nlmod #628](https://github.com/gwmod/nlmod/pull/628) | 說明大型模型如何停用季節性流量觀測 | **已合併** |
| 52 | [gwmod/nlmod #629](https://github.com/gwmod/nlmod/pull/629) | 篩選後沒有資料時略過 CNC 與 WEL 套件 | **已合併** |
| 53 | [NHFLO/tools #79](https://github.com/NHFLO/tools/pull/79) | 放置 Tata 水井前篩選資料並略過不合適的井篩 | 開放中 |
| 54 | [usb-tools/python-hid-parser #34](https://github.com/usb-tools/python-hid-parser/pull/34) | 同一陣列項目的不相容用途只回報一次 | 開放中 |
| 55 | [Deltares/HYDROLIB-core #1350](https://github.com/Deltares/HYDROLIB-core/pull/1350) | 支援只有橋墩及組合式的橋梁定義 | 開放中 |
| 56 | [opera-adt/opera-utils #236](https://github.com/opera-adt/opera-utils/pull/236) | 重新設定 DISP 參考基準時允許各產品使用不同遮罩 | 開放中 |
| 57 | [NHFLO/tools #80](https://github.com/NHFLO/tools/pull/80) | 回傳 CHD 套件實際使用的海水位時間序列 | 開放中 |
| 58 | [Deltares/HYDROLIB-core #1351](https://github.com/Deltares/HYDROLIB-core/pull/1351) | 以目錄模式轉換外力資料時傳遞路徑格式設定 | 開放中 |
| 59 | [fedora-python/tox-current-env #96](https://github.com/fedora-python/tox-current-env/pull/96) | 說明使用 --current-env 時由哪一個 Python 執行命令 | 開放中 |
| 60 | [egberts/bind9_parser #75](https://github.com/egberts/bind9_parser/pull/75) | 修正 ISC 布林值範例，拒絕無效輸入 | 開放中 |
| 61 | [sphinx-contrib/autoprogram #87](https://github.com/sphinx-contrib/autoprogram/pull/87) | 保留多行參數說明中的相對縮排 | 開放中 |
| 62 | [fedora-python/tox-current-env #97](https://github.com/fedora-python/tox-current-env/pull/97) | 在 tox 4 的目前環境中保留原有的 PATH 搜尋順序 | 開放中 |
| 63 | [ManimCommunity/ManimPango #136](https://github.com/ManimCommunity/ManimPango/pull/136) | 讓純文字與標記文字共用 Pango 排版設定 | 開放中 |
| 64 | [gwmod/nlmod #630](https://github.com/gwmod/nlmod/pull/630) | 以布林遮罩重新取樣時保留模型層索引 | **已合併** |
| 65 | [Deltares/HYDROLIB-core #1352](https://github.com/Deltares/HYDROLIB-core/pull/1352) | 依演算法檢查潰壩缺口的成長參數 | 開放中 |
| 66 | [CenterForOpenScience/waterbutler #508](https://github.com/CenterForOpenScience/waterbutler/pull/508) | 說明 OSFStorage 如何取得檔案系統目錄 | 開放中 |
| 67 | [NHFLO/tools #81](https://github.com/NHFLO/tools/pull/81) | 重複建立河川邊界時避免重複計入池塘傳導係數 | 開放中 |
| 68 | [opera-adt/opera-utils #237](https://github.com/opera-adt/opera-utils/pull/237) | 允許依位移觀測時間儲存空間變異數 | 開放中 |
| 69 | [Deltares/HYDROLIB-core #1353](https://github.com/Deltares/HYDROLIB-core/pull/1353) | 支援在 MDU 輸出區段指定 mapOutputPolygonFile | 開放中 |
| 70 | [usb-tools/python-hid-parser #35](https://github.com/usb-tools/python-hid-parser/pull/35) | 未提供報告 ID 時列出可用的 ID | 開放中 |
| 71 | [gwmod/nlmod #631](https://github.com/gwmod/nlmod/pull/631) | 允許 gdf_to_grid 將格位輸出為整數欄位 | **已合併** |
| 72 | [ubersan/pylic #142](https://github.com/ubersan/pylic/pull/142) | 加入全域詳細模式，將診斷資訊寫到標準錯誤 | 開放中 |
| 73 | [gwmod/nlmod #632](https://github.com/gwmod/nlmod/pull/632) | 輸出時間與模型一致時保留時間座標屬性 | **已合併** |
| 74 | [NHFLO/tools #82](https://github.com/NHFLO/tools/pull/82) | 允許使用離線水位分區與快取資料建立排水邊界 | 開放中 |
| 75 | [sphinx-contrib/autoprogram #88](https://github.com/sphinx-contrib/autoprogram/pull/88) | 在產生的文件中隱藏指定選項，保留命令列說明 | 開放中 |
| 76 | [gwmod/nlmod #633](https://github.com/gwmod/nlmod/pull/633) | 讓 xyz_to_cid 接受平面座標和指定的模型層 | 開放中 |
| 77 | [sphinx-contrib/autoprogram #89](https://github.com/sphinx-contrib/autoprogram/pull/89) | 讓 pytest 收集內嵌測試時不必啟動 Sphinx | 開放中 |
| 78 | [bubblesub/ass_tag_parser #22](https://github.com/bubblesub/ass_tag_parser/pull/22) | 在寬鬆模式下容許格式錯誤的裁切標籤並保留註解範圍 | 開放中 |

</details>

[回到投稿進度](#投稿進度)
