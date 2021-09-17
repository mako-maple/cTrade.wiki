# 市場情報取得用ファイルを作成

V_MarketDataRequest.cpp  
W_MarketDataIncrementalRefresh.cpp  


## 追加したメッセージを呼び出せるように修正

Application.h  
Appclication.cpp  

# コンパイル

追加したソースもコンパイル対象に含めて

```bash
sed  -ie  '/client\.cpp \\$/a\        V_MarketDataRequest\.cpp \\\n        W_MarketDataIncrementalRefresh\.cpp \\'  Makefile.am
```

コンパイル

```bash
make 
```


# 市場情報取得

起動したら V キーのあとEnter で < V > MarketDataRequest を送信  
市場情報が表示されること  


```bash
./client  client.config  SSL

x) Security List Request
V) Market Data Request

q) Quit

Action: V

20210916-23:59:31.521     109.694     2     109.696
20210916-23:59:32.218     109.695     1     109.696
20210916-23:59:32.466     109.694     2     109.696
20210916-23:59:33.335     109.693     3     109.696
20210916-23:59:34.225     109.694     2     109.696
20210916-23:59:34.991     109.695     1     109.696
20210916-23:59:35.193     109.694     2     109.696
20210916-23:59:35.406     109.696     1     109.697
```

市場情報の　［　取得日時　売値　差　買値　］　が表示されました
