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


## for文
```
for(i = 0; i < 10; i++)
  # 処理
next
```
ループの終了用キーワードは全て`next`です。  
for文はおおよそJavascriptのように記述することが出来ますが、初期化部と増量部で[[local文|Syntax_Declare]]などは出来ません。  

## while文
```
while(condition)
  # 処理
next
```
特に説明することはありません。

## foreach文
```
# length-based foreach
foreach(i in source)
  # 処理
next

# coroutine foreach
foreach(i of coroutine_func:(args))
  # 処理
next
```
foreachには2種類あり、それぞれ"length-based foreach"、"coroutine foreach"と名前がついています。
### length-based foreach
```
foreach(i in list)
  # 処理
next

for(_ = 0; _ < list.length; _++)
  i = list[_]
  # 処理
next
```
このコードのfor文と同じようなコンパイル結果になります。  
なお、上のコードで_となっているカウンタ用の変数は"139ba5ef-Couter"のような形式で参照されるため、
コード内からは参照出来ず、名前が衝突することもありません。

**ただし、1/2^32程度の確率でカウンタ同士が衝突する可能性があります。**
### coroutine foreach
```
foreach(i of coroutine_func:(args))
  # 処理
next

coroutine _ = coroutine_func:(args)
while(coresume(_, i))
  # 処理
next
```
このコードのwhile文と同じようなコンパイル結果になります。  
なお、上のコードで_となっているカウンタ用の変数は同じくコード内からは参照出来ず、名前が衝突することもありません。  
**尤も、1/2^32程度の確率でカウンタ同士が衝突する可能性があります。**  
**いいですか、1/2^32程度の確率でカウンタ同士が衝突する可能性があるのです。**

## continue・break・label-breaking・single-line loop
C#などと同じように、continue文やbreak文を利用することが出来ます。また、
```
while loop_name(condition1)
  while(condition2)
    if (hoge) then continue loop_name
  next
next
```
というように、全てのループ文にはキーワードとカッコの間に識別子を挟むことでラベルとし、
continueとbreakでそのラベルを参照してそのループのレベルでジャンプできます。  
指定しなかった場合は通常どおり最も内側のループのレベルでジャンプします。

さらに、全てのループ文で単行記述することが可能です。