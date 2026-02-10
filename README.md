# WFC イベント空き状況チェッカー

World Family Club（WFC）のイベント空き状況を Google Colab で簡単にチェックできるツールです。

PCへのインストール不要。スマホからでも使えます。

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chiaki92/wfc-event-checker/blob/main/wfc_event_checker.ipynb)

## 必要なもの

- **WFC会員番号**とパスワード
- **Googleアカウント**（Colabを開くために必要）

これだけです。

## 使い方

1. 上の「Open in Colab」ボタンをクリック
2. セルを上から順に実行
3. 会員番号・パスワードを入力
4. 結果が表示されます

## 機能

- イベントの空き状況をワンクリックで確認
- 前回との差分を自動検出（空き復活・満席・残りわずか）
- Gmail通知（オプション）
- 繰り返し自動チェック（オプション）
- 全国6エリアに対応

## Gmail通知を使う場合

メールで通知を受け取りたい場合は、Gmailの「アプリパスワード」が必要です。

1. Googleアカウントで2段階認証を有効にする
2. [アプリパスワードを作成](https://support.google.com/accounts/answer/185833)
3. ノートブックの入力欄にメールアドレスとアプリパスワードを入力
