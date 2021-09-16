# 通貨一覧取得用ファイルを作成

x_SecurityListRequest.cpp  
y_SecurityList.cpp

## 追加したメッセージを呼び出せるように修正

Application.h  
Appclication.cpp  


## 標準仕様にない独自フィールドを利用するための修正

### cTrade/src/C++/FixFieldNumbers.h

ファイル末尾に独自仕様 1007、1008 を追加して

```bash
cat ../../src/C++/FixFieldNumbers.h  |   \
tr  '\n' '\\n'  |   \
sed -e 's/\}\\\}\\#endif \/\/FIX_FIELDNUMBERS_H/  const int SymbolName = 1007;  \/\/ spotware\\    const int SymbolDigits = 1008;  \/\/ spotware\\  \}\\\}\\#endif \/\/FIX_FIELDNUMBERS_H/'  |   \
tr '\\' '\n'  >  /tmp/FixFieldNumbers.h
```

差異を確認

```diff
diff  -u  ../../src/C++/FixFieldNumbers.h  /tmp/FixFieldNumbers.h
@@ -1533,6 +1533,8 @@
     const int StreamAsgnAckType = 1503;
     const int RelSymTransactTime = 1504;
     const int StreamAsgnType = 1617;
+    const int SymbolName = 1007;  // spotware
+    const int SymbolDigits = 1008;  // spotware
   }
 }
 #endif //FIX_FIELDNUMBERS_H
```

問題なければ反映

```bash
cp   /tmp/FixFieldNumbers.h   ../../src/C++/FixFieldNumbers.h
```


### cTrade/src/C++/FixFields.h

こちらも同じくファイル末尾に独自仕様 1007、1008 を追加して

```bash
cat ../../src/C++/FixFields.h  |   \
tr  '\n' '\\n'  |   \
sed -e 's/\}\\#endif \/\/FIX_FIELDS_H/  DEFINE_INT(SymbolName);   \/\/ spotware\\  DEFINE_STRING(SymbolDigits);    \/\/ spotware\\\}\\#endif \/\/FIX_FIELDS_H/'  |   \
tr '\\' '\n'  >  /tmp/FixFields.h
```

差異を確認

```diff
diff  -u  ../../src/C++/FixFields.h  /tmp/FixFields.h
@@ -1535,5 +1535,7 @@
   DEFINE_INT(StreamAsgnAckType);
   DEFINE_UTCTIMESTAMP(RelSymTransactTime);
   DEFINE_INT(StreamAsgnType);
+  DEFINE_INT(SymbolName);   // spotware
+  DEFINE_STRING(SymbolDigits);    // spotware
 }
 #endif //FIX_FIELDS_H
```

問題なければ反映

```bash
cp   /tmp/FixFields.h   ../../src/C++/FixFields.h
```



# 設定ファイルに取引したい通貨Noの設定を追加

### client.config

```cfg
～～追加～～

# OPTION setting
SYMBOL=4

～～～～～
```

SYMBOL の数値は取引可能通貨一覧から見つける


# Make 準備

### 追加したソースもコンパイル対象に含める

```bash
sed  -ie  '/client\.cpp \\$/a\        x_SecurityListRequest\.cpp \\\n        y_SecurityList\.cpp \\'  Makefile.am
```

### コンパイル

quickfix 本体側のソースに手を入れたので全体を再コンパイル

```bash
cd ../../
make 
sudo make install
```


# 取引可能通貨一覧の取得

組み込んだ < x > SecurityListRequest で通貨一覧を取得できること

### まずログイン

```bash
cd examples/client/
./client   client.config   SSL

x) SecurityListRequest

q) Quit

Action:
```


### x キーのあとEnter で < x > SecurityListRequest を発行

取引可能通貨一覧が表示されること

