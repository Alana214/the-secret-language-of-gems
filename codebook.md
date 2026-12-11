# Codebook v2.6 | 寶石象徵意義與翻譯研究分類手冊

From Feng Shui to Crystal Healing: A Cross-Cultural Study of Gemstone Symbolism and Translation

Status: consolidated coding framework, 11 December 2026; student-approved decisions on 18 theme labels and seven correspondence cases. Bibliographic records verified by the student. / 統一編碼準則；學生已確認18條分類及7條翻譯模式個案，文獻書目已由學生核實。

## Scope / 範圍
Unit: one existing bilingual corpus entry; retain its ID, wording and URLs. The six themes are project-specific operational categories. / 每條雙語語料為一個單位，保留編號、原文及網址。六類為本研究自訂操作框架。

| Code | Definition / 定義 | Decision rule / 判斷規則 | Theory source / 理論依據 | Positive / 正例 | Negative / 反例 | Boundary / 邊界 |
|---|---|---|---|---|---|---|
| LR Love & Relationships 愛情與人際關係 | Romantic and social bonds, friendship and family. 愛情、友情、家庭及社交聯繫。 | Interpersonal relationship is the main outcome. 以人際關係為主要功能。 | Schwartz 1992: benevolence; Ryff 1989: positive relations | #605 attracting romance — 招桃花 | #90 uplift mood — 提升人們的情緒 (HW) | #105 fostering social connections — 開拓人脈: LR; WS secondary only if occupational context supports it. 人際優先，事業須有語境支持。 |
| WS Wealth & Success 財富與成就 | Financial prosperity, career, status and achievement. 財富、事業、地位與成就。 | Explicit financial or external achievement. 明確指向財務或外在成就。 | Schwartz 1992: achievement, power | #430 legitimate wealth — 正財 | #143 Courage — 堅定的勇氣 (WG) | #666 increasing fortune — 增加財運: WS in Chinese, English potentially PL; record divergence. 中文明確財運，英文可能泛指運勢。 |
| PL Protection & Luck 守護與運勢 | Protection from external harm and general luck. 外在防護與一般好運。 | Explicit protection or unspecified luck. 明確防護或未指定領域的好運。 | Schwartz 1992: security | #239 protect the home — 保護家宅平安 | #430 legitimate wealth — 正財 (WS) | #655 sense of security — 安全感: HW for psychological feeling; PL for external protection. 心理感受與外在防護分開。 |
| HW Healing & Well-being 療癒與身心健康 | Claimed physical and emotional well-being, comfort and recovery. 身心健康、舒適及恢復的宣稱。 | Bodily or psychological state is the outcome. 以身體或心理狀態為主要功能。 | Grad 2002; Ryff 1989 | #90 uplift mood — 提升人們的情緒 | #251 balancing the Five Elements — 平衡五行 (SC) | #617 tranquility, freshness, and communication — 平靜、清新和溝通: HW provisionally, using the first explicit function when none is dominant. 無主次時暫取首個明確功能。 |
| WG Wisdom & Personal Growth 智慧與自我成長 | Cognitive abilities, creativity, confidence and character. 認知、創意、自信及性格成長。 | Personal ability or character rather than health or external success. 個人能力而非健康或外在成就。 | Schwartz 1992: self-direction; Ryff 1989: personal growth | #143 Courage — 堅定的勇氣 | #90 uplift mood — 提升人們的情緒 (HW) | #96 Strength and resilience — 力量和堅毅: WG for character, HW for bodily recovery. 性格堅毅與身體力量依語境區分。 |
| SC Spirituality & Cultural Beliefs 靈性與文化信仰 | Religion, spiritual energy, cultural systems and rituals. 宗教、靈性能量、文化體系及儀式。 | The cultural system or ritual is the central focus. 文化體系或儀式為核心。 | Geertz 1973; Schwartz 1992 | #251 balancing the Five Elements — 平衡五行 | #605 attracting romance — 招桃花 (LR) | #559 Romance & Networking Sector — 桃花位: SC primary, LR secondary. 方位優先，愛情次要。 |

