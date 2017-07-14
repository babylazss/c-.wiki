# LINQ

查询表达式必须以from开头，以select或者group结尾

from r in Formulal.getChampions()
where r.Country ==""
orderby r.Wins descending
select r;
