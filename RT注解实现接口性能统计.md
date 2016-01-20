# Web 应用之性能监控

<!-- create time: 2016-01-18 16:36:56  -->

> web应用的监控，qps,rt,异常数,tps等等，用于判断成勋
> 

##1. RT 注解，实现方法的RT计算

### 设计思路:
> 使用注解来实现，用切面来拦截要计算的方法
> 
> 只需要在待计算RT的方法上，加一个 @RT，即可

### 实现：

**注解类 RT.java**

```java
//RT.java
/**
 * 在方法上添加RT注解，表示要计算其rt
 * Created by yihui on 16/1/19.
 */
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface RT {

}
```

**切面类 RTAspect**

```java
package com.mogu.hui.biz.monitor;

import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Pointcut;
import org.springframework.stereotype.Component;

/**
 * 切面,用于计算RT
 * Created by yihui on 16/1/19.
 */
@Component
@Aspect
public class RTAspect {
    private static final org.slf4j.Logger logger = org.slf4j.LoggerFactory.getLogger(RTAspect.class);
    @Pointcut("@annotation(com.mogu.hui.biz.monitor.annotation.RT)")
    public void rtAspect() {

    }

    /**
     * 直接拦截有RT注解的方法
     * @param joinPoint
     * @return
     * @throws Throwable
     */
    @Around("rtAspect()")
    public Object aroundRt(JoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            Object result = ((ProceedingJoinPoint) joinPoint).proceed();
            long end = System.currentTimeMillis();
            logger.info("{} cost : {}", joinPoint, end - start);
            return result;
        } catch (Throwable e) {
            throw e;
        }
    }

}

```

**配置文件 .xml**

```xml
<!-- 下面的这个扫描很重要 -->
<context:component-scan base-package="com.mogu.hui"/>
<aop:aspectj-autoproxy/>
<!-- 激活自动代理功能 -->
<aop:aspectj-autoproxy proxy-target-class="true"/>
```

**依赖包 .pom**

```pom
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-aop</artifactId>
    <version>${spring.version}</version>
</dependency>
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>${spring.version}</version>
</dependency>
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-aspects</artifactId>
    <version>${spring.version}</version>
</dependency>
```

### 测试

1. 单元测试: 这里其实是比较容易测试成功的，只是需要注意一下创建bean的方法而已

    ```
    @Service("calculate")
    public class Calculate {
        public Calculate() {
        }
        
        @RT
        public int tt(int n) {
            if (n <= 1) {
                return 1;
            } else if (n == 2) {
                return 2;
            } else {
                return add(n - 1) + add(n - 2);
            }
        }
    }
    
    public class MonitorTest {
        Calculate calculateService;
        @Before
        public void setup() {
            ApplicationContext apc = new ClassPathXmlApplicationContext("classpath*:service.xml", "classpath*:webapp/*.xml");
            calculateService = apc.getBean("calculateService", Calculate.class);
        }
        
        @Test
        public void cla() {
            int ans = calculateService.tt(10);
            System.out.println(ans);
        }
    }
    ```

2. web 测试: 直接在controller中调用

    ```java
    @Controller
    public class CalculateController {
    
        @Autowired
        private Calculate calculate;
    
        @RequestMapping(value = "/add/{num}")
        public String add(@PathVariable int num) {
            if (num <= 0) {
                System.out.println("The parameter is error!");
            }
    
            int result = calculate.tt(num);
            System.out.println(result);
            return "index";
        }
    }
    ```

## QA ：
在拦截controller的时候，最开始始终无法进入切面类中，一个解决方案可以参考 [http://blog.csdn.net/czmchen/article/details/42392985](http://blog.csdn.net/czmchen/article/details/42392985)

其中主要需要注意的是xml中的几行代码：

```xml
<!-- 启动对@AspectJ注解的支持 -->  
<aop:aspectj-autoproxy/> 
<!--通知spring使用cglib而不是jdk的来生成代理方法 AOP可以拦截到Controller->   
<aop:aspectj-autoproxy proxy-target-class="true" />  
```

然后就可以愉快的进行使用了