## Coding protocol / 編碼規則
1. Check eligibility and alignment first. Bare names or physical descriptions without symbolic context: N/A if clearly outside scope; REVIEW if uncertain. 先判斷是否符合研究範圍及雙語對應；確定不合者標記 N/A，證據不足標記 REVIEW。
2. Read both versions and available context. Explicit cultural system/location labels take SC; explicit outcomes take their relevant theme even when culturally worded. 閱讀雙語及上下文；文化體系或方位優先 SC，明確功效按功能分類。
3. One primary theme and optional secondary themes; use dominant contextual meaning, then first explicit theme in English file order only as a reproducible fallback, flag ambiguity. 一個主要類別，可有次類；無主次時暫按英文首個明確意義，標記為 REVIEW。
4. If languages diverge, record category_en/category_zh separately when supported; shared primary is a display convention, not evidence of cultural frequency differences. 雙語歧義另記各語言分類，總表主類不等於文化差異統計。
5. human_checked records student source verification: Yes = student-verified; No = not yet student-verified. Coding uncertainty is recorded separately. human_checked 記錄學生人工核對狀態：Yes 為已核對，No 為尚未核對；分類疑問另行記錄。

## Translation patterns / 翻譯對應模式
| Code | Definition and rule / 定義與規則 | Pilot example / 試行例 |
|---|---|---|
| EQ | Core meaning equivalent, not necessarily literal. 核心語義一致，不要求逐字。 | #90 uplift mood — 提升人們的情緒 |
| CA | Culture-specific counterpart; cultural reference is central. 文化特定對應表達。 | #605 attracting romance — 招桃花 |
| EX | One version makes an implicit/general meaning more specific; record side. 一方將隱含或概括意義具體化，記錄語言側。 | #666 increasing fortune — 增加財運 (ZH more specific) |
| RD | One version has less semantic information; record side; distinguish from EX by context, use only one primary label. 一方資訊較少，記錄語言側，依上下文與 EX 區分。 | No unambiguous historical pilot example; see current examples below. 原試行無明確例子，見下方現行例子。 |
| SS | Core meaning changes, not just detail or cultural wording. 核心語義改變。 | No unambiguous historical pilot example; see current examples below. 原試行無明確例子，見下方現行例子。 |

Direction unknown: labels describe bilingual relations, not translator intent. If unclear, mark review; EX/RD cannot establish actual addition or omission without source direction. CA takes priority over equivalent wording when a culture-specific concept is central; SS takes priority when core meaning diverges. / 翻譯方向未明，僅描述對應關係；不推斷譯者意圖。若核心意義改變優先 SS，文化特定對應優先 CA，無法判定則歸入 REVIEW。

## Revision log / 修訂紀錄
Pilot file: gemstone_pilot_25.csv; prior recorded sampling method random.Random(42).sample(rows,25). Verified by the student. / 依既有試行表及其記錄的抽樣方法，學生已核對。

| v1.0 issue / 問題 | v1.1 decision / 修訂 | Evidence / 例 |
|---|---|---|
| Overlap between ritual and outcome / 儀式與功效重疊 | Explicit location/system SC; outcome separately / 方位與體系優先 SC | #559, #229, #226 |
| Protection vs emotional state / 防護與情緒重疊 | Distinguish external threat from subjective feeling / 區分外在威脅與心理感受 | #655 |
| Multiple themes / 多重意義 | Primary plus secondary; fallback flagged / 主次分類及暫定規則 | #617, #28 |
| Bare nickname / 單純別稱 | Eligibility review instead of forced SC / 不強行分類 | #575 flower of the desert — 沙漠之花 |
| Different specificity / 雙語具體程度不同 | Record language-side meaning and pattern / 記錄語言側差異 | #666 |

Pilot revision: #575 was subsequently classified as N/A. / 試行修訂：第575條最終歸為 N/A。

## Bibliography / 參考書目

