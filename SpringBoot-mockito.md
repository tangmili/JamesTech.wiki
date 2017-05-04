##测试帮助文档
帮助开发人员熟悉服务自测，编写符合测试规范的测试用例

1.[如何书写测试用例](#1)
2.[如何mock三方服务](#2)
3.[如何进行dao测试](#3)

###服务自测
服务自测包含接口测试和组件测试

**接口测试：**
接口测试，即传统的功能测试，在服务测试中又可以成为API测试。接口测试的目的是测试服务的实现是否符合接口的定义。

**组件测试**
组件测试，即传统的单元测试，测试对象是服务中包含的各个组件类，属于方法级别的测试，目的是测试方法的实现是否正确


**<p id="1"><p/>测试建议**

1） 测试用例根据业务逻辑分开编写，覆盖所有可能的业务情况，如查询订单是否存在，申请额度是否在接受范围（开发者根据具体情况决定）

2） 测试用例命名根据业务逻辑命名，方便后期维护（开发者根据具体情况决定）

3）测试类命名根据接口方法名或者组件类名定义（开发者根据具体情况决定）

4）**测试框架提供测试基础类TestBase, 所有测试类应当继承TestBase类（强制执行）**

5)  **Spring boot test 为每个测试类启动真实的容器，为了启动多次容器，要求所有注入bean，mock bean 统一放在测试基类中。（强制执行）**

测试基类（只需将CreditMicroService.class 替换为服务的入口类）
	
	@Run
	@SpringBootTest(classes = {CreditMicroService.class, MicroService.class}, webEnvironment = SpringBootTest.WebEnvironment.DEFINED_PORT)
	public class TestBase {
	
	    @Autowired
	    ......
	    
	    @MockBean
	    .....
	    static {
	    
		    System.setProperty("server.port", "2023");
		    System.setProperty("service.tag", "local");
		    
		    //测试数据库配置
		    System.setProperty("spring.datasource.driverClassName", "com.mysql.jdbc.Driver");
		    System.setProperty("spring.datasource.url", "jdbc:mysql://192.168.1.53:3306/test_unit?allowMultiQueries=true&zeroDateTimeBehavior=convertToNull&characterEncoding=UTF-8");
		    System.setProperty("spring.datasource.username", "xbapp2");
		    System.setProperty("spring.datasource.password", "rootxb_138M3o987AuEvUY19RG");
		    //参考sql脚本
		    System.setProperty("spring.datasource.schema","classpath:/sql/init.sql");
	    }
	}

一个典型的接口测试类例子：
	
	/**
	 * 额度申请接口测试
	 */
	public class CreditAppyTest extends TestBase {
	
	    /**
	     * 测试业务：60天内拒绝订单
	     */

	    @Test
	    public void creditApply_60Day_Can_Not_Apply(){
	    }
    
	     /**
	     * 测试业务：订单不存在
	     */

	    @Test
	    public void creditApply_order_not_exists(){
	    }
    
	}


###<p id="2"><p/>Mock测试
当进行接口测试和组件测试的时候，如果服务依赖第三方的服务，需要通过mock的方式排除依赖。在mock时，根据测试用例的不同，填充mock数据，模拟依赖服务的调用。

**技术储备**
Spring boot test集成了Mock框架Mockito，提供了@MockBean和@MockBeans注解方法。

@MockBean的功能是使用Mockito生成Mock实例，替换运行时的Bean实例。

例如：服务Aservice中调用服务Bserivice

业务代码中我们配置了Bclient的bean并在Aservice的Controller中调用了Bclient查询用户id

	@configration
	public class Appconfig{
		....
		@Bean
		Bclient bclient(){
		    return Bclient.instance(options,serviceTag,token);
		}
	
		....
	}
	
	@controller
	public class Acontroller{
	
		@Autowire
		Bclient bclient
		
		public String query(String outsysid){
			....
			//调用bservice 将外部号转为内部号
			String innerId = bclient.transferID(outsysid);
			.....
			return innerId;
		}
	}

**在进行服务测试时，我们应该通过Mock的方式排除Bclient的依赖**

在基类中添加字段

	 public class TestBase{
	 	@MockBean
	 	protected Bclient bclient;
	 	@Autowired
	 	protected Aclient aclient;
	 }
       
在服务A的测试用例中，我们通过MockBean动态替换B的client端：
   
	public class Atest extend TestBase{
	  
		/**
		*测试Aquery 接口
		*/
		@Test
		public void Test_query(){
		        //填充mock数据
		        //给予期望值
		        when(bclient.transferID("out001")).thenRetuen("Inner001");
			String ret = aclient.query("out001");
			Assert.isTrue(ret.equals("Inner001"));
		}
		
	}

**具体mockito的用法请参考**
https://static.javadoc.io/org.mockito/mockito-core/2.7.22/org/mockito/Mockito.html



###<p id="3"><p/>Dao测试

Dao层测试目的是确保准确的查询，准确的落库。

**测试要求**

a). 本service负责的数据库的操作不能做mock。所涉及的表以及初始数据由开发人员编写初始化sql脚本，脚本路径和命名请严格按照规范命名。

b). 操作其他service的数据库必须mock(这种情况本来应该不存在，此条要求是为了兼容已存在的业务代码，后期开发中应该尽量避免，每个service的数据库不应该直接暴露给其他service，开发中应当调用相应service的接口进行操作)

**测试方法概述**

在每次启动单元测试时，测试框架读取测试数据源配置，建立初始数据库连接，执行单元测试人员编写的初始sql脚本，进行数据库表和测试数据的初始化。

