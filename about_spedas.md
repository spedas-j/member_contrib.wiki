(オリジナルドキュメント作成日：2009年7月,  ここへの引っ越し日: 2013年9月)

# TDAS / SPEDAS とは？
SPEDAS は Space Physics Environment Data Analysis System の略。その実体はいわゆるTHEMIS Data Analysis software Suite (TDAS)。[THEMISプロジェクト](http://themis.ssl.berkeley.edu/index.shtml)のために開発・公開されてきたTDAS だが、THEMIS以外の衛星・地上データのライブラリがかなり増えてきたので、将来的にはこのような一般的な名前にしたいらしい。2012年12月のAGUの際には「こういう名前にして枠組を拡張してくぞ！」という宣言をTDAS開発チームがしている。ただ2013年9月現在、まだTDAS という名前の方が通りがいいので、以下ではTDASという単語を使うことにする。

# それでTDAS とはなに？
いわゆるTHEMIS tool, THEMISデータ解析ソフトのこと。カリフォルニア大学バークレー校(UCB)の研究者がでWind, FAST, CLUSTER衛星などのデータ解析ソフトとして長年開発してきた、IDL プログラム集。その後THEMIS PIのV. Angelopoulosがロサンゼルス校(UCLA)移ったので、UCLAの開発チームも一緒に開発を行っている。

IDLのメモリー上に読み込んだ各種データを **”tplot変数”と呼ばれるメタ情報付きデータ構造体** として管理し、tplot変数を直接引数にとる各種procedure, 関数で様々な処理を行うことができる。データの配列数・次元を明示的にプログラムに書かなくてもいいので、データ処理のためのプログラムが非常にシンプルに書ける。そのため割と低learning cost で習得することができる。

またTHEMISプロジェクトに合わせて、データファイルをネットワーク越しに自動でdownloadするprocedureが整備された。この恩恵は絶大で、データの在処を人づてに聞いたり、または計算機で検索したり、またそこからデータファイルをダウンロードしてローカルな計算機に整理整頓して置く(つまりDB化)という作業、さらにそこからデータを読み出すプログラムを自作するなど、データ解析にはいつも付きまとっていた一連の作業からユーザーを解放してくれる。

## TDASを自分のPCにインストールする

TDASは単なるIDL procedure群なので、IDL ver.6.3以降が動くWindows PC, Mac, Linux, Sunなら、どの環境でも動かすことができる。UCBのサーバーにあるzipファイルをダウンロードして解凍すればよいが、最近のversionのzipファイルは以下にも置いてある:

[http://gemsis01.stelab.nagoya-u.ac.jp/data/SATELLITE/themis/software/tdas/](http://gemsis01.stelab.nagoya-u.ac.jp/data/SATELLITE/themis/software/tdas/) 

ここにある最新のthmsw_current.zip というファイルがそれ。これを自分のPC上の適当なdirectoryに展開して、その中の”idl” directory以下がIDL_PATH に含まれるように設定するだけ。
なお、まったく新規にTDASをインストールする場合、Windows XP + IDL 7.0 の環境へインストールに関しては以下のURLに簡単なマニュアルがあるので、参考にするとよい。

[http://gemsis01.stelab.nagoya-u.ac.jp/data/SATELLITE/themis/doc/tdas_install_for_WinXP_STEL.pdf](http://gemsis01.stelab.nagoya-u.ac.jp/data/SATELLITE/themis/doc/tdas_install_for_WinXP_STEL.pdf) 


その後 idl [ENTER] でIDL起動、TDASをCUIで使う場合はthm_init [ENTER]、GUIを起動する場合は thm_gui [ENTER] (thm_initはthm_guiの中で自動実行される)。


### IDL_GEOPACKをインストールする

JHU/APL のHaje Korth氏より、Tsyganenko model計算およびGEOPACK(地球物理系の座標変換、磁力線トレースツール)をIDL上で動かすためのdynamic library module (DLM) が提供されており、これをインストールするとTDASの中のTsyganenko model関係のprocedureが使用できるようになる。Tsyganenko model計算をするつもりがなければ、インストールする必要はない。
gemsis01には既にインストール済みであるが、自分のPC, Mac, Linuxマシーンにも簡単にインストールできる。以下のzipファイルをダウンロードして、適当な場所に展開する。

[http://gemsis01.stelab.nagoya-u.ac.jp/data/SATELLITE/themis/software/idl_geopack/current/idl_geopack_all_67.zip](http://gemsis01.stelab.nagoya-u.ac.jp/data/SATELLITE/themis/software/idl_geopack/current/idl_geopack_all_67.zip) 

中にはWindows, Mac-PPC, Mac-x86, Sun, Sun64, Linux32, Linux64 用のファイルが置いてあるので、自分の計算機環境用のidl_geopack.dlm, idl_geopack.so (Windowsの場合はidl_geopack.dll)を、IDL_PATHが通っている場所に置いておくだけでよい。Sun64の場合は一緒にlibfsu.so.1 とlibsunmath.so.1 もコピーしないとうまく動かない。IDLが起動した状態で geopack_help [ENTER]と入力して、コマンドの使い方が表示されればインストールは成功している。

### TDASのマニュアル等

UCBに置いてあるdocumentのコピーが以下にある:

[http://gemsis01.stelab.nagoya-u.ac.jp/data/SATELLITE/themis/doc/](http://gemsis01.stelab.nagoya-u.ac.jp/data/SATELLITE/themis/doc/)  

またここにMay2008のGEMSIS meetingで堀が発表したTHEMIS analyais@STEL 2008年5月版のpptファイルも置いてある。

TDASの各IDL procedureの説明はTDAS distribution内のhtmlファイルに書いてある。gemsis01にインストールされているTDASのものは、以下のURLから参照可能:

[http://gemsis01.stelab.nagoya-u.ac.jp/data/SATELLITE/themis/socware/tdas/current/idl/_thmsw_doc.html](http://gemsis01.stelab.nagoya-u.ac.jp/data/SATELLITE/themis/socware/tdas/current/idl/_thmsw_doc.html) 


{{anchor anchor_4}}
!!TDASでプロットを作る際の標準的な手順

1.	日時を指定
(GUI: time range をクリック, CUI: timespan )

2.	データを指定、ロード
(GUI: Data Choices &#61664; Load Data, CUI: thm_load_xxx, “xxx”は観測器の略称)

3.	プロットする
(GUI: Active Data欄に対象tplot var.を入れてDraw Plot, CUI: tplot, vars)

## Tplot var. (tplot変数)とは

スカラー量またはベクトル量の時系列データと、そのデータについての情報(作成日時、作成者、単位、データ構造、プロット属性など)が入った構造体を指すタグのようなもの。IDL上では単なる文字列であるが、tplot var.を引数にとるIDL procedure (subroutineとかfunction、例えばtplot )に与えると、その文字列が指す構造体を参照して処理を行う。またIDL のメモリー上にある全てのtplot var.には通し番号が振られており、tplot var.を引数にとるprocedureはその通し番号を引数としてとることもできる。

時系列の時刻ラベルはTDAS内部での時刻表現、1970年1月1日00:00:00 UTからの秒数を倍精度小数(double)で表したもの、を使用している。自分で計算すると間違えやすいので、time_double() 関数を使って計算する方がよい。

Tplot var.を文字列でtplot 等の引数にする場合case-sensitiveになるので、大文字・小文字を正確に書く必要がある。また*, ? などのワイルドカードが使える。例えばtha_dens, tha_temp, tha_vel_x, tha_vel_y, tha_vel_z という5つのtplot var.がある場合:

tplot, ‘tha*’ 	;; 全てプロット

tplot,’tha_vel_?’	;; tha_vel_x, tha_vel_y, tha_vel_z の3つをプロット

## メモリー上のtplot var.をリスト表示: tplot_names, tnames()

tplot_names はそのまま実行すると、メモリー上にあるtplot var. 全部のリストを通し番号付きで表示する。またこれもワイルドカード付きの文字列を引数にとることができ、例えばtplot_names, ‘tha*’ とやることで、THEMIS-A probeに関するtplot var.のみをリストアップしたりできる。またtplot_names, /current とすると、直前のtplot commandでプロットされたtplot var.をリストアップする。さらにtplot_names, ‘tplot_var’,/verbose とすることで、tplot_varの詳細な情報(配列構造、データ属性など)が表示される。

tnames()も同様だが、これは文字列を返す関数なので、str = tnames() のようにして使う。str にはtplot var.の名前(文字列)が代入される。tnames()が返すtplot var.が複数あれば、str は文字列配列になる。またキーワードセットとして/tplotを加えると，直前のtplot commandで描画されたtplot変数名のみがstrに格納される。

## Tplot var.の中身をIDLの通常の変数に代入する

get_data, 'tplot_var', data=d 

d はX, Yという2つの要素を持つ構造体になる。粒子スペクトルのようなデータ(時間のほかに2次元、計3次元)ではさらにVという要素も付け加わる。

d.x: 時系列の時刻ラベルが入った倍精度小数値の配列

d.y: 各時刻でのデータ値が入った配列。データがスカラー量ならXと同じ数の1-D配列、ベクトル量なら[時刻ラベルの数] x 3という2-D配列、さらにenergy spectrum のようなデータの場合、[時刻ラベルの数] x [energy channel数] という2-D配列になる

d.v: データのうちの第２次元目が物理量を伴う場合、その値がこの配列に入る。具体的には粒子のenergy spectrumの場合、各energy channelのエネルギーの値がここに入る

例えば時刻N個分の30 energy channelのエネルギースペクトルデータの場合、d.x はN個の1次元配列、d.y はN×30の2次元配列となり、d.vもN×30の2次元配列となる。

## IDL上の変数から新たなtplot var.を生成する

store_data, ‘tplot_var’, data=d      (tplot_var は新しい変数の名前を指す文字列)

d は上記のget_data のところで書いたようなX, Yの要素を持つ構造体。Xは時刻ラベルであるがTDAS内部の時刻表記にする必要がある。
また”data”の後ろにIDLの構造体定義式をそのまま書くこともできる。例えば時刻ラベルが入った1440個のdouble配列、tlbl (dblarr(1440)) と、3-Dベクトル量のデータが入った配列、vec (fltarr(1440,3))を作成したあと、以下のようなcommandでtplot var.を生成することができる。

store_data, ‘tplot_var’, data={ x:tlbl, y:vec } 

### TDAS distributionに含まれるprocedures

置き場所: /data/SATELLITE/themis/software/tdas/current/idl/ 以下

[http://gemsis01.stelab.nagoya-u.ac.jp/data/SATELLITE/themis/software/tdas/current/idl/](http://gemsis01.stelab.nagoya-u.ac.jp/data/SATELLITE/themis/software/tdas/current/idl/) からアクセス可能

crib sheet は以下のdirectory、またはその配下のdirectoryのいたる所に散らばっている
