# 新規注文用のファイルを作成

< D > NewOrderSingle　新規注文の送信用  
< AF > OrderMassStatusRequest　注文一覧取得要求の送信用  
< F > OrderCancelRequest　注文取消し要求の送信用  
< 8 > ExecutionReport　注文結果、注文一覧要求結果、注文取消結果の受信用  


## 追加したメッセージを呼び出せるように修正

Application.h  
Appclication.cpp  

## 市場情報取得時にUTC時刻も表示するように修正

W_MarketDataIncrementalRefresh.cpp  


# コンパイル

追加したソースもコンパイル対象に含めるよう Makefile.am を修正してコンパイル  

```bash
make 
```


# 新規注文

```bash
x) Security List Request
V) Market Data Request

1) New Order Buy
2) New Order Sell
A) Order List

q) Quit

Action:
```

起動したら V キーのあとEnter で < V > MarketDataRequest を送信  
市場情報が表示されること  

#### よいタイミング？で  １ キーのあとEnter で < D > NewOrderSingle を［買い］方向で送信  

```bash

Action: 1
--- < D > ---- NewOrderSingle --------
  ID 24  Side BUY  Type LIMIT  Qty 10000  Px 100.000  New True

--- < 8 > ---- ExecutionReport --------
   37 OrderID        : 12355075
   41 origClOrdID    :
   11 ClOrdID        : 24
  911 TotNumReports  :
  150 ExecType       : 0  New
   39 OrderStatus    : 0  New
   55 Symbol         : 4
   54 Side           : 1
   38 OrderQty       : 10000
   40 OrdType        : 2
   44 Price          : 100
   99 StopPx         :
   59 TimeInForce    : 6
  126 ExpireTime     : 20211006-21:16:52.000
  151 LeavesQty      : 10000
   14 CumQty         : 0
   32 LastQty        :
    6 AvgPx          :
   60 TransactTime   : 20211006-21:16:22.651
   58 Text           :
  103 OrdRejReason   :
  721 PosMaintRptID  : 4895403
  584 MassStatusReqID:
```

##### 30秒放置すると注文自動無効

```bash
--- < 8 > ---- ExecutionReport --------
   37 OrderID        : 12355075
   41 origClOrdID    :
   11 ClOrdID        : 24
  911 TotNumReports  :
  150 ExecType       : C  Expired
   39 OrderStatus    : C  Expired
   55 Symbol         : 4
   54 Side           : 1
   38 OrderQty       : 10000
   40 OrdType        : 2
   44 Price          : 100
   99 StopPx         :
   59 TimeInForce    : 6
  126 ExpireTime     : 20211006-21:16:52.000
  151 LeavesQty      : 10000
   14 CumQty         : 0
   32 LastQty        :
    6 AvgPx          :
   60 TransactTime   : 20211006-21:16:52.001
   58 Text           :
  103 OrdRejReason   :
  721 PosMaintRptID  : 4895403
  584 MassStatusReqID:
```


#### よいタイミング？で  ２ キーのあとEnter で < D > NewOrderSingle を［売り］方向で送信  

```bash
--- < D > ---- NewOrderSingle --------
  ID 3  Side SELL  Type LIMIT  Qty 10000  Px 200.000  New True

--- < 8 > ---- ExecutionReport --------
   37 OrderID        : 12355085
   41 origClOrdID    :
   11 ClOrdID        : 3
  911 TotNumReports  :
  150 ExecType       : 0  New
   39 OrderStatus    : 0  New
   55 Symbol         : 4
   54 Side           : 2
   38 OrderQty       : 10000
   40 OrdType        : 2
   44 Price          : 200
   99 StopPx         :
   59 TimeInForce    : 6
  126 ExpireTime     : 20211006-21:21:26.000
  151 LeavesQty      : 10000
   14 CumQty         : 0
   32 LastQty        :
    6 AvgPx          :
   60 TransactTime   : 20211006-21:20:56.140
   58 Text           :
  103 OrdRejReason   :
  721 PosMaintRptID  : 4895412
  584 MassStatusReqID:
```

##### 売り方向も 30秒放置すると注文自動無効

```bash
--- < 8 > ---- ExecutionReport --------
   37 OrderID        : 12355085
   41 origClOrdID    :
   11 ClOrdID        : 3
  911 TotNumReports  :
  150 ExecType       : C  Expired
   39 OrderStatus    : C  Expired
   55 Symbol         : 4
   54 Side           : 2
   38 OrderQty       : 10000
   40 OrdType        : 2
   44 Price          : 200
   99 StopPx         :
   59 TimeInForce    : 6
  126 ExpireTime     : 20211006-21:21:26.000
  151 LeavesQty      : 10000
   14 CumQty         : 0
   32 LastQty        :
    6 AvgPx          :
   60 TransactTime   : 20211006-21:21:26.001
   58 Text           :
  103 OrdRejReason   :
  721 PosMaintRptID  : 4895412
  584 MassStatusReqID:
```


