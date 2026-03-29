# takalovideo Threads Workflow v3

Threadsで反応が取れる投稿を継続的に生成するために設計した `n8n` ワークフローの公開用リポジトリです。

このリポジトリには、実運用中のワークフローをそのまま置くのではなく、認証情報や各種IDを除去した **サニタイズ済み workflow export** を含めています。公開しながらも、分岐設計・投稿戦略・改善方針が分かるように整理しています。

## 何をするワークフローか

この workflow は、Threads投稿のインサイトを踏まえて、複数の構造パターンで短文会話を生成し、投稿まで自動化する想定で作られています。

主な流れ:

- スケジュール実行
- 投稿元データの取得
- 分岐ごとのプロンプトでシナリオ生成
- 仕上げ用ノードで調整
- 投稿テキスト化
- Threads API で投稿
- カウンター更新

## v3で重視した改善点

Threadsインサイトを元に、単に「きれいな会話」を作るのではなく、反応が出やすい構造へ寄せ直しています。

重視した構造:

- 対称カウンター型
- 論理破壊型
- 逆説的洞察型
- 誤解オチ型
- 世代間ギャップ型
- 時事反応差型

改善の狙い:

- 同じようなネタの連発を減らす
- 分岐ごとの役割を明確にする
- Threadsでのコメント・保存・拡散につながりやすい構造に寄せる
- ドクター工程の均質化を弱める

## 含まれているファイル

- `workflow.sanitized.json`
  - GitHub公開用に安全化した `n8n` workflow export
- `strategy.json`
  - Threadsインサイト分析を元にした改善方針のメモ
- `sanitize-n8n-workflow.mjs`
  - privateな workflow export を公開用にサニタイズするスクリプト

## workflow.sanitized.json について

この JSON は `n8n` にインポート可能な形式ですが、そのままでは実行用ではありません。

理由:

- credential の参照は削除済み
- Google Sheets の documentId / gid は伏せ字化済み
- Threads API の user ID / access token は伏せ字化済み
- instance metadata も除去済み

つまり、**構成確認・共有・レビュー用の公開版** です。

## サニタイズ対象

この公開版では主に以下を除去・置換しています。

- access token
- credential ID / name
- Google Sheets の documentId
- cachedResultUrl / gid
- Threads user ID
- instanceId
- 一部の固有名

## 再サニタイズ方法

private export から公開版を作る場合は次を使えます。

```bash
node sanitize-n8n-workflow.mjs <private-workflow.json> <public-output.json>
```

## 想定している用途

- `n8n` workflow 設計の公開
- Threads投稿自動化フローの共有
- AIプロンプトを含む運用改善の履歴管理
- インサイト分析ベースの構造改善メモの保存

## 補足

このリポジトリは「Threadsで伸ばすこと」を最優先にした設計の共有用です。AIアニメ化などの後段施策より前に、まず投稿単体で反応が出る構造づくりを重視しています。
