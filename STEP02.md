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

```bash


```



# 設定ファイルに取引したい通貨Noの設定を追加

client.config






