# 排程指示：卡卡夫人占星館「今日星座運勢」每日影片

Nathan 2026-11-19 設定。排程任務每天台北時間 04:49 開始，做好當天（D = 執行當天的台北日期）的影片，
在台北 06:00 發到 Facebook 粉專「卡卡夫人占星館」（facebook.com/zodiac.signs.zh）。
修改流程時改這份檔案（推上 main），排程會照最新版執行。

影片結構（約 2 分鐘，直式 1080×1920）。Nathan 2026-12-06：影片之後也會轉一份到 podcast，聽眾看不到畫面，所以畫面上的重要資訊旁白也要念出來（目前每個星座都會念幸運色和幸運數字，程式自動加）。
1. 開場約 15 秒：真人版卡卡夫人（Calywood 對嘴影片）打招呼、聊今天的話題（星座生日、節日、節氣或天氣，見 2 的 `opening`）、問一個互動問題，最後說「今天月亮在X座，十二星座運勢，從第十二名倒數！」。她多半不拿東西，雙手放鬆、像主持人一樣自然地聊天，偶爾才拿簡單道具（見 2 的 `open_scene`）。Nathan 2026-12-09：開場每天換一套衣服（見 2 的 `outfit`，可以重複，只要和昨天不同）；結尾片段不動。畫面只有字幕（胸前下方）、左邊直式日期牌、右邊直式「卡卡夫人」名牌，不放資訊框，也不放頂部標題條。
2. 十二星座第 12 名到第 1 名的圖卡：名次、星座圖、一句提醒（兩短句）、愛情／事業／財運星星、幸運色、幸運數字；旁白念名次、星座、短提醒、幸運色和幸運數字（每張約 7–8 秒）。
3. 開運推薦兩張卡：第一張吃的，第二張依星期輪換（見 4c）。
4. 結尾約 6 秒：固定的卡卡夫人道別片段（assets/outro，每天重複用，不必再做），疊上今日前三名與追蹤提示。

程式都在 zodiac/pipeline/：`sky.py`（星象＋建議排名）、`build.py`（plan：列出要合成的旁白；video：做影片）。
範本：zodiac/episodes/2026-11-19/episode.json（第一集）。

## 0. 準備
1. 用 current_time 工具確認現在時間（Asia/Taipei），D = 今天的日期（YYYY-MM-DD）。EP = zodiac/episodes/D。
2. repo 在 /home/claude/daily（排程訊息會交代如何取得）。`pip install --break-system-packages -q ephem lunardate`（lunardate 用來查農曆節日；numpy、scipy、pillow 通常已有，缺了就裝）。
3. 用 ToolSearch 一次載入要用的工具：Gemini_TTS 的 generate_speech；Image_MCP 的 create-image；Calywood 的 generate_video_multimodal、get_task；My_Postiz 的 postsListTool、uploadFromUrlTool、integrationSchedulePostTool；以及 WebFetch。工具剛開始可能還在連線，找不到就隔一兩分鐘再搜，或呼叫 RefreshMcpTools。試 3 次、間隔合計超過 5 分鐘仍缺 Gemini_TTS 或 My_Postiz，就照第 9 節通知並停止。
4. 防重複：postsListTool 查 (D 前一天)T20:00:00 到 DT06:00:00（UTC），只看 integrationId `cmwmx1fgl0074s680z7fug2uf`。已經有 D 的貼文（QUEUE 或 PUBLISHED）就什麼都不做、不通知，直接結束。

