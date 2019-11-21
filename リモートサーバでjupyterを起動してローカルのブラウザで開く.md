1. サーバを立てる（当たり前）
1. node.js, python3をインストール
1. jupyter, jupyterlabをインストール
1. サーバでポートフォワードを許可
1. sshクライアントでポートフォワードの設定をする
1. `jupyter notebook --generate-config`を実行（`~/.jupyter/jupyter_notebook_config.py`が作成される）
1. `~/.jupyter/jupyter_notebook_config.py`に下記を追記

    ```
    c = get_config()
    c.IPKernelApp.pylab = 'inline'
    c.NotebookApp.ip = '0.0.0.0'
    c.NotebookApp.open_browser = False
    c.NotebookApp.port = 8088
    c.NotebookApp.token = ''
    ```

1. jupyter labを起動
1. ローカルのブラウザで`localhost:[portNo]`にアクセス（portNoはポートフォワードで設定したやつ）

※パスワード設定したらなぜかパスワードがはねられるのでその辺は要調査