开发人员在@Test方法中，可以基于初始化的数据库数据进行辅助业务测试或者验证业务插入数据是否正常。例如：

	eg:额度管理60内授信拒绝逻辑
	--------------------------------------
	

	/**
	*一些通用数据初始化，如接口请求数据，mock数据
	*
	*特定的数据要求可以在每个测试用例@Test方法类指定，如更改订单号为空来测试订单不存在
	*该方法会在每次@Test方法之前调用,所以在@Test中对请求数据的改动不会互相影响
	*/
	@Before
	public void initData(){
        creditAmountReq = new CreditAmountReq();
        
        creditAmountReq.setOrgCode("org123456");
        creditAmountReq.setProductCode("pro123456");
        creditAmountReq.setIsOutUserid(false);
        creditAmountReq.setOutSysUserId("outid123456");

        creditAmountReq.setMobilePhone("18158207516");
        LoanInfo loanInfo =new LoanInfo();
        loanInfo.setApplyAmount(10000l);
        loanInfo.setContractNo("con123456");
        loanInfo.setMobilePhone("18158207516");
        loanInfo.setLoanPeriod(3);
        creditAmountReq.setLoanInfo(loanInfo);

        creditAmountReq.setCompanyName("mockCN");
        creditAmountReq.setDeviceInfo(new DeviceInfo());
        creditAmountReq.setEmergcontactPhNo("18158207517");
        creditAmountReq.setGpsDesc("gpsDesc");
        creditAmountReq.setIdNo("370883100000000000");
        creditAmountReq.setLatitude("latitude");

        creditAmountReq.setZmf("789");
        creditAmountReq.setRequestSeq("req123456");
        creditAmountReq.setRealName("lbb");

        //cif返回数据

        CustomerPersonCertDTO customerPersonCertDTO = new CustomerPersonCertDTO();
        CustomerPersonDTO customerPersonDTO = new CustomerPersonDTO();
        customerPersonDTO.setOrgCode("org123456");
        customerPersonDTO.setPhone("18158207516");
        customerPersonDTO.setMobile("18158207516");
        customerPersonDTO.setContractNo("con123456");
        customerPersonCertDTO.setCustomerPersonDTO(customerPersonDTO);
        CustomerAccountDTO customerAccountDTO =new CustomerAccountDTO();
        customerAccountDTO.setContractNo("con123456");
        customerAccountDTO.setContractName("lbb");
        customerAccountDTO.setOrgCode("org123456");
        customerPersonCertDTO.setCustomerAccountDTO(customerAccountDTO);
        customerPersonCertDTO.setCustomerCertificateDTO(new CustomerCertificateDTO());
        customerPersonCertDTO.setCustomerContactDTO(new CustomerContactDTO());
        when(cifCoreClient.findPersonCert("con123456")).thenReturn(customerPersonCertDTO);

    }
    
    /**
     * 人工审核拒绝客户近60天不能再次申请
     */
    	 
    @Test
    public void creditApply_60Day_Can_Not_Apply(){
        //sql脚本中已经准备好数据
        //INSERT INTO t_credit_order (order_no,org_code, product_code,contract_no,manual_code,manual_date,status) VALUES ('order123456','org123456', 'pro123456','con123456','TRUE',DATE_SUB(now(), INTERVAL 10 DAY),'FAIL');
        
        //调用额度申请
        CreditAmountRsp creditAmountRsp =creditLimitClient.creditApply(creditAmountReq);
        Assert.notNull(creditAmountRsp);
        Assert.isTrue(creditAmountRsp.getFailreason().contains("人工拒绝客户近60天不能再次申请"));
        Assert.isTrue(creditAmountRsp.getStatus().equals(CreditOrderStatusEnum.FAIL.getKey()));
    }
	
	-----------------------------------
	
**测试数据源配置**
为了统一本地测试环境和Jenkins构建环境，测试框架基类TestBase中已经预配置了以下数据源属性，**开发人员不必另行配置**，开发人员只需编写sql脚本

 	System.setProperty("spring.datasource.driverClassName", "com.mysql.jdbc.Driver");
 	System.setProperty("spring.datasource.url", "jdbc:mysql://192.168.1.53:3306/test_unit?allowMultiQueries=true&zeroDateTimeBehavior=convertToNull&characterEncoding=UTF-8");
 	System.setProperty("spring.datasource.username", "xbapp2");
 	System.setProperty("spring.datasource.password", "rootxb_138M3o987AuEvUY19RG");

**sql脚本规范<p id="sql"></p>**

sql脚本负责数据表初始化，测试数据初始化

路径根据基类中属性配置，例如：

	In server module :  /src/test/resources/sql/init.sql
	
书写规范：

	以额度管理服务的表为例：
	----------------------------------
	#删除已经存在的表
	DROP TABLE IF EXISTS t_credit_order;
	#新建表
	CREATE TABLE `t_credit_order` (
  		`order_no` varchar(32) NOT NULL COMMENT '订单号',
  		`request_serial` varchar(100) DEFAULT NULL COMMENT '请求流水号',
 		 `org_code` varchar(32) DEFAULT NULL COMMENT '机构号',
 		 ...
 	}
 	#初始化测试数据
 	#准备人工授信拒绝10天内订单
	INSERT INTO t_credit_order (order_no,org_code, product_code,contract_no,manual_code,manual_date,status) VALUES ('order123456','org123456', 'pro123456','con123456','TRUE',DATE_SUB(now(), INTERVAL 10 DAY),'FAIL');


        ...
        -------------------------------------------
        
 	
 	
