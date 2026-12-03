## # 1、Spring-Kapcb

------

> Spring基础原理以及整合SpringMVC以及MyBatis学习

Thanks For Jetbrains's All Products Packet Support!

<img src="https://img.shields.io/badge/kapcb-framework-green.svg"/>
<img src="https://img.shields.io/badge/kapcb-parent-orange"/>


### # 2、前言

- 记录自己关于`Spring`的学习笔记还有`Demo`，笔记均在`Demo`注释部分，后续会整理成`MarkDown`格式的文件发布在博客上。
- 如果觉得对您有帮助，您的`Start`就是对我最大的认同。
- 欢迎互相学习交流，如果项目中有问题的部分可以用邮箱联系我`eircccallroot@163.com`。
------

### # 3、其他项目

> 目前在维护的其它学习项目
<table>
    <tr>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/Java-Kapcb" target="_blank"><strong>Java-Kapcb</strong></a></td>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/Java-Kapcb" target="_blank"><b>Java基础的学习</b></a></td>
    </tr>
    <tr>
    	<td><a style="text-decoration: none;" href="https://github.com/kapbc/Spring-Kapcb" target="_blank"><strong>Spring-Kapcb</strong></a></td>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/Spring-Kapcb" target="_blank"><b>Spring、Spring MVC以及MyBatis的经典学习项目以及SSM整合学习项目</b></a></td>
    </tr>
    <tr>
    	<td><a style="text-decoration: none;" href="https://github.com/kapbc/SpringBoot-Kapcb" target="_blank"><strong>SpringBoot-Kapcb</strong></a></td>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/SpringBoot-Kapcb" target="_blank"><b>SpringBoot的基本原理以及与各种中间件的整合</b></a></td>
    </tr>
    <tr>
    	<td><a style="text-decoration: none;" href="https://github.com/kapbc/SpringCloud-Kapcb" target="_blank"><strong>SpringCloud-Kapcb</strong></a></td>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/SpringCloud-Kapcb" target="_blank"><b>Spring Cloud Netflix与Spring Cloud Alibaba的生态组件学习</b></a></td>
    </tr>
    <tr>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/H5-CSS3-Kapcb" target="_blank"><strong>H5-CSS3-Kapcb</strong></a></td>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/H5-CSS3-Kapcb" target="_blank"><b>Web前端H5与CSS3的基础入门学习</b></a></td>
    </tr>
    <tr>
    	<td><a style="text-decoration: none;" href="https://github.com/kapbc/JavaScript-Kapcb" target="_blank"><strong>JavaScript-Kapcb</strong></a></td>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/JavaScript-Kapcb" target="_blank"><b>Web前端JavaScript学习</b></a></td>
    </tr>
     <tr>
    	<td><a style="text-decoration: none;" href="https://github.com/kapbc/ES6-Kapcb" target="_blank"><strong>ES6-Kapcb</strong></a></td>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/ES6-Kapcb" target="_nlank"><strong>Web前端ES6学习</strong></a></td>
    </tr>
</table>

### # 4、项目简介

本仓库包含 88 个 Spring / SpringMVC / MyBatis 相关学习模块，每个模块独立可运行（Maven 多模块项目，根 `pom.xml` 聚合构建）。

> 默认凭据：数据库 / 中间件为本地演示默认值（用户名 `root` / `admin`，密码 `123456`），生产环境请替换为安全密码。

#### 模块索引

