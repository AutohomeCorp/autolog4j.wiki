# 访问日志

## 访问日志格式

字段名          | ES类型         | 说明
----------------|----------------|-------
log_at          | date           | 日志记录时间
cost            | integer        | 耗时（毫秒）
code            | short          | 状态码
client_ip       | ip        | 客户端IP
host            | keyword        | 域名
server_ip       | ip        | 服务器IP
method          | keyword        | 请求方式(GET,POST...)
uri_stem        | keyword        | url主干
query           | text           | 请求参数
ua              | text           | UserAgent
referer         | text           | Referer
form_string     | text           | post内容
response_content     | text           | 响应内容
parent_trace_id | keyword | 父请求id
trace_id | keyword | 本次请求id
x_forwarded_for | keyword array  | x_forwarded_for头

日志内容举例: 

```
2019-11-25T18:00:11.220+0800	586	200	127.0.0.1	autolog4j.autohome.com.cn	127.0.0.1	GET	/log/info	-	Java	-	-	{"returncode":0,"message":null,"result":null}	-	7031c7706a6f4c28a58aded63e0f8c42	-
```

## 依赖引入

```xml
<dependency>
    <groupId>com.autohome.autolog4j</groupId>
    <artifactId>accesslog</artifactId>
</dependency>
```

## 配置filter

```java
@Bean
public FilterRegistrationBean accessLoggingRegistration() {
    AccessLoggingFilter filter = new AccessLoggingFilter("\t");
    final Map<String, Integer> fieldLengthMap = ImmutableMap.of(
            "response_content", 800,
            "form_string", 1000);
    filter.setFieldLengthMap(fieldLengthMap);
    filter.setFixedHost("www.autohome.com.cn");

    FilterRegistrationBean filterBean = new FilterRegistrationBean(filter);
    filterBean.setDispatcherTypes(DispatcherType.REQUEST, DispatcherType.ASYNC);

    return filterBean;
}
```

## 配置logger

logger名固定为accessLogger，以log4j2配置为例:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration status="WARN">
    <properties>
        <property name="log.path">D:\\Tomcat\\autolog4j-examples\\log4j2\\logs</property>
        <!--accesslog config-->
        <property name="access.logger">AccessLogLocal</property>
        <property name="access.logger.level">INFO</property>
    </properties>

    <appenders>
        <!--accesslog start-->
        <RollingFile name="AccessLogLocal" ignoreExceptions="true"
                     fileName="${sys:log.path}/web_access.log"
                     filePattern="${sys:log.path}/web_access.log_%d{yyyy-MM-dd}">
            <PatternLayout charset="UTF-8" pattern="%m%n" />
            <Policies>
                <TimeBasedTriggeringPolicy interval="1" modulate="true" />
            </Policies>
        </RollingFile>
        <!--accesslog end-->        
    </appenders>

    <loggers>
        <AsyncLogger name="accessLogger" level="${sys:access.logger.level}" includeLocation="false" additivity="false">
            <appender-ref ref="${sys:access.logger}"/>
        </AsyncLogger>
    </loggers>
</configuration>
```

## 采集 

你可以记录文本后使用nxlog发送至服务，也可以选择不记录文本，直接走网络发送。
