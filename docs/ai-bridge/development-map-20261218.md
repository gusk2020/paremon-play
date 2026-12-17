# AI開発マップ（2026-12-18 / ラウンド game-maintenance-20261218-01）

> 中央受付 gusk2020/ai-work-bridge の Issue #11 による読み取り点検の結果。**このファイルだけが追加物**で、ゲームコード・設定・セーブ・公開版は変更していない。
> 事実＝実際に確認した内容、疑い／提案＝未検証の推測として区別する。トークン削減などの効果は**実測していないため断定しない**。

## 次のAIが最初に読む最小情報
- 既定ブランチ `main` @ `11ce283`（2026-11-11 初期インポート、v0.17を**無改変で保全**）。`.github/workflows` は main に無い。
- 実質的な整備は PR #1（claude/migration-test-foundation, Draft, head `e01d896`, 125ファイル, 仕様正本化・回帰テスト基盤・起動不能の修復）。**mainにはまだ入っていない**。#2 は中央受付の試験PR。

## 所在と参照優先順
1. `README.md` → `docs/source/Paremon_handoff_20261106.md`（引継ぎ）→ `docs/source/Paremon_GitHub_migration_20261111.md`（移行記録）
2. ゲーム本体: `paremon_crossplatform_v17.html`（単体HTML, 約54KB）。画像は `paremon_monsters2/`、ロゴ `paremon_logo_center_crop2.png`（相対パス参照）。
3. 仕様・テストの最新は PR #1 のブランチ側を見ること（mainのみでは古い）。

## 保護すべきもの
- main の v0.17 HTML・画像（「保全」が目的のコミット）。Pagesは無効（has_pages=false）。
- セーブの保存先は今回の点検では**未確認**。

## 確認できたリスク
- 事実: main に自動テストが無い。CI は PR #1 側にのみ存在（`ci.yml`）。
- 疑い: README記載の「起動不能の修復」が main に未反映のため、main の HTML が起動しない可能性（**実機未確認**）。

## 推奨（提案）
- PR #1 のレビュー・マージ判断を別ラウンドでユーザーGOの下に行う（本ラウンドでは触っていない）。

## 計測の可否
- 取得できるのはPR/コミット情報のみ。CI実績なし（main）。

## 中央受付への参照
- 受付: https://github.com/gusk2020/ai-work-bridge （`docs/ROUTING-AND-SAFETY.md`、`docs/EXECUTION-METRICS.md`）
- 作業は ChatGPT での明示GO → 受付Issue → `ai-bridge-go` ラベル1回 → Claude 1回実行 → 最終コメント1件、の一往復。マージ・公開・削除・課金は個別承認が必要。

## 計測
- 本点検での使用量・トークン・費用は取得手段がなく**不明**（0ではない）。所要時間は受付Issueの最終コメントを参照。
