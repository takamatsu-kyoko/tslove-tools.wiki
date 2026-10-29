# QuickSetupGuide - macOS

>[!CAUTION]
> このドキュメントは内容が古くなったため非推奨です

----


このドキュメントでは macOS において pythonをインストールしてからツールを実行するまでの流れを示します。

詳細な説明は行わず最短でツールの実行ができるような手順となっています。各操作の内容について詳細をお知りになりたい場合は他の資料をあたってください。

説明の内容や画面は2022年2月頃にmacOS Big Sur (バージョン 11.6.4)で実行したものに基づきます。時期やバージョンによっては内容と異なる場合もあるので、その場合は適宜読み替えてください。


手順の概要は以下のとおりです。
1. Pythonのインストール
2. 仮想環境の作成
3. ツールのインストール
4. ツールの実行

## 0. ライセンスの確認

このドキュメントを含めtslove-toolsはMITライセンスのもとでリリースされています。[ライセンスファイル](https://github.com/takamatsu-kyoko/tslove-tools/blob/master/LICENSE)は配布物の中に同梱されています。

MITライセンスの一般的な和訳は[こちら](https://licenses.opensource.jp/MIT/MIT.html)にありますが、和訳とライセンスファイルの内容に差異がある場合はライセンスファイルの内容が優先されます。

## 1. ターミナルの起動

ツールの実行やpythonのインストールはコマンドラインで行いますので、まずターミナルを起動します。

1. Finderのメニューから`移動`→`アプリケーション`を選択してアプリケーションフォルダを開きます

![Finderメニュー](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/launch-shell-01.png)

2. アプリケーションフォルダ内の`ユーティリティ`フォルダをダブルクリックして開きます

![アプリケーションフォルダ](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/launch-shell-02.png)

3. ユーティリティフォルダ内の`ターミナル`をダブルクリックします

![ユーティリティフォルダ](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/launch-shell-03.png)

4. ターミナルのウィンドウが開きます

![ターミナルウィンドウ](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/launch-shell-04.png)

## 2. Pythonのインストール

tslove-toolsの実行にはpythonのバージョン3系のものが必要ですが、現状macOSに標準でインストールされているpythonはバージョン2系のものです。python3系のインストールについては複数の方法がありますがこの手順ではコマンドラインデベロッパーツール経由でのインストールを行います。

ターミナルにて **python3 --version** と入力して`Enter`を押します。(以降「入力してEnterを押します」は「入力します」と表記します)

入力するのは python ではなく python3 です。 末尾の３を付けずに python と入力した場合はバージョン2系のpythonを指定したことになりますのでご注意ください。

![python3 --version](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/install-python-01.png)

入力後 Python 3.8.2 のように3から始まる番号が表示された場合はバージョン3系のPythonはインストールされています。以降の手順は飛ばして 3. 仮想環境の作成と有効化 へ進んでください。

バージョン3系のPythonがインストールされていない場合次のようなウィンドウが開きます。インストールボタンをクリックしてインストールを開始します。途中で使用許諾契約が表示された場合は内容を確認してインストールを継続する場合は同意するボタンをクリックします。

![インストールの確認](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/install-python-02.png)

インストールが完了すると次のようなウィンドウが表示されるので完了ボタンをクリックしてウィンドウを閉じます。

![インストールの完了](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/install-python-03.png)

再度ターミナルにて **python3 --version** と入力します。Python 3.8.2 のようなバージョンが表示されたらバージョン3系のPythonのインストールは完了です。

![python3 --version(インストール後)](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/install-python-04.png)

## 3. 仮想環境の作成と有効化

ターミナルにて **python3 -m venv tslove-tools** と入力します。この操作でtslove-tools用の仮想環境が作成されます。(pythonではなくpython3です。ご注意ください)

![python -m venv tslove-tools](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/install-tool-01.png)

つづいて **source tslove-tools/bin/activate** と入力します。この操作で仮想環境が有効化されます。

![souce tslove-tools/bin/activate](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/install-tool-02.png)

仮想環境が有効になるとコマンド入力行の先頭に(tslove-tools)が追加されて表示されるようになります。

![仮想環境が有効化された状態](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/install-tool-03.png)

つづいて pip のアップグレードを行います。**pip install --upgrade pip** と入力します。

![pip install --upgrade pip](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/install-tool-04.png)

(pipとはpythonのプログラムをインストールするための仕組みです。本ドキュメント作成時点ではインストールされるpipのバージョンが古く以降に説明するtslove-toolsのインストールに支障があるためこのタイミングでアップグレードしておきます)

## 4. tslove-toolsのインストール

**pip install https://github.com/takamatsu-kyoko/tslove-tools/releases/download/vX.X.X/tslove-tools-X.X.X.tar.gz** と入力します。(このままコピーしても動かないのでご注意ください。続きをお読みください)

![pip install tslove-tools](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/install-tool-05.png)

URLに含まれるX.X.Xはtslove-toolsのバージョン番号です。2022年2月27日現在最新版は0.4.3です。最新のリリースについては https://github.com/takamatsu-kyoko/tslove-tools/releases/latest を確認して読み替えてください。(読み替えは2箇所あります)

インストール自体は上記のpip install で完了しますが、このまま作業を続ける場合は **rehash** と入力します。一度ターミナルを閉じて再度実行する場合は不要です。

![rehash](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/install-tool-06.png)

## 5. diarydumpの実行

ターミナルにて **diarydump -o Documents/tslove-diary** と入力します。Documents/tslove-diaryはファイルの出力先です。

![diarydump -o Documents/tslove-diary](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/dump-diary-01.png)

ツールを実行するとT's Love のユーザ名とパスワードを求められるので入力してください。

パスワードはのぞき見防止のため入力した文字が表示されないようになっています。

![ユーザ名とパスワードの入力](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/dump-diary-02.png)

ログインに成功すると日記のダウンロードが始まります。

![diarydump実行中の様子](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/dump-diary-03.png)

サーバの負荷を考慮し日記のダウンロードは一定間隔を開けているので時間がかかりますが、終了すると done. と表示されます。

![diarydump完了の様子](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/dump-diary-04.png)

ターミナルを終了するには **exit** と入力します。プロセスが完了しましたと表示されたらターミナルを終了します。

![exit](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/exit-shell-01.png)

出力先に Documents/tslove-diary を指定していた場合、ダウンロードしたファイルは書類フォルダの中のtslove-diaryフォルダの中にあります。

![tslove-diaryフォルダ](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/dump-diary-05.png)

tslove-diaryフォルダの中の数字.htmlのファイルが日記のファイルで index.html ファイルが一覧のファイルです。

tslove-diaryフォルダの中にあるimagesフォルダの中に画像がダウンロードされています。

## おしまい

お疲れ様でした。Pythonのインストールからツールの実行までの手順は以上です。

### 後日もう一度実行したい場合

pythonとtslove-toolsのインストールや仮想環境の作成は一度行えば次回以降は不要となります。後日改めてdiarydumpを実行したい場合の手順は以下のとおりです。

1. ターミナルの起動
   1. Finderのメニューから`移動`→`アプリケーション`を選択してアプリケーションフォルダを開きます
   2. アプリケーションフォルダ内の`ユーティリティ`フォルダをダブルクリックして開きます
   3. ユーティリティフォルダ内の`ターミナル`をダブルクリックします
2. 仮想環境の有効化
   1. ターミナルにて **source tslove-tools/bin/activate** と入力
3. diarydumpの実行
   1. ターミナルにて **diarydump -o Documents/tslove-diary** と入力

### バージョンアップ

ツールのバージョンアップは仮想環境を有効にした後で pip install を再度実行することで行います。

1. ターミナルの起動
   1. Finderのメニューから`移動`→`アプリケーション`を選択してアプリケーションフォルダを開きます
   2. アプリケーションフォルダ内の`ユーティリティ`フォルダをダブルクリックして開きます
   3. ユーティリティフォルダ内の`ターミナル`をダブルクリックします
2. 仮想環境の有効化
   1. ターミナルにて **source tslove-tools/bin/activate** と入力
3. 新しいバージョンをインストール
   1. ターミナルにて **pip install https://github.com/takamatsu-kyoko/tslove-tools/releases/download/vX.X.X/tslove-tools-X.X.X.tar.gz** と入力
   - バージョン番号(X.X.X)の箇所は最新のバージョンに読み替えてください

## コマンドラインオプション等の詳細

ツールの実行方法に関するドキュメントは[こちら](https://github.com/takamatsu-kyoko/tslove-tools/blob/master/doc/diarydump.rst)にもありますので参照してください。

## 書類フォルダへのアクセス制限について

macOSの機能としてターミナルで動作するプログラムから書類フォルダへのアクセスが制限されることがあります。たとえば別の環境で取得したダウンロードしたファイルをコピーしてきてそのフォルダを出力先に指定した場合などに発生します。

ターミナルで動作するプログラムが最初に書類フォルダにアクセスしようとした際に以下のウィンドウが表示されます。その場合はOKボタンをクリックしてください。

![アクセス許可を求めるウィンドウ](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/allow-access-folder-01.png)

以前に許可しないを選択していたなどでこのウィンドウが表示されなかった場合は以下の手順でターミナルからのアクセスを許可します。

1. `リンゴマーク`→`システム環境設定`を選択してシステム環境設定を開きます

![リンゴマーク](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/allow-access-folder-02.png)

2. `セキュリティとプライバシー`を選択します

![システム環境設定](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/allow-access-folder-03.png)

3. `プライバシー`タグを選択して左側のリストから`ファイルとフォルダ`を選択します
4. 下のアプリケーションにファイルとフォルダのアクセスを許可。の中からターミナルの下にある "書類"フォルダ の前あるチェックボックスをチェックします

![セキュリティとプライバシー](https://github.com/takamatsu-kyoko/tslove-tools/blob/images/quicksetupguide-macos/allow-access-folder-04.png)


