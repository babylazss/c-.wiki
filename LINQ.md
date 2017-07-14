# LINQ

查询表达式必须以from开头，以select或者group结尾

from r in Formulal.getChampions()
where r.Country ==""
orderby r.Wins descending
select r;


### 扩展方法
扩展方法必须在静态类中声明，必须为静态方法，不能在泛型中

         public static class sng
        {
               public static void Foo(this string s)//必须加this
               { 
               }
        }
  string s = "";
            s.Foo();



定义 LINQ扩 展方法的一个类是 system.Linq名 称空间中的 Enumerable.



### 推迟查询的执行

### 标准的查询操作字符


WhereOfType<TResult>筛选操作符定义了返回元素条件


Select和SelectMany 投射操作符用于把对象转换为另一个类型的新对象。

等等。。。

### 用索引筛选


并不是所有的查询都可以用linQ来完成。


### 类型筛选

objectI] data = ( "° ne"` 2` 3' “Ⅱ￡our"` "￡ ive"、 6 )氵
var query = data.ofType(string)()；
foreach (var s in query)
(
Console。 WriteLine〈 s)`
)


### 复合的from子句

。。。。。
# 未看