- Baker, Mona. 2011. *In Other Words: A Coursebook on Translation*. 2nd ed. London and New York: Routledge. https://doi.org/10.4324/9780203832929.
- Bruun, Ole. 2008. *An Introduction to Feng Shui*. Cambridge: Cambridge University Press.
- Geertz, Clifford. 1973. *The Interpretation of Cultures: Selected Essays*. New York: Basic Books.
- Grad, Frank P. 2002. “The Preamble of the Constitution of the World Health Organization.” *Bulletin of the World Health Organization* 80 (12): 981–84.
- Kunz, George Frederick. 1913. *The Curious Lore of Precious Stones*. Philadelphia and London: J. B. Lippincott. https://library.si.edu/digital-library/book/curiousloreprec00kunz.
- McClean, Stuart. 2013. “The Role of Performance in Enhancing the Effectiveness of Crystal and Spiritual Healing.” *Medical Anthropology* 32 (1): 61–74. https://doi.org/10.1080/01459740.2012.692741.
- Newmark, Peter. 1988. *A Textbook of Translation*. New York: Prentice-Hall International.
- Ryff, Carol D. 1989. “Happiness Is Everything, or Is It? Explorations on the Meaning of Psychological Well-Being.” *Journal of Personality and Social Psychology* 57 (6): 1069–81. https://doi.org/10.1037/0022-3514.57.6.1069.
- Schwartz, Shalom H. 1992. “Universals in the Content and Structure of Values: Theoretical Advances and Empirical Tests in 20 Countries.” *Advances in Experimental Social Psychology* 25: 1–65. https://doi.org/10.1016/S0065-2601(08)60281-6.
- Sung, Shih-Hsiang. 2014. “The Flowing Materiality of Crystal: A Global Commodity Chain of Fengshui Objects from Brazil, China to Taiwan.” PhD diss., University of Pittsburgh.
- Teidearu, Tenno. 2019. “The Practice of Wearing Crystals in Contemporary New Spirituality in Estonia: Supporting Oneself in Everyday Life.” *Journal of Ethnology and Folkloristics* 13 (1): 131–54. https://doi.org/10.2478/jef-2019-0007.

The six themes draw conceptually on Schwartz, Ryff, Geertz and Grad; the five correspondence labels are project-specific operational definitions informed by Baker (2011) and Newmark (1988), not their published taxonomy. Bruun, Kunz, Sung, Teidearu and McClean provide subject background. The cited literature is used as conceptual and cultural background, not as evidence of clinical efficacy. / 六類參考價值觀、心理福祉、文化象徵及健康概念；五種模式參考 Baker 與 Newmark，並非照搬其分類。其餘五項提供專題背景。相關文獻作為理論及文化背景，而非臨床療效證據。

## Binding clarifications / 統一準則（如與前文衝突，以本節為準）
- Eligibility: N/A for established out-of-scope material; REVIEW for insufficient evidence. Neither is a seventh theme. / 已確認不適用用 N/A，證據不足用 REVIEW，均非第七類。
- Dominant meaning first; if genuinely coequal, first explicit eligible function in English order for shared primary only. Record fallback; independently code each language using its own order and context. Secondary themes must be explicit and unique. / 核心意義優先，無主次時總表按英文首個明確功能，記錄此規則；各語言獨立判斷，次類不得重複。
- LR: interpersonal love, family, friendship and social bonds; self-compassion and self-love HW unless context establishes another outcome. / 人際愛情家庭友情；自愛及自我關懷通常 HW。
- WS: financial, career, status or external achievement; domain-specific luck follows domain (wealth WS, romance LR). General luck PL. / 財運 WS、桃花運 LR、一般好運 PL。
- PL: external protection and prevention, including disease prevention; existing illness treatment HW. Subjective security HW. / 外在防護及預防疾病 PL，治療及安全感 HW。
- HW: physical and emotional state, recovery, inner peace, physical vitality. WG: cognitive skills, confidence, creativity, character and personal development. Mental clarity WG unless relief of distress is central. / 身心狀態 HW；認知、自信、品格及成長 WG。
- SC: explicit religious/metaphysical system, ritual, location or concept; do not assign merely because the website discusses feng shui. Spiritual energy SC, physical vitality HW, unspecified energy REVIEW. Purity and abundance require context. / 宗教靈性體系、儀式、方位 SC；不能按網站主題直接分類。純潔、豐盛及未限定能量依語境。

