# 小学校教員による生成AIを使った授業準備・教材作成（教員側の利用、2026年12月時点）

> **調査方法の注記（必読）**: このセッションでは WebFetch がすべての対象ホストで「ENOTFOUND」になった（ネットワーク許可リスト外）。確認したホストは pref.yamaguchi.lg.jp、leadingdxschool.mext.go.jp、note.com、edu.watch.impress.co.jp。そのため、**以下はすべて WebSearch の結果に出たスニペットと要約に基づいており、記事やPDFの本文は読めていない**。すべての項目が実質的に「(snippet)」扱いである。数値や引用は、統合する前に一次資料で確かめてほしい。
> 既存ノート（`小学校の生成AI活用実践/teacher_workload.md`）は、所見、学級通信、アンケート分析、自治体の導入状況、利用率調査、ツールのシェアを扱っている。本ノートでは**授業準備・教材作成**に絞り、重複は避けた。
> 出典の信頼度は次の3段階で示す。**[公]** 公的機関・大学、**[業]** ベンダー・企業（自社に有利な書き方の可能性あり）、**[個]** 個人ブログ・note・アフィリエイト系サイト（信頼度は低め）。

## 1. 学習指導案・単元計画・板書計画の下書き、発問づくりの壁打ち、教材研究

### Takeaway
公的な位置づけとしては、国のガイドラインVer.2.0が「授業で扱う教材や確認テスト問題のたたき台作成」を授業準備の支援例に挙げている。ただし、**小学校の教員が指導案や発問をAIと「壁打ち」した実践報告で、公的なものはまだ少ない**。具体的なワークフローはnoteなどの個人発信が中心で、時間削減の数値もほとんどが体験談である。