# 注文一覧と注文取消

注文した後で Ａ キーのあとEnter で 注文一覧<AF> を送信  
注文一覧が表示されること  

表示された注文に対して自動的に注文取消<F> を送信し  
注文取消情報が表示されること  

#### 買いと売りの注文を出して

```bash

--- < D > ---- NewOrderSingle --------
  ID 4  Side BUY  Type LIMIT  Qty 10000  Px 100.000  New True

--- < 8 > ---- ExecutionReport --------
   37 OrderID        : 12355088
   41 origClOrdID    :
   11 ClOrdID        : 4
  911 TotNumReports  :
  150 ExecType       : 0  New
   39 OrderStatus    : 0  New
   55 Symbol         : 4
   54 Side           : 1
   38 OrderQty       : 10000
   40 OrdType        : 2
   44 Price          : 100
   99 StopPx         :
   59 TimeInForce    : 6
  126 ExpireTime     : 20211006-21:24:00.000
  151 LeavesQty      : 10000
   14 CumQty         : 0
   32 LastQty        :
    6 AvgPx          :
   60 TransactTime   : 20211006-21:23:30.759
   58 Text           :
  103 OrdRejReason   :
  721 PosMaintRptID  : 4895415
  584 MassStatusReqID:


--- < D > ---- NewOrderSingle --------
  ID 5  Side SELL  Type LIMIT  Qty 10000  Px 200.000  New True

--- < 8 > ---- ExecutionReport --------
   37 OrderID        : 12355089
   41 origClOrdID    :
   11 ClOrdID        : 5
  911 TotNumReports  :
  150 ExecType       : 0  New
   39 OrderStatus    : 0  New
   55 Symbol         : 4
   54 Side           : 2
   38 OrderQty       : 10000
   40 OrdType        : 2
   44 Price          : 200
   99 StopPx         :
   59 TimeInForce    : 6
  126 ExpireTime     : 20211006-21:24:01.000
  151 LeavesQty      : 10000
   14 CumQty         : 0
   32 LastQty        :
    6 AvgPx          :
   60 TransactTime   : 20211006-21:23:31.500
   58 Text           :
  103 OrdRejReason   :
  721 PosMaintRptID  : 4895416
  584 MassStatusReqID:
```

#### 注文一覧を要求

```bash
--- < AF > ---- OrderMassStatusRequest --------

```

［売り］の注文(Side=2)確認後に、自動的に <F> キャンセル要求を送信

```bash
--- < 8 > ---- ExecutionReport --------
   37 OrderID        : 12355089
   41 origClOrdID    :
   11 ClOrdID        : 5
  911 TotNumReports  : 2
  150 ExecType       : I  Order Status
   39 OrderStatus    : 0  New
   55 Symbol         : 4
   54 Side           : 2
   38 OrderQty       : 10000
   40 OrdType        : 2
   44 Price          : 200
   99 StopPx         :
   59 TimeInForce    : 6
  126 ExpireTime     : 20211006-21:24:01.000
  151 LeavesQty      : 10000
   14 CumQty         : 0
   32 LastQty        :
    6 AvgPx          :
   60 TransactTime   : 20211006-21:23:31.500
   58 Text           :
  103 OrdRejReason   :
  721 PosMaintRptID  : 4895416
  584 MassStatusReqID: 6

--- < F > ---- OrderCancelRequest --------
  ID 5


```

［買い］の注文(Side=1)確認後に、自動的に <F> キャンセル要求を送信

```bash
--- < 8 > ---- ExecutionReport --------
   37 OrderID        : 12355088
   41 origClOrdID    :
   11 ClOrdID        : 4
  911 TotNumReports  : 2
  150 ExecType       : I  Order Status
   39 OrderStatus    : 0  New
   55 Symbol         : 4
   54 Side           : 1
   38 OrderQty       : 10000
   40 OrdType        : 2
   44 Price          : 100
   99 StopPx         :
   59 TimeInForce    : 6
  126 ExpireTime     : 20211006-21:24:00.000
  151 LeavesQty      : 10000
   14 CumQty         : 0
   32 LastQty        :
    6 AvgPx          :
   60 TransactTime   : 20211006-21:23:30.759
   58 Text           :
  103 OrdRejReason   :
  721 PosMaintRptID  : 4895415
  584 MassStatusReqID: 6

--- < F > ---- OrderCancelRequest --------
  ID 4

```

### キャンセル要求結果

