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



