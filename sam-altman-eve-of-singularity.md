---
title: 天生的加速主義者，想替 AI 設一道上限：Sam Altman 談奇點前夕、數學、agent 群與新文藝復興
subtitle: a16z 對談：Sam Altman 與 Ben Horowitz、Erik Torenberg（2026-12-06 上傳，46:29）
date: 2026-12-07
description: Sam Altman 說自己是天生的技術加速主義者，卻主張要有限制 AI 比人聰明多少的共同上限。本文整理他在 a16z 對談裡對密碼學、時間壓縮、數學突破、agent 群、機器人與公眾情緒的看法，並把數字與官方資料的落差集中在一節。
language: zh-Hant-TW
sources:
  - type: 影片
    title: 'Sam Altman on What AI Could Make Possible Next（a16z，2026-12-06 上傳，46:29）'
    url: https://www.youtube.com/watch?v=oXqDllZfe5g
---

# 天生的加速主義者，想替 AI 設一道上限：Sam Altman 談奇點前夕、數學、agent 群與新文藝復興

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿，見〈製作說明〉。

引言附影片時間戳，可點開對照原音；全文中譯見[繁中譯文頁](translation-zh.html)，中英對照可用[雙語播放器](player.html)。

Sam Altman 說自己是「天生的技術加速主義者」（[09:46](https://www.youtube.com/watch?v=oXqDllZfe5g&t=586s)）。可是在這場對談裡，他主張要有一道共同的上限，約束 AI 能比人聰明多少，並把這個結論稱作「令人遺憾的」（[09:59](https://www.youtube.com/watch?v=oXqDllZfe5g&t=599s)）。理由很直接：他對「按下完整 RSI（遞迴自我改進，指 AI 自己改進自己）的按鈕、而人類什麼都沒出事」這件事，信心區間不算高（[10:12](https://www.youtube.com/watch?v=oXqDllZfe5g&t=612s)）。

這場對談由 a16z 共同創辦人 Ben Horowitz 與主持人 Erik Torenberg 對 Altman，從密碼學、數學突破，一路談到機器人與美國人為什麼不愛 AI。

![概念插畫：一邊是快速轉動的機械齒輪與光點，一邊是緩慢走在小路上的人，兩者之間隔著一道細細的刻度線。](images/hero-16x9.webp)
*插圖（AI 生成）。*

## 三十秒版

- **密碼學是第一個例子**：Altman 預期擅長數學的模型會在現行密碼系統裡找到嚴重缺陷，但他不知道有迫在眉睫的危機（[01:48](https://www.youtube.com/watch?v=oXqDllZfe5g&t=108s)）。
- **時間變怪了**：他說活在奇點裡最奇怪的體驗是時間感（[05:49](https://www.youtube.com/watch?v=oXqDllZfe5g&t=349s)），也說自己已無法對 2029 年做有把握的預測（[30:50](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1850s)）。
- **想要共同上限**：OpenAI 開始公開 perplexity（衡量模型預測下一個字詞好壞的指標），並主張限制 AI 比人聰明多少；他說這不必是永久上限（[06:49](https://www.youtube.com/watch?v=oXqDllZfe5g&t=409s)、[07:28](https://www.youtube.com/watch?v=oXqDllZfe5g&t=448s)）。
- **數學是這一年的證據**：他說自己對「電腦能證明什麼」的直覺錯了，並挑戰聽眾找出一位預期模型年底前就做到這些的專家（[17:46](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1066s)、[18:21](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1101s)）。
- **更像文藝復興**：他說這會比較像文藝復興，而不是工業革命，至少如果一切順利（[22:36](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1356s)）；並說 AI 會大幅通縮，生活品質上升（[26:04](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1564s)）。
- **agent 群**：他認為大量 agent（能自己分步驟做事的 AI 程式）以低中心化方式協作，是一條新增的擴張軸線（[32:22](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1942s)）。
- **機器人還沒有 ChatGPT 時刻**：要讓人看到、相信它是真的、能互動（[40:40](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2440s)）。
- **讀的時候要記得**：Altman 是 OpenAI 執行長；節目由 a16z 製作，說明欄聲明 a16z 及關係企業可能持有所討論公司的投資。

## 講者是誰，站在什麼位置

Sam Altman 是 OpenAI 執行長；Ben Horowitz 是創投公司 a16z 的共同創辦人；Erik Torenberg 是這個節目的主持人。影片說明欄寫著：a16z 及關係企業可能持有所討論公司的投資。所以 Altman 講的是公司負責人對自家政策的說法，Horowitz 與 Torenberg 的看法也都來自投資產業鏈上的人。

影片前 1 分 15 秒是預告，多半取自後面的對談，另含取自他處的新聞與活動片段；開頭那句「We are on the eve of the singularity」，正片出處是 Altman 在 35:43 的話（見第六節）。本文引用的時間戳都指向正片。

## 一、先從密碼學談起：數學進步，舊鎖不一定撐得住

Torenberg 開場就問：OpenAI 剛加入另外七家公司，呼籲更快轉向後量子密碼學（能抵抗量子電腦的加密方式）（[01:18](https://www.youtube.com/watch?v=oXqDllZfe5g&t=78s)），為什麼是現在？

Altman 的回答分三層：模型的數學能力進步得很快，他預期世界各地的許多模型都會變得擅長數學，也預期這類模型會在現行密碼系統裡找到嚴重缺陷（[01:33](https://www.youtube.com/watch?v=oXqDllZfe5g&t=93s)）；但他不知道有迫在眉睫的危機，不需要全世界都跳窗（[01:48](https://www.youtube.com/watch?v=oXqDllZfe5g&t=108s)）；從現在開始帶著急迫感做，是好事。他還主張，手上有先進數學模型的人，應該和政府合作，開發「更久也更穩固」的新加密方式（[02:07](https://www.youtube.com/watch?v=oXqDllZfe5g&t=127s)）。

Horowitz 追問怎麼讓大型實驗室有序地走到那一步。在這一點上，Altman 說密碼學比較特別，因為政府的利害關係太大：新演算法在哪裡做、怎麼驗證、誰在什麼時候看到什麼，是政府「正確地決定由他們來決定」的事（[02:53](https://www.youtube.com/watch?v=oXqDllZfe5g&t=173s)、[03:38](https://www.youtube.com/watch?v=oXqDllZfe5g&t=218s)）。

Horowitz 後來把它叫作「煤礦裡的金絲雀」：他說現行加密靠的是人類智力的極限，**沒有人證明它們撐得住，只是還沒人想到怎麼破**；若在新系統就位之前先把舊系統搞壞，就糟了（[11:35](https://www.youtube.com/watch?v=oXqDllZfe5g&t=695s)）。

## 二、時間變怪了：機器用機器的速度，人用人的速度

談完加密，Altman 把問題拉大：我們要怎麼活過奇點？他想談的是，就算一切順利，日常生活會變成什麼樣子（[04:01](https://www.youtube.com/watch?v=oXqDllZfe5g&t=241s)）。他預期下一代模型的一個特徵，是只要給足算力與某種資料迴圈，就能發明過去不可能發明的東西：小的像新遊戲，中等的像設計新晶片、寫新的 kernel（底層運算程式），大的像太空電梯或奈米機器人；順序難預測，但趨勢在這個時間點看起來確定（[04:29](https://www.youtube.com/watch?v=oXqDllZfe5g&t=269s)、[04:59](https://www.youtube.com/watch?v=oXqDllZfe5g&t=299s)）。

Horowitz 把重點放在速度：以前靠人類智慧，至少能預期節奏；現在假設**要把一千年的發明壓進一年左右，採用的過程要怎麼走**，才不會「把自己炸成碎片」（[05:28](https://www.youtube.com/watch?v=oXqDllZfe5g&t=328s)）。Altman 說活在奇點裡最奇怪的體驗是時間變得很怪（[05:49](https://www.youtube.com/watch?v=oXqDllZfe5g&t=349s)）；Horowitz 補充，歷史已經不是好嚮導，因為速度變了。

![示意圖：機器時間與人的時間兩條軸線並列，機器端由小事到大事，人的這端是採用、制度、理解。](images/fig-time-zh.svg)
*圖：依 Altman 與 Horowitz 的說法整理的「機器時間與人的時間」概念示意，不代表比例。*

後來 Altman 又談到預測的視野：他說感覺上，2000 年時可以準確預測 2020 年，2020 年時也還能預測 2025 年，現在他不覺得自己能對 2029 年做出很有把握的預測（[30:50](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1850s)）。

## 三、「天生的加速主義者」為什麼要談上限

這一節是整場對談的主軸。

Altman 先說，OpenAI 開始公開自家模型的 perplexity，好讓人感覺到模型變聰明的速度（[06:19](https://www.youtube.com/watch?v=oXqDllZfe5g&t=379s)）。接著是他的主張：**社會會想要一個限制，約束模型比人聰明多少**，這樣人才能理解發生了什麼、做出像樣的預測；無法完全理解的東西，也可能更難控制（[06:49](https://www.youtube.com/watch?v=oXqDllZfe5g&t=409s)）。他補充這不必是永久上限，因為人類也會變聰明，可能靠機器解釋得更好、生物學發現或腦機介面；**他看重的是人與 AI 之間的差距**（[07:28](https://www.youtube.com/watch?v=oXqDllZfe5g&t=448s)）。

> 重點：Altman 提出兩條對他最重要的原則：人要穩穩掌握未來；權力不要過度集中在單一模型、公司或個人（[08:02](https://www.youtube.com/watch?v=oXqDllZfe5g&t=482s)）。

Altman 用「多元主義的精神」與「多家前沿公司、開源也是其中一部分」來描述後者，並說更重要的是誰取得算力和模型（[08:21](https://www.youtube.com/watch?v=oXqDllZfe5g&t=501s)）。

![圖：Altman 說的兩條原則，與「共同上限」所處的位置。](images/fig-limits-zh.svg)
*圖：依 Altman 在對談中的說法整理，不代表 OpenAI 政策全文。*

Torenberg 提到 Dwarkesh 前一天發表的提案：要求實驗室在用模型做 RSI 之前，先讓公眾使用（[09:00](https://www.youtube.com/watch?v=oXqDllZfe5g&t=540s)）。Altman 的回答是：「我不確定這個方法，但我同意目標」。他更在意的是「共同上限」，也就是整個產業同意要走多快、走多遠，比「大家先用過再拿去做自動化研究」更重要，但他對更好的點子保持開放（[09:18](https://www.youtube.com/watch?v=oXqDllZfe5g&t=558s)、[10:22](https://www.youtube.com/watch?v=oXqDllZfe5g&t=622s)）。

談到 OpenAI 自己的做法，Altman 說在公開 perplexity 之後，「本週稍早」發表了一份提案：以 perplexity 為依據的上限，並依安全疑慮與「人類與 AI 的智慧差距」來控管；他們正與其他實驗室討論，也在擬定更具體的方案，這不會是唯一有效的辦法，但他對達成協議「合理樂觀」（[14:31](https://www.youtube.com/watch?v=oXqDllZfe5g&t=871s)、[15:08](https://www.youtube.com/watch?v=oXqDllZfe5g&t=908s)）。

Horowitz 在中間轉述了與 Demis（Hassabis）的對話：Demis 說 DeepMind 曾提出自我改進的想法，後來退開了，因為不走那條路也能得到很多好處。Horowitz 說這讓他有點意外，也讓他覺得在解決眼前問題之前就把智慧再推得更遠，越來越有點令人擔心；但難處是不能只有一家停下來，得連 OpenAI、Anthropic 和世界各地的實驗室一起（[12:56](https://www.youtube.com/watch?v=oXqDllZfe5g&t=776s)、[14:03](https://www.youtube.com/watch?v=oXqDllZfe5g&t=843s)）。

## 四、數學是這一年的證據

談到數學，Altman 的說法有個轉折：用最新的內部模型時，他感覺到「**我們對這些模型能做什麼、不能做什麼的直覺，根本是錯的**」；一年前他會說，沒有電腦能向你證明某件事「無法被任何計算破解」，現在他對這類問題抱持不可知（[17:46](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1066s)、[18:01](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1081s)）。他接著挑戰聽眾：找一位 AI 或數學專家，說他預期模型在今年年底前做到這些（[18:21](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1101s)）。照 Horowitz 的說法，他和數學教授聊過，他們原本都不這麼認為；Torenberg 接著說，教授們的說法是模型做不出突破、沒有創造力（[18:28](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1108s)、[18:36](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1116s)）。

Horowitz 說這是另一種智慧，因為「沒有人類會寫出 25 萬頁的證明」（[18:45](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1125s)）。Altman 接著說，看著機器「幾個小時左右就吐出一千萬行以上的 Lean（數學證明的形式化驗證語言）驗證」，會覺得這裡有個不同的東西（[18:57](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1137s)）。這兩個數字都是口頭舉例，影片沒有指名成果（落差見第九節）。

Horowitz 還說，人類的數學解法「必須優雅」，對機器來說優雅卻不是一件事；他公司裡的數學教授對應用數學特別興奮，因為既然理論被證明了，「可以拿來做什麼」變得更寬廣；他並說，重要的理論數學突破已經「幾十年」沒有出現了（他自己加了「某種程度上」的限定）（[19:09](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1149s)、[19:21](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1161s)、[19:38](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1178s)）。他也提到，整個線上社會可能因此有風險，那就沒那麼有趣了（[19:54](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1194s)）。

## 五、新文藝復興，還是工業革命的重演

Torenberg 問：如果今年是數學突破的一年，明年會是生物、醫學與科學嗎？Altman 預期那裡也會有大進展，但需要實體資料迴圈會慢多少，他沒有強烈的直覺；他聽過專家對「AI 能比資料有限的人類多推進多少」給出差很大的預測，所以「走著看」（[20:13](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1213s)）。他覺得有希望的，是想做困難科學問題的新創公司：「以前他們不會想接這種案子，現在可以了」（[20:42](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1242s)）。

Horowitz 最近讀了很多工業革命的資料，他說那是最好的類比：前工業時代的生活比一般想像粗糙，平均壽命 35 歲，不管多富有，你的家人大概都有一半會死；他提到 J.P. Morgan 的第一任妻子重病，醫生開的藥是黑啤酒，後來去世（[21:27](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1287s)、[22:14](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1334s)）。他期待未來的人回頭看會說：「你們死於癌症？太荒謬了」，前提是大家都活得下來。

Altman 建議 Horowitz 也讀讀文藝復興。

> 重點：Altman：「我認為這會比較像文藝復興，而不是工業革命，至少如果一切順利的話」（[22:36](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1356s)）

Horowitz 說，**文藝復興是社會重組，不只是技術突破**；Altman 補充，那是社會重組、大量科學進展、新舊想法的組合、許多領域同時出現的創造力爆發（[22:47](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1367s)）。他說經歷工業革命的人覺得有趣、陌生又可怕，也很高興有了物質豐裕，但在工廠輪著瘋狂的班、做不用動腦的事，或許讓人覺得更不像人（[23:34](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1414s)）。Horowitz 接話：這裡也會有一些這種轉變（[23:43](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1423s)）。

![示意圖：左側是工廠流水線上整齊排列的人影，右側是廣場上各自做不同事的人群。](images/fig-renaissance-16x9.webp)
*插圖（AI 生成）：概念示意，不是史實場景。*

Horowitz 的看法是，工業革命讓人高度專業分工，現在有了 AI，「每個人什麼都能做，每個人都是文藝復興人」；但像他這個年紀的人要重新適應，「有點像離開農場去福特上班」。Altman 說農場、工廠和現代生活都不輕鬆，「我不覺得人生應該是輕鬆的」；他更在意的是人們希望事情變好、有更多選項空間、能在更高的層次貢獻（[24:07](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1447s)、[24:30](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1470s)）。

依 Altman 的說法，看人第一次用 AI 是他最大的樂趣之一：把從沒用過 AI 的孩子，或一位 85 歲長輩放在 ChatGPT 的語音模式前，「他們開始做出很驚人的事」，這會比任何先前的技術都更容易學、更容易創造價值（[25:11](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1511s)）。

他對經濟的粗略圖像是 AI「大幅通縮」：Horowitz 接著說社會會變得「富裕很多」，Altman 補成「感覺富裕很多」；GDP 也許會下降，但那可能是個很糟的指標，**人的實質生活品質會大幅上升**；二三十年後的人會「不相信我們過得多糟」，甚至覺得比被開黑啤酒更糟（[26:04](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1564s)）。Torenberg 問，孩子們會覺得 2026 年的什麼最難相信？Altman 舉的是「你竟然會得感冒和流感」，還有每天單程通勤一個半小時、不是良性掙扎的苦工（[26:50](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1610s)、[27:30](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1650s)）。他也說，談工作價值時容易忘記多數人其實不愛自己的工作（[27:45](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1665s)）。

被問到 AI 做得比人好之後，人會專精什麼，Altman 說他不想講得太具體，但有一點很確定：人們在乎別人，很多情境你要的是人而不是機器。他不認為世界想看 AI 網紅，也不認為 YouTuber 會被自己的 AI 版本取代（[29:00](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1740s)、[29:29](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1769s)）。他同時希望人類除了陪伴與娛樂，還能創造實用價值（[29:52](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1792s)）。

## 六、agent 群、重度使用者，與「奇點前夕」

Torenberg 問起 agent 群：它是這次數學突破的主要原因之一，接下來呢？Altman 認為，很多 agent 組成大型團隊、以相當去中心化的方式協調來解同一個問題，是「**一條基本、新增的擴張軸線**」（也就是投入更多算力就能變強的新方向），還可能有一些不錯的對齊性質；現在可以把更多算力有成效地投入一個有價值的問題（[32:22](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1942s)）。他想做一張圖：自 2020 年起，每一年「能有成效地花在單一問題上的最大算力（以美元計）」，那條線上升得「難以置信地快」（[32:46](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1966s)）。

談到數學，他說：「你可以有一支一萬個 agent 的艦隊在協調運作，它們能做到一些你很難想像一萬個人能做到的事：沒有領導者來協調、沒有自我，毫不動感情地願意放棄一個想法去追更有希望的那個，沒有作者的自尊」（[33:08](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1988s)）。

![示意圖：許多 agent 節點以低中心化方式協作，匯流向同一個有價值的問題。](images/fig-swarm-zh.svg)
*圖：「agent 群協作解同一個問題」的概念示意，節點數量不代表實際規模。*

Torenberg 接著說：有一小群重度使用者獲得極大的價值並花很多錢，但整體經濟還沒有擴散；他舉的是 Stripe 約花 1%、一般公司約 0.1%、實驗室則是兩位數且持續增加（[33:55](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2035s)）。Altman 預期大家都會大幅增加：不太用的公司會多用很多，做科學前沿的公司會用得「瘋狂地多」。他覺得我們在「野心的規模」上還不夠有創意，所以還看不出用量會多集中；但他最興奮的是「一年做出一千年或一百年的科學」，那需要大量算力，所以大致仍會是少數人用得特別多的型態（[34:32](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2072s)、[34:51](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2091s)）。

市場的預測分歧很大，Torenberg 的描述是：華爾街彷彿認為泡沫要破，舊金山在談「RSI 前夕」（[35:20](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2120s)）。Altman 先說「你剛才說的每一種，我都能指出一些真實的成分」，接著說：「**我認為舊金山那群人是對的，我們正處在奇點前夕**」（[35:43](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2143s)）。他最難接受的，是同時對「超級智慧明年就到」有很強的預測、又能確切告訴他經濟會怎麼走的人（[36:16](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2176s)）。

Altman 另外提到，那些「三位創辦人加一大群 agent」的新創是研究未來公司型態的好對象；一年前最深信 AI 的新創都還沒到那一步，現在有些真的到了（[36:31](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2191s)）。Horowitz 說，依他所見，「已經沒有長期了」。Altman 以前是投資人，他說如果現在還在投資，會對把資金鎖十年很不安，問 Horowitz 怎麼看；Horowitz 回答：現在熱門的領域可能很快消失，但創辦人似乎都意識到了，併購大增，SaaS 末日論（SaaSpocalypse）的緩衝期比外界以為的長（[37:14](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2234s)、[37:46](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2266s)、[38:49](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2329s)）。

## 七、機器人：還沒有它的 ChatGPT 時刻，以及「別發瘋」

機器人這一塊，Horowitz 說他們看過那麼多機器人模型，然後「Astra」突然在機器人能力上勝過其他人，是真正的意外；他說他們沒投多少機器人公司，做過 World Labs，後來賣給了 AMD，他稱那同樣令人震驚（[39:33](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2373s)、[39:54](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2394s)）。Altman 回應：Astra 的機器人能力連他們自己也感到意外，下一個模型還會再有一次意外（[39:43](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2383s)、[40:20](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2420s)）。

那麼機器人的 ChatGPT 時刻會長怎樣？Altman 說，ChatGPT 之所以成功，是因為人可以真的和它互動，而且相信那是真的，不是排練過的腳本演示；機器人版本會是「**給機器人一個任務，看它完成**」，不一定要親臨現場，用直播也可以，但必須讓人感到驚人、互動、真實，因為大家已經對機器人跳舞麻痺了（[40:40](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2440s)、[40:57](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2457s)）。

Torenberg 提到他和 Altman 有同一位教練 Joe Hudson，問 Altman 自己和公司如何管理不確定性、不要恐慌。Altman 說：OpenAI 試著當「務實的中間派」，站在任何一個極端都容易發瘋或造成傷害，來回擺盪太大也難受（[41:27](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2487s)）。他轉述一位最親近的人的忠告：成功的條件就是「**不要發瘋**」，而多數在 AI 公司工作的人似乎都會發瘋；他一開始笑，現在覺得這是比聽起來重要的建議（[41:59](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2519s)）。他認為，好好說明「我們在做什麼、為什麼、在不同能力水準時打算怎麼調整」，而不是只喊「這是世界上最可怕的事，所以我們要做 X 或 Y 的極端措施」，本身就有幫助（[42:32](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2552s)）。

## 八、美國人為什麼不愛 AI

Torenberg 的問題是：美國在 AI 情緒上比中國和其他一些國家都低，原因是什麼、可以做什麼？Altman 說他看過一張圖，一個軸是國家財富，另一個軸是個人主義到集體主義的光譜：越富有、越個人主義，越不喜歡 AI；他說自己完全沒驗證過，但覺得有意思也可信，並強調「不是完美的相關」，可能只是人們隨手猜的（[43:02](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2582s)、[43:20](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2600s)、[43:45](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2625s)）。

他自己的解釋是：**美國人覺得自己在 AI 面前有很多可能失去的，較貧窮國家的人則有更多可得**（[43:58](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2638s)）。Horowitz 插話：沒有自由也沒有財富的人，聽到 AI 大概是好事；Altman 接著說，即使是「我連最基本的醫療都負擔不起」，也會想「我接受」（[44:10](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2650s)）。Horowitz 再舉墨西哥為例：他說墨西哥醫療支出占 GDP 2.5%、GDP 約為美國的四分之一、整體花費約為美國的四十分之一，所以「他們有我們認為等於沒有的全民健保」，現在正在做 AI 醫生，像是奇蹟（[44:27](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2667s)）。

Altman 另一個說法更尖銳：AI 產業的基本推銷詞，聽起來像「我們給你物質財富，換你的自由、能動性與書寫未來的能力」；美國人普遍已經相當富有，但很珍惜自由與自決。**如果 AI 公司傳達的是「你可以當一隻快樂的寵物」，那對多數美國人聽起來很糟**（[44:55](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2695s)、[45:20](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2720s)）。Horowitz 說那是糟糕的訊息，而且是糟糕的方向；Altman 贊同（[45:35](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2735s)）。Altman 希望人們看到的是這樣的世界：用上所有需要的 AI 去貢獻、創造價值，在正和的社會裡仍能用自己的工作把事情推向大方向（[45:47](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2747s)）。

## 九、引用前要知道的落差

下表只列「講者說的」與「官方資料」有實質差異的幾項，官方資料的取得日為 2026-12-07。

| 講者說的 | 官方資料 | 本文處理 |
|---|---|---|
| Torenberg：OpenAI 與另外七家發聲明呼籲加速後量子遷移（[01:18](https://www.youtube.com/watch?v=oXqDllZfe5g&t=78s)） | OpenAI 2026-12-02 頁面：聲明署名為 Amazon、Anthropic、Apple、Cloudflare、Google、Meta、Microsoft、OpenAI、Oracle，共九家（[官方頁](https://openai.com/index/joint-statement-post-quantum-cryptography/)） | 以官方頁為準；主持人口述少算一家 |
| Altman：預期擅長數學的模型會找出現行密碼系統的嚴重缺陷（[01:33](https://www.youtube.com/watch?v=oXqDllZfe5g&t=93s)） | Anthropic 2026-07-28 公開了 HAWK 簽章候選與縮減版 AES 的研究層級弱點，原文寫「neither of these results has a practical impact on today's computer systems」（[Anthropic](https://www.anthropic.com/news/discovering-cryptographic-weaknesses)） | 這是 Altman 的預期；已公開的成果官方稱對現行系統無實務衝擊 |
| Altman：OpenAI 提案以 perplexity 為依據的上限，並與「人類與 AI 的智慧差距」掛鉤（[14:31](https://www.youtube.com/watch?v=oXqDllZfe5g&t=871s)） | OpenAI〈People must remain in control of the future〉（2026-11-30，Altman 與 Brockman 署名）寫「evolving limits on how smart superintelligence becomes relative to people」，perplexity 被稱為「our closest approximation of model IQ」；Pachocki〈Perplexity and Intelligence〉（2026-11-22）提議以 perplexity 等指標訂出「common limits」，在監控能力達到某個具體里程碑前不跨越（[11-30 文](https://openai.com/index/people-must-remain-in-control-of-the-future/)、[11-22 文](https://openai.com/index/perplexity-and-intelligence/)）。兩頁都沒有「human-AI differential」這個詞 | 限制的對象是模型能力，perplexity 是衡量依據之一，不是「perplexity 數值的上限」；措辭是影片裡的說法 |
| Torenberg：Dwarkesh 的提案要求先讓公眾使用（[09:00](https://www.youtube.com/watch?v=oXqDllZfe5g&t=540s)） | Dwarkesh Patel 2026-12-02 文章：「No model can be used to build its successor until it has been publicly deployed to users for at least 90 days」（[原文](https://www.dwarkesh.com/no-internal-external-gap)） | 原提案是「公開部署至少 90 天後，才可用來建造後繼模型」，與主持人的概述方向相符 |
| Horowitz：沒有人類會寫 25 萬頁的證明（[18:45](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1125s)）；Altman：一千萬行以上的 Lean 驗證（[18:57](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1137s)） | 查不到 25 萬頁的出處。行數最接近的是 Anthropic 的費馬最後定理形式化：「it wrote 13 million lines of Lean」（2026-09-04，歷時 11 天，[原文](https://www.anthropic.com/research/formalizing-fermats-last-theorem)）；另有二手說法提到 Axiom Math 的 Stacks Project 形式化，未核實 | 兩人都沒指名成果；本文只寫他們說了什麼 |
| Altman：一萬個 agent 協作（[33:08](https://www.youtube.com/watch?v=oXqDllZfe5g&t=1988s)） | 最接近的官方說法：OpenAI 2026-09-08 Navier–Stokes 說明頁寫「the group that produced the Navier–Stokes resolution involved on the order of 10,000 concurrent agents」（[官方頁](https://openai.com/index/navier-stokes-solution/)），頁面未見獨立專家驗證；Altman 當場沒有指名是哪個成果 | 規模是 OpenAI 自述 |
| Altman：舊金山那群人說的「奇點前夕」是對的（[35:43](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2143s)） | 查不到 OpenAI 官方使用「eve of the singularity」；Altman 2025 年的文章〈The Gentle Singularity〉寫的是「We are past the event horizon; the takeoff has started」（[Altman 部落格](https://blog.samaltman.com/the-gentle-singularity)）。Torenberg 轉述舊金山說的是「RSI 前夕」，Altman 回應時說 singularity | 這是 Altman 的判斷，不是可驗證的事實 |
| Horowitz：墨西哥醫療支出占 GDP 2.5%、整體約為美國四十分之一（[44:27](https://www.youtube.com/watch?v=oXqDllZfe5g&t=2667s)） | 世界銀行：2023 年墨西哥衛生支出占 GDP 5.5%（美國 16.7%）；人均衛生支出墨西哥約 761 美元、美國約 13,473 美元，約 1/18（[世界銀行資料](https://api.worldbank.org/v2/country/MEX/indicator/SH.XPD.CHEX.GD.ZS?format=json)） | 方向成立，數字不採用 |

此外：Horowitz 轉述的 Demis（Hassabis）談話、Torenberg 說的 Stripe 約 1% 等花費比例（三個比例的分母也沒交代），都是口述，查不到公開的第一手出處；Torenberg 說的「美國在 AI 情緒上特別低」，公開調查的方向大致相符，但同樣偏低的國家不只美國（中國的確切數字未取得）；Altman 引的「財富×個人主義」散點圖，他自己說沒有驗證。Astra 一詞，影片裡沒講全名，依語境與 OpenAI 官方模型名推斷指 OpenAI 的 GPT-6 Astra。

## 重點結論

核心主張仍是第三節那道約束 AI 比人聰明多少、由產業共同訂的上限，現階段正與其他實驗室討論；他說這不必是永久上限。

他沒有說死的部分更值得留意：**上限怎麼訂、具體提案長什麼樣，他說還在擬**；他舉的數學證據是口頭舉例，沒有指名成果；對 agent 群、機器人與公眾情緒，他給的是方向與假設，不是已驗證的結論。讀他的話時，可以把它當成 **OpenAI 執行長現在怎麼想**，而不是現況報告。

## 製作說明

本導讀由 AI 模型完成，不是人類分析，未經人工逐句校稿：Claude Sonnet 5.5 統籌、撰稿，Claude Sonnet subagent 查證與審稿，Gemini 4 Hydrogen（agy）聽音校對與翻譯，Codex 審稿與生成封面、文藝復興兩張概念圖，其餘三張示意圖為手寫 SVG。字幕為機器產生，已用 agy 聽音逐段校對說話者與專名，但沒有逐句對照原音；本文不引用畫面資訊。譯文頁與播放器的翻譯同樣由 AI 完成。數字與官方說法的差異集中於第九節。

譯文頁與播放器：[繁中譯文頁](translation-zh.html)、[雙語播放器](player.html)。

## 來源清單

- 影片：[Sam Altman on What AI Could Make Possible Next（a16z，2026-12-06）](https://www.youtube.com/watch?v=oXqDllZfe5g)
- [OpenAI：Joint statement on transition to post-quantum cryptography（2026-12-02）](https://openai.com/index/joint-statement-post-quantum-cryptography/)
- [OpenAI：People must remain in control of the future（2026-11-30）](https://openai.com/index/people-must-remain-in-control-of-the-future/)
- [OpenAI：Perplexity and Intelligence（Jakub Pachocki，2026-11-22）](https://openai.com/index/perplexity-and-intelligence/)
- [Dwarkesh Patel：Anthropic & OpenAI should release their secret internal models（2026-12-02）](https://www.dwarkesh.com/no-internal-external-gap)
- [Anthropic：Discovering cryptographic weaknesses（2026-07-28）](https://www.anthropic.com/news/discovering-cryptographic-weaknesses)
- [Anthropic：Formalizing Fermat's Last Theorem（2026-09-04）](https://www.anthropic.com/research/formalizing-fermats-last-theorem)
- [OpenAI：On the Navier–Stokes Millennium Prize Problem（2026-09-08）](https://openai.com/index/navier-stokes-solution/)
- [Sam Altman：The Gentle Singularity（2025）](https://blog.samaltman.com/the-gentle-singularity)
- [世界銀行：衛生支出占 GDP（墨西哥）](https://api.worldbank.org/v2/country/MEX/indicator/SH.XPD.CHEX.GD.ZS?format=json)
