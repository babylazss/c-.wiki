# 事务处理阶段
激活，准备，提交
## ACID属性

事务的特征可以用ACID术语来定义

事务的属性
Atomicity(原子性)：表示一个工作单位
Consistency（一致性）：事务开始前和结束后的状态必须有效
Isolation（隔离性）：表示并发事务独立于状态
Durability（持久性）：事务完成后必须以可持久方式存储
## 数据库与实体类

using System.Transactions;



[assembly: AllowPartiallyTrustedCallers()]
namespace ItcastOA.DAL
{
    public class studenDAl
    {
        public void AddStudent(student student)
        {
            var connection=new SqlConnection();
            connection.Open();
            try 
	{	        
		SqlCommand command=connection.CreateCommand();
                command.CommandText="insert@dd";
                command.Parameters.AddWithValue("",student.FirstName);
                command.ExecuteNonQuery();
	}
	finally
            {
                connection.Close();
            }
               
        }
    }
    [Serializable]
    public class student
    {
        public string FirstName{get;set;}
        public string LastName{get;set;}
        public string company{get;set;}
        public override string ToString(){
 	 return String.Format("{0}{1}",FirstName,LastName);
}
    }


## ADO.net的事务

sqlcommande的属性有TRansaction，可以与sqlconnection的BeginTransaction（）方法关联起来


要使事务成功必须调用sqlTransaction 的Commit（）方法，如果有错误，调用Rollback（）方法，并撤销每个修改


    public  class CourseData
    {
        public void ADdSource()
        {
            var connection=new SqlConnection();
            SqlCommand courseCommand=connection.CreateCommand();
            courseCommand.CommandText="";
            connection.Open();
            SqlTransaction tx=connection.BeginTransaction();//开始事务
            try 
	{	        
		courseCommand.Transaction=tx;
                courseCommand.Parameters.AddWithValue("",object co);
                courseCommand.ExecuteNonQuery();
                tx.Commit();
	}
	catch (Exception e)
	{
		Trace.Write("");
        tx.Rollback();
		
	}
        }
    }


## using System.EnterpriseServices;

可以获得许多服务

优点：不需要显示的进行事务处理，会自动创建事务，。只需要给类添加[Transaction]特性即可，[AutoComplete]把方法
标记为自动设置事务的状态位，如果该方法成功就设置成功位来提交事务。


 
     [Transaction(TransactionOption.Required)]
    public  class CourseData:ServicedComponent
    {
       [AutoComplete]
        public void ADdSource()
        {
            var connection=new SqlConnection();
            SqlCommand courseCommand=connection.CreateCommand();
            courseCommand.CommandText="";
            connection.Open();
            SqlTransaction tx=connection.BeginTransaction();//开始事务
            try 
	{	        
		courseCommand.Transaction=tx;
                courseCommand.Parameters.AddWithValue("",20);
                courseCommand.ExecuteNonQuery();
                tx.Commit();
	}
	catch (Exception e)
	{
		Trace.Write("");
        tx.Rollback();
		
	}
        }
    }


## using System.Transactions;
Transaction是所有事务处理类的基类

定义了所有事务类都可以使用的属性，方法和事件

CommittableTransaction是唯一一个支持提交的事务类，这个类有一个commit方法，所有其他事务类都只能回滚

DependentTransaction类用于依赖于其他事务的事务。

subordinateTransaction类和分布式事务协调器（DTC）一起使用



