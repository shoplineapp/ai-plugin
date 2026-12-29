# 指標計算邏輯

所有金額欄位是物件，一律讀 `.dollars`。若本檔無法讀取，改用 SKILL.md 的規則並在畫面註明「計算邏輯未載入，數字可能與 Shoplytics 不同」。

## 期間

| 模式 | 範圍 | 比較 | 標籤 |
| --- | --- | --- | --- |
| 近 14 天（預設） | 含今天的 14 天；前 7 天與近 7 天（滾動，不是日曆週） | 同時點：前 7 天取到與今天相同的時刻（即 7 天前的同一時間） | 前 7 天／近 7 天，「vs 前 7 天」 |
| 月報（兩個完整月份） | 上上月 1 日 00:00 至上月最後一天 23:59:59（59–62 天），不含本月 | 整月比較：兩個月都已結束，直接比總額，不做同期截斷；兩個月天數不同時另附日均（總額 ÷ 該月天數） | 實際月份「M 月」，「vs M 月」（例「vs 10 月」） |
| 指定期間 | 品牌指定的一段時間（例「12/5–12/10」「上週」「11 月」；「本月」用下一列），最長 31 天 | 預設比緊鄰的前一段等長期間（例 12/05–12/10 比 11/29–12/04），天數相同直接比總額；含今天時截到同一時間點，見表下說明 | 實際日期「MM/DD–MM/DD」，「vs 前 N 天」 |
| 指定期間・上月同期 | 品牌說「本月」（本月 1 日到現在），或指定期間並明說「上月同期」 | 比上個月相同日期；含今天時比到「上月同一天、同一時間點」為止的累計（例 12/14 15:00 看本月：12/01–12/14 15:00 比 11/01–11/14 15:00）。上個月沒有的日期只算到上月最後一天結束（例 3/31 比 2/01–2/28），畫面註明兩邊天數，另附日均 | 「vs M 月同期」（例「vs 11 月同期」） |
| 近 7 天（降級） | 含今天的 7 天；只在 `response_fields` 不生效時使用（見 SKILL.md「欄位過濾與 token」） | 不做比較 | 近 7 天，不顯示「vs 前 7 天」 |

- 期間以台灣、香港時間（`+08:00`）界定，但**送進查詢的時間一律換成 UTC**（例：台灣 7/13 00:00 寫成 `2026-07-12T16:00:00Z`），避免 `+` 號在網址中被當成空白而丟掉時區。`+08:00` 只用於畫面顯示與建立優惠的 `start_at`／`end_at`。
- **比較期截到同一時間點**：分析期間含今天時，今天還沒過完，比較期的最後一天也只算到與資料時間相同的時刻，之後建立的訂單不算；不可拿今天的累計去比完整的一天。近 14 天、含今天的指定期間與上月同期都適用；KPI、業績趨勢、商品、會員、優惠、購物金與點數的比較數字用同一個截止時間。不含今天的期間與月報兩邊都是完整的日子，不截。
- **日均**（只在兩邊天數不同時附上）：總額 ÷ 天數；本期含今天時，日均只用到昨天為止的完整天數計算（分子分母都不含今天），今天的金額另外標「累計至 HH:MM」。
- **查詢截止時間 `created_before`**：分析期間含今天時（近 14 天、近 7 天、含今天的指定期間），一律用執行當下的時間換成 UTC，不用今天 23:59:59，避免把未來時間帶進查詢；月報、不含今天的指定期間與空狀態改看較早的雙週時（見 SKILL.md「無訂單」），用該期最後一天 23:59:59（`+08:00`）換成 UTC。畫面的「資料時間」與這個截止時間相同。
- 總筆數只看第一頁（不帶 `previous_id`）回傳的 `pagination.total_count`；帶 `previous_id` 的後續頁 `total_count` 會是 0。
- 指定期間最長 31 天，加上比較期間共不超過 62 天；超過時依 SKILL.md「超出期間」處理。說「月報／MoM」仍跑月報，不套用指定期間。
- 單次取得上限 62 天。月份邊界要正確處理（例如今天是 3/1、3/31、8/31、10/2）。