### Translation correspondence / 翻譯對應
Apply SS > CA > EX > RD > EQ, with REVIEW whenever evidence is insufficient. / 優先次序 SS、CA、EX、RD、EQ；證據不足 REVIEW。
- SS: substantive change in concept, action, outcome or referent. #104 boost confidence / 展現自信. Minor natural wording differences are not SS.
- CA: culturally specific counterpart with broadly compatible function. #605 attracting romance / 招桃花. Shared cultural terminology alone is not CA.
- EX: compatible specification of an implicit or general concept. #666 increasing fortune / 增加財運 (ZH more specific, classification depends on context).
- RD: absence of an independently meaningful component, not merely shorter wording. #271 Counters petty people and negative influences / 化解小人 (candidate: ZH less explicit about negative influences; classification depends on context).
- EQ: equivalent core meaning, including idiomatic paraphrase. #90 uplift mood / 提升人們的情緒.
- EX and RD are descriptive distinctions: specification versus missing independent component, not evidence of actual addition or deletion. Record EN/ZH side, evidence and uncertainty. Unknown translation direction remains unknown. / EX 與 RD 分別指概念具體化與獨立信息缺失，不推斷翻譯方向或意圖。

### Statistics / 統計
One primary theme and one primary correspondence label per eligible entry; exclude N/A and REVIEW from theme denominator. Report unresolved counts. Secondary-theme counts may exceed entry totals. Pattern statistics use valid pattern labels, separately report provisional status and terminology scope. Bilingual comparison uses paired eligible entries with independently assigned language codes; language is not a proxy for culture. / 主類及模式各只計一次；主題分母排除 N/A、REVIEW；次類可多計；模式另報暫定狀態；雙語比較不等於兩種文化的獨立樣本。

### Optional discourse layer / 額外話語分析（尚未編碼）
SYM symbolic association 象徵聯想; BEL attributed belief 信念轉述; EFF efficacy claim 功效宣稱; RIT ritual instruction 儀式指引; DIS disclaimer 功效限制. Code only with sufficient sentence context; REVIEW otherwise. This is separate from the six themes and is not a verified measure of commercial intent or actual efficacy. / 只在完整語境支持時編碼，否則歸入 REVIEW；不代表商業意圖或真實療效。

### v2.0 revision record / 修訂紀錄
Consolidated eligibility, theme boundaries, independent bilingual coding, EX/RD distinction, denominator rules and optional discourse analysis after the 666-entry pair review. The existing 25-entry pilot is retained as historical evidence, not a new v2.0 pilot. No corpus labels were changed in this framework-only revision. / 統一上述規則，保留原25條試行紀錄；本次未重新試行或改動語料標註。

## v2.1 revision record / 最新修訂紀錄

Current corpus / 現行語料庫: `corpus.csv` (website V64). / 網站 V64 語料庫。

### Student-approved theme decisions / 學生確認分類

| ID | English | 中文 | Primary |
|---|---|---|---|
| 19 | The lotus flower, rarity, exceptionality | 蓮花、稀有、非凡 | N/A |
| 44 | Spring | 春季 | N/A |
| 87 | Natural forces | 自然力量 | SC |
| 88 | Transformation | 變幻 | N/A |
| 89 | Endless possibilities | 無盡的可能性 | WG |
| 109 | keen sense of beauty | 對美有靈敏的觸覺 | N/A |
| 110 | balance life and work | 平衡生活與工作 | N/A |
| 140 | Unconquerable and indestructible | 堅不可摧 | N/A |
| 198 | king of stones | 國王之石 | WS |
| 216 | like a magnifying glass | 像放大鏡一樣 | N/A |
| 245 | Crystals are precious gemstones gifted by nature. | 水晶是大自然饋贈的寶石。 | N/A |
| 425 | high mountain sanctuaries | 高山聖域 | SC |
| 428 | crystal companions | 水晶夥伴 | N/A |
| 520 | positive nourishment | 正面滋養 | HW |
| 523 | sage | 鼠尾草 | N/A |
| 526 | natural frequencies | 天然頻率 | SC |
| 575 | flower of the desert | 沙漠之花 | N/A |
| 577 | stone of the ocean | 海洋之石 | N/A |

