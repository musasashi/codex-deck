# Codex Deck

## はじめる

必要なものは **WSL・WindowsのVS Code 1.106以降とWSL拡張・WSL内の公式Codex CLI・Node.js 24以降（WSL内でのVSIX作成用）** です。

1. VS CodeからWSLに接続して、作業フォルダーを開きます。
2. WSL内に公式Codex CLIをインストールし、WSLのターミナルで`codex --version`を確認します。
3. WSL内のターミナルで、このリポジトリのルートからVSIXを作成します。

   ```sh
   npm ci
   npm run package
   ```

4. WSLに接続したVS Codeの拡張機能ビューで「VSIXからのインストール」を選び、生成された`.vsix`ファイルをWSL側にインストールします。
5. アクティビティバーの「Codex Deck」→「＋」でタスクを作成します。

WSL内の公式Codex CLIとサインイン状態を共有します。初回のサインインは、タスク右上の「•••」→「アカウント」から行えます。入力欄に `/` を入力するとコマンド一覧が開きます。`/plan` でプランモードを切り替え、`/plan 指示` で計画の作成を依頼できます。