## KPI

KPI 四張卡只算**最近那一段**，▲▼ 是對前一段的變化：

| 模式 | 大數字 | ▲▼ 比較 |
| --- | --- | --- |
| 近 14 天（預設） | 近 7 天 | vs 前 7 天 |
| 月報 | 上月（例 11 月） | vs 上上月（例「vs 10 月」） |
| 指定期間 | 品牌指定的那段（例 12/01–12/14） | vs 前一段等長期間（「vs 前 N 天」）；「本月」與上月同期為「vs M 月同期」 |
| 近 7 天（降級） | 近 7 天 | 不比較 |

KPI 下方「成立 N 筆，已扣除已取消 N 筆（NT$X）」也只算最近那一段。

**各區塊看哪段期間**（最近那一段＝分析區間，前一段＝比較區間）：

| 區塊 | 期間 |
| --- | --- |
| KPI、會員 vs 非會員（回購率除外）、優惠套用次數統計、購物金與點數折抵 | 只算分析區間，並列出對比較區間的變化 |
| 商品變化 | 比較兩段（分析區間金額與變化 %） |
| 業績趨勢、訂單出貨狀態與待辦卡、回購率 | 看分析＋比較區間合計（回購率 7 天太短，用合計才有意義） |

變化的寫法同 KPI：張數用「多 N 張／少 N 張」，金額與每單平均用 %，占比用 pp；比較區間為 0 時寫「{比較區間}無…」（例「前 7 天未套用」「前 7 天未使用」），不算 %。

| 指標 | 計算 |
| --- | --- |
| 成交訂單總額 ★主數字 | Σ 有效訂單集合 S′ 中、建立於最近那一段的每張訂單目前的 `total.dollars`；**扣除已取消，保留未付款** |
| 有效訂單數 | S′ 的訂單數（以 `id` 去重） |
| 每單平均成交總額 | 成交訂單總額 ÷ 有效訂單數；分子分母都不含已取消，用同一次擷取、同一期間與幣別；分母為 0 時顯示「—」 |
| 有使用優惠的成交占比（自訂） | S′ 中至少套用一檔非回饋類優惠，或套用購物車加價購（判斷方式見「購物車加價購怎麼算」；主商品加購不算）的訂單金額加總 ÷ 成交訂單總額，以訂單為單位去重。贈品／加購類、定期購打折與折價都算非回饋類。只套用回饋類優惠（回饋類 `discount_type` 見「其他區塊的算法」的優惠方式）的訂單不算入分子；同時套用回饋類與非回饋類時算入。`promotion_items.promotion.discount_type` 缺值的優惠無法確認是非回饋類，不據以算入分子，並在提示框註明筆數 |

期間比較（vs 前 7 天、月報 vs M 月）：訂單數用絕對張數（「多 21 張 vs 前 7 天」）；金額與每單平均成交總額用 %（「+12% vs 前 7 天」）；比例用 pp（「佔比 +5pp」）。% 與 pp 一律用原始值計算（未四捨五入的金額、每單平均成交總額與占比），算完最後才四捨五入到整數；不可先把每單平均成交總額取整數、或先把占比四捨五入後再相減或相除。

## 計算集合 S（所有訂單類統計共用）

本 Skill 只能取得**目前的訂單快照**，取不到建單時的金額與跨期異動紀錄，因此不照 Shoplytics 依異動發生期間認列，所有數字都是快照估算。

S ＝ 分析期間內建立、符合下列條件的訂單：

1. 以 `created_after`／`created_before` 完整分頁取單，依 `id` 去重，並核對 `created_at` 落在期間內。
2. EC 來源：排除 `created_by` 為 `pos`、`shop_crm`、`import`、`openapi`；其餘都算 EC，包括 `shop`、`admin`、`sc`、`mc`、`sc_manual_order`、`post`，`created_by` 為 null 視為 `shop`。
3. 排除 `status` 為 `temp`、`removed`；**保留未付款與已取消訂單**。
4. 併單：**排除 `combined_to_order_id` 有值的併單來源單，保留合併後的新單**；拆單的母單與子單都計入，各按目前金額計算。
5. 按 `currency_iso` 分開計算，不同幣別不加總。

