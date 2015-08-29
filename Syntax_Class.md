# クラス
```
class ClassName
  local field = 0;
  
  func some_instance_method
  endfunc
  
  func static some_class_method
  endfunc
endclass
```
`class`～`endclass`の間に記述します。トップレベル、クラス内部に記述することが出来ます。
クラス名は基本的に.NETと同じくアッパーキャメルで命名することを推奨します。

また、クラス内では、[[local文|Structure_Declare]]でフィールドを、[[funcブロック|Structure_Method]]でメソッドを定義できます。
クラス内では、`func static`とすることでインスタンスメソッドの代わりにクラスメソッドを定義することが出来ます。