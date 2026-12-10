# 小学校教員による生成AIの校務・授業準備活用（教員側の利用、2023–2026）

> 調査方法についての注記: このセッションでは WebFetch が使えなかった（mext.go.jp、news.mynavi.jp などが「ENOTFOUND」になり、ネットワーク許可リストの外）。そのため、以下の内容はすべて WebSearch の結果に出たスニペットと要約に基づいており、PDF本文は読めていない。数値はスニペットの文言どおりに引用している。統合段階で掲載する場合、とくに重要な数値は一次資料のPDFで確認してほしい。スニペットからしか確かめられなかった項目には「(snippet)」と付けた。

## 1. 記録されている具体的な教員の利用場面（学級通信、所見、授業案、テスト、保護者向け文書など）

### Takeaway
最も多く記録され、効果も数値で示されているのは、通知表の**所見の素案**、**学級通信・学校だより**、保護者向け文書、**アンケート集計・分析**である。授業準備（教材作成）は教員の自己申告では利用率が高いが、時間削減の数値は少ない。テスト問題作成・特別支援の個別教材・英語教材については、確認できた具体例が少ない。

### Cited Findings
- **所見（通知表）**: 文科省の令和6年度実証では、埼玉県新座市で「20名以上の所見作成にかかる期間を、これまでの1ヶ月程度から1週間程度へ大幅に短縮」したと報告されている — [MEXT 成果報告会資料 2025-03-07](https://www.mext.go.jp/content/20250704-mxt_jogai01_000035317_1.pdf); [MEXT 成果報告書 R7.3](https://www.mext.go.jp/content/20250704-mxt_jogai01_000035317_6.pdf) (snippet)
- **所見**: 文科省の資料には別の数値として「所見の素案作成 5日→2-3日 に削減」もある。上の「1か月→1週間」とは別の事例・単位とみられる — [MEXT 成果報告会資料](https://www.mext.go.jp/content/20250704-mxt_jogai01_000035317_1.pdf) (snippet)
- **特別支援学級の所見**: 「特別支援学級の生徒の学期末の所見を実証システムを用いて作成した。大幅な時間削減に繋がるとともに、個々の生徒をより細やかに見取るきっかけとなった」。生徒ごとにプロンプトを調整した例で、時間削減に加えて、生徒一人ひとりをより細かく見取る効果が述べられている — [MEXT 成果報告書 R7.3](https://www.mext.go.jp/content/20250704-mxt_jogai01_000035317_6.pdf) (snippet)
- **報告書作成**: 5〜6時間かかっていた作業が約1時間になった — [MEXT 成果報告書 R7.3](https://www.mext.go.jp/content/20250704-mxt_jogai01_000035317_6.pdf) (snippet)
- **アンケート分析**: 結果を見て傾向を考える作業が、1〜2時間から「添削なども含めて20分程度」になった。石垣市では、アンケート分析が「数日」から「数時間」に、児童生徒の分析が「1日」から「半日」になった — [MEXT 石垣市教委 報告](https://www.mext.go.jp/content/20250704-mxt_jogai01_000035317_2.pdf); [MEXT 成果報告書](https://www.mext.go.jp/content/20250704-mxt_jogai01_000035317_6.pdf) (snippet)
- **学級通信・学校だよりの翻訳**: 奈良市立鼓阪小学校などは外国にルーツを持つ児童が多く、生成AIと翻訳ツールを使い分けて学級通信や学校だよりを翻訳している — [MEXT 資料（2026年 AI活用これまでの取組）](https://www.mext.go.jp/content/20260630-mxt_shuukyo01-000050664_2.pdf) (snippet)
- **学校通信（つくば市立研究学園小学校、リーディングDXスクール事例）**: Copilotで原案を作り、通信の作成時間が大きく減った。一方で、何号も作ると似た文章になりやすいため、教員が自分でチェックする必要があるとしている。プロンプトを工夫して求める出力に近づけることも重要とされた — [leadingdxschool.mext.go.jp 事例](https://leadingdxschool.mext.go.jp/wp/wp-content/uploads/2025/06/B108222000310.pdf); [事例A1](https://leadingdxschool.mext.go.jp/files/achieve_r6/ai/B108222000310_A1.pdf) (snippet)
- **保護者向け文書**: 埼玉県幸手市立西中学校（中学校の事例）は、単元テストの意義を生徒と保護者に説明する文章をAIで作成した。文科省パイロット校事例集に「校務利用 ～保護者向け文章の作成～」として載っている — [MEXT 資料 2025](https://www.mext.go.jp/zyoukatsu/ai/contents/2025/archive/20250729_01.pdf) (snippet)
- **全国調査に挙がった活用例**: 文科省の校務DX調査（2026年3月公表）の報道では、「学校便りや通知表の所見欄の原案づくり、授業で集めた感想の取りまとめ」が例として挙がっている — [秋田魁新報 2026-03-09](https://www.sakigake.jp/news/article/20260309CO0075/)
- **学級通信・所見（鹿児島市）**: 鹿児島市教委はMicrosoft 365 Copilotで所見や学級通信の定型文を作り、教員が伝えたい内容の執筆に集中できるようにしている。低学年の学級通信は週に数回、時には毎日出ることもある。保護者向けプリントの作成にもCopilotを使っている — [Impress IT 鹿児島市教委](https://it.impress.co.jp/articles/-/29050); [ReseEd 2026-06-30](https://reseed.resemom.jp/article/2026/06/30/13576.html)
- **授業準備（教材作成）**: 小中高の教職員を対象にした民間調査（eラーニング戦略研究所、2026年4月）では、授業準備での利用率が74.4%で、用途は「教材作成」が最多だった。校務での利用率は84.2%（小学校のみの内訳ではない）— [こどもとIT](https://edu.watch.impress.co.jp/docs/news/2116627.html) (snippet)
- **授業準備（Copilot）**: Microsoftのスポンサード記事に、社会科の授業で使う地図資料を、Copilotに「○○県の地図を入れて作成して」と指示して用意し、授業作りが楽になったという教員の声がある（ベンダーの事例紹介）— [こどもとIT Sponsored](https://edu.watch.impress.co.jp/docs/topic/special/1645554.html)
- **個別学校の実践（Gemini/NotebookLM）**: 岡山市立平井小学校で、GeminiとNotebookLMを校務と授業に使う事例が紹介されている — [PC-Webzine](https://www.pc-webzine.com/article/3506)

### Inferences
- 所見と学級通信は、文章を大量に定型的に書く必要があるので、時間削減が最も見えやすい。小学校は学級担任制で、学級通信を出す頻度も高いため、中学・高校より効果が大きくなる可能性が高い（推論）。
- 時間削減が「数日→数時間」「1か月→1週間」のように**期間**で示されている例が多い。作業時間そのものを測った数値は少ない。

### Gaps
- テスト問題作成、行事計画、議事録要約、英語教材、特別支援の個別教材（所見以外）について、小学校の実例と数値は見つからなかった（リーディングDXスクール事例集 leadingdxschool.mext.go.jp/achieve/ai/ に載っている可能性はある）。
- 検索要約には「熊本市立清水小学校で学級通信・添削の作業時間が30〜50%短縮」という記述が出たが、出典URLを特定できなかったため、本文には入れていない。
- 「事務作業で平均16分、授業準備で平均30分の短縮」（日経BP「教育とICT Online」、New Education Expo 2025）という数値もあるが、どの自治体の数値か、またその前提条件は確認できていない — [教育とICT Online](https://project.nikkeibp.co.jp/pc/atcl/19/06/21/00003/062600639/) (snippet; 未検証)

## 2. 市町村レベルの導入（横須賀市、東京都、その他）と報告された成果

### Takeaway
小中学校での導入は市町村教委が単位になっている。文科省の実証（石垣市・岩倉市・新座市・宝塚市、R7は嬉野市など）と、Microsoft 365 Copilot（鹿児島市）またはGoogle Gemini/NotebookLM（中野区・鈴鹿市・枚方市・船橋市・福岡市）への全教員展開が主流である。横須賀市の「約22,700時間削減」は**市役所全体**の見込みで、教員の数値ではない。東京都の「都立AI」は**都立学校**（主に高校・特別支援学校）が対象で、区市町村立の小学校は含まれない。

### Cited Findings
- **横須賀市**: ChatGPT導入の効果は「業務効率化（最低年22,700時間）」の**見込み**で、市役所職員全体の数値。報道では「削減した」と言い切る書き方もあり、表現が誇張されている — [総務省資料](https://www.soumu.go.jp/main_content/000989878.pdf); [AI総研 事例](https://www.ai-souken.com/case/429)
- **横須賀市教委**: 2025年度から市立学校に自動採点サービスと、学級通信などの文章作成を支援する生成AIを導入する方針。目的は教職員の長時間勤務の解消 — [神奈川新聞 カナロコ 2025-02](https://www.kanaloco.jp/news/government/article-1150777.html)
- **東京都「都立AI」**: 全都立学校256校（児童・生徒約14万人）で生成AIを使った学習を始める（2025-05-12発表）。都立学校専用の環境で、入力内容は学習に使われない。GPT-4o-mini以上に対応し、提供はコニカミノルタジャパン。教員向けには「公務の定型的な文書を、AIがドラフト作成する」ことで負担を減らす狙いがあり、テンプレートやカスタムAIの作成機能もある。研究校はR5に9校、R6に20校 — [東京都教育委員会 報道発表 2025-05-12](https://www.kyoiku.metro.tokyo.lg.jp/information/press/2025/05/2025051201); [東京都 報道発表](https://www.metro.tokyo.lg.jp/information/press/2025/05/2025051209); [Impress Watch](https://www.watch.impress.co.jp/docs/news/2013477.html)
- **文科省の実証（R6）**: 沖縄県石垣市・愛知県岩倉市・埼玉県新座市・兵庫県宝塚市が「セキュアな環境における生成AIの校務での利活用のユースケース創出」に取り組んだ。成果は所見・報告書・アンケート分析の削減時間（1節参照）— [MEXT 実証研究(R6)ページ](https://www.mext.go.jp/a_menu/shotou/zyouhou/detail/mext_02710.html); [成果報告書](https://www.mext.go.jp/content/20250704-mxt_jogai01_000035317_6.pdf)
- **文科省の実証（R7）**: 「セキュアな環境における生成AIの校務利用の実証研究事業」に嬉野市・新座市・宝塚市などが参加。11種類のユースケースについて「当該業務にかかる時間」「現状の負担感」「生成AIの活用状況」を集めた。個人情報を含むデータレイクを使う生成AIチャットボットも実証した。成果報告会は2026-03-17 — [MEXT R7実証ページ](https://www.mext.go.jp/a_menu/shotou/zyouhou/detail/mext_00074.html); [成果報告会資料 2026.3.17](https://www.mext.go.jp/content/20260304-mxt_shuukyo01-000041839_18.pdf) (snippet)
- **鹿児島市**: 教委がMicrosoft 365 Copilotを導入し、所見・学級通信・保護者向けプリントに使っている（担当は教育DX担当部長の木田博氏）。どこからでも校務ができるロケーションフリー化も進めている。市の総合教育会議資料（R7.12）では、小学校教諭の平日の在校等時間は約10時間45分。削減時間の数値は確認できなかった — [Impress IT](https://it.impress.co.jp/articles/-/29050); [鹿児島市 総合教育会議資料](https://www.city.kagoshima.lg.jp/kikakuzaisei/kikaku/seisaku-k/sougoukyoikukaigi/documents/03_siryou1.pdf)
- **中野区**: 2025年12月から、区内の全小中学校29校にGemini・NotebookLMを導入。利用者は教員に限り、目的は校務の効率化（ベンダーの導入事例ページ）— [富士電機ITソリューション 導入事例](https://www.fujielectric.co.jp/fsl/adoption/nakano/index.html)
- **鈴鹿市**（2026-04-23報道資料）: 教職員の一般業務に生成AIを取り入れて事務負担を減らす。ツールはGemini（年齢制限なし）とNotebookLM（13歳以上）— [鈴鹿市 報道資料](https://www.city.suzuka.lg.jp/_res/projects/default_project/_page_/001/017/027/2026042301.pdf)
- **船橋市**: 小・中・特別支援学校向けの生成AI利活用ガイドブック第2版（2026年5月）で、Google GeminiとCanva AIの利用を認めている — [船橋市教委 ガイドブック](https://www.city.funabashi.lg.jp/kodomo/keikaku/002/p142560_d/fil/BOE_guidebook.pdf)
- **枚方市**: 保護者向け文書（2026-04-30）で、教委が管理する環境でGeminiとNotebookLMを使うと案内している — [枚方市教委](https://hirakata.schoolweb.ne.jp/2720025/download/document/18276185)
- **福岡市**: 2026年6月から、市立小中・特別支援学校の全教員を対象に、Gemini・NotebookLM・Canva AIのハンズオン研修を実施（研修事業者の記事）— [Master Education](https://master-education.jp/column/fukuoka-city-ai-training/)
- **スタディポケット for TEACHER**: 運営会社によると、R6年度以降「25自治体以上/200校以上」で導入を支援した。経産省の「探究・校務改革支援補助金2025」に採択され、1年間無償で使える自治体もあった。2026年4月以降の契約は全国の学校教育機関向けに期限なしで無償化すると発表している（いずれも企業の発表）— [ASCII](https://ascii.jp/elem/000/004/188/4188031/); [ReseMom PR](https://resemom.jp/release/prtimes/20250729/152418.html); [経産省 効果報告](https://www.meti.go.jp/policy/servicepolicy/service/pdf/tankyu50.pdf)
- **県のガイド**: 熊本県教委が教職員用ガイドブック（2026年3月）、岩手県教育センターが「校務における生成AI活用ガイド」、岐阜県がリーフレットを作成している — [熊本県](https://www.pref.kumamoto.jp/uploaded/life/267623_825602_misc.pdf); [岩手県教育センター](https://www1.iwate-ed.jp/04kenkyu/01contents/r07/r07_joho_0.pdf); [岐阜県](https://www.pref.gifu.lg.jp/uploaded/attachment/436567.pdf)

### Inferences
- 2025〜26年度にかけて、GIGA端末のOS・クラウドに合わせて、Google Workspace系の自治体はGemini/NotebookLM、Microsoft 365系の自治体はCopilotを採用する形が広がっている。MM総研の見出し「授業はGWSで校務はM365の利用が最多」とも合っている（3節参照）。
- 教員を対象にした時間削減の数値（自治体全体の集計）は、文科省の実証4〜5市以外ではほとんど公表されていない。

### Gaps
- 横須賀市教委が2025年度に導入した学校向け生成AIの効果検証結果は見つからなかった。
- 鹿児島市・中野区のCopilot/Gemini導入の削減時間は確認できなかった。
- 区市町村立小学校向けで「都立AI」に相当するような都内の取組は確認していない。

## 3. 文科省の政策（校務DX・働き方改革）と教員の利用率調査

### Takeaway
文科省は、ガイドラインVer.2.0（2024-12-26）で、校務での生成AI活用を働き方改革の手段として「積極的に」使うよう位置づけている。そのうえでパイロット校の拡大（R6の66校→R7の281校）と校務実証を進めている。利用率の調査は何を数えているかで数値が大きく変わる。全国の学校単位の調査では「一定程度取り組む」学校は17.2%（前年2.7%）、教委回答のMM総研調査では小中55%、教員本人に聞いた民間調査では校務84.2%、授業準備74.4%である。

### Cited Findings
- **ガイドラインVer.2.0**: 2024-12-26公表（暫定版Ver.1.0は2023年7月）。主な読み手は教職員・教育委員会。生成AIの仕組みを理解し、出力が適切か判断できる範囲で、校務に積極的に使うことは有用とし、業務効率化・働き方改革につながることが期待されている — [MEXT ガイドライン資料](https://www.mext.go.jp/content/20241220-mxt_jogai01-000039176_01.pdf); [MEXT 生成AI about](https://www.mext.go.jp/zyoukatsu/ai/about.html)
- **パイロット校**: 「指定校：R6:66校→R7:281校（協力校含む）」。R8年度の趣旨は「教職員の働き方改革の一環として、生成AIを日々の公務に活用し、業務改善を行う取り組み実践を創出」で、児童生徒の指導に関わる業務、学校運営、外部対応の支援も対象になる — [MEXT 2026年資料](https://www.mext.go.jp/content/20260430-kyoikushokuin-000049466_1-1.pdf) (snippet); 「パイロット校478校の実践」を紹介した解説記事もある — [エレファンキューブ](https://www.elephancube.co.jp/2026/07/school-genai-478-cases/)（校数の数え方は不明）
- **文科省は慎重な書き方をしている**: 「業務の性質や各地域・学校の状況によるが、校務における生成AIの活用は時間削減が起きうる可能性」 — [MEXT 成果報告会資料](https://www.mext.go.jp/content/20250704-mxt_jogai01_000035317_1.pdf) (snippet)
- **文科省の校務DX調査（2026-03-09公表、2025-09-01時点、公立小中・特別支援学校 約2万8千校）**: 生成AIの活用に「一定程度取り組んでいる」学校は17.2%（前年2.7%）。「全く活用していない」は58.9%から16.3%に減った。同じ日に「GIGAスクール構想の下での校務DXチェックリスト」も公表された — [秋田魁新報](https://www.sakigake.jp/news/article/20260309CO0075/); [ReseEd 2026-03-10](https://reseed.resemom.jp/article/2026/03/10/12785.html)
- **MM総研「生成AI利用環境調査」（2026-03-05発表、2025年11〜12月実施）**: 教員が校務などで生成AIを使っていると答えた**教育委員会**の割合は、公立小中55%、公立高校91%、全体56%。2025年3月時点の17%から上がった。対象は都道府県教委47と市区町村教委1,741で、有効回答は34都道府県・1,299市区町村。見出しは「授業はGWSで校務はM365の利用が最多」 — [MM総研 プレスリリース](https://www.m2ri.jp/release/detail.html?id=708); [こどもとIT/Yahoo](https://news.yahoo.co.jp/articles/f94c13b8131caf50ee6c3941b78bddee624bf1aa); [教育家庭新聞](https://www.kknews.co.jp/news/20260317o02)
- **教員本人に聞いた民間調査**: eラーニング戦略研究所（2026年4月、小中高の教職員）では、校務での利用率84.2%、授業準備での利用率74.4%、教材作成が最多で、約9割が効果を実感していた — [こどもとIT](https://edu.watch.impress.co.jp/docs/news/2116627.html)。別の調査では「AI活用率が前年比で1.5倍、約8割は週1回以上利用」 — [こどもとIT](https://edu.watch.impress.co.jp/docs/news/2118372.html)。アルサーガパートナーズ（n=328）では57.9%（前回37.2%） — [Arsaga](https://www.arsaga.jp/blog/frontline-education-ai-design-survey-2026/)（いずれもWeb調査で、母集団に偏りがある可能性がある）
- **令和7年度「学校における教育の情報化の実態等に関する調査」**（2026-03-01時点、確定版2026年11月）が公表されている。生成AIの校務利用に関する項目があるかどうかは、本文を読めず確認できなかった — [MEXT 調査結果ページ](https://www.mext.go.jp/a_menu/shotou/zyouhou/detail/mext_00095.html); [概要PDF](https://www.mext.go.jp/content/20261124-mxt_shuukyo01-000051746_000.pdf)
- **TALIS 2024（日本の小学校も参加: 202校、教員3,356名）**: OECDのカントリーノートでは、日本の教員のうち過去12か月に授業でAIを使わなかった人の88%が「AIを使った指導の知識・スキルがない」と答えた（OECD平均75%）。65%は「学校にAI利用のインフラがない」と答えた（同37%）。この数値が小学校分か中学校分かは確認できなかった — [OECD TALIS 2024 Japan note](https://www.oecd.org/en/publications/results-from-talis-2024-country-notes_e127f9e2-en/japan_b48b1dd7-en.html); [NIER ポイント](https://www.nier.go.jp/kokusai/talis/pdf/talis2024_point.pdf)
- **中教審**: 2026年4〜6月に「学校教育におけるAI活用に関するこれまでの取組（と今後の方向性）」を整理した。試行錯誤の段階から本格導入の段階に移ったとする解説記事がある — [MEXT 2026-06-30資料](https://www.mext.go.jp/content/20260630-mxt_shuukyo01-000050664_2.pdf); [エデュテクノロジー解説](https://www.edutechnology.co.jp/post/ai-trends2026)

### Inferences
- 利用率は「学校単位で組織的に取り組んでいる」（約17%）と「個々の教員が使っている」（50〜80%台）の間に大きな差がある。組織として使う仕組みが整っていないまま、個人の自主的な利用が先に広がっている可能性が高い。
- 2024年度（前年2.7%）から2025年度にかけての急増は、GIGA第2期の端末更新、Gemini/Copilotの教育向け無償提供の拡大、パイロット校の拡大が重なった結果と考えられる（推論。因果関係は検証されていない）。

### Gaps
- 小学校だけを取り出した教員個人の利用率は、文科省・民間調査のどちらでも見つからなかった。
- 文科省の令和7年度情報化実態調査に生成AIの項目があるかどうかは未確認。

## 4. 注意点（所見の個人情報、正確性、著作権）

### Takeaway
最大の制約は、所見のように児童の個人情報を扱う業務を一般向けの生成AIに入力できないことである。そのため、文科省はセキュアな環境での実証を行い、自治体ガイドは「原則入力禁止、匿名化すれば例外」としている。出力の確認（正確性、似通った文章の繰り返し）は教員の責任とされている。著作権について校務に絞った具体的な記述は、今回の検索では見つけられなかった。

### Cited Findings
- 「通知表の所見のように児童生徒の重要な情報を扱う業務は、一般向けの生成AIサービスには入力できません」。そのため文科省の実証はセキュアな環境（R7では個人情報を含むデータレイクとチャットボット）で行われている — [memstock記事](https://media.memstock.com/articles/school-generative-ai-teachers-staffroom-2026); [MEXT R7実証資料](https://www.mext.go.jp/content/20260304-mxt_shuukyo01-000041839_18.pdf) (snippet)
- 熊本県教委の教職員用ガイドブック（2026年3月）: 未公表の機密情報や特定の個人を識別できる情報の入力は原則禁止。児童生徒の名前を伏せるなど匿名化した情報は例外とする。国ガイドラインのBox-5（利活用が考えられる例・不適切な例）とBox-6（留意事項）を参照するよう求めている — [熊本県教委 ガイドブック](https://www.pref.kumamoto.jp/uploaded/life/267623_825602_misc.pdf); [熊本県 ページ](https://www.pref.kumamoto.jp/site/kyouiku/267623.html)
- 正確性・品質: つくば市の実践では、通信を何号も作ると同じような文章になりがちで、教員が主体的にチェックする必要があると報告された — [leadingdxschool 事例](https://leadingdxschool.mext.go.jp/wp/wp-content/uploads/2025/06/B108222000310.pdf) (snippet)
- 国ガイドラインは、出力が適切かを教員が判断できる範囲で使うことを前提にしている — [MEXT ガイドライン資料](https://www.mext.go.jp/content/20241220-mxt_jogai01-000039176_01.pdf)
- テスト関連: 2023年の暫定ガイドラインは、定期考査や小テストでの扱いを論点として挙げている（詳細はスニペットでは読めなかった）— [MEXT 暫定ガイドライン](https://www.mext.go.jp/content/000332373.pdf) (snippet)
- 評価方法への批判: 「時間が削減できた」という一つの変数だけで効率化を測っている、という指摘がある — [大橋淳史 note](https://note.com/jrdoctor/n/n19cf9a95ed71) (snippet)
- 東京都の「都立AI」は、入力データを学習に使わず、不適切なやり取りをフィルタリングする専用環境として作られている。自治体が独自の環境を用意する理由の典型例である — [東京都教委 報道発表](https://www.kyoiku.metro.tokyo.lg.jp/information/press/2025/05/2025051201)

### Inferences
- 小学校の所見で最も効率化しやすい方法は「教員が観察メモ（匿名）を入力して、AIが文章を整える」形であり、匿名化のルールとセキュアな環境の有無が、所見でどれだけ使えるかを決めている（推論）。
- 所見をAIで作ったと保護者が感じた場合の信頼の問題（説明責任）については、公的資料の記述を確認できなかった。

### Gaps
- 校務・授業準備（ワークシート、教材）での著作権の留意点（著作権法30条の4、35条の扱い）を具体的に書いた教育委員会資料は、今回の検索では見つからなかった。国ガイドラインVer.2.0本文で確認する必要がある。
- 所見のAI利用を保護者に開示するかどうかについての方針は見つからなかった。

## 5. 使われているツール

### Takeaway
自治体単位では、GIGAのクラウド基盤に合わせて**Microsoft 365 Copilot**（鹿児島市、つくば市の事例）と**Google Gemini/NotebookLM**（中野区・鈴鹿市・枚方市・船橋市・福岡市・岡山市の学校）が主流である。ほかに、校務特化SaaSの**スタディポケット for TEACHER**（25自治体以上）、自治体独自の専用環境（都立AI、文科省実証のセキュア環境）、Canva AIがある。ChatGPTは横須賀市役所のように行政側での導入が目立つ。

### Cited Findings
- MM総研: 「授業はGWSで校務はM365の利用が最多」（見出し）— [こどもとIT/Yahoo](https://news.yahoo.co.jp/articles/f94c13b8131caf50ee6c3941b78bddee624bf1aa)
- Microsoft 365 Copilot: 鹿児島市教委 — [Impress IT](https://it.impress.co.jp/articles/-/29050)。Copilot: つくば市立研究学園小 — [leadingdxschool](https://leadingdxschool.mext.go.jp/files/achieve_r6/ai/B108222000310_A1.pdf)
- Gemini/NotebookLM: 中野区（全29校、教員のみ）、鈴鹿市、枚方市、福岡市（研修）、岡山市立平井小 — [富士電機](https://www.fujielectric.co.jp/fsl/adoption/nakano/index.html); [鈴鹿市](https://www.city.suzuka.lg.jp/_res/projects/default_project/_page_/001/017/027/2026042301.pdf); [枚方市](https://hirakata.schoolweb.ne.jp/2720025/download/document/18276185); [Master Education](https://master-education.jp/column/fukuoka-city-ai-training/); [PC-Webzine](https://www.pc-webzine.com/article/3506)
- Gemini + Canva AI: 船橋市 — [船橋市ガイドブック](https://www.city.funabashi.lg.jp/kodomo/keikaku/002/p142560_d/fil/BOE_guidebook.pdf)
- スタディポケット for TEACHER: 「プロンプト不要」の逆引きモードを持ち、国の暫定ガイドラインに準拠して開発。2026年4月以降は無償化 — [ASCII](https://ascii.jp/elem/000/004/188/4188031/); [ReseMom](https://resemom.jp/release/prtimes/20250729/152418.html)
- 都立AI（GPT-4o-mini以上、コニカミノルタジャパン、都立学校のみ）— [東京都教委](https://www.kyoiku.metro.tokyo.lg.jp/information/press/2025/05/2025051201)
- ChatGPT: 横須賀市役所（行政全体）— [総務省資料](https://www.soumu.go.jp/main_content/000989878.pdf)

### Inferences
- 2026年度は、スタディポケットの無償化とGoogle/Microsoftの教育向けAI提供が重なり、ライセンス費用が導入を妨げる要因ではなくなりつつある。今後の差は、研修・ガイドライン・セキュアな環境（個人情報）が整っているかどうかで生まれると考えられる（推論）。

### Gaps
- ツール別のシェア（MM総研の詳細な内訳）は数値で確認できなかった。
- 個人契約のChatGPTを教員が私的に業務で使う「シャドーAI」の実態は、データが見つからなかった。