| 编号 | 模块目录 | 编号 | 模块目录 |
| :--: | :-- | :--: | :-- |
| 001 | `Spring-IOC-Principle` | 002 | `Spring-IOC-BeanFactory` |
| 003 | `Spring-IOC-ApplicationContext` | 004 | `Spring-IOC-Bean-DI` |
| 005 | `Spring-Log-Log4j` | 006 | `Spring-IOC-Bean-Complex` |
| 007 | `Spring-IOC-FactoryBean` | 008 | `Spring-IOC-Bean-Lifecycle` |
| 009 | `Spring-IOC-Singleton` | 010 | `Spring-IOC-Prototype` |
| 011 | `Spring-IOC-Autowired` | 012 | `Spring-IOC-ExternalConfigurationFile` |
| 013 | `Spring-IOC-Bean-Annotation` | 014 | `Spring-IOC-Bean-AutowiredAndQualifier` |
| 015 | `Spring-IOC-Annotation` | 016 | `Spring-Log-Log4j2` |
| 017 | `Spring-Log-Logback` | 018 | `Spring-Resultful-ThreadPool` |
| 019 | `Spring-Test-Junit4` | 020 | `Spring-AOP-Principle` |
| 021 | `Spring-AOP-Principle-XML` | 022 | `Spring-Test-Junit5` |
| 023 | `Spring-AOP-JDK` | 024 | `Spring-AOP-CGLIB` |
| 025 | `Spring-Data-JdbcTemplate` | 026 | `Spring-Data-Transaction` |
| 027 | `Spring-Data-Transaction-XML` | 028 | `Spring-Data-Transaction-Annotation` |
| 029 | `SSM-Base` | 030 | `SSM-Test` |
| 031 | `SSM-Demo` | 032 | `SSM-Email` |
| 033 | `Spring-Test-Junit5-Simplify` | 034 | `Spring-Resultful` |
| 035 | `Spring-Function-Nullable` | 036 | `Spring-Function-GenericApplicationContext` |
| 037 | `Spring-Schedule-Task` | 038 | `Spring-Schedule-Quartz` |
| 039 | `Spring-Shiro` | 040 | `Spring-Annotation-Configuration` |
| 041 | `Spring-Annotation-Value` | 042 | `Spring-Annotation-Value2` |
| 043 | `Spring-Shiro-Jwt` | 044 | `Spring-Validation` |
| 045 | `Spring-MVC-HelloWorld` | 046 | `Spring-MVC-HelloWorld2` |
| 047 | `Spring-MVC-HelloWorld3` | 048 | `Spring-Annotation-Shiro` |
| 049 | `Spring-MVC-Params` | 050 | `Spring-Dubbo-Consumer` |
| 051 | `Spring-Dubbo-Interface` | 052 | `Spring-Dubbo-Provider` |
| 053 | `Spring-MVC-Interceptor` | 054 | `Spring-MVC-FileUpload` |
| 055 | `Spring-MVC-Filter` | 056 | `Spring-Redis-Annotation` |
| 057 | `Spring-Log4j2` | 058 | `Spring-Thymeleaf` |
| 059 | `Spring-Thymeleaf-Annotation` | 060 | `Spring-Data-MyBatis` |
| 061 | `Spring-Data-MyBatis-Cascade` | 062 | `Spring-Data-MyBatis-Params` |
| 063 | `Spring-Data-MyBatis-SQL` | 064 | `Spring-Data-MyBatis-Configure` |
| 065 | `Spring-Data-MyBatis-DynamicSQL` | 066 | `Spring-Data-MyBatis-CRUD` |
| 067 | `Spring-Data-MyBatis-Base` | 068 | `Spring-Data-MyBatis-Update` |
| 069 | `Spring-Jwt` | 070 | `Spring-SpringMVC-MyBatis` |
| 071 | `Spring-Shiro-Jwt-Project` | 072 | `SpringMVC-Shiro-Jwt` |
| 073 | `Spring-MVC-Params` | 074 | `Spring-MVC-Annotation` |
| 075 | `Spring-MVC-Exception` | 076 | `Spring-RateLimiter` |
| 077 | `Spring-Logback` | 078 | `Spring-Redis` |
| 079 | `Spring-AMQP-RabbitMQ-Producer` | 080 | `Spring-AMQP-RabbitMQ-Consumer` |
| 081 | `Spring-AMQP-RabbitMQ-Producter-XML` | 088 | `Spring-All-Annotation` |
|  89 | `Spring-Web-Thymeleaf` | 095 | `Spring-Empty-Demo2` |
| 096 | `Spring-Empty-Demo1` | 097 | `Spring-Empty-Demo` |
| 098 | `Spring-Web-Thymeleaf` | 099 | `Spring-Utils` |

### # 5、后期计划
流光容易把人抛,红了樱桃,绿了芭蕉!
