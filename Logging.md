Apollo comes with default logback xml config

```xml
<configuration>

    <shutdownHook class="ch.qos.logback.core.hook.DelayingShutdownHook"/>

    <appender name="LOG" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>/var/log/apollo.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>/var/log/apollo.%d{yyyy-MM-dd-HH-mm}.log</fileNamePattern>
            <maxHistory>30</maxHistory>
        </rollingPolicy>

        <encoder>
            <pattern>%d [%thread] %-5level %logger{35} - %msg %n</pattern>
        </encoder>
    </appender>

    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d [%thread] %-5level %logger{35} - %msg %n</pattern>
        </encoder>
    </appender>

    <root level="info">
        <appender-ref ref="LOG" />
    </root>
    <root level="info">
        <appender-ref ref="STDOUT"/>
    </root>
</configuration>
```

You can override it by setting the environment variable `APOLLO_LOGBACK_XML_PATH` and making sure to mount the file under the specified location.