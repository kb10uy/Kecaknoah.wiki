# 制御構造
## if文
```
if (expression) then
  # 処理
elif (condition) then
  # 処理
else
  #処理
endif
```
このようにします。条件式の前後にはC#同様必ずカッコを付ける必要があります。
また、if節、elif節の部分にはthenキーワードが必要です。  
elifはいくつでも繋げられます。また、elif節とelse節は省略可能です。

```
if (condititon) then statement else statement
```
このように1行で書くことも可能です。この場合、記述できる処理は単行の物に限ります。
この場合でもelse節は省略可能です。


##caseブロック
```
case(target)
  when val1:
    #処理
  when val2:
    #処理
  default:
    #処理
endcase
```
caseの後の対象値の式はカッコでくくる必要があります。また、whenの対象値の後にはコロンを付ける必要があります。  
default節は省略可能です。また、when節を続けて書くと複数の値に同じ処理を割り当てられます。

なお、case文は
```
if (false) then
elif (target == val1) then
  #処理
elif (target == val2 || target == val3) then
  #処理
else
  # default処理
endif
```
というようなif文と同等のコンパイル結果となるため、後ろのほうが判定が遅れます。  
この仕様はほぼ改良されることはありません。実装の都合上。