## 1. 星象與天氣
1. `python3 zodiac/pipeline/sky.py D --json EP/sky.json`：印出月亮星座（含當天是否換座）、月相、太陽、逆行、緊密相位、「今天：…｜明天：…」一行（節日、節氣、太陽換星座與要祝生日快樂的星座），以及建議排名與星星分數。
2. 天氣（台北）：先用 WebFetch 讀
   https://api.open-meteo.com/v1/forecast?latitude=25.03&longitude=121.56&daily=temperature_2m_max,temperature_2m_min,precipitation_probability_max,weather_code&timezone=Asia%2FTaipei&forecast_days=1
   取當天最高、最低溫（°C）、降雨機率、天氣代碼（0 晴、1–3 多雲、45/48 霧、51–57 毛毛雨、61–67 雨、80–82 陣雨、95+ 雷雨）。讀不到（排程中常因權限逾時失敗）就用 CNA 的 search_news，keyword「天氣」、kind CAP、日期 D-1 到 D，讀中央氣象署「明天白天天氣預報」（D-1 傍晚發布）或「今天白天天氣預報」裡臺北市那行，同一頁也常有當天的天氣新聞（破紀錄、冷氣團等）。再不行就用 WebSearch「台北 今天 天氣」；都失敗就開場不提溫度。
   判斷天氣特不特別（給第 2 節開場用）：以季節來說明顯偏熱或偏冷（例：冬天高溫二十八度以上、夏天三十六度以上、低溫十二度以下）、降雨機率六成以上或雷雨、和昨天差五度以上、寒流、冷氣團、颱風、豪雨或破紀錄，算特別；其他算普通。
3. 讀昨天的 zodiac/episodes/(D-1)/episode.json（如果有），避免和昨天重複：排名前三、提醒句、幸運色、幸運數字、互動問題、開運推薦。開場動作（`open_scene`）的寫法和 D-1 不同；D-1 或 D-2 有拿道具，今天就不拿；衣服（`outfit`）和 D-1 不同。

## 2. 寫 episode.json
格式照範本（zodiac/episodes/2026-11-19/episode.json），欄位：
- `date`：D。`weather`：{city, summary}（給貼文用）。`sky`：一句星象（給貼文用，例「月亮在雙魚，火星木星在獅子座合相」）。
- `opening`：開場旁白，也是字幕來源。固定收尾之前 40–60 字，結構：招呼（可帶星期）＋今天的話題與一句貼心提醒＋一個互動問題（每天換，例如「你是什麼星座？留言跟我說！」「今天心情幾分？留言告訴我！」「你最想把好運用在哪裡？」）＋固定收尾「今天月亮在X座，十二星座運勢，從第十二名倒數！」（月亮當天換座可說「月亮走進X座」）。數字寫成中文（十五度），只用「，。！？、」標點，不用英文、引號、括號。
  今天的話題（Nathan 2026-12-06 指示：天氣沒什麼特別時，改聊節日或時節；太陽換星座那天祝那個星座生日快樂），依序挑：
  1. 太陽換星座的那天（sky.py「今天」有「太陽…走進X座」）：一定要祝這個星座生日快樂，例「今天太陽走進摩羯座，摩羯座的朋友生日快樂！」。
  2. 今天的節日或節氣（sky.py「今天」那欄），或明天的預告（例「明天就是聖誕節」）：說一句應景的話，例冬至吃湯圓、大雪節氣注意保暖、中秋賞月、跨年夜許願。清明、中元等日子語氣溫和，不開玩笑。
  3. 特別的天氣（第 1 節的判斷）。
  4. 都沒有就簡單聊天氣，或聊星期（週一打氣、週末放鬆）、月相（滿月、新月）、季節等時節話題。
  天氣普通而有 1 或 2 時，天氣可以不提或幾個字帶過；天氣特別時可以和 1、2 一起說，但固定收尾前不超過 60 字。
- `signs`：12 項，`rank` 12→1，每項：
  - `key`：aries taurus gemini cancer leo virgo libra scorpio sagittarius capricorn aquarius pisces。
  - 排名從 sky.json 的建議出發，可以調換相鄰名次增加變化，但第 1 名要是星象明顯有利的星座（月亮所在或三分相）；盡量不要和昨天的前三名完全相同。
  - `love` `work` `money`：1–5，名次越前面整體越高，第 1 名至少都 4。
  - `color`：2–3 字中文色名；`hex`：對應色碼；`num`：1–99。都不要和昨天同一星座一樣。旁白會念出來（程式自動接在 say 後面：「幸運色天空藍，幸運數字二十二。」），所以色名要一聽就懂（天空藍、珊瑚紅、薄荷綠），不用生僻字；`num` 照樣寫阿拉伯數字，程式會轉成中文。
  - `tip`（畫面）：兩短句用「，」分開，每句 13 字內，結尾「。」或「！」，例「心思容易飄，重要的事先寫下來。」。
  - `say`（旁白第二句，前面「第X名，X座。」程式會自己加）：12 字內，兩段用「，」分開，結尾「。」或「！」，意思同 tip 但更短，例「重要的事，先寫下來。」。
  - 語氣正面、實用；後段名次是溫柔提醒，不要觸霉頭。不寫健康醫療斷言、不給投資或理財標的建議、不提賭博。12 句要各不相同，也不要照抄昨天。
