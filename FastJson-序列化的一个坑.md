## 序列化的坑
>背景： 今天在测试评价列表的时候发现一个问题，返回的数据结果中有个字段和预期的不一致

### 1. 场景重现：
如下图，将BaseUser序列化为字符串，该类有两个成员变量`name`, `isUser`, 对应的get、set函数为IDE自动生成

将对象 `new BaseUser("测试", true)` 序列化的结果为 `{"name":"测试","user":true}`

**而我们希望的是: `{"name":"测试","isUser":true}`**

![](https://github.com/liuyueyi/java-web/blob/dev/doc/img/fastjson_1.png)

### 2. 产生原因：
单步进入FastJson，发现序列化对象的成员前面的key是根据Getter方法来生成的
![](https://github.com/liuyueyi/java-web/blob/dev/doc/img/fastjson_2.png)

### 3. 对比GSON
同样上面的代码，换成Gson进行序列化，结果如下：
![](https://github.com/liuyueyi/java-web/blob/dev/doc/img/fastjson_3.png)

### 3. tip
在使用fastJson序列化的时候，需要注意getter方法，特别是成员名为isXXX时，自动生成的get方法是 `isXXX()` ，可能是不满足业务需求的

如上面我遇到的问题，将 isUser的get方法改成了 `isIsUser()`
