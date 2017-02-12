## ebcliのインストールと環境変数の設定
Elastic Beanstalkには、デプロイしたり、ssh接続したり、管理運用に便利な専用コマンドがある  
AWS CLIに入っているので、仮想環境は無効にしてから

    sudo pip install awscli
    sudo pip install --upgrade --user awsebcli

ではいる  
そしたらawscliが使う既定権限を~/.aws/configに記述する

    [default]
    output = text
    region = ap-northeast-1
    aws_access_key_id = 'AWS_ACCESS_KEY'
    aws_secret_access_key = 'AWS_SECRET_KEY'

プロジェクトディレクトリ(eb_wt_django)に移動して、ebコマンドを使って初期設定をする

    eb init
    (region を選択)
    (Application Nameを入力 ここではEB_WT_Django)
    (It appears you are using Python. Is this correct?　にyを選択)
    (バージョンを選択　ここでは3.4)
    (ssh接続許可yを選択)
    (新規鍵を入力か、既存のものを選択)
    (*鍵を新規で作った場合、パスフレーズ入力後、~/.sshに鍵ができているのて、ssh利用時にはそれが使われる)

で、AWSにEBのアプリができている  
ebアプリには環境をいくつも作れ、本番・テスト・ステージング…など、必要な用途に合わせて自由に各環境を作って運用できる
サンプル用の環境を作る

    eb create
    (環境名の入力)
    (DNSで使われるプリフィックスの入力)

ここまですると、初回のデプロイと同時に環境が作られる。　　
また、プロジェクトディレクトリ直下に.elasticbeanstalk/config.ymlができて、設定が保存される  
試しに現在ある環境リストをで表示してみる

    eb list