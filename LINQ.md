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



