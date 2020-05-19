1、
```
@Data
@Entity
@Table(name = "report_html")
@AllArgsConstructor
@NoArgsConstructor
public class ExaminationReportHtmlEntity {

    @Column(name = "ID")
    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE,generator = "HTML_SEQ")
    @SequenceGenerator(sequenceName = "html_seq",allocationSize = 1,name = "HTML_SEQ")
    private Long id;

```
保存记录到report_html时报错
```
2020-05-19 03:53:03,907 [pool-2-thread-1] [WARN] org.hibernate.engine.jdbc.spi.SqlExceptionHelper - SQL Error: 0, SQLState: 42501 
2020-05-19 03:53:03,908 [pool-2-thread-1] [ERROR] org.hibernate.engine.jdbc.spi.SqlExceptionHelper - ERROR: permission denied for sequence html_seq 

```
解决方法 参考
```
Since PostgreSQL 8.2 you have to use:

GRANT USAGE, SELECT ON SEQUENCE cities_id_seq TO www;
GRANT USAGE - For sequences, this privilege allows the use of the currval and nextval functions.
Also as pointed out by @epic_fil in the comments you can grant permissions to all the sequences in the schema with:
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO www;
https://stackoverflow.com/questions/9325017/error-permission-denied-for-sequence-cities-id-seq-using-postgres
```
postgres 基本语法

用户是postgres
```
[msusr@localhost ~]$ sudo su postgres
[sudo] password for msusr: 
bash-4.2$ plsql -d insurance
bash: plsql: command not found
bash-4.2$ psql -d insurance
could not change directory to "/home/msusr": Permission denied
psql (9.5.21)
Type "help" for help.
insurance=# SELECT nextval('html_seq');
```




