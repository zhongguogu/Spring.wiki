今天发现在jvm参数中，用-XX:+PrintGCDateStamps 替换 -XX:PrintGCTimeStamps，就可以打印真实的gc时间信息，而不像现在相对启动时间的秒数。
 
exec nohup java \
	-Xms256M -Xmx1014M -XX:MetaspaceSize=16M -XX:MaxMetaspaceSize=256M \
	-verbose:gc -XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:logs/gc.log \
	-Dfile.encoding="UTF-8" \
        -jar tt.jar & 2>&1

