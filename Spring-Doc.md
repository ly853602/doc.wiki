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

