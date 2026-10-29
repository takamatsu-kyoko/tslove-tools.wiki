# QuickSetupGuide - windows

>[!CAUTION]
> このドキュメントは内容が古くなったため非推奨です。

----

このドキュメントでは windows10 において pythonをインストールしてからツールを実行するまでの流れを示します。

詳細な説明は行わず最短でツールの実行ができるような手順となっています。各操作の内容について詳細をお知りになりたい場合は他の資料をあたってください。

説明の内容や画面は2020年5月頃にwindows10 home(64bit ver.1909)で実行したものに基づきます。時期やバージョンによっては内容と異なる場合もあるので、その場合は適宜読み替えてください。

文章中の \ (バックスラッシュ) は 円記号に読み替えてください。

手順の概要は以下のとおりです。
1. windowsの種類を確認
2. Pythonのインストール
    1. サイトからダウンロード
    2. インストール
3. ツールのインストール
4. ツールの実行

## 0. ライセンスの確認

このドキュメントを含めtslove-toolsはMITライセンスのもとでリリースされています。[ライセンスファイル](https://github.com/takamatsu-kyoko/tslove-tools/blob/master/LICENSE)は配布物の中に同梱されています。

MITライセンスの一般的な和訳は[こちら](https://licenses.opensource.jp/MIT/MIT.html)にありますが、和訳とライセンスファイルの内容に差異がある場合はライセンスファイルの内容が優先されます。

## 1. windowsの種類(64bit版か32bit版)の確認

最近のwindowsには64bit版と32bit版が存在します。

pythonのインストーラーが64bit用と32bit用で別のもとが用意されているため、事前にwindowsのシステムの種類を確認します。

### 1. 設定アプリを起動します

`Winキー`を押してメニューを表示し、歯車のアイコンをクリックして設定アプリを起動します。

![設定アプリの起動](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/lookup-arch-01.png)

### 2. システムを選択します

設定アプリのシステムメニューを選択します。

![システムメニューの選択](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/lookup-arch-02.png)

### 3. バージョン情報を選択します

左側のメニューからバージョン情報を選択します。

![バージョン情報の選択](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/lookup-arch-03.png)

### 4. システムの種類を確認します

デバイスの仕様セクションのシステムの種類に書かれている内容を確認します。

- 64bitの場合
  - 64 ビット オペレーティングシステムと記載されています
- 32bitの場合
  - 32 ビット オペレーティングシステムと記載されています (多分)

以下の画面は64bitの場合の画面の例です。

![システムの種類](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/lookup-arch-04.png)

## 2. Python のインストール

### 1. インストーラをダウンロードします

https://python.org/downloads/release/python-383/ を開きます。ページを進めるとFilesのセクションがあります。

インストーラーは64bit用と32bit用で別なので、先程確認したwindowsのシステムの種類に対応したインストーラーを選択します。

- 64bitの場合
  - Windows x86-64 web-based installer を選択します
- 32bitの場合
  - Windows x86 web-based installer を選択します

![Files](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/install-python-02.png)

ダウンロードしたインストーラーはそのまま実行してください。

![インストーラーの実行](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/install-python-03.png)

### 2. インストーラーの実行

インストーラーを実行すると以下の画面が表示されます。

画面下部の２つのチェックボックスのうち Add Python 3.8 to PATH のチェックボックスにチェックします。(Install launcher for all users (recommended) はどちらでよいですが、この手順書では外します)

チェックボックスの変更が終わったら Install Now の部分をクリックしてインストールを開始します。

![インストーラーの起動](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/install-python-04.png)

インストールが終わると以下のような画面が表示されるので、closeボタンを押してインストーラーを終了します。

![インストーラーの進捗](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/install-python-06.png)

## 3. ツールのインストール

### 1. コマンドプロンプトの起動

`Winキー`と`r`を同時に押してファイル名を指定して実行を開きます。名前欄に **cmd** と入力してOKボタンを押します。

![ファイル名を指定して実行](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/launch-shell-01.png)

コマンドプロンプトが起動します。

![コマンドプロンプト](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/launch-shell-02.png)

コマンド入力行の先頭は環境によっておそらく異なります。Windows10の場合は C:\Users\ユーザ名>となっていると思います。(ユーザ名の箇所は実際のwindowsのユーザ名になります)

### 2. 仮想環境の作成と有効化

コマンドプロンプトで **python -m venv tslove-tools** と入力してEnterを押します。この操作でtslove-tools用の仮想環境が作成されます。

(以降「入力してEnterを押します」は「入力します」と表記します)

![仮想環境の作成](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/install-tool-01.png)

つづいて **tslove-tools\Scripts\activate.bat** と入力します。この操作で仮想環境が有効化されます。

![仮想環境の有効化](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/install-tool-02.png)

仮想環境が有効になるとコマンド入力行の先頭に(tslove-tools)が追加されて表示されるようになります。

![仮想環境](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/install-tool-03.png)

もしactivate.batを実行しようとした際に「指定されたパスが見つかりません」と表示されて仮想環境の有効化に失敗する場合は、仮想環境作成時のコマンドをpythonからpyに変更して**py -m venv tslove-tools** のように入力してみてください。

### 3. ツールのインストール

![ツールのインストール](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/install-tool-06.png)

**pip install https://github.com/takamatsu-kyoko/tslove-tools/releases/download/vX.X.X/tslove-tools-X.X.X.tar.gz** と入力します。(このままコピーしても動かないのでご注意ください。続きをお読みください)


URLに含まれるX.X.Xはtslove-toolsのバージョン番号です。2020年7月26日現在最新版は0.4.0です。最新のリリースについては https://github.com/takamatsu-kyoko/tslove-tools/releases/latest を確認して読み替えてください。(読み替えは2箇所あります)


![パッケージファイル](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/install-tool-04.png)

pipのバージョンが最新ではないという警告メッセージ(WARNING: You are using pip version XX.X.X , however version YY.Y.Y is available.) が表示されることがあります。最初からインストールされているバージョンのpipでもツールのインストールには支障はないのでこのまま手順を進めてください。


## 4. ツールの実行

コマンドプロンプトで **diarydump -o Documents\tslove-diary** と入力します。Documents\tslove-diaryはファイルの出力先です。
環境によって読み替えが必要ですが、windows10でコマンド入力行の先頭が C:\Users\ユーザ名> でユーザ名がアルファベットの場合はおそらくこの指定で大丈夫です。

もし、windowsのユーザ名に日本語等アルファベット以外の文字を使用しいてコマンド入力行にアルファベット以外の文字が含まれる場合は diarydump を python -m tslove.diarydmp もしくは py -m tslove.diarydmp に読み替えてください。

- **python -m  tslove.diarydump -o Documents\tslove-diary**
  - 仮想環境の作成を python -m venv tslove-tools で行った場合
- **py -m  tslove.diarydump -o Documents\tslove-diary**
  - 仮想環境の作成を py -m venv tslove-tools で行った場合

![ツールの実行1](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/dump-diary-01.png)

ツールを実行するとT's Love のユーザ名とパスワードを求められるので入力してください。

パスワードはのぞき見防止のため入力した文字が表示されないようになっています。

![ツールの実行2](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/dump-diary-02.png)

ログインに成功すると日記のダウンロードが始まります。

![ツールの実行3](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/dump-diary-03.png)

サーバの負荷を考慮し日記のダウンロードは一定間隔を開けているので時間がかかりますが、終了すると done. と表示されてコマンド入力行が再び表示されます。

![ツールの実行4](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/dump-diary-04.png)

Windows10の環境でファイルの出力先に Documents\tslove-diary を指定していた場合、ダウンロードしたファイルはドキュメントフォルダの中のtslove-diaryフォルダの中にあります。

![ファイルの出力](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-win/dump-diary-05.png)

tslove-diaryフォルダの中の数字のファイルが日記のファイル index ファイルが一覧のファイルです。

tslove-diaryフォルダの中にあるimagesフォルダの中に画像がダウンロードされています。

## おしまい

お疲れ様でした。Pythonのインストールからツールの実行までの手順は以上です。

### 後日もう一度実行したい場合

pythonとツールのインストールや仮想環境の作成は一度行えば次回以降は不要となります。後日改めてツールを実行したい場合の手順は以下のとおりです。

1. コマンドプロンプトの起動
    1. `Winキー` + `r` を押してファイル名を指定して実行を起動する
    2. **cmd**と入力してOKボタンを押しコマンドプロンプトを起動する
2. 仮想環境の有効化
    1. コマンドプロンプトで **tslove-tools\Scripts\activate.bat** と入力
3. ツールの実行
    1. コマンドプロンプトで **diarydump -o Documents\tslove-diary** と入力

tslove-tools の version 0.3.2 には再実行した際に一覧ファイル(index)を上書きしてしまうという不具合があります。支障がある場合は出力先のフォルダを退避(移動や名前の変更)してから実行してください。この不具合は 0.4.X以降で修正される予定です。

### バージョンアップ

ツールのバージョンアップは仮想環境を有効にした後で pip install を再度実行することで行います。

1. コマンドプロンプトの起動
    1. `Winキー` + `r` を押してファイル名を指定して実行を起動する
    2. **cmd**と入力してOKボタンを押しコマンドプロンプトを起動する
2. 仮想環境の有効化
    1. コマンドプロンプトで **tslove-tools\Scripts\activate.bat** と入力
3. 新しいバージョンをインストール
    1. コマンドプロンプトで **pip install https://github.com/takamatsu-kyoko/tslove-tools/releases/download/vX.X.X/tslove-tools-X.X.X.tar.gz** と入力
    - バージョン番号(X.X.X)の箇所は最新のバージョンに読み替えてください



### コマンドラインオプション等の詳細

ツールの実行方法に関するドキュメントは[こちら](https://github.com/takamatsu-kyoko/tslove-tools/blob/master/doc/diarydump.rst)にもありますので参照してください。