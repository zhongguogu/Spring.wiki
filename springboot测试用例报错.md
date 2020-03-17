springboot测试用例报错
```
java.lang.IllegalStateException: Unable to find a @SpringBootConfiguration, you need to use @ContextConfiguration or @SpringBootTest(classes=...) with your test
```

### TransTableTest.java
```
package com.panda. $\color{red}{tablua}$.converter.api;
@RunWith(SpringRunner.class)
@SpringBootTest
public class TransTableTest 
```

### TransTableTest
```
package com.panda.$\color{yellow}{tabula}$.converter.api;
@SpringBootApplication
public class MainApplication
```

2.虽然你写了启动类但是你的启动类所在的包和单元测试的包不在同一级根目录下。如上图：一个是在cn.gitv.pro.charging.sncmcc，另一个是在cn.gitv.pro.charging，他们不在同一个目录下所以报 找不到启动类：
放在同一个包目录下就解决这个问题了。

总结：单元测试的测试类一定要和启动类在同一个根目录下 com.panda.$\color{yellow}{tabula}$.converter.api和com.panda. $\color{red}{tablua}$.converter.api;目录不一致
参考 https://blog.csdn.net/qq_25406669/article/details/87966497