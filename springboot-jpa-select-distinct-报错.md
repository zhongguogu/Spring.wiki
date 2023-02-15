select VERSION(),@@sql_mode;


```
SQL 错误 [3065] [HY000]: Expression #1 of ORDER BY clause is not in SELECT list, references column 'bigdata.newspopula2_.popularity' which is not in SELECT list; this is incompatible with DISTINCT
```
原因是mysql sql_mode 设置了
select VERSION(),@@sql_mode;
5.7.17-log	ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION


springboot在配置数据源的时候，动态指定sql_mode 
spring.datasource.jdbc-url=jdbc:mysql://10.1.1.1:3314/db?**sessionVariables=sql_mode=NO_ENGINE_SUBSTITUTION&useSSL=false&**useUnicode=true&characterEncoding=utf-8


相关代码
com.mysql.jdbc.ConnectionImpl private void setSessionVariables()
throws SQLException
todo  需要花时间研究下 jdbc加载源码