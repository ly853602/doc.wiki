# Ioc
* IOC全称：  Inversion of Control，核心是依赖注入
* 依赖注入的方式：
* 构造器注入
* 工厂方法注入
* 属性set方法注入

## ApplicationContext和BeanFactory的区别
* IOC中的bean的初始化，组装，和生命周期都是由IOC容器进行管理
* bean的类信息和依赖关系都由容器中具体的映射配置元数据进行维护

## 基础xml(包含xml和groovy)
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        https://www.springframework.org/schema/beans/spring-beans.xsd">
    <bean id="..." class="...">  
        <!-- collaborators and configuration for this bean go here -->
    </bean>

    <bean id="..." class="...">
        <!-- collaborators and configuration for this bean go here -->
    </bean>

    <!-- more bean definitions go here -->
</beans>
```
* id:bean的个性标识，字符串型
* class:bean的类型，使用全类名

## 实例化容器
```
ApplicationContext context = new ClassPathXmlApplicationContext("services.xml", "daos.xml");
```
## 组合配置xml文件
```
<beans>
    <import resource="services.xml"/>
    <import resource="resources/messageSource.xml"/>
    <import resource="/resources/themeSource.xml"/>

    <bean id="bean1" class="..."/>
    <bean id="bean2" class="..."/>
</beans>
```
## 使用容器
```
// create and configure beans
ApplicationContext context = new ClassPathXmlApplicationContext("services.xml", "daos.xml");

// retrieve configured instance
PetStoreService service = context.getBean("petStore", PetStoreService.class);

// use configured instance
List<String> userList = service.getUsernameList();
```
## 灵活加载配置文件
### xml加载
```
GenericApplicationContext context = new GenericApplicationContext();
new XmlBeanDefinitionReader(context).loadBeanDefinitions("services.xml", "daos.xml");
context.refresh();
```
### Grovy加载
```
GenericApplicationContext context = new GenericApplicationContext();
new GroovyBeanDefinitionReader(context).loadBeanDefinitions("services.groovy", "daos.groovy");
context.refresh();
```
## bean的属性
```
Class

Name

Scope

Constructor arguments

Properties

Autowiring mode

Lazy initialization mode

Initialization method

Destruction method
```
#Bean OverView
## 给bean设置别名
```
<alias name="myApp-dataSource" alias="subsystemA-dataSource"/><alias name="myApp-dataSource" alias="subsystemB-dataSource"/>
```
## 给bean设置多个名称
```
<bean id ="user" name="user3,user4" class="com.entity.user">
    <property name="name" value="${name}"></property>
</bean>
```
## 构造器实例化
1. 必须提供构造器，默认使用无参构造器
```
<bean id="exampleBean" class="examples.ExampleBean"/>

<bean name="anotherExample" class="examples.ExampleBeanTwo"/>
```
2. 工厂方法实例化
2.1. 静态工厂方法
```
<bean id="clientService"
    class="examples.ClientService"
    factory-method="createInstance"/>
```
2.2. 非静态工厂方法
```
<bean id="clientService"
    factory-bean="serviceLocator"
    factory-method="createClientServiceInstance"/>
```
## 注入(DI)
1. 对象引用注入
```
<bean id="beanOne" class="x.y.ThingOne">
        <constructor-arg ref="beanTwo"/>
        <constructor-arg ref="beanThree"/>
    </bean>
```
2. 根据属性类型注入
```
<bean id="exampleBean" class="examples.ExampleBean">
    <constructor-arg type="int" value="7500000"/>
    <constructor-arg type="java.lang.String" value="42"/>
</bean>
```
3. 根据属性索引注入
```
<bean id="exampleBean" class="examples.ExampleBean">
    <constructor-arg index="0" value="7500000"/>
    <constructor-arg index="1" value="42"/>
</bean>
```
4. 根据属性名称注入
```
<bean id="exampleBean" class="examples.ExampleBean">
    <constructor-arg name="years" value="7500000"/>
    <constructor-arg name="ultimateAnswer" value="42"/>
</bean>
```
5.set方法依赖注入
### 构造器和set方法注入的使用原则
1. 有限构造器注入
2. 构造器注入存在循环注入，set方法不存在，如下
```
<bean id="user" name="user3,user4" class="com.entity.user">
        <constructor-arg index="0" value="zs"/>
        <constructor-arg index="1" ref="order"/>
    </bean>

    <bean id="order" class="com.entity.Order">
        <constructor-arg name="orderNo" value="10"/>
        <constructor-arg name="user" ref = "user"/>
    </bean>
```
6. 通过命名空间注入
```
p命名空间
<bean id="myDataSource" class="org.apache.commons.dbcp.BasicDataSource"
        destroy-method="close"
        p:driverClassName="com.mysql.jdbc.Driver"
        p:url="jdbc:mysql://localhost:3306/mydb"
        p:username="root"
        p:password="masterkaoli"/>
c命名空间
 <bean id="beanOne" class="x.y.ThingOne" c:thingTwo-ref="beanTwo"
        c:thingThree-ref="beanThree" c:email="something@somewhere.com"/>
```
7. 注入properties属性
```
<bean id="mappings"
    class="org.springframework.context.support.PropertySourcesPlaceholderConfigurer">

    <!-- typed as a java.util.Properties -->
    <property name="properties">
        <value>
            jdbc.driver.className=com.mysql.jdbc.Driver
            jdbc.url=jdbc:mysql://localhost:3306/mydb
        </value>
    </property>
</bean>
```
8. 通过idref注入字符串类型的属性
```
<bean id="theTargetBean" class="..."/>

<bean id="theClientBean" class="...">
    <property name="targetName">//注意targetName是字符串类型，不是引用类型
        <idref bean="theTargetBean"/>
    </property>