**有效訂單集合 S′** ＝ S 中目前 `status` 不是 `cancelled` 的訂單。除了「訂單出貨狀態」（要用完整的 S 分出已取消段落），KPI、業績趨勢、商品、會員、優惠、購物金與點數等所有金額與訂單數統計都用 S′。

- `combined_to_order_id` 必須用 `include_fields: ["combined_to_order_id"]` 要求回傳，並同時列在 `response_fields`（`items.combined_to_order_id`）。不帶 `include_fields` 時這個欄位不會出現且不報錯，**欄位缺漏不能當成沒有併單**：此時在提示框註明「無法確認併單，金額可能重複計算」。
- 一律用目前的 `total.dollars`，不另外加運費、不再扣折扣。目前金額已反映建單後的編輯，不再加編輯差額。
- 不扣退貨：訂單快照無法還原退貨金額與歷程，`order_delivery.status` 為 `returned` 也不能當成退貨金額。
- 不計算淨營業額，也不另外查本期取消、退貨單或訂單活動紀錄。
- 計算邏輯說明須寫明「快照估算、已扣除取消、未扣除退貨」，不得宣稱等於 Shoplytics。

## 欄位清單（`response_fields` 都要加 `items.` 前綴）

| 用途 | 欄位 |
| --- | --- |
| 識別與時間 | `id`、`order_number`、`created_at`、`status`、`created_by`、`combined_to_order_id`（須加 `include_fields`）、`currency_iso` |
| 金額 | `total`、`subtotal`、`order_discount` |
| 付款 | `order_payment.status`、`order_payment.payment_type`、`order_payment.name_translations`、`order_payment.paid_at` |
| 物流 | `order_delivery.status`、`order_delivery.platform`、`order_delivery.name_translations`、`order_delivery.shipped_at`、`order_delivery.arrived_at`、`order_delivery.collected_at`、`order_delivery.total` |
| 會員 | `is_guest_checkout`、`membership_tier_data`、`customer_id`（只用來算回購率，不輸出） |
| 商品 | `subtotal_items.item_type`（品項類型）、`subtotal_items.item_id`（商品 ID；與 `item_type` 一起分組）、`subtotal_items.item_data.promotion_id`（加購品所屬活動；只列到這一層，不取整個 `item_data`）、`subtotal_items.title_translations`、`subtotal_items.quantity`、`subtotal_items.total`、`subtotal_items.is_preorder`、`subtotal_items.preorder_note_translations` |
| 優惠（訂單內） | `promotion_items.discounted_amount`、`promotion_items.coupon_code`、`promotion_items.promotion.{id,title_translations,coupon_type,discount_type,requires_membership,first_purchase_only,whitelisted_tag_contents}` |
| 購物金與點數 | `user_credit`、`order_points`、`order_points_to_cash` |
| 分頁（不加 `items.` 前綴） | `pagination`（取 `total_count`；沒列時會被濾掉） |
| 優惠清單（`shopline_get_promotions`） | `id`、`title_translations`、`coupon_type`、`draw_from`、`codes`、`drew_coupon_count`、`use_count`、`discount_type`、`discount_on`、`extended_promotion_id`、`discount_amount`、`discount_percentage`、`first_purchase_only`、`requires_membership`、`whitelisted_tag_contents`、`membership_tier_id`、`status`、`start_at`、`end_at`、`created_at` |

- 不讀取顧客姓名、電話、Email、收件地址。
- 物流狀態一律讀 `order_delivery.status`（SHOPLINE 送貨狀態），**不讀** `delivery_status`（第三方物流回傳狀態）。
- 回饋類欄位（`earned_points`、`member_point_summary`、`auto_reward_credit_summary`）不算折抵。

