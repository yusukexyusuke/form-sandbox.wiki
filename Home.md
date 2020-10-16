# Cloud9

## tips
* [AWS cloud9でファイルを自動保存する方法](https://www.malanka.tech/entry/2020/01/28/074847)

## どのくらいお金かかるの？
```
AWS Cloud9 には追加料金はかかりません。AWS Cloud9 開発環境に Amazon EC2 インスタンスを使用する場合は、コードの実行と保存に使用された コンピューティング とストレージのリソース分 (例: EC2 インスタンス、 EBS ボリューム) のみのお支払いとなります。また、AWS Cloud9 開発環境を、SSH 経由で、追加料金なしで、既存の Linux サーバー (オンプレミスサーバーなど) に接続できます。

実際に使用した分に対してのみ料金が発生します。最低料金や前払いの義務はありません。AWS Cloud9 開発環境内で作成または使用する AWS リソース (AWS Lambda 関数など) の通常の AWS 料金が課金されます。

AWS 無料利用枠の対象である新規の AWS のお客様は、AWS Cloud9 を無料でご利用いただけます。AWS Cloud9 環境で無料利用枠を超えるリソースを利用した場合、それらのリソースには通常の AWS 料金が課金されます。
```
[引用](https://aws.amazon.com/jp/cloud9/pricing/)

## AWS Cloud9 環境の Amazon EC2 インスタンスは常に稼働していますか?
```
AWS Cloud9 では、Cloud9 経由で作成された Amazon EC2 インスタンスの既定の自動ハイバネーション設定が 30 分に設定されています。この設定を使用すると、EC2 インスタンスは IDE を終了して 30 分後に自動的に停止し、IDE を再度開いたときにのみ再起動します。その結果、アクティブに作業しているときのみ EC2 インスタンスの料金が発生します。インスタンスの再起動が必要な場合は、IDE 内のアクティブな端末セッションがすべて失われ、IDE を開くまでに待ち時間が生じることがあります。ユースケースによっては、自動ハイバネーション設定を構成したり、EC2 インスタンスを常にオンに保つこともできます。
```
[引用](https://aws.amazon.com/jp/cloud9/faqs/)

## 料金が想定上にかからないようにチェックする方法
[[AWS]CloudWatchで料金アラートを設定](https://qiita.com/kono-hiroki/items/18eabffd3edd325d4924)

* [Cloud9とGitHubを連携させる方法](https://qiita.com/higu1988/items/3a9c4fe528c2388bdc7f)

# Git
* [Git command alias](https://github.com/yusukexyusuke/form-sandbox/wiki/Git-command-alias)