- `bonus`：2 張卡。第 1 張固定吃的（chip「今日開運美食」或「今日開運飲品」），依天氣和月亮星座的元素挑；第 2 張依星期輪換：一 今日開運去處、二 今日開運小習慣、三 今日開運去處、四 今日開運穿搭、五 週末開運去處、六 今日開運活動、日 今日開運去處。去處用一般類型或知名公共場所（美術館、河濱公園、溫泉、老街、圖書館…），不寫特定店家或品牌；下雨就選室內。每張欄位：
  - `chip` 6 字內；`title` 9 字內；`lines` 兩行各 12 字內（第一行帶星象理由，第二行生活提醒）。
  - `say`：旁白 40 字內；第 1 張開頭固定「最後是卡卡夫人的開運推薦！」。
  - `img_prompt`（英文）：描述畫面主體，最後固定加上：「Square illustration for a horoscope video card. Cute, friendly modern 2D illustration with soft cel shading, crisp clean outlines, rich jewel tones (royal blue, purple, teal, gold), cozy mood, a few tiny sparkles. No people, no text, no letters, no logos.」
- `open_scene`：開場影片裡卡卡夫人的動作，一句中文、40 字內、結尾不加標點，會原樣填進第 4 節 prompt 的 {open_scene}。Nathan 2026-11-22 指示：自然為主，不一定要拿東西（每天拿東西時手部常不好看）。規則：
  - 預設不拿道具：雙手放鬆，自然地放在桌上或輕輕交疊，說話時偶爾自然地比個小手勢，或身體微微前傾、輕輕點頭。手的動作少而慢，不要一直動。
  - 偶爾可以拿一件簡單道具配合當天主題（節日、天氣、開運推薦），但 D-1 或 D-2 有拿道具，今天就不拿（大約一週最多兩天）。道具放在胸前的桌面上或輕輕拿在胸前，不要遮到臉和嘴，也不要舉到臉旁邊；道具上不要有文字、商標、品牌，不用手機、電腦等螢幕；不要細碎的手指動作（翻書頁、抽牌、轉動小東西）。
  - 都不要：喝東西、吃東西或把東西靠近嘴邊，大幅揮手、站起來或走動（會影響對嘴）。
  - 寫法和 D-1 不同（不拿道具的日子動作可以相近，換個說法和小細節即可）。
  - 範例（不拿道具，大多數日子）：雙手輕輕交疊放在桌上，微笑著身體稍微前傾｜雙手自然放在桌面上，說到重點時輕輕攤開一隻手｜雙手放鬆擺在桌上，說話時輕輕點頭、偶爾歪頭微笑｜一手輕放在桌面上，另一手在胸前自然地比個小手勢｜雙手輕放在桌上，說到留言時對著鏡頭親切地笑一下。
  - 範例（拿道具，偶爾）：桌上放著一杯冒著熱氣的花草茶，雙手輕輕圍著杯子｜胸前的桌面上放著一顆微微發光的水晶球，雙手輕放在兩旁｜桌上擺著一盞發出暖光的星星小夜燈，雙手放鬆交疊在前面。
