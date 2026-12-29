# yuno-webdesign フロントエンドAIスクール 設計書（design）

- 作成日: 2026-12-29
- もとになる仕様: `spec.md`（F-1〜F-33、S-1〜S-11）
- ステータス: ドラフト（運営者の承認待ち）

この文書は「どう作るか」を決める。コードやSQLは書かない。`spec.md` と食い違うときは、`spec.md` を正とする。

新しく決める必要が出たことは【要確認 D-番号】とし、12 章にまとめる（D-2、D-6、D-7 は進める中で決める）。

## 1. 全体の構成

| 部品 | 役割 | 使うもの |
|---|---|---|
| 画面とサーバー | 画面の表示、権限の確認、データの読み書き | Next.js＋TypeScript（置き場所: Vercel） |
| データベース | 会員、受講、提出などの保存 | PostgreSQL（置き場所: Supabase） |
| ログイン | 会員登録、メール確認、パスワード | Supabaseのログイン機能 |
| 決済 | カードの受け付け、領収書、返金 | Stripeの決済ページ |
| メール | 案内や通知の送信 | Resend |
| 練習画面 | 受講生のコードの実行 | 受講生のブラウザの中（7章） |

```text
受講生・講師・管理者のブラウザ
   │
   ├─ 画面とサーバー（Next.js） ─┬─ PostgreSQL・ログイン（Supabase）
   │        ▲                    └─ メール（Resend）
   │        │ 入金・期限切れ・返金の通知
   ├─ 決済ページ（Stripe）
   │
   └─ 練習用の枠（サイト本体から隔離）
```

**基本の考え方**

- 大事な変更（受講の開始、合否、権限）は、必ずサーバーで行う。ブラウザから直接は書き換えさせない。
- 入金したかどうかは、Stripeからの通知だけで判断する。
- 日付は日本時間で数える。時刻は世界標準時で保存する。

## 2. 技術の選定と費用

### 2.1 PostgreSQLの置き場所（U-13）

| 候補 | 良い点 | 気になる点 |
|---|---|---|
| **Supabase（おすすめ）** | ログイン機能が付く。Proなら毎日のバックアップを7日分残せる | 無料版は1週間使わないと止まり、バックアップもない |
| Neon | 使った分だけの料金で、小さく始めやすい | 料金の情報が記事によって違い、確認が必要。月額が読みにくい |
| 自前のサーバー | 料金が一定で、自由度が高い | 更新、障害対応、バックアップを自分で行う |

**Supabase Proをおすすめする。** 会員登録やパスワードを自作せずに済み、仕様のバックアップの条件（1日1回・7日分）も満たせるため。中身は普通のPostgreSQLなので、あとで別の場所へ移すこともできる。【要確認 D-1】

### 2.2 月の運用費（公開後）

1ドル160円、消費税10%がかかると仮定した試算。

| サービス | プラン | 月額 |
|---|---|---|
| Supabase | Pro | 25ドル |
| Vercel | Pro（1人） | 20ドル |
| Resend | 無料（1日100通、月3,000通まで） | 0ドル |
| 合計 | | 45ドル ＝ **約7,900円** |

- **上限の1万円に収まる。** 同じ条件なら、1ドル約202円までは1万円を超えない。
- ドメインを新しく取る場合の費用と、Stripeの手数料は含まない。
- 使いすぎによる追加料金を防ぐため、各サービスで上限や通知を設定する。
- 有料契約は、運営者が承認してから行う。

### 2.3 開発中と試用中の費用

- 開発中は、手元のパソコンと無料プランで進める。
- Vercelの無料プランは個人・非商用に限られる。3人の試用から有料に切り替えるか、試用前に規約を確認する。【要確認 D-2】

### 2.4 出典（確認日: 2026-12-29）

公式ページの内容を、検索結果の要約で確認した。契約前に、もう一度ページを開いて確かめる。

