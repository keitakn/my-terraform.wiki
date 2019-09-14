# 事前準備
AWSアカウント

# ハンズオン当日までにやる事

以下の2つのリポジトリを自身のGitHubアカウントにフォークして下さい。

- https://github.com/keitakn/my-terraform
- https://github.com/keitakn/go-rest-api


https://github.com/keitakn/my-terraform のREADMEを参考にAWS上にリソースを作成して下さい。

https://github.com/keitakn/go-rest-api のECRへのプッシュスクリプトを利用して作成したECRリポジトリにプッシュするとFargateのアプリケーションの起動が確認出来るかと思います。

放置すると、それなりに課金されるので一度動作確認をしたら、Terraformでリソースを削除しておく事をオススメします。