- `outfit`：開場卡卡夫人今天穿的衣服，一句中文、30 字內、結尾不加標點，會原樣填進第 4 節 prompt 的 {outfit}（build.py 不讀這個欄位）。Nathan 2026-12-09 指示：每天換一套，可以重複。規則：
  - 和 D-1 不同；更早的日子穿過的可以再穿。從下面的衣櫃挑，也可以照同樣寫法自己搭配。
  - 依季節和天氣：冷天（低溫二十度以下或冬天）穿毛衣、絲絨、披肩等厚一點的；熱天穿襯衫、薄針織等清爽的。節日可以應景（聖誕節紅或綠色毛衣、農曆新年紅色立領盤扣上衣）。
  - 寫清楚上衣顏色和款式，最多再加一件配件（項鍊、披肩、圍巾或帽子）。不戴帽子的日子要寫「不戴帽子」，不然常會沿用素材照片裡的深藍色貝雷帽。
  - 不要文字、商標、品牌或細碎圖案，不要低胸、露肩或太花俏的造型；臉、髮型和月亮耳環交給素材，不用寫。
  - 衣櫃（冷天）：酒紅色高領針織毛衣，戴金色小星星項鍊，不戴帽子｜深藍色貝雷帽，配淡紫色披肩和米白色毛衣（原本的造型）｜墨綠色絲絨上衣，戴珍珠項鍊，不戴帽子｜深紫色絲絨上衣，披著金色細邊的深藍色披肩，不戴帽子｜駝色針織開襟外套，內搭白色高領上衣，不戴帽子｜寶藍色圓領毛衣，圍著米白色柔軟圍巾，不戴帽子｜灰粉色針織開襟衫，戴金色月亮項鍊，不戴帽子｜黑色高領上衣，戴酒紅色貝雷帽。
  - 衣櫃（熱天）：白色雪紡襯衫，戴金色小星星項鍊，不戴帽子｜淡藍色亞麻襯衫，不戴帽子｜鵝黃色短袖薄針織衫，不戴帽子｜薄荷綠無袖針織上衣，外搭白色薄開襟衫，不戴帽子。
- 星座名稱、日期區間程式會自己帶，不用寫。

## 3. 旁白（Gemini TTS）
1. `python3 zodiac/pipeline/build.py EP plan` → EP/tts/plan.json（16 段：open、s12…s1、bonus1、bonus2；s 段是「第X名，X座。say幸運色X，幸運數字X。」約 30 字）。程式已把「雙」換成同音的「霜」（Gemini 念不好「雙」），畫面字幕仍是「雙」，不要自己再改。
2. 每段呼叫 generate_speech，text、style、voice（Sulafat）、language（cmn-tw）、model（gemini-2.5-flash-tts）、format（wav）都照 plan.json；可一次送出多個呼叫。用 `curl -sSf -o EP/tts/<id>.wav "<url>"` 下載。open 那段的 url 留著，第 4 步要用。
3. 檢查：wav 約 48,000 bytes/秒，一個中文字約 0.28 秒。某段比預期長一倍以上（可能把 style 念出來或重複）或明顯太短，就重新合成；同一段失敗 3 次就停止並通知。style 只能用英文（中文 style 會被念出來）。

## 4. 開場對嘴影片（Calywood）
open 那段一好就先送出（要 5–10 分鐘），等待時去做其他旁白和圖片：
- generate_video_multimodal：model `seedance-flash`，portrait_asset_ids `["asset-20261119101855-dz79b"]`（真人素材庫「卡卡夫人」），audio_urls `[open 的 url]`，duration = open.wav 秒數無條件進位（最多 30），aspect_ratio `9:16`，resolution `720p`，prompt 用這個範本，把 {outfit}、{open_scene} 換成 episode.json 的 `outfit`、`open_scene`，其餘一字不改：
  「[Asset 1] 穿著{outfit}，坐在溫馨的占星工作室裡，正面對著鏡頭，{open_scene}，像親切的主持人一樣笑著跟觀眾聊天說早安。她說話的嘴型與 [Audio 1] 的語音完全同步，表情自然生動，有自然的眨眼、微笑和輕微點頭，偶爾頭稍微側一下。雙手放鬆、手指形狀自然，手的動作少而輕柔緩慢，不遮住臉和嘴。鏡頭固定不動，中景構圖，人物保持在畫面中央，背景的燭光和小燈泡微微閃爍。寫實影像風格，柔和光線。」