### Cited Findings
- **国ガイドラインVer.2.0の例示**: 児童生徒の指導に関わる業務の支援（授業準備・部活動・生徒指導など）として、「授業で取り扱う教材や確認テスト問題のたたき台を作成する」が挙がっている。内容が適切かを判断できる範囲で使うことが前提 — [[公] MEXT 資料 20251006](https://www.mext.go.jp/content/20251006-mext_kyoiku01-000042806_07.pdf) (snippet)
- **発問の候補出し（中学校、足立区の事例）**: 発問の仕方に悩む教員が生成AIに発問の候補を出させ、「発問の引き出しを広げてもらうことで、授業デザインがスムーズに行えるようになった」。留意点として、学習指導要領・教科書との照合が挙がっている。**中学校の事例である** — [[公] leadingdxschool 事例 132121_11](https://leadingdxschool.mext.go.jp/files/achieve_r5/ai/132121_11.pdf) (snippet；検索要約による校種・自治体の同定)
- **Gemini in Google Classroom による指導案の下書き**: 学年、トピックや基準、授業の大まかな内容を入力すると、学習目標と指導案の概要が自動で作られる。その後の対話で「導入・展開・終末」の形式に直せる — [[個] note「Gemini in Google Classroom」ガイド](https://note.com/aki_6392/n/n299f8011c9a2) (snippet)
- **「AIに質問させる」型の指導案作成**: 先にAIに教員の指導観や児童の実態を質問させ、その答えを使って授業案を組み立てる方法。「10分で指導案完成」とうたっている — [[個] note（AI講師×教員20年）](https://note.com/holy_murre1680/n/nfa635cee15ca) (snippet、タイトルのみ)
- **年間指導計画**: 全学年の年間指導計画の下書きをGeminiで作り、約2時間で済んだ（以前は40〜60時間）という教務主任の報告がある。**この記事は「Claude Coworkで自動作成」と明記されたnoteの研修会レポートで、個人の体験談である。検証はされていない** — [[個] note（ICT教育研究会レポート）](https://note.com/atari_ryuma/n/n581188540ef4) (snippet)
- **Geminiを使った「攻め」の授業準備（プロンプト付き）**: 現役教員のnote記事がある。本文は取得できなかった — [[個] note 現役教師のEdu×AI活用術](https://note.com/edu1ai_hatena/n/n21bd43313cec) (タイトルのみ)；Google Workspace for Education でGeminiを使う「3つの時短術」 — [[個] note Masaland](https://note.com/masaland/n/ne8ef457995d0) (タイトルのみ)
- **国語の教材研究・板書案**: 明治図書の研究会「AIと創る『国語科授業』の新しい形〜ウェルビーイングな教材研究〜」（第39回岩下村塾、2026-03-27）では、教材分析の手法を学ばせたAIに有名な教材や詩を読み込ませ、どのような板書案・指導案ができるかを扱うと案内されていた — [[業/公] 明治図書 教育zine](https://www.meijitosho.co.jp/eduzine/study/?id=20260100) (snippet)
- **「ごんぎつね」（小4）の発問研究**: 教材情報と発問を入力すると、教材に合った意見を生成するシステムの開発が学会で発表された（教員が発問を検討する際の補助を想定）— [[業] schooltakt 学会発表](https://schooltakt.com/blog/48727/) (snippet)
- **指導案の一貫性の問題**: 指導案の一部をAIで作ると、人が全体を統合しないと整合性が崩れる。例として「学習内容は教科書と違う方向なのに評価規準は教科書に沿っている」といったズレが挙がっている — [[個] ビットのAI活用術「生成AIで指導案を作るときに、やってはいけないこと」](https://bitaiagent.substack.com/p/ai-bdf) (snippet)
- **京都府教委の教員向けCopilotプロンプト集**「明日から使えるプロンプト」 — [[公] 京都府教委 EducationCopilot10.pdf (2025-01)](https://www.kyoto-be.ne.jp/digilearning-center/cms/wp-content/uploads/2025/01/EducationCopilot10.pdf) (snippet、中身は未確認)
- **山口県の資料**: 「自分で作成した指導案やテスト問題等をアップして、発展的な問題や正答率が低かった分野を克服するための問題を作成」する使い方を例示している。他人の著作物ではなく**自作資料**を入力する使い方として提示されている — [[公] 山口県 資料 220423.pdf](https://www.pref.yamaguchi.lg.jp/uploaded/attachment/220423.pdf) (snippet)

### Inferences
- 小学校の教員がAIを使う場面として最も実用的なのは、「下書きの指導案を一から作らせる」ことより、**発問の候補を広げる**、**指導案の形式を整える**、**年間・単元計画のたたき台を作る**ことだと読み取れる。公的事例も「たたき台」「候補」という言葉に統一されている。
- 「10分で指導案」「40〜60時間→2時間」といった数値は個人の発信によるもので、比較条件も示されていない。報告書に載せる場合は、体験談として扱うべきである。

### Gaps
- 小学校で、指導案・板書計画を生成AIで作って時間を測った公的な実践報告（リーディングDXスクールのAIパイロット校事例）は、本文を読めなかったため特定できなかった。
- 「教科書教材の分析」をAIで行う小学校の具体的なプロンプトは、一次資料で確認できなかった。

## 2. ワークシート・プリント・テスト・練習問題の作成、採点・ルーブリック・作文評価の補助

### Takeaway
ルーブリックと記述評価の補助には、文科省の実証事業として公的な証拠がある（学芸大附属竹早校のGPT-4 API、小5の社会・国語のルーブリック生成）。一方、算数の文章題・漢字・難易度別プリントについては、公的な小学校事例も具体的なプロンプトも見つからなかった。

### Cited Findings
- **ルーブリックの生成（R6文科省実証）**: 小5の社会・国語の学習指導要領を入力して、教科をまたいで使える観点のルーブリックを生成させ、現場の教員が妥当かを確かめた — [[公] MEXT R6 先端技術・教育データ実証 報告](https://www.mext.go.jp/content/20250822-mxt_shuukyo01-000033768-007.pdf) (snippet)
- **記述評価の支援（R5、東京学芸大学附属竹早小・中）**: GPT-4 APIに「児童生徒の記述と教員の評価基準（ルーブリック等）を入力することで、記述の観点毎の点数、観点毎のフィードバックを生成」。教員が評価する際の参考になる水準とされ、最終的な評価は教員が総合的に行う — [[公] MEXT R5 実証報告](https://www.mext.go.jp/content/20240304-mxt_shuukyo02-000027064_06.pdf); [[業] PR TIMES カナメ](https://prtimes.jp/main/html/rd/p/000000004.000112864.html); [robotstart 2024-04-15](https://robotstart.info/article/2024/04/15/350420.html) (snippet)
- **AI採点の偏り**: 上位層の採点精度は教員と同等だったが、中位・下位層ではAIのほうが甘く採点する傾向があった（崇城大学の研究、検索要約による）— 一次URLは特定できず。**未確認**
- **熊本市立桜山中学校（AIパイロット校）**: 「評価の設定等」「意見の要約」での校務利用（中学校の事例）— [[公] leadingdxschool C143210000105.pdf](https://leadingdxschool.mext.go.jp/wp/wp-content/uploads/2025/06/C143210000105.pdf) (タイトルのみ)
- **作文ルーブリックのプロンプト**: 小5「書くこと」の指導事項をふまえたルーブリックを表形式で作る指示文が、教員向けのプロンプト集として公開されている — [[個] note tozaki_edu「明日から使える！生成AIプロンプト集」](https://note.com/tozaki_edu/n/nb577d6ee084d) (snippet)
- **GPTs「Rubric（ルーブリック）AI採点さん」**: ①ルーブリックを提出、②作文や振り返りを入力、③採点、という手順 — [[個] ChatGPT GPTs](https://chatgpt.com/g/g-7eyA1aUIA-rubric-ruhurituku-aicai-dian-san) (snippet)
- **NotebookLMで小テスト・授業資料を作る**: リーディングDXスクールの資料で紹介されている。元にする資料の信頼性を事前に確かめることが条件 — [[公] leadingdxschool B115222400040.pdf](https://leadingdxschool.mext.go.jp/wp/wp-content/uploads/2025/06/B115222400040.pdf) (snippet)
- **プロンプトの基本（JST「生成AI活用ガイド」）**: 役割を与える、はっきり指示する、数を指定する、条件を細かく決める — [[公] JST ai_guide 0006](https://scienceteam.jst.go.jp/app/uploads/2025/03/ai_guide_2024_2_b1_0006.pdf) (snippet)
- **ルーブリックと採点の自動生成サービス**（「お題」を入れるとルーブリック評価基準と採点を自動で作る。主にレポート課題向け）— [[業] 神戸新聞 PR TIMES 2024-11](https://www.kobe-np.co.jp/info/prtimes/202411/c45857_r187.shtml)

### Inferences
- 算数の文章題を難易度別に作る、漢字練習を作るといった用途は、教員の個人利用では最も一般的だと推測される（既存ノートの民間調査で「教材作成が最多」）。しかし公的な事例に記録された例がなく、検証されていない。
- 作文評価では、R5〜R6の実証が一貫して「AIは観点別の参考点とフィードバックの案まで、最終評価は教員」と線を引いている。

### Gaps
- 算数の文章題（数値の整合、答えの誤り）をAIで作ったときの誤り率についての国内報告は見つからなかった。
- 漢字テストの自動採点（手書き文字の認識）と生成AIの関係は確認できなかった。

## 3. 外国語・外国語活動の教材、画像生成によるイラスト・スライド素材、動画・音声教材

### Takeaway
英語では、文科省の「AIを活用した英語教育強化」事業（46団体・326校）が主に**児童がAIと話す練習**を扱っており、ALTとの打ち合わせ準備や会話スクリプト作成など教員側の利用を記録した資料は見つからなかった。画像生成ではCanva AIが中心で、著作権の注意点（作品名やキャラクター名を入れない、Web公開は35条の範囲外）が自治体資料・解説記事で共通している。

### Cited Findings
- **文科省の英語教育AI事例集（2026年3月）**: 全国46団体・326校で実践。小学校の「話す」活動でAIを使う事例が中心 — [[公] ai-eigo.mext.go.jp](https://ai-eigo.mext.go.jp/resultsreport/pdf/r7_37.pdf); [MEXT 20260424資料](https://www.mext.go.jp/content/20260424-mxt_kyoiku01-000039753_0001.pdf) (snippet)
- 東京学芸大学: 生成AIのアバターと会話するVR教材を開発し、小学校の単元で帯活動として1単元に4〜5回実施した。愛媛大学: ALTとの会話の前に、AI英会話で事前練習をした（いずれも児童が使う事例）— [[公] ai-eigo r7_06](https://ai-eigo.mext.go.jp/resultsreport/pdf/r7_06.pdf); [r7_41](https://ai-eigo.mext.go.jp/resultsreport/pdf/r7_41.pdf) (snippet、どの資料がどの事例かの対応は検索要約による)
- **ALTとの打ち合わせ**: 札幌市教委の資料に、使う言語材料を確認する手順とSmall Talkのスクリプト例がある（生成AIへの言及はない）— [[公] 札幌市](https://www.city.sapporo.jp/kyoiku/top/kokusairikai/documents/sankousiryouichitoni.pdf) (snippet)
- **Canva AIの画像の扱い**: Canvaは入力・出力の著作権を主張しない。他人の著作物を無断で画像生成に使うことは禁止。特定の人物の画像は作らないよう推奨 — [[業] AI Smiley](https://aismiley.co.jp/ai_news/review-canva-ai/); [[業] sungrove](https://www.sungrove.co.jp/canva-ai/) (snippet、Canvaの規約原文は未確認)
- **徳島県（GIGAポータル）の注意点**: 「キャラクター名・作品名・既存画像の入力は避ける」、出力を確認する — [[公] 徳島県教育センター gigaportal](https://gigaportal.tokushima-ec.ed.jp/file/144) (snippet)
- 自治体ガイドライン: 生成AIで作ったイラストを学校のHPで公開する、コンクールに応募するといった場合は、著作権侵害のリスクを慎重に確かめる。授業で使うのは35条の対象になりうるが、誰でも見られるWebへの掲載は35条の範囲を超える — [[個] maruc.work](https://maruc.work/safe-ai-use-in-schools-copyright); [[個] note oroken「授業はOKでも学校だよりは危険？」](https://note.com/t_e039/n/n1c41f484db12) (snippet)
- **Canvaの教員向け書籍**: 京都府の公立小学校教員・坂本良晶氏（Teacher Canvassador）の学陽書房の書籍（立ち読みPDF）— [[業] 学陽書房](https://www.gakuyo.co.jp/files/tachiyomi/65493.pdf) (snippet、AI機能の記述の有無は未確認)
- **NotebookLMの音声解説・Gemの教育利用**: 2025年9月、Google Classroomで教員がGemやNotebookLMのノートブックを作り、クラスの資料を情報源にして、ポッドキャスト形式の音声概要などの学習教材を作れるようになった — [[業] Google Workspace Updates 2025-09](https://workspaceupdates.googleblog.com/2025/09/educators-create-gems-notebooks-google-classroom.html)。カタログによると、音声概要には年齢条件（18歳以上）と1日の上限がある — [[業] Google gfe-gemini-catalog](https://services.google.com/fh/files/misc/gfe-gemini-catalog.pdf) (snippet)
- **教科書から動画教材を作る**: 「教科書をアップロードするだけで」スライドを自動で作り、ナレーション付き動画を量産する手順を紹介するnote記事がある。著作権上の問題がある可能性を指摘しておく — [[個] note Silver LifeStyle](https://note.com/silver_lifestyle/n/n673bb0e6f76b) (タイトルのみ)
- **英語教師向けの書籍**: 『英語教師・学習者のための生成AI「超」活用術』（山本康太、明治図書、2025-07-25）。**中学校が対象** — [[業] 明治図書](https://www.meijitosho.co.jp/detail/4-18-317937-1)

### Inferences
- 小学校の外国語では、学級担任が英語の会話スクリプトやSmall Talkの例をAIで作る使い方は、潜在的に効果が大きいと考えられる。ただし、公的な記録が見つからない「空白領域」である。
- Google系の音声解説・Gem共有はベンダーが発表した機能で、小学校での実践数は確認できない。年齢条件があるため、教員が使う前提の機能になる。

### Gaps
- ALTとの打ち合わせ文書、英語の歌・チャンツの作成にAIを使った小学校事例。
- 画像生成AIを教材に使った小学校の具体的事例（何年生・何教科で使ったか）。

## 4. 特別支援教育・個別最適化の教材（ルビ振り、やさしい日本語化、日本語指導が必要な児童、ソーシャルストーリー）

### Takeaway
やさしい日本語化はeboardの専用ツール（トヨタ財団助成の実証、2027年3月末まで無償）が先行しており、ディスレクシアの子どもへの実証で約5人に4人が「読むのが楽になった」と答えた。特別支援学校では、文科省の実証で、過去の指導データから個別の指導案や年間指導計画をAIで作る取組がある。ソーシャルストーリーをAIで作った国内の公的事例は見つからなかった。

### Cited Findings
- **規模**: 日本語指導が必要な児童生徒は約6.9万人（2023年度、文科省調査）— [[公/業] トヨタ財団 実証ページ](https://www.toyotafound.or.jp/activity/joint/contribution/joint46_contribution01.html) (snippet)
- **eboard「やさしい日本語」化ツール**: 学校のプリントや指示文を平易な日本語に変換し、ルビを付ける。母語からの翻訳や、教員が日本語レベルに合わせて個別に調整する機能もある。教科書やプリントを撮影すると即座に変換する機能を開発した。ディスレクシアの子どもへの実証では、約5人に4人が「文章を読むのが楽になった」と答えた（実証参加者の回答で、独立した評価ではない）。2027年3月末まで無償提供 — [[業] eboard](https://info.eboard.jp/yasashii-japanese.html); [[業] eboard 2025-06-12](https://info.eboard.jp/news/info/20250612.html); [[公] トヨタ財団](https://toyotafound.my.salesforce-sites.com/psearch/JoseiDetail?name=D23-MG-0036); [ReseEd 2026-05-22](https://reseed.resemom.jp/article/2026/05/22/13301.html) (snippet)
- **ルビの一括付与**: 文章を生成AIに貼り付け、学年を指定して「習っていない漢字だけ」にルビを振らせる — [[個] 教師の生成AI活用ブログ 2026-08-09](https://www.english-education.jp/2026/08/09/furigana-ruby-ai/) (snippet)。（推論）学年別の漢字配当をLLMが正確に判定できる保証はなく、確認が必要
- **特別支援学校の実証（文科省）**: 過去の指導データを使って、生成AIが個別の指導案・年間指導計画・個別の教育支援計画・流れ図の案を作り、教員が討議して改善する。実証は静岡県教委と県立特別支援学校など — [[公] MEXT 20260514 資料 005](https://www.mext.go.jp/content/20260514-mxt_shuukyo01-000042009_005.pdf); [006](https://www.mext.go.jp/content/20260514-mxt_shuukyo01-000042009_006.pdf); [MEXT 20250808](https://www.mext.go.jp/content/20250808-mxt_syuukyo01-000042009_1.pdf) (snippet)
- **兵庫県立氷上特別支援学校（PEF助成研究）**: 知的障害特別支援学校で、授業の準備と振り返りに生成AIの対話システムを使う効果を検証。副題は「児童生徒の実態に合わせた授業の実現」— [[公] PEF 2024_81](https://pef.or.jp/db/pdf/2024/2024_81.pdf) (snippet)
- **都の研修報告**: 都立特別支援学校の教員研修で、生成AIで授業案を作り、一人ひとりに合わせた教材に手直しした。スライド、ワークシート、評価の観点のたたき台まで作れるが、最終的な責任は教員が持つ — [[公] 東京都教職員研修センター r7 134](https://www.kyoiku-kensyu.metro.tokyo.lg.jp/08ojt/fukyu/files/BFG_paper/r7/134_r7_kenkyu.pdf) (snippet)
- **書籍**: 『特別支援教育を担当する先生のための生成AI活用ガイド』（黒田一之 編著、明治図書、2026-06-05）。教材準備と授業計画、子どもの「好き」を生かす実践例。全プロンプトのスプレッドシートが特典 — [[業] こどもとIT ブックラボ](https://edu.watch.impress.co.jp/docs/knowledge/kodomoit-booklab/2116618.html) (snippet)
- 学級通信・学校だよりの翻訳（奈良市立鼓阪小）は既存ノートで扱っているので重複を避ける。

### Inferences
- 特別支援学級・通級では、「個別の指導計画」という書類作業と、「個別の教材」という教材作成の両方にAIが入りつつある。公的な実証は特別支援**学校**が中心で、小学校の特別支援学級への応用は手薄である。

### Gaps
- ソーシャルストーリー、絵カード、視覚支援カードをAIで作った国内の小学校事例。
- やさしい日本語化について、生成AIの出力の誤訳率や意味が変わってしまう割合の評価。

## 5. ツール別の授業準備での使い方（NotebookLM、Gem、GPTs、Copilot、Canva AI、スタディポケット）と、教科書・指導書を入力することの是非（著作権）

### Takeaway
NotebookLMやGemに教科書・指導書を入れてよいかについて、**文化庁・SARTRASの公式見解（生成AIに特化したもの）は見つからなかった**。教科書会社への問い合わせでは「三社三様」の回答だったという報告があり、まだ解釈が固まっていない段階である。公的資料が勧めているのは「自作資料（指導案、自作テスト）を入れる」使い方である。

### Cited Findings
- **NotebookLM**: 自作の指導案やテストをアップロードして、発展問題や、つまずいた分野の克服問題を作る — [[公] 山口県](https://www.pref.yamaguchi.lg.jp/uploaded/attachment/220423.pdf) (snippet)。小テストや授業資料を作る際は、元の資料の信頼性を確かめる — [[公] leadingdxschool](https://leadingdxschool.mext.go.jp/wp/wp-content/uploads/2025/06/B115222400040.pdf) (snippet)
- **教科書本文の入力**: 教科書会社3社に「教科書本文をAIに入れていいか」と問い合わせたところ、回答は「三社三様」だった。SARTRASの運用指針には生成AIの記述がまだない、という個人の報告 — [[個] X記事](https://x.com/rohimotoiwaka/article/2073208831128269229) (snippet；個人の報告で未検証)
- 授業準備のための利用は35条の範囲で認められうる。一方、LMSに置いて児童が取り出せる状態にすると公衆送信にあたり、設置者が補償金を払っていることが前提になる、という解説 — [[個] maruc.work 第3回](https://maruc.work/ai-reading-documents-copyright) (snippet)
- **SARTRASの基本ルール（教科書会社のQ&Aによる）**: 設置者が届け出て補償金を払えば、授業目的の利用は無許諾でできる。ただし教材データの全部を配信することは避ける。当該授業の分だけをその都度アップし、授業後に削除する — [[業] 光村図書 Q&A](https://www.mitsumura-tosho.co.jp/qa-contact/qa/use-of-textbooks-when-creating-learning-videos); [光村 指導者用デジタル教科書](https://www.mitsumura-tosho.co.jp/qa-contact/qa/use-of-digital-textbooks-for-teacher); [[業] 教育芸術社](https://textbook.kyogei.co.jp/202104/copyright_kyogei2021.pdf); [[公] SARTRAS FAQ](https://sartras.or.jp/faqs/) (snippet)
- **文化庁「AIと著作権に関する考え方について」**: 小委員会の見解で、法的拘束力はなく、特定の生成AIについて確定的な法的評価をするものではない — [[公] 文化庁](https://www.bunka.go.jp/seisaku/chosakuken/aiandcopyright.html) (snippet)。生成物を利用するときは、権利制限規定にあたるかと、既存の著作物と似ていないかを確かめる — [[公] 東京大学 生成AIと著作権 (2026-04)](https://genai.t.u-tokyo.ac.jp/assets/materials/01_03_生成AIの注意点・リスク_03_生成AIと著作権.pdf) (snippet)
- **海外の参考**: 出版社はライセンスで、第三者サービス（NotebookLMなど）へのアップロードを通常禁じている。許可や例外がない限りアップロードしない（ミネソタ大学）— [[公] UMN](https://it.umn.edu/node/157986) (snippet)
- **Gem / NotebookLM と Google Classroom の連携**（2025-09）: 教員が授業資料を情報源にしてGemを作り、生徒に共有できる — [[業] Google Workspace Updates](https://workspaceupdates.googleblog.com/2025/09/educators-create-gems-notebooks-google-classroom.html)。札幌市立南の沢小学校のGemini活用事例（保健学習と授業の効率化）がGoogleの事例集に載っている — [[業] Google case study](https://services.google.com/fh/files/misc/gemini-for-education-casestudy.pdf) (snippet、詳細不明)
- **Copilot**: 京都府教委の教員向けプロンプト集 — [[公] 京都府](https://www.kyoto-be.ne.jp/digilearning-center/cms/wp-content/uploads/2025/01/EducationCopilot10.pdf)
- **GPTs**: ルーブリック採点のGPTs（2節を参照）
- **スタディポケット for TEACHER**: 授業準備の機能については、今回の検索では新しい情報が得られなかった（既存ノートの「逆引きモード」「2026年4月以降無償化」を参照）
- **NotebookLMの教員向け書籍**（2026年1月刊、国立国会図書館の登録）— [[公] NDL Search](https://ndlsearch.ndl.go.jp/en/books/R100000002-I034500216) (snippet、書名は未確認)
- **パイロット校の書籍**: 『AIと仲間と学び合う』（梅野哲 他 編著、明治図書。小中のAIパイロット校の実践で、DL付録にプロンプト実例集。2025-10に2刷）— [[業] 明治図書](https://www.meijitosho.co.jp/detail/4-18-430822-0)

### Inferences
- 実務での安全な線引きは、(1) 自作資料や公開資料をNotebookLMに入れる、(2) 教科書・指導書は「必要な範囲」で授業準備に使うだけにとどめ、児童に配信したり共有Gemに入れたりしない、(3) 学校のアカウント（学習に使われない環境）で使う、になりそうである。ただし、これを明言した教委資料は確認できていない。

### Gaps
- 指導書（教師用指導書）のPDFを生成AIに入れることについての、教科書会社の公式見解の原文。
- 文化庁「AIと著作権に関するチェックリスト＆ガイダンス」に、教育機関向けの記述があるか。
- 国ガイドラインVer.2.0本文での、30条の4・35条の具体的な扱い（既存ノートでも未解決）。

## 6. 報告されている品質の問題（誤り、学習指導要領とのズレ、画一化）と教員の確認方法

### Takeaway
どの資料も「たたき台、最終責任は教員」という原則を示している。具体的な確認項目として挙がっているのは、学習指導要領・教科書との照合、学習段階に合っているか、存在しない出典、評価規準と学習内容の整合である。確認作業そのものに時間がかかり、時間削減の効果を打ち消しうるという指摘もある。

### Cited Findings
- 発問をAIで作る際の留意点として、学習指導要領・教科書との照合を挙げている（足立区・中学校）— [[公] leadingdxschool](https://leadingdxschool.mext.go.jp/files/achieve_r5/ai/132121_11.pdf) (snippet)
- AIはもっともらしい誤情報、存在しない出典、学習段階に合わない説明、偏った例を出すことがある。確認項目は、学習目標とのズレ、各設問が目標にどうつながるか説明できるか — [[個] sensei-awesome「生成AIで教材作成｜授業で使う前に確認したい7項目」2026-09-19](https://sensei-awesome.com/2026/09/19/ai-education-material-review-checklist/) (snippet)
- 指導案は、人が統合しないと「学習内容と評価規準のズレ」が起きる — [[個] bitaiagent](https://bitaiagent.substack.com/p/ai-bdf) (snippet)
- 教材1つごとにハルシネーションの事実確認、学習指導要領との照合、著作権の確認をすると時間がかかる — [[業] AI新聞(エクサウィザーズ)](https://exawizards.com/column/article/generative-ai-education/); [[業] キュリオシティ](https://curiosity-biz.co.jp/insights/kyoiku-seisei-ai-katsuyo/) (snippet、どちらが言ったかの対応は検索要約による)
- 文科省の暫定ガイドラインは、出力に誤りや偏りがありうることを前提に、人が判断し責任を持つことを重視している — [[公] MEXT 暫定GL Ver1.0](https://www.mext.go.jp/content/20240725-mxt_jogai01-000037149_100.pdf) (snippet)
- AI採点は中位・下位層を甘く採点する傾向がある（2節、未確認）
- 画一化（似た文章になる）は学級通信で報告されている（既存ノート、つくば市）。授業教材での画一化を実証的に述べた資料は見つからなかった。

### Inferences
- 確認の工程は、大きく(1) 事実・計算の正しさ、(2) 学習指導要領・教科書との整合（目標・評価規準）、(3) 学年への適合（語彙・既習漢字・既習事項）、(4) 著作権（似ていないか、出典）に分けられる。(2)と(3)は小学校特有の負担で、学年別漢字配当や既習事項をAIが誤りやすい点（推論）が、ルビ付けや文章題作成の品質に直結する。

### Gaps
- 授業準備でのAIの誤りの頻度や種類を体系的に調べた国内調査は見つからなかった。
- 「画一化」（全国の教員が同じAI教材を使い、授業が均質になる）への懸念を論じた教育学的な論考は、今回の検索では見つからなかった。