## 其他區塊的算法

- **業績趨勢**：S′ 中每張訂單依 `created_at`（換成 `+08:00` 的日期）把 `total.dollars` 加到當天；近 14 天、近 7 天與指定期間每天一根柱子（指定期間比較期與本期並排，共最多 62 根），今天的數字是累計到資料時間為止，不納入峰值判斷；月報把每日數字再加總成每週一根：每週為週一到週日，第一週從上上月 1 日算到第一個週日，之後每週完整 7 天、跨月不切開，最後一週算到上月最後一天；最高週只比完整 7 天的週。月報另算兩個月各自的總額與日均（總額 ÷ 該月天數）。附一句判讀（例「週末強、平日弱」；月報以兩個月的總額比較，天數不同時一併看日均）。版面依 report-layout.md「業績趨勢變化」。
- **商品變化**（只用 S′）：只算 `subtotal_items.item_type` 為 `Product`（一般商品）、`ProductSet`（組合商品）、`CustomProduct`（自訂商品）、`AddonProduct`（加購品，購物車加價購與主商品加購都統一叫加購品；顧客以加購價實際付錢，金額已計入商品小計）的品項，排除贈品（`Gift`，金額通常為 0）；遇到其他沒列出的 `item_type` 一樣不列入，並在提示框註明「有 N 筆品項類型未知，未列入商品排行」。分組方式：
  - 有 `item_id` 的品項（一般商品、組合商品、加購品）依 `item_type`＋`item_id` 分組加總 `subtotal_items.total`（組合商品與一般商品的 ID 來自不同的表，要一起看才不會撞號）。加購品與同一商品的一般售出分開列，名稱後加「（加購品）」。
  - `item_id` 為空的品項（自訂商品，例如手動建單時臨時加入的「客製刻字服務」）沒有商品主檔，依 `item_type`＋顯示名稱分組（顯示名稱的取法見下一點，沒有繁中名稱時用英文或其他語言的名稱分組），名稱後加「（自訂商品）」；不可把所有自訂商品合併成一個商品。
  - 顯示名稱：`title_translations` 依序取 `zh-hant`、`en`、`zh-cn`，再取其他任一個有填的語言；全部空白才顯示「(未命名)」（和優惠名稱的取法相同）。有 `item_id` 的品項，名稱只用來顯示，不用來分組。同一組（同 `item_type`＋`item_id`）在不同訂單的名稱不同時（例如商品改過名），以 `created_at` 最新那筆訂單的名稱為主。探測時整批都沒有回傳 `item_id` 才全部改用顯示名稱分組，並在畫面註明「商品改名或同名商品可能被拆開或合併」。
  - 近 7 天 vs 前 7 天（月報為上月 vs 上上月）算 %，取竄升與下滑。**% 比的是該商品的銷售總金額**（該商品在該期間所有訂單的 `subtotal_items.total` 加總，未扣整筆訂單的折扣、不含運費），不是件數或訂單數；前 7 天有銷售、近 7 天沒有銷售時為 ▼100%。**竄升依上升 % 由大到小、下滑依下降 % 由大到小排序**，用未四捨五入的 % 比較，不依減少或增加的金額排序。本期沒有銷售的商品都是 ▼100%，最多列 3 個，最近賣出的排前面，其餘只在表下寫個數（寫法見 report-layout.md）。比較期金額為 0、本期有銷售的商品不算 %，變化寫「{比較期間}無銷售」（例「前 7 天無銷售」「10 月無銷售」「前 14 天無銷售」「11 月同期無銷售」），歸在竄升，排在有 % 的商品之後，彼此依本期金額由高到低。加購品金額通常較小，不和其他商品搶名次：本期有賣出加購品時另外列出，依本期金額由高到低最多 3 個。前 7 天（月報為上上月）無資料時改為「當年度」熱銷排行（當年度＝今年 1 月 1 日 00:00（`+08:00`）到現在）。下滑商品是促銷候選。
  - **當年度熱銷排行的取法**：用 `shopline_get_orders` 以 `created_after`＝今年 1/1 分頁取得，`include_fields` 為 `["combined_to_order_id"]`，`response_fields` 只留 `items.id`、`items.status`、`items.created_by`、`items.combined_to_order_id`、`items.subtotal_items.item_type`、`items.subtotal_items.item_id`、`items.subtotal_items.title_translations`、`items.subtotal_items.quantity`、`items.subtotal_items.total`、`pagination`，`per_page` 取 250；`items.id` 是翻頁用的（下一頁的 `previous_id` 帶上一頁最後一筆的 `id`），不是顧客個資。套用計算集合 S 的來源與併單規則，另排除 `status` 為 `cancelled` 的訂單，依 `item_type`＋`item_id` 加總 `subtotal_items.total`（品項類型、分組與名稱規則同商品變化：加購品列入、贈品排除，自訂商品依名稱分組），取前 5 名。
  - **筆數上限**：先用 `per_page` 為 1 探測 `pagination.total_count`；今年超過 2,000 筆時不拉整年，改看月報範圍（上上月 1 日至上月最後一天），並在畫面註明「訂單量大，改看最近兩個完整月份」，避免耗時與耗 token。
  - 這個整年查詢只用來做商品與優惠的當年度排行，是 62 天上限的例外；只取排行所需欄位，不取顧客資料。畫面標示「當年度（1/1–今天）」。
