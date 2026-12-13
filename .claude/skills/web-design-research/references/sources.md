# 参考サイト一覧と調べ方

URLは変わることがある。開けない場合は、サイト名で WebSearch して最新のURLを探す。

---

## 1. Kage（MCP連携）
- URL: https://kage.design
- MCP: `https://kage.design/mcp`（無料・認証不要）
  - Claude Code での追加: `claude mcp add --transport http kage https://kage.design/mcp`
  - claude.ai: 設定 → コネクタ → カスタムコネクタに上記URLを登録
- 中身: 実在プロダクトのUIデザイン集。デザインを選ぶと、コーディングエージェント向けのプロンプトに変換できる。
- 調べ方:
  1. 利用可能なツール一覧に Kage の MCP ツール（名前に `kage` を含むもの）があるか確認する。
  2. あれば、要件のキーワード（業種・雰囲気・ページ種別）でデザインを検索し、合うものを2〜3件選んでプロンプトを取得する。
  3. MCP がなければ kage.design を WebFetch で閲覧する。それもできなければ「Kage未接続」とメモに書き、ユーザーに上記の追加方法を案内する。
- 注意: 規約上、大量の一括取得（スクレイピング）は禁止。必要な分だけ取得する。

## 2. Minimal Gallery
- URL: https://minimal.gallery
- 中身: ミニマルで質の高いWebサイトの事例集（カテゴリ・タグで絞り込める）。
- 調べ方:
  1. トップや案件に近いカテゴリ（ポートフォリオ、エージェンシー、プロダクト、ショップ等）を閲覧する。
  2. 方向性が近いサイトを3〜5件選び、可能なら実サイトも開いて「レイアウト・余白・タイポグラフィ・配色・ナビゲーション」の観点で特徴をメモする。
- 代替: 開けない場合は WebSearch で「minimal website design inspiration [業種]」などを検索する。

## 3. React Bits
- URL: https://reactbits.dev
- 中身: アニメーション付きのReactコンポーネント集（テキストアニメーション、背景、カード、カーソル演出など）。JS/TS・CSS/Tailwind の各版がある。
- 調べ方:
  1. 方針メモの「動き」に合う部品を、カテゴリ（Text Animations / Animations / Components / Backgrounds）から2〜4件選ぶ。
  2. 部品ページで依存ライブラリ（例: gsap, framer-motion, three など）を確認する。依存が重い部品は、軽い案件では避ける。
- 実装時: React プロジェクトなら公式の導入手順（コードコピー or CLI）。素のHTMLなら、動きの仕組みを読んで CSS / vanilla JS で再実装する。
- 代替: GitHub の DavidHDev/react-bits リポジトリからコードを読む。

## 4. prompt motion（AIモーショングラフィックス・プロンプトライブラリ）
- URL: https://share.google/ICS8HvYdmFaN6jwlU （ユーザーから共有された Google の共有リンク。開くと本来のサイトに転送される）
  - 転送先のURLが分かったら、このファイルのURLをそちらに書き換えてよい。
- 中身: Webサイト向けのモーション・3D表現のプロンプト集。一部は無料、残りは会員向けの可能性がある。
- 調べ方:
  1. 上記リンクを開き、要件の「動き」に近いプロンプトを1〜3件探す（ヒーローの演出、スクロール連動、3D背景など）。
  2. 無料で閲覧できる範囲だけを使う。有料部分を回避して取得しようとしないこと。
- 代替: 開けない場合は WebSearch で「prompt motion AI motion graphics prompt library」を検索する。それでも見つからなければ「未調査」とメモに書く。

## 5. VibePrompt（UI Prompt Library & Tailwind CSS Snippets）
- URL: https://share.google/gzKFGgTlNDHl6UlVD （ユーザーから共有された Google の共有リンク。開くと本来のサイトに転送される）
  - 転送先のURLが分かったら、このファイルのURLをそちらに書き換えてよい。
- 中身: UIデザイン用のプロンプト集と、Tailwind CSS のコードスニペット集。
- 調べ方:
  1. 上記リンクを開き、案件の雰囲気キーワードやページ種別（ヒーロー、料金表、問い合わせフォーム等）に近いプロンプトを1〜3件選ぶ。
  2. Tailwind スニペットは、プロジェクトが Tailwind を使っていればそのまま参考にし、使っていなければ同じ見た目を通常のCSSに書き換えて使う（Tailwindを新たに導入するのはユーザーが望んだ場合だけ）。
  3. 無料で閲覧できる範囲だけを使う。
- 代替: 開けない場合は WebSearch で「VibePrompt UI Prompt Library Tailwind CSS Snippets」を検索する。それでも見つからなければ、Anthropic の frontend aesthetics の指針（汎用的なデフォルトを避ける、意図のあるフォント・配色を選ぶ）を参考に、自分で雰囲気プロンプトを書き、メモに「Vibe Prompt未調査」と明記する。