```bash
x

x) SecurityListRequest

q) Quit

Action:
Currency Pair List
        ID: 1    EURUSD  digit(5)
        ID: 2    GBPUSD  digit(5)
        ID: 3    EURJPY  digit(3)
        ID: 4    USDJPY  digit(3)

        *********************************************************************
        ID: 4    USDJPY  digit(3)
        *********************************************************************

        ID: 5    AUDUSD  digit(5)
        ID: 6    USDCHF  digit(5)
        ID: 7    GBPJPY  digit(3)
        ID: 8    USDCAD  digit(5)
        ID: 9    EURGBP  digit(5)
        ID: 10   EURCHF  digit(5)
        ID: 11   AUDJPY  digit(3)
        ID: 12   NZDUSD  digit(5)
        ID: 13   CHFJPY  digit(3)
        ID: 14   EURAUD  digit(5)
        ID: 15   CADJPY  digit(3)
        ID: 16   GBPAUD  digit(5)
        ID: 17   EURCAD  digit(5)
        ID: 18   AUDCAD  digit(5)
        ID: 19   GBPCAD  digit(5)
        ID: 20   AUDNZD  digit(5)
        ID: 21   NZDJPY  digit(3)
        ID: 22   USDNOK  digit(4)
        ID: 23   AUDCHF  digit(5)
        ID: 24   USDMXN  digit(4)
        ID: 25   GBPNZD  digit(5)
        ID: 26   EURNZD  digit(5)
        ID: 27   CADCHF  digit(5)
        ID: 28   USDSGD  digit(5)
        ID: 29   USDSEK  digit(4)
        ID: 30   NZDCAD  digit(5)
        ID: 31   EURSEK  digit(4)
        ID: 32   GBPSGD  digit(4)
        ID: 33   EURNOK  digit(4)
        ID: 34   EURHUF  digit(2)
        ID: 35   USDPLN  digit(4)
        ID: 36   USDDKK  digit(4)
        ID: 37   GBPNOK  digit(4)
        ID: 38   AUDDKK  digit(4)
        ID: 39   NZDCHF  digit(5)
        ID: 40   GBPCHF  digit(5)
        ID: 41   XAUUSD  digit(2)
        ID: 42   XAGUSD  digit(3)
        ID: 43   USDTRY  digit(5)
        ID: 44   NGAS  digit(3)
        ID: 45   USDZAR  digit(5)
        ID: 46   BTC/USD  digit(2)
        ID: 47   ETH/USD  digit(2)
        ID: 48   LTC/USD  digit(2)
        ID: 49   XBN/USD  digit(2)
        ID: 50   XRP/USD  digit(5)
        ID: 51   EUR/CHF  digit(5)
        ID: 52   AUD/JPY  digit(3)
        ID: 53   NZD/USD  digit(5)
        ID: 54   CHF/JPY  digit(3)
        ID: 55   EUR/AUD  digit(5)
        ID: 56   CAD/JPY  digit(3)
        ID: 57   GBP/AUD  digit(5)
        ID: 58   EUR/CAD  digit(5)
        ID: 59   GBP/CAD  digit(5)
        ID: 60   AUD/NZD  digit(5)
        ID: 61   NZD/JPY  digit(3)
        ID: 62   AUD/USD  digit(5)
        ID: 63   AUD/CHF  digit(5)
        ID: 64   GBP/NZD  digit(5)
        ID: 65   EUR/NZD  digit(5)
        ID: 66   USD/SEK  digit(5)
        ID: 67   NZD/CAD  digit(5)
        ID: 68   GBP/NOK  digit(5)
        ID: 69   AUD/DKK  digit(4)
        ID: 70   NZD/CHF  digit(5)
        ID: 71   GBP/CHF  digit(5)
        ID: 72   XAU/USD  digit(2)
        ID: 73   EUR/JPY  digit(3)
        ID: 74   EUR/GBP  digit(5)
        ID: 75   CAD/CHF  digit(5)
        ID: 76   USD/CHF  digit(5)
        ID: 77   AUD/CAD  digit(5)
        ID: 78   USD/SGD  digit(5)
        ID: 79   GBP/USD  digit(5)
        ID: 80   EUR/SEK  digit(5)
        ID: 81   EUR/NOK  digit(5)
        ID: 82   EUR/HUF  digit(3)
        ID: 83   USD/JPY  digit(3)
        ID: 84   GBP/JPY  digit(3)
        ID: 85   USD/PLN  digit(5)
        ID: 86   USD/DKK  digit(5)
        ID: 87   XAG/USD  digit(3)
        ID: 88   GBP/SGD  digit(5)
        ID: 89   EUR/USD  digit(5)
        ID: 90   USD/TRY  digit(5)
        ID: 91   USD/CAD  digit(5)
        ID: 92   USD/NOK  digit(5)
        ID: 93   USD/ZAR  digit(5)
        ID: 94   USD/MXN  digit(4)
        ID: 95   Australia 200  digit(2)
        ID: 96   Europe 50  digit(1)
        ID: 97   France 40  digit(1)
        ID: 98   Germany 30 (Mini)  digit(1)
        ID: 99   Hong Kong 50  digit(2)
        ID: 100  Japan 225  digit(0)
        ID: 101  Spain 35  digit(1)
        ID: 102  UK 100  digit(1)
        ID: 103  US SPX 500 (Mini)  digit(1)
        ID: 104  US Tech 100 (Mini)  digit(1)
        ID: 105  Wall Street 30 (Mini)  digit(0)
        ID: 106  XTI/USD  digit(2)
        ID: 107  XBR/USD  digit(3)
q
```

今後利用するので取引希望通貨の ID を メモ　しておく  
　USDJPY（ドル円） なら、ID 4  
　CADJPY（カナダドル円）なら、ID 15  
　EURUSD（ユーロドル）なら、ID 1  
  
q キー Enter でログアウト  


