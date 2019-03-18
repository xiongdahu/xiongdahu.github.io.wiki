---
title: 'spring-jpa-中crudRepository处理组合主键'
date: 2016-10-10
tags: 
  - java
  - code
--- 

## 组合主键
如果一个entity的主键是有两列组合成的，那么在jpa中需要将这两列封装成一个类：
```
@Embeddable
public class Pk implements Serializable {
    String name;
    Date time;
//override the hashcode and equals method
}

//使用组合主键
@Entity
public class MyEntity{

     @EmbeddedId
     private Pk id;

     //other fields

}
```

到这一步都很简单，后面有一个细节需要注意的是：dao(JPA叫repository)接口中，如果要继承CrudRepository的话，泛型参数主键是PK，findOne的参数也是PK。

```
PK primarykey  = new PK(name,time);
...=myEntityRepo.findOne(primarykey);

```


还有一种方法是，将组合主键映射为一个类：

仍然是上面的Pk类作为Base的主键，但是不需要任何注解：

```
@Entity
@IdClass(value=Pk.class)
class Base implements Serializable {
	@Id
	String agent;
	
	@Id
	Date querytime;

}
```


## 继承1-抽象类
继承有个细节需要注意，就是在spring-data-jpa自动生成的表中是以抽象类名作为表名的，多了一列dtype作为自类名称。
我不知道是不是jpa规定的，这里有点细节不清楚,根据[doc](http://docs.oracle.com/javaee/6/tutorial/doc/bnbqn.html):

>Abstract entities can be queried just like concrete entities. If an abstract entity is the target of a query, the query operates on all the concrete subclasses of the abstract entity:

```
@Entity
public abstract class Employee {
    @Id
    protected Integer employeeId;
    ...
}
@Entity
public class FullTimeEmployee extends Employee {
    protected Integer salary;
    ...
}
@Entity
public class PartTimeEmployee extends Employee {
    protected Float hourlyWage;
}

```

上面的代码中用spring-data-jpa自动生成的表的名字是employee.并且多了一列dtype，值为FullTimeEmployee/PartTimeEmployee。

## 继承2-@MappedSuperclass
还有一种继承，使用@MappedSuperclass，这样能避免上面说的多个子类型公用一张表。直接看例子：

```
//groovy代码，这是我们的组合主键
class Pk implements Serializable{

	String agent;
	Date querytime;


	public Pk(){}

	public Pk(String agent,Date time){
		this.agent = agent
		this.querytime = time
	}

	@Override
	public int hashCode() {
		return  new  HashCodeBuilder( 17 ,  37 )
				.append(agent)
				.append(querytime).toHashCode( );
	}

	@Override
	public boolean equals(Object o) {
		boolean  equals  =   false ;
		if  ( o  != null && Pk.class.isAssignableFrom(o) )  {
			Pk pk  =  (Pk) o;
			equals  = (new  EqualsBuilder()
					.append(agent, pk.agent)
					.append(querytime, pk.querytime)).isEquals()
		}
		return  equals;
	}
}

//将组合主键添加到所有entity的基类中，这样减少一个代码，同时展示entity继承
//@MappedSuperclass 没有对应的表，没有查询语句，不能有对应的repository接口。
@MappedSuperclass
@IdClass(value=Pk.class)
class Base implements Serializable {
	@Id
	String agent;
	
	@Id
	Date querytime;

}

//使用这个基类
@Entity
class Data extends Base{
	//primary key in Base
	
	double user
	double sys
	double nice
	double idle	
}

```
