###网金所代码评审意见
####用户信息类
#####用户注册
1. 现有获取客户ID的方式为使用存储过程获取用户信息表中的当前最大的ID，然后加一
- **劣势：**
从逻辑上理解，获取一个ID的本质为获取一个计数器的下一个值，而与已有客户的信息无关，而现在的逻辑每次都要获取已有用户ID的最大值，再取下一个值
- **另一种实现方式：**
客户ID的获取，采用流水号计数器实现，方式如下
1）在计数器表run_sn_counter中增加两笔记录，分别为：个人客户ID计数器和企业客户ID计数器，计数器长度为14
2）获取客户ID时，根据客户类型获取计数器的下一个值
3）若是企业客户，则客户ID为 1 + 14位流水号 + 1位校验位
4）若是个人客户，则客户ID为 2 + 14位流水号 + 1位校验位
涉及代码:
<code>CustInfoLogic. getInsertCustomerId</code>

#####修改邮箱
现在修改邮箱的业务逻辑层及数据库访问层的相关代码如下：
``` java
public void modifyMobileNo(CustInfo custInfo) {
	String customerId = custInfo.getCustomerId();
	checkExsistsByCustomerId(customerId);
	custInfoMapper.updateMobileNo(custInfo);
}
...
int updateEmail(CustInfo custInfo);
```
从业务上理解没修改邮箱的逻辑应该是：给我一个客户ID，我把这个客户ID的邮箱修改为你给的值，则，从这个角度理解，代码应写成如下形式：
``` java
public void modifyMobileNo(String customerId, String email) {
	checkExsistsByCustomerId(customerId);
	custInfoMapper.updateMobileNo(customerId, email);
}
...
int updateEmail(String customerId, String email);
```
这样写的好处是
- 去除不必要的入参
- 仅仅从函数名称和入参中，即可判断出实现的基础逻辑
#####修改手机号
存在于修改邮箱一样的问题