- [Supabase 料金](https://supabase.com/pricing)、[Supabase 請求のFAQ](https://supabase.com/docs/guides/platform/billing-faq)
- [Vercel 料金](https://vercel.com/pricing)、[Vercel 利用規約](https://vercel.com/legal/terms)
- [Resend 料金](https://resend.com/pricing)
- [Stripe 料金](https://stripe.com/en-jp/pricing)、[Stripe 在庫が限られる場合の決済ページ](https://docs.stripe.com/payments/checkout/managing-limited-inventory)

## 3. データベースの設計（PostgreSQL）

共通の決まり:

- すべての表に `id`（uuid）、`created_at`（timestamptz）を付ける。変わる表には `updated_at` も付ける。
- 金額は税込の円を、整数（integer）で持つ。
- 状態は決まった値だけを入れられるようにする（check制約）。

### 3.1 会員

| 表 | 主な列 | 制約・関係 |
|---|---|---|
| `profiles` | `user_id` uuid、`display_name` text、`role` text、`deleted_at` timestamptz | `user_id` はログイン機能の会員と1対1。`role` は student / instructor / admin。最初は必ず student |
| `consents` | `user_id`、`document` text、`version` text、`agreed_at` timestamptz | 上書きせず、同意のたびに追加する |
| `withdrawal_requests` | `user_id`、`reason` text、`status` text、`handled_by`、`handled_at` | `status` は open / done。未対応は1人1件まで |

メールアドレスとパスワードはログイン機能の側で管理し、`profiles` には写さない。

### 3.2 コース・受講・決済

| 表 | 主な列 | 制約・関係 |
|---|---|---|
| `courses` | `title`、`price_yen` integer、`capacity` integer、`duration_days` integer、`is_open` boolean | 最初の値は 49800、15、56 |
| `enrollments` | `user_id`、`course_id`、`source` text、`status` text、`hold_expires_at`、`started_at`、`day1_on` date、`ends_on` date、`access_ends_on` date、`completed_at`、`started_by` | `source` は stripe / invoice。`status` は 3.6 を参照 |
| `payments` | `enrollment_id`、`method` text、`amount_yen` integer、`status` text、`stripe_session_id`、`stripe_payment_id`、`paid_at`、`refunded_yen` integer、`receipt_url` | `status` は pending / paid / failed / refunded / partially_refunded。Stripeの番号は重複不可 |
| `stripe_events` | `event_id` text、`type` text、`status` text、`processed_at`、`error` text | **`event_id` は重複不可** |
| `waitlist` | `email`、`course_id`、`notified_at` | 同じコースに同じメールは1件まで |

### 3.3 教材と学習

| 表 | 主な列 | 制約・関係 |
|---|---|---|
| `weeks` | `course_id`、`number` integer、`title`、`goal` | コースの中で `number` は重複不可 |
| `lessons` | `week_id`、`slug`、`position` integer、`title`、`body_markdown` text、`starter_code` jsonb、`is_published` boolean、`is_sample` boolean、`verified_on` date | `slug` は重複不可。見本はコースに1つだけ |
| `lesson_progress` | `enrollment_id`、`lesson_id`、`completed_at` | 同じ組み合わせは1件まで |
| `practice_saves` | `enrollment_id`、`lesson_id`、`html`、`css`、`js` | 同じ組み合わせは1件まで。大きさに上限を付ける |
| `quiz_questions` | `lesson_id`、`position`、`question`、`choices` jsonb、`answer` integer、`explanation` | 答えは、解答前のブラウザに送らない |
| `quiz_answers` | `enrollment_id`、`question_id`、`choice` integer、`is_correct` boolean、`answered_at` | 解答のたびに追加する |

教材の本文は、変更の履歴を残すためファイルで管理し、公開するときにデータベースへ取り込む。公開・非公開だけは管理画面で切り替える。

### 3.4 課題・質問

| 表 | 主な列 | 制約・関係 |
|---|---|---|
| `assignments` | `week_id`、`title`、`body_markdown`、`criteria` jsonb、`max_attempts` integer | 1週に1つ。`max_attempts` の最初の値は3（初回＋再提出2回） |
| `submissions` | `enrollment_id`、`assignment_id`、`attempt` integer、`url` text、`body` text、`note` text、`status` text、`due_on` date、`submitted_at` | `status` は waiting / passed / resubmit。同じ課題で `attempt` は重複不可。添削待ちは課題ごとに1件まで |
| `reviews` | `submission_id`、`reviewer_id`、`result` text、`comment` text、`minutes_spent` integer | 1つの提出に1件。`minutes_spent` は空でもよい |
| `questions` | `enrollment_id`、`lesson_id`、`body`、`status` text、`due_on` date | `status` は waiting / answered |
| `question_replies` | `question_id`、`author_id`、`body` | 受講生が追記すると、質問は waiting に戻る |
| `business_holidays` | `on_date` date、`reason` text | 祝日と講師の休み。返信期限の計算に使う |

### 3.5 修了・通知・記録

| 表 | 主な列 | 制約・関係 |
|---|---|---|
| `certificates` | `enrollment_id`、`number` text、`name_on_certificate`、`issued_at` | 受講1件に1枚 |
| `notifications` | `recipient_id`（空き通知は空）、`recipient_email`、`kind` text、`dedupe_key` text、`status` text、`attempts` integer、`sent_at` | **`dedupe_key` は重複不可**。同じ通知を2回送らない |
| `audit_logs` | `actor_id`、`action` text、`target_table`、`target_id`、`detail` jsonb | 追加だけでき、変更と削除はできない |

### 3.6 受講の状態

| 状態 | 意味 | 次の状態 | 定員に数えるか |
|---|---|---|---|
| `held` | 決済ページへ進み、席を仮押さえ中 | active / expired | 数える |
| `active` | 受講中 | ended / stopped / refunded | 数える |
| `ended` | 受講期間が終わった | refunded | 数えない |
| `expired` | 決済されず、仮押さえが切れた | active（遅れて入金が届き、空きがある場合だけ） | 数えない |
| `stopped` | 管理者が停止した | active / refunded | 数えない |
| `refunded` | 全額返金された | ― | 数えない |

- 教材・提出・質問を使えるのは `active` で、`ends_on` 以前のときだけ。`ended` の人は、`access_ends_on` まで教材を読める。
- `ended` への切り替えは1日1回の処理で行う。処理が遅れても、利用できるかは日付でも確かめる。
- `stopped` から `active` に戻すときも、定員を確かめる。
- 修了は状態ではなく `completed_at` で表す。

### 3.7 定員超えと二重払いを防ぐ仕組み

| 起こりうること | 防ぎ方 |
|---|---|
| 最後の1席に2人が同時に申し込む | 席を取る処理の間、コースの行をロックし、1人ずつ数えて登録する |
| 1人が2つの画面で申し込む | 同じ人・同じコースで `held` か `active` は1件まで、という部分的な重複禁止を付ける。`ended` の人は新しく申し込める【要確認 D-3】 |
| 同じ入金の通知が2回届く | `stripe_events` に同じ番号を登録できないようにし、登録と受講の開始を1つの処理にまとめる |
| 席だけ取って支払わない | 決済ページの期限を最短の30分にし、期限切れの通知で席を空ける |
| 期限切れの通知が届かない | 定期処理でStripeの状態を確かめてから席を空ける。確かめずに空けることはしない |

## 4. 権限

2段階で守る。サーバーで役割を確かめ、さらにPostgreSQLの行ごとの制限（RLS）でも、見られる行を絞る。

| 表 | 未ログイン | 受講生 | 講師 | 管理者 |
|---|---|---|---|---|
| `profiles` | × | 自分を読む・名前を変える | 担当に必要な名前だけ読む | 読む・役割を変える |
| `consents` `withdrawal_requests` | × | 自分の分を読む・作る | × | 読む・退会申請を対応済みにする |
| `courses` `weeks` | 読む | 読む | 読む | 読む・変える |
| `lessons` `assignments` `quiz_questions` | 見本のレッスンだけ | 受講が有効なら、公開済みを読む | 読む | 読む・公開を切り替える |
| `enrollments` | × | 自分の分を読む | 読む | 読む・開始・停止 |
| `payments` | × | 自分の分を読む | × | 読む |
| `stripe_events` `audit_logs` | × | × | × | 読む |
| `lesson_progress` `practice_saves` `quiz_answers` | × | 自分の分を読む・書く | 進み具合だけ読む | 読む |
| `submissions` `questions` | × | 自分の分を読む・作る | 読む・状態を変える | 読む・状態を変える |
| `reviews` | × | 自分の分を読む（添削時間は除く） | 読む・作る | 読む・作る |
| `question_replies` | × | 自分の質問の分を読む・作る | 読む・作る | 読む・作る |
| `certificates` | × | 自分の分を読む | × | 読む |
| `waitlist` | 登録だけ | 登録だけ | × | 読む |
| `notifications` | × | × | × | 読む |
| `business_holidays` | × | × | 読む・変える | 読む・変える |

- 受講生は、自分の `role`、受講の状態、合否を変えられない。
- 管理者が自分の管理者権限を外す操作は、最後の1人なら止める。
- 確認問題の正解は、サーバーが答え合わせをしてから返す。

## 5. 画面とURL

| # | 画面 | URL | 見られる人 |
|---|---|---|---|
| S-1 | 紹介ページ | `/` | 全員 |
| S-1 | 見本のレッスン | `/sample` | 全員 |
| S-1 | 空き通知の登録 | `/waitlist` | 全員 |
| S-2 | 会員登録・ログイン・再設定 | `/signup` `/login` `/reset-password` | 全員 |
| S-3 | 申込の確認 | `/apply` | メール確認が済んだ会員 |
| S-4 | 申込の結果 | `/apply/result` | 申し込んだ本人 |
| S-5 | マイページ | `/dashboard` | 受講生 |
| S-6 | レッスン | `/lessons/[slug]` | 受講が有効な人 |
| S-7 | 課題 | `/assignments/[week]` | 受講が有効な人 |
| S-8 | 設定、領収書、修了証 | `/settings` `/settings/receipts` `/certificate` | 本人 |
| S-9 | 添削・質問 | `/teach` `/teach/submissions/[id]` `/teach/questions/[id]` | 講師、管理者 |
| S-9 | 休みの登録 | `/teach/holidays` | 講師、管理者 |
| S-10 | 管理 | `/admin/enrollments` `/admin/lessons` `/admin/instructors` `/admin/metrics` | 管理者 |
| S-11 | 規約など | `/terms` `/privacy` `/legal` | 全員 |

- 問い合わせは、既存サイトのフォーム（`contact.html`）へリンクする。同じ機能を2つ作らずに済む。【要確認 D-4】
- 見る権限がない画面では、データがあるかどうかを伝えない。

## 6. 主な処理の流れ

### 6.1 カードで申し込む

1. `/apply` で注意事項を表示し、同意を受ける
2. サーバーが、メールの確認、同意、二重申込、定員を確かめる
3. 席を `held` で確保し、同意を記録する
4. 期限30分のStripeの決済ページを作り、受講生を移す
5. 受講生が支払うと、Stripeから通知が届く
6. 通知の署名を確かめ、金額と通貨が正しいか、同じ通知を処理済みでないかを確かめる
7. 1つの処理で、決済を `paid`、受講を `active` にし、日付を入れ、案内メールを予約する
8. `/apply/result` は、受講が始まるまで「確認中」と表示する

**日付の決め方**: 入金日を0日目とし、`day1_on` は翌日、`ends_on` はその55日後（56日目）。`access_ends_on` は U-11 が決まるまで `ends_on` と同じにする。

**例外**

| 場面 | 扱い |
|---|---|
| 支払いをやめた、失敗した | 理由と「もう一度申し込む」を表示する。仮押さえ中なら同じ決済ページに戻す |
| 席を空けたあとに入金の通知が届いた | 空きがあれば受講を始める。なければ始めずに管理者へ知らせ、返金するかを人が決める |
| 金額が合わない | 受講を始めず、管理者へ知らせる |

### 6.2 請求書払いで始める（F-33）

1. 受講する人が会員登録し、`/apply` で「請求書払い」を選んで、同意だけを行う
2. 管理者が、入金を確かめて `/admin/enrollments` で会員を選ぶ
3. 入金日、金額、メモを入力する
4. サーバーが、同意、二重申込、定員を 6.1 と同じ方法で確かめる
5. 受講を `active`（`source` は invoice）にし、`started_by` と `audit_logs` に記録する

請求書を送ってから入金までは、席を自動では押さえない。入金後に満席だと困るため、管理者は請求書を送る前に空きを確かめる。【要確認 D-5】

### 6.3 課題の提出と添削

1. 受講生が、公開URLか文章と、説明を送る
2. サーバーが、受講期間、回数、添削待ちがないことを確かめる
3. `due_on` に3営業日後を入れる（土日と `business_holidays` を除く）
4. 講師に通知する
5. 講師がコメントと合否を付ける。必要なら分数も入れる
6. 1つの処理で添削を保存し、提出の状態を変え、受講生への通知を予約する
7. 全課題が合格なら `completed_at` を入れ、修了証を出せるようにする

- 第2〜6週の課題は、レッスンを読み終えていなくても提出できる。
- 第8週の課題は、第7週の仕様書が合格してから提出できる。
- 上限まで不合格でも、次の週の課題へは進める。第7週だけは、講師が範囲を絞る案内を書き、管理者が回数を1回増やせる。
- 最終日までに出された課題は、期間が過ぎても添削する。その再提出を受けるかは U-11 と合わせて決める。

### 6.4 返金

1. 管理者が、U-7 の条件を確かめ、Stripeの管理画面で返金する
2. 返金の通知が届く
3. 全額なら、決済と受講を `refunded` にし、教材を使えなくする
4. 一部なら、金額だけを記録し、受講を止めるかは管理者が決める

請求書払いの返金は銀行振込で行い、管理画面で記録する。

### 6.5 定期処理

| 処理 | 間隔 | 内容 |
|---|---|---|
| 仮押さえの確認 | 10分ごと | 期限を過ぎた `held` をStripeに確かめ、`expired` か `active` にする |
| 通知の送信 | 5分ごと | 予約済みのメールを送る。失敗したら最大5回まで再送する |
| 期間の終了 | 1日1回 | `ends_on` を過ぎた受講を `ended` にし、空きが出たら空き通知を予約する |
| 期間終了の案内 | 1日1回 | 終了の7日前の受講生へ通知を予約する |
| 期限切れの知らせ | 1日1回 | 返信の期限を過ぎた提出と質問を、講師へまとめて知らせる |

実行の仕組みは、Supabaseの定期実行を第1候補とし、タスク分けの前に最新の仕様を確かめる。Vercelの従来の定期実行（Cron Jobs）は、[公式ブログ](https://vercel.com/blog/cron-jobs)で旧機能の扱いになっているため、前提にしない。

## 7. 練習画面の隔離

受講生のコードはサーバーに送って動かさず、**受講生自身のブラウザの、隔離した枠（iframe）の中**だけで動かす。

| 守ること | 方法 |
|---|---|
| ログイン情報や会員情報を読ませない | 枠に `sandbox` を付け、`allow-scripts` だけを許可する。`allow-same-origin` は付けない |
| 外へデータを送らせない | 枠の中の通信を、CSP（読み込み先の制限）で止める |
| 本体の画面を書き換えさせない | 枠から本体への連絡は、決まった形のメッセージ（実行結果とエラー）だけを受け取り、文字として表示する |
| 画面が固まるのを防ぐ | 「実行」を押したときだけ動かす。動かす前に内容を保存し、固まっても失わないようにする |
| 他人のコードを開いたときの被害を防ぐ | 講師が見る場合も、同じ隔離した枠を使う |

無限ループで画面が固まる動きはブラウザによって違うため、試作で確かめる。

## 8. メール通知

| 種類 | 送る相手 | きっかけ |
|---|---|---|
| メールアドレスの確認、パスワード再設定 | 本人 | ログイン機能から送る |
| 受講開始の案内 | 受講生 | 受講が `active` になった |
| 添削の完了 | 受講生 | 添削が保存された |
| 質問への返信 | 受講生 | 講師が返信した |
| 期間終了の7日前 | 受講生 | 1日1回の処理 |
| 提出・質問の知らせ | 講師 | 受講生が送った |
| 退会申請の受付 | 本人、管理者 | 申請された |
| 空きの知らせ | 登録した人 | 席が空いた |
| 確認が必要な決済 | 管理者 | 6.1 の例外が起きた |

- 本文に、提出物や質問の全文は載せない。リンクを開いて見てもらう。
- 空きの知らせは席を保証しない。先着順だと本文に書く。

## 9. エラー・記録・バックアップ

| 項目 | 方針 |
|---|---|
| 利用者への表示 | 何が起きたか、次に何をすればよいかを書く。内部の情報は見せない |
| 入力の確認 | ブラウザとサーバーの両方で行う。URLは `https` だけを受け付ける |
| 文章の表示 | 受講生の文章は、HTMLとして実行されない形で表示する |
| 決済の通知の失敗 | 失敗を返してStripeに再送してもらい、管理者にも知らせる |
| メールの失敗 | 受講の開始や添削は取り消さず、メールだけを再送する |
| 操作の記録 | 受講の開始・停止、返金の記録、役割の変更、回数の追加、教材の公開を `audit_logs` に残す |
| 動作の記録 | パスワード、カード情報、提出物の本文を記録に書かない |
| 秘密の情報 | 各サービスの鍵は環境変数に置き、リポジトリに入れない |
| バックアップ | Supabase Proの毎日のバックアップ（7日分）。公開前に、別の場所への復元を1回試す |
| 環境 | 開発用と本番用で、データベースとStripeのモードを分ける |

## 10. テストの方針

**先にテストを書いてから作る部分**（間違うと、お金か個人情報に影響するもの）

| 対象 | 確かめること |
|---|---|
| 決済の通知 | 同じ通知が2回来ても受講は1件。署名や金額が違えば始まらない |
| 定員 | 残り1席に同時に申し込んでも、15人を超えない |
| 二重申込 | カードと請求書払いのどちらの組み合わせでも、受講は1件 |
| 日付 | 入金の翌日が1日目、56日目が最終日。月末、年末、日本時間の0時前後でも正しい |
| 返信の期限 | 土日、祝日、講師の休みを除いて3営業日 |
| 権限 | 4章の表の×を、すべて実際に試して断られる |
| 提出の回数 | 3回までは出せ、4回目は断られる |
| 修了 | 8課題すべての合格で修了になり、7課題ではならない |

**通しで確かめる流れ**

1. 会員登録 → 決済（Stripeのテストモード）→ レッスン → 提出 → 再提出 → 合格
2. 請求書払いの手動開始 → 受講
3. 全額返金 → 教材が開けなくなる

**人が確かめること**: 教材のわかりやすさ、スマホの見え方、キーボード操作、メールの文面

## 11. 仕様との対応表

| 機能 | 画面 | 主な表 | 設計の場所 |
|---|---|---|---|
| F-1 紹介ページ | S-1 | `courses` | 5 |
| F-2 見本のレッスン | S-1 | `lessons` | 4、5 |
| F-3 会員登録 | S-2 | `profiles` | 1、8 |
| F-4 ログイン | S-2 | ログイン機能 | 1 |
| F-5 パスワードの再設定 | S-2 | ログイン機能 | 8 |
| F-6 退会の申請 | S-8 | `withdrawal_requests` | 3.1、8 |
| F-7 一括払い | S-3、S-4 | `enrollments` `payments` | 6.1 |
| F-8 二重払いの防止 | S-3 | `enrollments` `stripe_events` | 3.7 |
| F-9 決済の失敗 | S-4 | `payments` | 6.1 |
| F-10 返金の反映 | S-10 | `payments` `enrollments` | 6.4 |
| F-11 領収書 | S-8 | `payments` | 4、5 |
| F-12 定員の管理 | S-1、S-3 | `courses` `enrollments` | 3.6、3.7 |
| F-13 空き通知 | S-1 | `waitlist` | 8 |
| F-14 レッスン表示 | S-6 | `lessons` `weeks` | 4、5 |
| F-15 進み具合 | S-5、S-6 | `lesson_progress` | 3.3 |
| F-16 練習画面 | S-6 | `lessons` | 7 |
| F-17 練習画面の安全 | S-6 | ― | 7 |
| F-18 練習の保存 | S-6 | `practice_saves` | 3.3、7 |
| F-19 確認問題 | S-6 | `quiz_questions` `quiz_answers` | 3.3、4 |
| F-20 課題の提出 | S-7 | `assignments` `submissions` | 6.3 |
| F-21 添削 | S-7、S-9 | `reviews` | 6.3 |
| F-22 再提出 | S-7 | `submissions` | 3.4、6.3 |
| F-23 質問 | S-6、S-9 | `questions` `question_replies` | 3.4 |
| F-24 添削待ちの一覧 | S-9 | `submissions` `questions` `business_holidays` | 6.3、6.5 |
| F-25 添削時間の記録 | S-9 | `reviews` | 3.4 |
| F-26 修了証 | S-8 | `certificates` | 6.3 |
| F-27 メール通知 | ― | `notifications` | 6.5、8 |
| F-28 講師への通知 | ― | `notifications` | 6.3、8 |
| F-29 受講生の管理 | S-10 | `enrollments` `payments` `audit_logs` | 3.6、4 |
| F-30 教材の公開管理 | S-10 | `lessons` | 3.3、4 |
| F-31 講師の管理 | S-10 | `profiles` `audit_logs` | 4 |
| F-32 数字の確認 | S-10 | `enrollments` `payments` `reviews` | 11.1 |
| F-33 手動の受講開始 | S-3、S-10 | `enrollments` `payments` `audit_logs` | 6.2 |

規約の画面（S-11）は、F-1 の「5項目の表示」と `consents` に対応する。

### 11.1 数字の計算方法

| 指標 | 計算 |
|---|---|
| 受講者数 | 入金済みの受講の数。全額返金は除く |
| 修了率 | `ends_on` を過ぎた受講のうち、`completed_at` があるものの割合。全額返金と停止は除く |
| 売上 | 入金額から返金額を引いた合計（税込） |
| 添削時間 | 週の `minutes_spent` の合計を、その週の受講中の人数で割る。入力のない添削の件数も並べて表示する |

## 12. 運営者に確認が必要なこと

| # | 内容 | おすすめ | 期限 |
|---|---|---|---|
| D-1 | PostgreSQLの置き場所（U-13） | Supabase Pro | この設計の承認時 |
| D-2 | 試用の段階から有料プランにするか | 開発中は無料。試用の前に規約を確認し、必要なら切り替える | 試用前 |
| D-3 | 期間が終わった人の再受講 | 新しい申込として、もう一度購入できる | この設計の承認時 |
| D-4 | 問い合わせは既存サイトのフォームを使う | 使う | この設計の承認時 |
| D-5 | 請求書払いの席を、入金前に押さえるか | 押さえない。送る前に管理者が空きを確かめる | この設計の承認時 |
| D-6 | スクールのコードの置き場所 | 新しいリポジトリ。既存サイトと技術も公開先も違うため | タスク分けの前 |
| D-7 | スクールのURL | 既存ドメインのサブドメイン（例: school.…） | 公開前 |

`spec.md` で「設計中」が期限の仮置き（K-11、K-12、K-15〜K-18）は、この設計の承認をもって決定とする。

## 更新履歴

- 2026-12-29: 初版作成