- 約每 60 秒 get_task 一次；完成後 `curl -sSf -o EP/open.mp4 "<影片連結>"`。
- seedance-flash 不行就改用 HappyWan（Nathan 2026-12-26 指示）：送出時就報錯（例如 2026-12-26 的 `ModelNotOpen`，帳號沒開通 Flash 模型）或任務失敗，都不再重送 flash，直接用同樣的參數和 prompt 再送一次，只把 model 改成 `happywan`。HappyWan 失敗就同樣參數重送一次。到台北 05:40 仍沒有可用的影片，就不等了：不放 open.mp4，build 會自動改用卡卡夫人照片的備案開場（字幕一樣），照常發布，並在通知裡註明。
- 費用：seedance-flash 約 NT$3.5/秒（Seedance 2.6 Flash 720p，20 秒約 NT$70，依實際用量計費，約 ±15%）；happywan 720p 約 NT$4/秒（21 秒 NT$83.2，送出時鎖定，失敗不收費）。`seedance`（Seedance 2.6 一般版）21 秒約 NT$214，太貴，不在備案順序裡。不要用 minimax（音訊上限 15 秒，也不支援真人素材庫）。

## 5. 開運推薦圖片（Image MCP）
create-image 兩張：prompt 用 img_prompt，size 1024x1024，quality high，background opaque，下載成 EP/bonus1.png、EP/bonus2.png。用 Read 看過：主題對、沒有文字或人物。不合格重做一次。

## 6. 做影片與檢查
1. `python3 zodiac/pipeline/build.py EP video`（約 3 分鐘）。它會：處理音訊（加速 1.33 倍）、把 Calywood 影片的嘴型對齊旁白、算開場字幕時間、畫圖卡、混音、壓成約 16.5 MB 的 EP/video.mp4（碼率依長度自動調整；檔案大於約 20 MB 時 Postiz 發 FB 會失敗），並輸出 EP/check/sheet.jpg。
2. 檢查輸出：長度 110–135 秒（加了幸運色和數字後約 125 秒；太長就縮短開場或開運推薦的旁白，只重新合成改過的段落）；大小 ≤ 18.5 MB；印出的 path cost ≤ 0.35（太高代表對嘴對不上：把 open.mp4 移走改用備案再 build 一次）。
3. 用 Read 打開 EP/check/sheet.jpg：開場字幕完整、日期牌是 D、圖卡文字沒有超出或重疊、第 1 名和前三名正確、推薦圖片與標題相符。再打開 EP/check/fb_view.jpg（iPhone 用 FB 全螢幕看到的範圍，紅色是 FB 的按鈕、標題和狀態列）：字幕、日期牌、名牌、圖卡文字都不能壓到紅色區域或被左右裁掉。版面安全區在 build.py 的 FB_ZONES／SAFE_X（Nathan 2026-11-23 用 iPhone 17 Pro 截圖量的）。有問題就修 episode.json 再 build。開場若手或道具遮到臉或嘴、手部明顯變形（手指數量或形狀怪異）、道具上出現文字或商標，或動作怪異，或衣服上出現文字、商標或明顯破圖，當作 Calywood 失敗（衣服只是和 `outfit` 描述不完全一樣，或沒換成功仍是原本造型，不算失敗，照常使用；照片備案開場和結尾片段一律是原本的造型，不用處理）：台北 05:40 前還來得及就同樣參數重送一次，否則移走 open.mp4 改用備案開場再 build（並照第 9 節通知）。

