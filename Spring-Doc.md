# Ioc
* IOC全称：  Inversion of Control，核心是依赖注入
* 依赖注入的方式：
* 构造器注入
* 工厂方法注入
* 属性set方法注入

# ApplicationContext和BeanFactory的区别
* IOC中的bean的初始化，组装，和生命周期都是由IOC容器进行管理
* bean的类信息和依赖关系都由容器中具体的映射配置元数据进行维护

# 基础xml(包含xml和groovy)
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