    public static class Utilities
    {
        public static bool AbortTx()
        {
            Console.WriteLine("");
            return Console.ReadLine()=="u";
        }
        public static void DisplayTransactionInfomation(string title,TransactionInformation ti)
        {
            if (ti!=null)
            {
                Console.WriteLine(title);

                Console.WriteLine("",ti.CreationTime);
                Console.WriteLine("",ti.Status);
                Console.WriteLine("",ti.LocalIdentifier);
                Console.WriteLine("",ti.DistributedIdentifier);
            }
	
        }
    }


## 可提交的事务

Transaction类不能以编程事务提交，没有提交事务的方法，唯一支持事务提交的是CommittableTransaction类
    public class studenDAl
    {
        public void AddStudent(student student,Transaction tx)
        {
            var connection=new SqlConnection();
            connection.Open();
            try 
	{	        
                if (tx!=null)
                    connection.EnlistTransaction(tx);
		SqlCommand command=connection.CreateCommand();
                command.CommandText="insert@dd";
                command.Parameters.AddWithValue("",student.FirstName);
                command.ExecuteNonQuery();
	}
	finally
            {
                connection.Close();
            }
               
        }
    }


CommittableSamples的CommittableTransaction（）方法：
    public class studenDAl
    {
        static void CommittableTransaction()
        {
            var tx=new CommittableTransaction();//可提交的事务
            Utilities.DisplayTransactionInfomation("TX created",tx.TransactionInformation);
            try 
	{	        
		var s1=new student
        {
            FirstName="jos",
            LastName="cw",
            company="asd"
        };
                var db=new studenDAl();
                db.AddStudent(s1,tx);
                if (Utilities.AbortTx())
	{
		 throw new ApplicationException("wwdw");
	}

                tx.Commit();
	}
	catch (Exception e)
	{
		
		Console.WriteLine(e.Message);
        Console.WriteLine();
        tx.Rollback();
	}
            Utilities.DisplayTransactionInfomation("tx",tx.TransactionInformation);
        }


        public void AddStudent(student student,Transaction tx)
        {
            var connection=new SqlConnection();
            connection.Open();
            try 
	{	        
                if (tx!=null)
                    connection.EnlistTransaction(tx);
		SqlCommand command=connection.CreateCommand();
                command.CommandText="insert@dd";
                command.Parameters.AddWithValue("",student.FirstName);
                command.ExecuteNonQuery();
	}
	finally
            {
                connection.Close();
            }
               
        }
    }

## 事务处理的升级

事务的升级需要启动分布式事务协调器（DTC），启动Component Services MMC插件就可以看到运行在系统上的所有DTC事务

## 依赖事务

使用依赖事务可以影响多个线程的某个事务，会依靠另一个事务，并影响事务的结果

   public class v
    {
        static void DependentTransaction()
        {
            var tx=new CommittableTransaction();
            Utilities.DisplayTransactionInfomation("",tx.TransactionInformation);
            try {	        
		new Thread(TxThread).Start(tx.DependentClone(DependentCloneOption.BlockCommitUntilComplete));
                if (Utilities.AbortTx())
	{
		 throw new ApplicationException("");
	}
	}
	catch (Exception e)
	{
		
		Console.WriteLine(e.Message);
        tx.Rollback();
	}


            Utilities.DisplayTransactionInfomation("",tx.TransactionInformation);
        }
        static void TxThread(object obj)
        {
            DependentTransaction tx= obj as DependentTransaction;
            Utilities.DisplayTransactionInfomation("",tx.TransactionInformation);
            Thread.Sleep(3000);
            tx.Complete();
            Utilities.DisplayTransactionInfomation("",tx.TransactionInformation);
        }
    }
## 环境事务

使用环境事务不需要手动用连接登记事务，

可以创建CommittableTransaction对象，把它赋予Transaction.Current属性
另一种方法是使用TransactionScope类:Complete()方法设置事务作用域的成功位，Dispose（）完成该作用域，如果该作用域与根作用域相关就回滚

        static void TransactionScope()
        {
            using(var scope=new TransactionScope()){
		    Transaction.Current.TransactionCompleted+=onTransactionCompleted;
                Utilities.DisplayTransactionInfomation("",Transaction.Current.TransactionInformation);
                var s1=new student{
                    FirstName="",
                    LastName="",
                    company=""
                  
                };
                var db=new studenDAl();
                db.AddStudent(s1);
                if (!Utilities.AbortTx())
	{
		 scope.Complete();
	}

                else
                {
                    Console.WriteLine("");
                    scope.Dispose();
                }
	}
        }


## 嵌套的作用域和环境事务

使用TransactionScope类还可以嵌套作用域。嵌套的作用域可以直接位于原来的作用域


## 多线程和环境事务

## 隔离级别
如果不完全隔离事务外部的作用域，可能出现问题，问题有三类：
脏读：另一个事务可以读取在一个事务中改变的记录
不可重复读：
幻读：当读取一个范围内的信息


隔离级别用IsolationLevel枚举定义

## 自定义资源管理器















































 





























