## 7. 貼文文字（EP/post.txt）
純文字，不用 #、**、--- 等 Markdown，不加 AI 說明（Nathan 會寫在粉專簡介）。格式：
```
M/D（週X）卡卡夫人今日星座運勢 🔮

（有星座生日、節日或節氣時先寫一句，例「今天太陽走進摩羯座，摩羯座生日快樂！」；沒有就省略這行）台北今天…（天氣一句＋貼心提醒）

今日星象：（sky 一句）

今日運勢排行
1 X座　2 X座　3 X座
4 X座　5 X座　6 X座
7 X座　8 X座　9 X座
10 X座　11 X座　12 X座

卡卡夫人今日開運推薦
吃：（第 1 張 title），（第 1 張 lines 第一行）
（第 2 張的短標，例「去」「穿」「做」）：（title），（lines 第一行）

（開場的互動問題）留言告訴卡卡夫人 👇
記得追蹤，明天早上見！

#星座 #今日運勢 #星座運勢 #十二星座 #卡卡夫人
```
貼文標題（Postiz 的 title 設定）：「M/D 今日星座運勢排行｜卡卡夫人占星館」。

## 8. 上傳與排程
影片經由公開 repo 的暫存分支 `media-zodiac` 交給 Postiz。這個分支只給本任務用，平時只有 README.md；不要動 main 以外的其他分支（media、media-taronews、media-sci、media-stock 是別的任務的）。
1. `mkdir -p /home/claude/zodiac-media && cd /home/claude/zodiac-media && git init -q -b up && git remote add origin https://github.com/chihuangchiu/daily`（已存在就清掉重建），寫 README.md 一行「Temporary media for Postiz (卡卡夫人占星館). Removed right after upload.」，複製 EP/video.mp4 成 zodiac-D.mp4，commit（作者 `-c user.name="Claude" -c user.email="noreply@anthropic.com"`），`git push -f origin up:media-zodiac`。
2. `curl -sI https://raw.githubusercontent.com/chihuangchiu/daily/media-zodiac/zodiac-D.mp4` 確認 200 且大小正確（剛推送可等幾秒，最多重試 5 次），再用 uploadFromUrlTool 上傳，取得 {id, path}；`curl -sI <path>` 確認 Postiz 那份大小相同。
3. 立刻清空分支：`git checkout -q --orphan clean && git rm -rq --cached . && git add README.md && git commit -qm "clean" && git push -f origin clean:media-zodiac`。force push 被拒時改用一般 push：fetch media-zodiac、在上面加檔 commit push，上傳後 git rm 那個檔再 commit push。
4. integrationSchedulePostTool：integrationId `cmwmx1fgl0074s680z7fug2uf`，isPremium false，shortLink false，type `schedule`，date = (D 前一天)T22:00:00Z（台北 06:00；若已過，用現在加 5 分鐘），settings `[{"key":"post_type","value":"post"},{"key":"title","value":"M/D 今日星座運勢排行｜卡卡夫人占星館"}]`，postsAndComments 一項：attachments `[path]`，content 是 post.txt 每一行包成 `<p>…</p>`、空行 `<p></p>`、HTML 跳脫。
5. postsListTool 確認已排在正確時間。接著等到台北 06:03（Bash 每次 sleep 不超過 9 分鐘），再查一次：PUBLISHED 就完成；ERROR 就用同一個 path、type `now` 重發一次，再等 2 分鐘確認；仍是 ERROR 照第 9 節通知。

## 9. 記錄與回報
1. 把 EP/episode.json、EP/post.txt、EP/sky.json commit 到 main（先 git pull --rebase；其他產物都被 .gitignore 排除），訊息「Zodiac D」，push。
2. 一切順利（發布成功、開場是 Calywood 對嘴影片，seedance-flash 或 HappyWan 做的都算）：不發任何通知，直接結束。
3. 用了備案開場、重發過，或任何一步失敗：用 PushNotification 通知 Nathan，內容用 <routine_summary> 包起來，第一句寫明今天影片發了沒、幾點、哪裡出問題與確切錯誤。影片做好但沒能發布時，用 SendUserFile（status proactive）傳 EP/video.mp4，並用 SendUserMessage 附上 post.txt 全文，讓他手動發。需要他處理的（例如到 Customize → Connectors 對 Calywood、Gemini TTS 或 My Postiz 按 Reconnect、Calywood 儲值）要寫清楚。
4. 絕不發布沒檢查過或不完整的影片。