</bean>
```
9. 注入父容器元素
```
<!-- in the parent context -->
<bean id="accountService" class="com.something.SimpleAccountService">
    <!-- insert dependencies as required as here -->
</bean>

<!-- in the child (descendant) context -->
<bean id="accountService" <!-- bean name is the same as the parent bean -->
    class="org.springframework.aop.framework.ProxyFactoryBean">
    <property name="target">
        <ref parent="accountService"/> <!-- notice how we refer to the parent bean -->
    </property>
    <!-- insert other configuration and dependencies as required here -->
</bean>
```
10. 内部类注入-特点，内部类不用定义id,name 和scope
```
<bean id="outer" class="...">
    <!-- instead of using a reference to a target bean, simply define the target bean inline -->
    <property name="target">
        <bean class="com.example.Person"> <!-- this is the inner bean -->
            <property name="name" value="Fiona Apple"/>
            <property name="age" value="25"/>
        </bean>
    </property>
</bean>
```
11. <list/>, <set/>, <map/>
```
<bean id="moreComplexObject" class="example.ComplexObject">
    <!-- results in a setAdminEmails(java.util.Properties) call -->
    <property name="adminEmails">
        <props>
            <prop key="administrator">administrator@example.org</prop>
            <prop key="support">support@example.org</prop>
            <prop key="development">development@example.org</prop>
        </props>
    </property>
    <!-- results in a setSomeList(java.util.List) call -->
    <property name="someList">
        <list>
            <value>a list element followed by a reference</value>
            <ref bean="myDataSource" />
        </list>
    </property>
    <!-- results in a setSomeMap(java.util.Map) call -->
    <property name="someMap">
        <map>
            <entry key="an entry" value="just some string"/>
            <entry key ="a ref" value-ref="myDataSource"/>
        </map>
    </property>
    <!-- results in a setSomeSet(java.util.Set) call -->
    <property name="someSet">
        <set>
            <value>just some string</value>
            <ref bean="myDataSource" />
        </set>
    </property>
</bean>
```
### 定义父子类
```
<beans>
    <bean id="parent" abstract="true" class="example.ComplexObject">
        <property name="adminEmails">
            <props>
                <prop key="administrator">administrator@example.com</prop>
                <prop key="support">support@example.com</prop>
            </props>
        </property>
    </bean>
    <bean id="child" parent="parent">
        <property name="adminEmails">
            <!-- the merge is specified on the child collection definition -->
            <props merge="true">
                <prop key="sales">sales@example.com</prop>
                <prop key="support">support@example.co.uk</prop>
            </props>
        </property>
    </bean>
<beans>
```
12. 内嵌属性注入
```
<bean id="something" class="things.ThingOne">
    <property name="fred.bob.sammy" value="123" />
</bean>
```
13. 依赖注入
```
<bean id="beanOne" class="ExampleBean" depends-on="manager,accountDao">
    <property name="manager" ref="manager" />
</bean>

<bean id="manager" class="ManagerBean" />
<bean id="accountDao" class="x.y.jdbc.JdbcAccountDao" />
```
14. 空串和null值得表示方式
```
<bean class="ExampleBean">
    <property name="email" value=""/>
</bean>

<bean class="ExampleBean">
    <property name="email">
        <null/>
    </property>
</bean>
```
### 懒加载
```
不会再容器启动的时候初始化，在第一次请求获取的时候初始化
//单个bean
<bean id="lazy" class="com.something.ExpensiveToCreateBean" lazy-init="true"/>

//所有bean
<beans default-lazy-init="true">
    <!-- no beans will be pre-instantiated... -->
</beans>
```
### 自动注入属性
1. 不能自动注入基本数据类型
2. 注入不精确
3. 不推荐使用
```
<bean id="user" class="com.entity.user"/>

<bean id="order" class="com.entity.Order" autowire="byType">
```
### single实现获取protoType Bean
```
package fiona.apple;

// no more Spring imports!

public abstract class CommandManager {

    public Object process(Object commandState) {
        // grab a new instance of the appropriate Command interface
        Command command = createCommand();
        // set the state on the (hopefully brand new) Command instance
        command.setState(commandState);
        return command.execute();
    }

    // okay... but where is the implementation of this method?
    protected abstract Command createCommand();
}

<!-- a stateful bean deployed as a prototype (non-singleton) -->
<bean id="myCommand" class="fiona.apple.AsyncCommand" scope="prototype">
    <!-- inject dependencies here as required -->
</bean>

<!-- commandProcessor uses statefulCommandHelper -->
<bean id="commandManager" class="fiona.apple.CommandManager">
    <lookup-method name="createCommand" bean="myCommand"/>
</bean>
```
### scope
1. single
2. prototype
3. request
4. session
5.application
6. websocket
7. 自定义scope

### 自定义bean的特性
1. 生命周期回调
1.1 实现InitializingBean接口，重写afterPropertiesSet()方法
1.2 实现DisposableBean接口，重写destroy()方法
1.3 使用JSR250,@PostConstruct/@PreDestroy
1.4 使用init-method、destroy-method

2. ApplicationContextAware/BeanNameAware 
3. 自定义bean前置处理器，实现BeanPostProcessor 
3.1 可以重写有两个方法
```
@Nullable
	default Object postProcessAfterInitialization(Object bean, String beanName) throws BeansException {
		return bean;
	}

@Nullable
	default Object postProcessBeforeInitialization(Object bean, String beanName) throws BeansException {
		return bean;
	}

```
### 使用FactoryBean自定义实例化逻辑

### 使用注解进行容器配置
1. 注解注入优先级高于xml注入，也就是说xml会覆盖注解注入的值
2. 隐式开启注解
```
<context:annotation-config/>//注意，只会扫描当前容器的注解
```