### Approved correspondence decisions / 已確認翻譯模式

| ID | English | 中文 | Before | After | Rationale / 理由 |
|---|---|---|---|---|---|
| 148 | Conceive | 就能懷孕 | EX | EQ | Equivalent conception / 懷孕概念一致 |
| 205 | the flow of “qi” and “energy” within the space influencing us | 空間中「氣」與「能量」的流動在影響著我們 | RD | EQ | Core information retained / 核心信息保留 |
| 239 | protect the home | 保護家宅平安 | EX | EQ | Compatible idiomatic protection / 自然守護表達 |
| 292 | Supports career advancement | 助事業 | RD | RD | Career advancement less explicit in ZH / 中文升遷信息較少 |
| 504 | currently single | 正處於感情空窗期 | EX | EQ | Idiomatic equivalent / 慣用對應 |
| 610 | attracting wealth | 招正財 | EX | CA | Culture-specific wealth term / 正財文化概念 |
| 624 | symbolic meanings | 功效寓意 | EX | SS | Efficacy concept introduced in ZH / 中文涉及功效概念 |

EX retains its existing code and name, with its operational definition limited to semantic specification. No translation direction is inferred. / 保留原代碼及名稱，操作定義限定語義具體化，不推斷方向。

### Current statistics / 現行統計

| Primary theme | Count | % of 622 |
|---|---:|---:|
| SC | 230 | 36.98% |
| HW | 97 | 15.59% |
| WG | 97 | 15.59% |
| LR | 89 | 14.31% |
| WS | 69 | 11.09% |
| PL | 40 | 6.43% |

N/A: 44; REVIEW primary: 0; total: 666. Human source checks: 300/666 (45.05%); classification approval is not source verification. / 人工分類確認不等於原文核對。

| Pattern | Count | % of 666 |
|---|---:|---:|
| EQ | 539 | 80.93% |
| CA | 60 | 9.01% |
| SS | 43 | 6.46% |
| EX | 21 | 3.15% |
| RD | 3 | 0.45% |

These are current recorded labels, not fully context-validated findings. The original 25-entry pilot remains historical; no new pilot or discourse-layer coding was performed. / 統計為現行標註，並非全面語境驗證結果；未重新試行25條或完成話語層編碼。

## v2.2 revision record / 修訂紀錄

Removed the unlisted theoretical citation from PL; Schwartz (1992), security, remains its conceptual basis. No coding rules, examples or corpus labels were changed. / 移除 PL 未列入參考書目的理論引註，保留 Schwartz（1992）的安全價值作為概念依據；分類規則、例子及語料標註不變。

## v2.5 synchronization / 同步紀錄
Restored the reviewed classification snapshot, retained 300 student source checks, and recorded the four corpus-wide collection dates: 2026-12-02, 2026-12-03, 2026-12-10, 2026-12-11. Individual retrieval dates are not known. / 恢復已審查分類版本，保留300條人工原文核對，記錄全庫四個收集日期；未分配個別語料日期。

## v2.6 final synchronization / 最終同步
Entry 100: Chinese wording corrected to 永恆的愛情 by the student; EQ and LR unchanged. No new independent source verification or recoding was performed. / 第100條中文由學生更正為「永恆的愛情」；EQ及LR不變，未新增獨立原文核對或重新編碼。
Semantic equivalence describes pair-level meaning, not identical cultural beliefs. Cultural adaptation concerns culturally specific framing; semantic shift concerns changes in meaning or emphasis. Interpretive discussion of cultural transmission, symbolic value and efficacy does not constitute a new coding layer. / 語義對等指雙語配對的詞義對應，不代表文化信仰相同；文化調適涉及文化特定表達，語義轉變涉及意義或重點改變。文化傳播、象徵價值及功效的分析並非新增編碼層。
Network counts use recorded gemstone labels and primary themes, without merging aliases or counting secondary themes. / 網絡按現有寶石標籤及主要主題計算，不合併異名或計算次要主題。
