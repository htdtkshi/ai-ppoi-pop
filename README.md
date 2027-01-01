# ai-ppoi-pop

日本の店内POP・フライヤーらしい「AIっぽい」販促デザインを作るための
Agent Skills形式のスキルです。

極太の筆文字見出し、巨大な価格、吹き出しとバッジ、水彩背景に実写風の食品と
ちびキャラが同居する、あの量産型の型を再現します。実在の店内POPを観察して
特徴を言語化したもので、観察に使った写真はこのリポジトリに含まれていません。

## 作例

基本形のプロンプトで生成した焼き芋POPです。題材と価格は試作のものです。

![焼き芋POP作例](assets/example-yakiimo.webp)

## できること

- 商品・価格・入れる文字を聞き取り、型（基本形／横長／黒板風／講演会形／季節の営業案内／黒地・金文字／季節イベント全面装飾／上下2商品＋人物／まとめ・○選グリッド／人物イラスト＋筆文字見出しのSNS広告／サムネイル・コラージュ）を選ぶ
- 背景色を季節と用途で選ぶ（黄色は迎春・特売向きで、毎回黄色にはしない）
- 画像生成できない環境（Claudeなど）向けに、HTML/CSS＋SVGで描く代替手順つき
- AIっぽさの強さを調整する（余白、書体の数、バッジの数、装飾の量）
- 文字化けを防ぐ形で画像生成プロンプトを組み立てる
- 生成後の文字・価格の確認項目を示す

画像生成そのものは各アプリ・ツールの機能に依存します。生成できない環境では
プロンプトの提示までを行います。

## 導入

### Claude Code / Codex / Antigravity など

```bash
npx skills add htdtkshi/ai-ppoi-pop
```

Antigravityだけに入れる場合：

```bash
npx skills add htdtkshi/ai-ppoi-pop -a antigravity
```

手で入れる場合は、このフォルダを各ツールのスキル置き場へコピーしてください。

- Claude Code: `~/.claude/skills/ai-ppoi-pop/`
- Codex / Antigravity（プロジェクト内）: `.agents/skills/ai-ppoi-pop/`
- Antigravity（全プロジェクト共通）: `~/.gemini/config/skills/ai-ppoi-pop/`

### Geminiアプリ

Web版Geminiの「カスタマイズ → Skills → 作成 → アップロード」から、
`SKILL.md` 単体、またはこのフォルダを固めたzipをアップロードしてください。
更新時は上げ直しが必要です。

## 使い方

導入後、「店内POPを作って」「フライヤーのプロンプトを考えて」のように
頼むと、スキルが読み込まれます。商品名・価格・入れたい文字を一緒に
伝えると、そのまま進められます。

## English

An Agent Skill for creating Japanese retail POP and flyer designs in the
over-decorated, AI-generated style: extra-bold brush-letter headlines, huge
price tags, speech bubbles and badges, photorealistic food on watercolor
backgrounds with chibi characters. Based on observing real in-store POPs and
describing their traits in words; no source photos are included.

Install with `npx skills add htdtkshi/ai-ppoi-pop`, or upload `SKILL.md`
to the Gemini app via Customize → Skills → Create → Upload.

## ライセンス

MIT
