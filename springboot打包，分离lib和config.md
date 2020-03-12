背景：一个springboot项目jar包有100多M，但是实际代码只有几百K，去大部分是依赖的lib，去客户测试环境部署时，发现问题，修改完成后，更新jar包，需要全量替换，每次传输100多M，传输很慢。
### 优化：将依赖lib和配置文件与jar包分离。
....parse-report-mgt/
       ....config/
       ....lib/
       ....parse-report-mgt-1.0.1-SNAPSHOT.jar

### pom文件
```
       <plugins>
            <!--<plugin>-->
                <!--<groupId>org.apache.maven.plugins</groupId>-->
                <!--<artifactId>maven-compiler-plugin</artifactId>-->
                <!--<configuration>-->
                    <!--<source>1.8</source>-->
                    <!--<target>1.8</target>-->
                    <!--<encoding>UTF-8</encoding>-->
                <!--</configuration>-->
            <!--</plugin>-->

            <!--利用maven-jar-plugin插件打jar包 -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-jar-plugin</artifactId>
                <version>3.1.1</version>
                <configuration>
                    <archive>
                        <!--设置jar依赖的第三方jar的目录前缀 和下放的copy-dependency所设置的目录相对应 -->
                        <manifest>
                            <addClasspath>true</addClasspath>
                            <classpathPrefix>lib/</classpathPrefix>
                            <!--配置jar启动类 -->
                            <mainClass>com.panda.parse.report.mgt.MainApplication</mainClass>
                            <useUniqueVersions>false</useUniqueVersions>
                        </manifest>
                        <manifestEntries>
                            <Class-Path>./</Class-Path>
                        </manifestEntries>
                    </archive>
                    <excludes>
                        <exclude>*.properties</exclude>
                        <exclude>*.yml</exclude>
                        <exclude>*.xml</exclude>
                        <exclude>config/**</exclude>
                    </excludes>
                </configuration>

            </plugin>
            <!--设置jar所依赖的三方jar包存放的路径 -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-dependency-plugin</artifactId>
                <executions>
                    <execution>
                        <id>copy-dep</id>
                        <phase>prepare-package</phase>
                        <goals>
                            <goal>
                                copy-dependencies
                            </goal>
                        </goals>
                        <configuration>
                            <outputDirectory>${project.build.directory}/lib</outputDirectory>
                            <overWriteReleases>false</overWriteReleases>
                            <overWriteSnapshots>false</overWriteSnapshots>
                            <overWriteIfNewer>true</overWriteIfNewer>
                        </configuration>
                    </execution>
                </executions>
            </plugin>

            <!--利用maven的assembly插件 打包-->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-assembly-plugin</artifactId>
                <version>3.2.0</version>
                <executions>
                    <execution>
                        <id>1.0</id>
                        <phase>package</phase>
                        <goals>
                            <goal>single</goal>
                        </goals>
                        <configuration>
                            <descriptors>
                                <descriptor>${basedir}/src/main/assembly/assembly.xml</descriptor>
                            </descriptors>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
```

### assembly.xml
````
 <id>1.0</id>
    <formats>
        <!--设置assembly包文件格式-->
        <format>tar.gz</format>
    </formats>
    <includeBaseDirectory>false</includeBaseDirectory> <!-- disable the creation of root's distribution dir in the archive -->

    <fileSets>
        <!-- config files -->
        <fileSet>
            <directory>${basedir}/src/main/resources</directory>
            <excludes></excludes>
            <includes>
                <include>*.properties</include>
                <include>*.xml</include>
            </includes>
            <!--设置文件权限-->
            <fileMode>0644</fileMode>
            <!--设置配置文件输出的外部文件夹-->
            <outputDirectory>./config</outputDirectory>
        </fileSet>
        <!-- scripts -->
        <fileSet>
            <directory>${basedir}/src/main/assembly/bin</directory>
            <includes>
                <include>*.sh</include>
                <include>*.bat</include>
            </includes>
            <fileMode>0755</fileMode>
            <!--设置项目相关脚本输出的外部文件夹-->
            <outputDirectory>./bin</outputDirectory>
        </fileSet>
        <!-- executable jar -->
        <fileSet>
            <directory>${project.build.directory}</directory>
            <!--设置项目jar以及项目依赖的第三方jar输出的外部文件夹-->
            <outputDirectory>./</outputDirectory>
            <includes>
                <include>*.jar</include>
                <!--注意此处是将项目依赖的第三方jar全部copy至assembly打包出来的目录中
                如果没有此段，则lib目录是在target目录下，而不会存放于assembly打包的目录中-->
                <include>/lib/*</include>
            </includes>
            <fileMode>0755</fileMode>
        </fileSet>
    </fileSets>
```
### 注意点
```
maven的maven-jar-plugin插件打包依赖的SNAPSHOT的jar包就会表现为MANIFEST.MF中的Class-Path: lib/facede-user-1.0-20160512.093945-1.jar但是打包到../lib/facede-user-1.0-SNAPSHOT.jar下面包,这样就会出现找不到类的情况。如下加上<useUniqueVersions>false</useUniqueVersions>就可以
强制的把MANIFEST.MF中的Class-Path: lib/facede-user-1.0-20160512.093945-1.jar转化成Class-Path:/lib/facede-user-1.0-SNAPSHOT.jar
```
参考https://www.jianshu.com/p/cd539d649589
   https://www.jb51.net/article/130335.htm
