```
server.tomcat.accesslog.pattern=%t [%I] %a "%r" %s %b ( %D ms)
[22/May/2020:00:59:24 +0800] 10.24.21.83 "GET /api/board/totalReportsNum HTTP/1.1" 200 ( 8 ms)

   %a    远端IP
    %A 本地IP
    %b    响应中发送的字节，不包含HTTP头，如果为0，使用”-”
    %B    响应发送的字节数，不包含HTTP头
    %h    远端主机名（如果resolveHosts=false），远端的IP
    %H    请求协议
    %l    从identd返回的远端逻辑用户名，总是返回’-’
    %m    请求的方法
    %p    收到请求的本地端口号
    %q    查询字符串
    %r    请求的第一行
    %s　响应的状态码
    %S    用户的sessionID
    %t    日志和时间，使用通常的log格式
    %u    认证以后的远端用户（如果存在的话，否则为’-’）
    %U    请求的ＵＲＩ路径
    %v    本地服务器的名称
    %D　处理请求的时间，以毫秒为单位
    %T    处理请求的时间，以秒为单位
%a - Remote IP address，远程ip地址，注意不一定是原始ip地址，中间可能经过nginx等的转发
%A - Local IP address，本地ip
%b - Bytes sent, excluding HTTP headers, or '-' if no bytes were sent
%B - Bytes sent, excluding HTTP headers
%h - Remote host name (or IP address if enableLookups for the connector is false)，远程主机名称(如果resolveHosts为false则展示IP)
%H - Request protocol，请求协议
%l - Remote logical username from identd (always returns '-')
%m - Request method，请求方法（GET，POST）
%p - Local port，接受请求的本地端口
%q - Query string (prepended with a '?' if it exists, otherwise an empty string
%r - First line of the request，HTTP请求的第一行（包括请求方法，请求的URI）
%s - HTTP status code of the response，HTTP的响应代码，如：200,404
%S - User session ID
%t - Date and time, in Common Log Format format，日期和时间，Common Log Format格式
%u - Remote user that was authenticated
%U - Requested URL path
%v - Local server name
%D - Time taken to process the request, in millis，处理请求的时间，单位毫秒
%T - Time taken to process the request, in seconds，处理请求的时间，单位秒
%I - current Request thread name (can compare later with stacktraces)，当前请求的线程名，可以和打印的log对比查找问题
%h 远程的主机名或IP
%l 远程的逻辑用户名
%u 通过身份验证的远程用户
%t 通用日志格式的日期和时间
%r 请求
%s 返回的HTTP状态码
%b 响应中发送的字节，不包括HTTP头
```