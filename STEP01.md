# 自動売買用ディレクトリ作成

### examples 配下に自動売買用ディレクトリ client を作成

```bash
cd  examples
mkdir  client
cd  client
```

# 初期ファイル作成

Applicathion.h  
Application.cpp  
client.cpp  
client.config  
　※接続情報はcTraderのFIX APIメニューを確認して設定  
　　接続はSSLを利用するのでポートもSSLのポートを確認


# 設定ファイルダウンロード

cTraderの FIX4..4 用定義ファイル（xmlファイル）をダウンロードする

```bash
curl  -O  https://help.ctrader.com/fix/FIX44-CSERVER.xml
```


# Make 準備

### Makefile.am

他のディレクトリからコピーして持ってくる（一部sedで書き換え）

```bash
cat   ../tradeclient/Makefile.am  |  sed    -e 's/tradeclient/client/g'  >  Makefile.am
```

### 自動売買用 [ client ] ディレクトリもコンパイル対象に追加

examples　ディレクトリのファイルを編集

```bash
cd ..  
sed -ie 's/gui$/gui  client/' Makefile.am
```

一番上のディレクトリのファイルを編集

```bash
cd ..  
sed -i".org" -e "/^    examples\/executor\/Makefile/i     examples\/client\/Makefile" configure.ac
```

### 自動売買用 client ディレクトリのMakefileを作成

```bash
./bootstrap
./configure  --with-openssl
```


# コンパイル

```bash
cd  examples/client
make 
```


# 動作確認

### 起動
コンパイルした ./client  に設定ファイルを指定して、 SSL 接続を行う

```bash
./client   client.config   SSL
```

Logon の表示が出ること  
q キー入力＋Enterで Logout すること  

```bash
q) Quit
Action:
Logon - FIX.4.4:Sender.12345678->CSERVER:TRADE

Logon - FIX.4.4:Sender.12345678->CSERVER:QUOTE

q

Logout - FIX.4.4:Sender.12345678->CSERVER:TRADE

Logout - FIX.4.4:Sender.12345678->CSERVER:QUOTE
```

### 通信のログファイルが作成されていること

```bash
ls  store/
　　FIX.4.4-Sender.12345678-CSERVER-QUOTE.body
　　FIX.4.4-Sender.12345678-CSERVER-QUOTE.header
　　FIX.4.4-Sender.12345678-CSERVER-QUOTE.seqnums
　　FIX.4.4-Sender.12345678-CSERVER-QUOTE.session
　　FIX.4.4-Sender.12345678-CSERVER-TRADE.body
　　FIX.4.4-Sender.12345678-CSERVER-TRADE.header
　　FIX.4.4-Sender.12345678-CSERVER-TRADE.seqnums
　　FIX.4.4-Sender.12345678-CSERVER-TRADE.session

ls log/
　　FIX.4.4-Sender.12345678-CSERVER-QUOTE.event.current.log
　　FIX.4.4-Sender.12345678-CSERVER-QUOTE.messages.current.log
　　FIX.4.4-Sender.12345678-CSERVER-TRADE.event.current.log
　　FIX.4.4-Sender.12345678-CSERVER-TRADE.messages.current.log
　　GLOBAL.event.current.log
　　GLOBAL.messages.current.log
```

### うまくログインできない場合

設定ファイルの接続先やポート、Username、Password も確認   
ログファイルも確認（以下は見やすいように整形してます）  

```bash
cat  log/FIX.4.4-Sender.12345678-CSERVER-QUOTE.messages.current.log
　8=FIX.4.4
　9=142
　35=A
　34=1
　49=Sender.12345678
　52=20210804-21:11:13.848
　56=CSERVER
　57=QUOTE
　553=12345678
　554=password
　98=0
　108=30
　141=Y
　10=102
```

> 35=A  でログイン要求を投げている通信文で  
> 553=ユーザ名 と  
> 554=パスワード に client.config に設定した文字列が設定されていること  

