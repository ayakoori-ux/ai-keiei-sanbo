# AI経営参謀（ai-keiei-sanbo）

Google スプレッドシートの経営データを Claude で分析し、レポートや助言を出す Google Apps Script です。

## 機能

（これから決めます）

## スクリプト プロパティ

GAS エディタの「プロジェクトの設定」→「スクリプト プロパティ」に設定します。

| プロパティ名 | 内容 |
|---|---|
| `CLAUDE_API_KEY` | Claude API のキー（[Claude Console](https://platform.claude.com/) で発行） |

## セットアップ

1. Node.js をインストールする
2. https://script.google.com/home/usersettings で「Google Apps Script API」をオンにする
3. このフォルダで `npx @google/clasp login` を実行して Google アカウントにログインする
4. 次のどちらかで GAS プロジェクトと紐づける
   - 新しいスプレッドシートごと作る: `npx @google/clasp create --type sheets --title "AI経営参謀" --rootDir src`
   - 既存のスプレッドシートを使う: スプレッドシートの「拡張機能」→「Apps Script」で開き、「プロジェクトの設定」のスクリプト ID を使って `npx @google/clasp clone <scriptId> --rootDir src`
5. `git diff` で `src/appsscript.json` が上書きされていないか確認する（されていたら `git checkout src/appsscript.json`）
6. `npx @google/clasp push`

## 使い方

- `npx @google/clasp push` … ローカルの変更を GAS に反映
- `npx @google/clasp pull` … GAS エディタの変更をローカルに取り込む
- `npx @google/clasp open-script` … GAS エディタを開く
