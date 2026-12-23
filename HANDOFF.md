# 引き継ぎメモ：Web制作リサーチ用スキル「web-design-research」

## これまでにやったこと
- Web制作の前に5つの参考サイトを調べ、「デザイン方針メモ」を作ってから制作するスキルを作成した。
- 置き場所: このリポジトリ（DIGITAL-MEISHI2）のブランチ `claude/focused-gates-md3jy2`
  - `.claude/skills/web-design-research/SKILL.md` … 手順・メモの形式
  - `.claude/skills/web-design-research/references/sources.md` … 5サイトのURLと調べ方
  - `dist/web-design-research.skill` … claude.ai にアップロードする用

## 5つの参考サイト
| サイト | URL | 状態 |
|---|---|---|
| Kage | https://kage.design （MCP: https://kage.design/mcp） | MCP未接続。PCで追加が必要 |
| Minimal Gallery | https://minimal.gallery | OK |
| React Bits | https://reactbits.dev | OK |
| prompt motion | https://share.google/ICS8HvYdmFaN6jwlU | 共有リンクのまま。転送先URLが未確認 |
| VibePrompt | https://share.google/gzKFGgTlNDHl6UlVD | 共有リンクのまま。転送先URLが未確認 |

## 残っている作業（PCでやること）
1. Kage の MCP を追加する
   `claude mcp add --transport http kage https://kage.design/mcp`
2. prompt motion と VibePrompt の共有リンクを開き、転送先の本来のURLを `references/sources.md` に書き換える
3. 5サイトに実際にアクセスできるか、スキルを動かしてテストする（クラウド環境では通信制限のため未テスト）
4. スキルを使う場所に配置する
   - どのプロジェクトでも使う → `~/.claude/skills/web-design-research/` にコピー
   - Next Ability Studio で使う → NextAbility リポジトリの `.claude/skills/web-design-research/` にコピーしてコミット
5. 修正したら `dist/web-design-research.skill` を作り直す（claude.ai 用）