```bash
--- < 8 > ---- ExecutionReport --------
   37 OrderID        : 12355089
   41 origClOrdID    : 5
   11 ClOrdID        : 7
  911 TotNumReports  :
  150 ExecType       : 4  Cancelled
   39 OrderStatus    : 4  Cancelled
   55 Symbol         : 4
   54 Side           : 2
   38 OrderQty       : 10000
   40 OrdType        : 2
   44 Price          : 200
   99 StopPx         :
   59 TimeInForce    : 6
  126 ExpireTime     : 20211006-21:24:01.000
  151 LeavesQty      : 10000
   14 CumQty         : 0
   32 LastQty        :
    6 AvgPx          :
   60 TransactTime   : 20211006-21:23:32.956
   58 Text           :
  103 OrdRejReason   :
  721 PosMaintRptID  : 4895416
  584 MassStatusReqID:

--- < 8 > ---- ExecutionReport --------
   37 OrderID        : 12355088
   41 origClOrdID    : 4
   11 ClOrdID        : 8
  911 TotNumReports  :
  150 ExecType       : 4  Cancelled
   39 OrderStatus    : 4  Cancelled
   55 Symbol         : 4
   54 Side           : 1
   38 OrderQty       : 10000
   40 OrdType        : 2
   44 Price          : 100
   99 StopPx         :
   59 TimeInForce    : 6
  126 ExpireTime     : 20211006-21:24:00.000
  151 LeavesQty      : 10000
   14 CumQty         : 0
   32 LastQty        :
    6 AvgPx          :
   60 TransactTime   : 20211006-21:23:33.224
   58 Text           :
  103 OrdRejReason   :
  721 PosMaintRptID  : 4895415
  584 MassStatusReqID:
```

無事に注文がキャンセルされました










<HR>


# サーバ設置地域の検証

### 東京サーバの場合

FXサーバが送信して、東京サーバが受信するまで約 0.128 秒かかっている  

東京サーバ受信時刻　　　　　 FXサーバ送信時刻  
2021/09/22 02:20:55.131   20210922-02:20:55.003     109.368     3     109.371  
2021/09/22 02:21:03.170   20210922-02:21:03.043     109.369     3     109.372  
2021/09/22 02:21:03.727   20210922-02:21:03.599     109.367     5     109.372  
2021/09/22 02:21:08.021   20210922-02:21:07.894     109.366     4     109.370  
2021/09/22 02:21:08.879   20210922-02:21:08.752     109.366     5     109.371  
2021/09/22 02:21:09.542   20210922-02:21:09.415     109.369     4     109.373  
2021/09/22 02:21:10.043   20210922-02:21:09.916     109.368     5     109.373  
2021/09/22 02:21:25.886   20210922-02:21:25.759     109.370     4     109.374  
2021/09/22 02:21:27.506   20210922-02:21:27.379     109.371     3     109.374  
2021/09/22 02:21:33.242   20210922-02:21:33.115     109.370     4     109.374  
2021/09/22 02:21:34.134   20210922-02:21:34.006     109.369     5     109.374  

### ロンドンサーバの場合

FXサーバが送信して、ロンドンサーバが受信するまで約 0.005 秒  

ロンドンサーバ受信時刻　　　 FXサーバ送信時刻  
2021/09/22 02:25:48.012   20210922-02:25:48.007     109.369     2     109.371  
2021/09/22 02:25:50.670   20210922-02:25:50.665     109.370     2     109.372  
2021/09/22 02:25:50.871   20210922-02:25:50.865     109.372     1     109.373  
2021/09/22 02:25:51.172   20210922-02:25:51.167     109.371     3     109.374  
2021/09/22 02:25:55.021   20210922-02:25:55.016     109.370     3     109.373  
2021/09/22 02:25:55.208   20210922-02:25:55.203     109.370     2     109.372  
2021/09/22 02:25:55.781   20210922-02:25:55.776     109.370     3     109.373  
2021/09/22 02:25:55.962   20210922-02:25:55.957     109.371     3     109.374  
2021/09/22 02:25:56.783   20210922-02:25:56.778     109.371     2     109.373  
2021/09/22 02:25:56.976   20210922-02:25:56.971     109.370     3     109.373  
 

### 時間差比較

ロンドンと東京では地球約半周分の通信距離の差があるので東京に置いたサーバで取引しようとする場合、ロンドンに置いたサーバで取引している人たちよりも  
***約 0.123 秒遅れて*** 
情報を確認して、判断して、要求を出すことになる。  
ロンドンサーバで取引している人の注文やら決済やらが終わってから、東京サーバの人は情報を確認することになるわけで自動売買の場合は致命的な差になってしまう。  
  
たとえるなら電話での取引と、郵便での取引のようなもの。  
郵便で情報を受け取って、郵便で注文を出しても、電話で取引している人には絶対にかなわないわけで。  
サーバの物理的な場所というのはしっかり準備しなければならないということか。  


