## 从简单数据类型开始

using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class Product
    {
        string name;
        public string Name { get { return name;} }
        decimal price;
        public decimal Price{get {return price;}}
        public Product(string name,decimal price)
        {
            this.name = name;
            this.price = price;
        }
        public static ArrayList GetSampleProducts()
        {
            ArrayList list = new ArrayList();
            list.Add(new Product("hello", 45.4m));
            return list;
        }
    }
}

在c#1可以对GetSampleProducts方法中的ArrayList添加任何非Product类型数据，并且不会报错，这是c#1的缺点



在c#2中改进了代码：
## c#2的强类型集合

c#2添加了泛型和私有赋值方法：
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class Product
    {
        string name;
        public string Name { get { return name;}
            private set { name = value; }  //私有的赋值方法
        }
        decimal price;
        public decimal Price{get {return price;}
            private set { price = value; }
        }
        public Product(string name,decimal price)
        {
            Name = name;//由给字段赋值变为给属性赋值
            Price = price;
        }
        public static List<Product> GetSampleProducts()
        {
            List<Product> list = new List<Product>();//改为泛型限制添加的数据的类型
            list.Add(new Product("hello", 45.4m));
            return list;
        }
    }
}

## c#3实现自动属性

using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class Product
    {
       
        public string Name
        {
            get;
            private set;    //自动属性
        }
        
        public decimal Price
        {
            get;
            private set;
        }
         Product()
        {
          
        }
        public static List<Product> GetSampleProducts()
        {
            return new List<Product>
        {
            new Product{Name="wet",Price=8.5m},   //新的赋值方式
            new Product{Name="ewe",Price=23.3m}
        };
        }
    }
}

因为这样更加保护了字段

## c#4中的命名参数

using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class Product
    {
        readonly string name;
        public string Name
        {
            get { return name; }
        }
        readonly decimal price;
        public decimal Price
        {
            get { return price; }
        }
        public  Product(string name,decimal price)
        {
            this.name = name;
            this.price = price;
        }
        public static List<Product> GetSampleProducts()
        {
            return new List<Product>
        {
           new Product(name:"cwd",price:23.3m),
           new Product(name:"dw",price:23.3m)    //命名参数
        };
        }
    }
}


总结变化：c#1只读属性弱类型集合=>c#2私有属性赋值方法，强类型集合=>c#3自动实现的属性增强的集合和对象初始化=>C#4命名实参更清晰的调用构造函数和方法



# 排序和过滤
## 按名称排序
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class ProductNameComparer:IComparer
    {
        public int Compare(object x,object y)
        {
            Product fist = (Product)x;
            Product second = (Product)y;
            return fist.Name.CompareTo(second.Name);
        }
public void tes()
        {
            ArrayList products = Product.GetSampleProducts();
            products.Sort(new ProductNameComparer());
            foreach (Product product in products)
            {
                Console.WriteLine(product);
            }
        }
        
    }
}

c#2引进了泛型

using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class ProductNameComparer:IComparer<Product>
    {
        public int Compare(Product x,Product y)
        {
            return x.Name.CompareTo(y.Name);
        }
public void tes()
        {
            List<Product> products = Product.GetSampleProducts();
            products.Sort(new ProductNameComparer());
            foreach (Product product in products)
            {
                Console.WriteLine(product);
            }
        }
        
    }
}

c#2再次使用泛型：
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class ProductNameComparer:IComparer<Product>
    {
        public int Compare(Product x,Product y)
        {
            return x.Name.CompareTo(y.Name);
        }
public void tes()
        {
            List<Product> products = Product.GetSampleProducts();
            products.Sort(delegate(Product x, Product y) { return x.Name.CompareTo(y.Name)});
        
        }
        
    }
}

C#3的Lambda表达式：

            products.Sort((x,y)=>x.Name.CompareTo(y.Name));

c#3使用一个扩展方法Orderby简化：
        List<Product> products = Product.GetSampleProducts();
            foreach (Product product in products.OrderBy(p=>p.Name))
            {
                //do something
            }

## 查询集合

c#1的查询需要运行循环：
  ArrayList products = Product.GetSampleProducts();
            foreach (Product product in products)
            {
                //do something
                if (product.Price>10m)
                {
                    //do someThing
                }
            }

c#2将测试和打印分开：

  List<Product> products = Product.GetSampleProducts();
            Predicate<Product> test = delegate(Product p) { return p.Price > 10m; };//测试条件
            List<Product> matches = products.FindAll(test);//匹配条件
            Action<Product> print = Console.WriteLine;
            matches.ForEach(print);//对每个元素执行指定的操作


c#3用Lambda表达式来测试：

    List<Product> products = Product.GetSampleProducts();
            foreach (Product product in products.Where(p=>p.Price>10))
            {
                //do something
            }


## 未知的数据类型

因为比如decimal只能表示值类型，如果商品价格未知就不能用null来赋值，这时可以用可空类型

c#2：

   decimal? prices;
        public decimal? Prices
        {
            get { return price; }
        }

用c#3显示未知数据
            List<Product> products = Product.GetSampleProducts();
            foreach (Product product in products.Where(p=>p.Price==null))
            {
                //
            }

## 可选参数和默认值

使用c#4可以声明一个默认值的参数：

  public Product(string name, decimal? price=null)
        {
            this.name = name;
            this.price = price;
        }

这就是可选参数。


# LINQ简介

LINQ是C#三的核心

## 查询表达式和进程内查询

  List<Product> products = Product.GetSampleProducts();
            var filtered = from Product p in products
                           where p.Price > 10
                           select p;


## 查询XML

  XDocument doc = XDocument.Load("xxx.xml");
            var filtered = from p in doc.Descendants("Product")
                           join s in doc.Descendants("Supplier")
                           on (int)p.Attribute("") equals (int)s.Attribute("")
                           where (decimal)p.Attribute("") > 0
                           orderby (string)s.Attribute(""),
                           (string)p.Attribute("")
                           select new
                           {

                           };

## LINQ to SQL C#3

## COM和动态类型

这是c#4特有的，互操作是4最重要的主题

### 使用com将数据保存到Excel中




## 与动态语言互操作

## c#在类型系统中的位置

c#1中的类型系统是静态的显示的和安全的

显示类型和隐式类型只有在静态语言中才有意义

避免使用强和弱描述c#类型系统，

。net1.1内建了以下三种集合类型：
1.数组
2.system。Collections命名空间中的弱类型集合
3.system。Collections.Specialized命名空间中的强类型集合

数组是强类型的

# c#1之外：构建于坚实基础之上的特性


## 与委托有关的特性


c#2在委托实例化上的改进

















































































































