- **會員 vs 非會員**（只用 S′）：`is_guest_checkout` 為 false 是會員，有 `membership_tier_data` 時取等級名稱。回購率以外都只算分析區間，並各列對比較區間的變化（訂單數張數差、訂單占比與成交總額占比 pp、每單平均成交總額 %），寫法見 report-layout.md「會員 vs 非會員」。報訂單占比、成交總額占比、每單平均成交總額（該群成交訂單總額 ÷ 該群有效訂單數，與 KPI 的每單平均成交總額算法相同）、回購率（看分析＋比較區間合計，表頭標「回購率（14 天）」，月報與指定期間寫實際天數；群組內 ≥ 2 筆訂單的顧客數 ÷ 群組顧客數，會員與非會員都依 `customer_id` 比對；`customer_id` 只用來比對，不輸出）。部分訂單沒有 `customer_id` 時只用有 ID 的訂單計算，表後註明「N 筆訂單沒有顧客 ID，未列入回購率」；群組內全部都沒有 ID 時寫「—」。
- **優惠套用統計**（只用 S′）：只算分析區間，每檔另列套用次數對比較區間的張數差（比較區間沒有套用寫「{比較區間}未套用」）。逐檔套用次數＝含該檔的訂單數；**帶動成交總額＝Σ 使用該檔訂單的 `total.dollars`**（一單多檔會重複計入，各列加總可大於整體，回饋型優惠最明顯，表下註記）；佔全部訂單。折扣成本＝Σ `discounted_amount.dollars`，選配欄位，不等於帶動成交總額。
  - **優惠套用次數統計以訂單上有套用的優惠計算**：分析區間或比較區間的訂單有套用就列入表格（領取券也一樣，不看優惠目前的狀態），兩段都沒有套用的不列。唯獨領取券，只要效期在分析區間內，另在表格下方提醒（見「領取券提醒」）。列出哪些優惠、套用次數與帶動成交總額，都從訂單的 `promotion_items`（購物車加價購從加購品的活動 ID）展開；優惠清單只用來補方式、對象、狀態與領取數。`use_count` 是累計數，可能和查得到的訂單數不同，不得用來推算本期次數、訂單或金額。
  - 優惠方式以優惠清單（promotion）的欄位為準，不用訂單內記錄的 `coupon_type`（舊訂單可能和優惠清單不一致）。依序判斷：
    1. `draw_from` 有值（等同 `apply_method` 為 `coupon`，優惠代碼類）：`coupon_code` → 優惠代碼－輸入代碼（後面接 `codes[0]`；`codes` 為空時不接）；`coupon_center` → 優惠代碼－領券中心；`coupon_link` → 優惠代碼－連結發券。後兩種合稱領取券。
    2. `draw_from` 為空、`coupon_type` 為 `draw` → 領取券（分不出領取方式）。
    3. `apply_method` 為 `affiliate_campaign` → 分潤活動。優惠清單不回傳 `apply_method`，改用 `shopline_search_promotions` 帶 `apply_method` 為 `affiliate_campaign` 取得 ID 清單比對；是否算回饋類仍看 `discount_type`。
    4. 其餘為自動套用（`apply_method` 為 `auto_apply`）：`discount_type` 屬贈品／加購類 → 自動・贈品／加購；屬回饋類 → 自動・回饋型；其他 → 自動套用。
    - 贈品／加購類 `discount_type`：`gift`（滿額贈）、`subscription_gift`（定期購送贈品）、`bundle_` 開頭且以 `_gift` 結尾（買就送）、`addon` 且 `discount_on` 為 `order`（購物車加價購；`discount_on` 為 `item` 的主商品加購不算優惠活動）。這類優惠列入優惠排行，也算入「有使用優惠的成交占比」。顧客沒有直接少付錢：贈品的 `discounted_amount` 為 0；加購價與原價的差額不另列折扣（加購品以加購價計入商品小計）。
    - **購物車加價購怎麼算**：活動不會出現在訂單的 `promotion_items`，改從加購品記錄的活動 ID 查：
      1. 取訂單中 `item_type` 為 `AddonProduct` 的品項，讀 `subtotal_items.item_data.promotion_id`。
      2. 用這個 ID 對優惠清單；清單裡沒有時用 `promotion_ids` 補查一次。
      3. 只算 `discount_type` 為 `addon` 且 `discount_on` 為 `order` 的活動（購物車加價購）。`discount_on` 為 `item` 是主商品加購，不算優惠活動，不列入排行，也不算入有使用優惠的成交占比。
      4. 一檔購物車加價購會拆成一檔主活動加數檔子活動（每個加購品一檔）。`extended_promotion_id` 有值時以它為主活動 ID，沒有值時用自己的 `id`；依主活動 ID 合併成一列，顯示主活動目前的名稱。
      5. 套用次數＝含該主活動加購品的訂單數（同一張訂單買多個加購品只算 1 次），帶動成交總額＝這些訂單的 `total.dollars` 加總。
      6. 讀不到活動 ID 或查不到活動時，不猜名稱、不列入排行與占比，表後註明「N 筆加購品查不到活動，未列入優惠統計」。
    - 回饋類 `discount_type`（消費後才給點數或購物金，不算有使用優惠的成交）：`point_reward`、`earn_purchase_points`、`credit_reward`、`member_point_redeem_gift`。
    - 定期購打折與折價（`subscription_` 開頭、不是 `subscription_gift`，例如 `subscription_amount`）是顧客結帳時真的少付錢的折扣，歸「自動套用」，算入有使用優惠的成交占比。
  - 對象：會員（`requires_membership`）、指定等級（`membership_tier_id`）、標籤名稱（`whitelisted_tag_contents`）、首購限定（`first_purchase_only`）、全部；不顯示適用通路。
  - **優惠狀態**一律用 `shopline_get_promotions` 回傳的 `status`、`start_at`、`end_at` 判斷（時間為 UTC，與現在時間比較），不憑名稱或印象猜：
    - 草稿：`status` 為 `draft`。
    - 進行中：`status` 為 `active` 或 `hidden`（隱藏；會員等級專屬優惠多為 `hidden`，表中狀態標「隱藏」），`start_at` 不晚於現在，且 `end_at` 為空或晚於現在。
    - 已上架、尚未開始：`status` 為 `active` 或 `hidden`，`start_at` 晚於現在。
    - 已結束：`status` 為 `active` 或 `hidden`，`end_at` 不晚於現在。
    - 其他 `status` 值照原值標示，不歸入以上任何一類。
  - 領取券使用率 ＝ `use_count` ÷ `drew_coupon_count`；兩者是目前的累計數（訂單取消時會扣回，不是只增不減），不得寫成本期數字。
  - **領取券提醒**（只寫在表格下方，不列進表格）：
    - 效期在分析區間內的領取券都算進提醒，不論有沒有訂單套用：`status` 為 `active` 或 `hidden`，`start_at` 為空或不晚於分析區間最後一刻，且 `end_at` 為空或不早於分析區間第一刻（效期和分析區間有重疊就算）。分析區間開始前已到期、分析區間結束後才開始、草稿的券都不寫，也不計入檔數。
    - 每檔只歸一類，四類加總＝總檔數：領了沒用、使用率偏低、還沒有人領取（領取為 0）、其餘已有人使用。
    - 領了沒用：領取大於 0、使用為 0。使用率偏低：領取滿 10 張、使用大於 0 但使用率低於 10%。附一句診斷（門檻？效期？入口？到期前推播）。寫法見 report-layout.md。
  - **近 14 天或月報期間無優惠資料時，改用「當年度」熱門套用排行榜**（當年度＝今年 1 月 1 日 00:00（`+08:00`）到現在）。分子與分母都從拉取的訂單計算，不用其他查詢回傳的筆數，也不用優惠清單的 `use_count`：
    1. **取得訂單**：用 `shopline_get_orders` 分頁拉當年度訂單，做法與筆數上限同「當年度熱銷排行的取法」（今年超過 2,000 筆時改看最近兩個完整月份並註明）；`response_fields` 再加 `items.total`、`items.currency_iso`、`items.subtotal_items.item_data.promotion_id`、`items.promotion_items.promotion.id`、`items.promotion_items.promotion.title_translations`、`items.promotion_items.promotion.discount_type`。商品也要看當年度時共用同一次拉取，不重複拉。
    2. **訂單範圍**：套用有效訂單集合 S′ 的規則，排除 POS、匯入等非網店訂單、併單來源單與已取消訂單，保留未付款。
    3. **當年度套用次數**：S′ 中含該檔的訂單數；購物車加價購依「購物車加價購怎麼算」計入，主商品加購不列入。
    4. **佔全部訂單**：套用次數 ÷ 同一批 S′ 的訂單數。一張訂單可套用多檔，各列加總可大於 100%，表後註明。
    5. **排序與列數**：依套用次數由多到少取前 5 檔；`帶動成交總額`＝這些訂單的 `total.dollars` 加總。優惠方式、對象與狀態用優惠清單補上。
    6. **範圍標示**：表格標題或副標寫「當年度（1/1–今天）」，並註明次數是訂單數、不含 POS 等非網店訂單。拉取中斷時不輸出排行，說明原因。這段期間也沒有訂單套用優惠時，寫「今年沒有訂單套用優惠」（改看最近兩個完整月份時，寫該期間）。
  - 優惠名稱依序取 `zh-hant`、`en`、`zh-cn`，再取其他任一個有填的語言；全部空白才顯示「(未命名)」。
- **購物金與點數折抵**（只用 S′）：只算分析區間；每列另列「vs 比較區間」：使用訂單的張數差、折抵金額的 %（比較區間沒有使用時寫「{比較區間}未使用」）。`user_credit.dollars` > 0 視為使用購物金；`order_points` > 0 視為使用點數，折抵額為 `order_points_to_cash.dollars`。各列使用訂單、每單平均成交總額（使用該項折抵的訂單成交總額 ÷ 使用訂單數）、折抵金額、每張訂單平均折抵、佔全部訂單。與成交訂單總額的計算無關，只呈現兌換情形。欄位不存在時整卡省略，不補 0。

## 格式

- 幣別：TWD → NT$、HKD → HK$，無法判斷預設台幣，每一處金額都套用，不同幣別不加總。
- 所有金額一律寫完整金額加千分位（例 NT$54,000），不用「萬」也不用 k，圖表標籤、商品與優惠列也一樣。
- 每個日期帶星期，例 07/13（一）。
