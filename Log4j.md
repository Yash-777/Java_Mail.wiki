
Logging API <sup>[stackpost](https://stackoverflow.com/a/47789493/5081877)</sup> - The Java Logging API facilitates software servicing and maintenance at customer sites by producing log reports suitable for analysis by end-users, system administrators, field service engineers, and software development teams. The Logging APIs capture information such as security failures, configuration errors, performance bottlenecks, and/or bugs in the application or platform. The core package includes support for delivering plain text or XML formatted log records to memory, output streams, consoles, files, and sockets. In addition, the logging APIs are capable of interacting with logging services that already exist on the host operating system.

 * [https://examples.javacodegeeks.com/enterprise-java/log4j/log4j-email-configuration-example/](https://examples.javacodegeeks.com/enterprise-java/log4j/log4j-email-configuration-example/)

>  Maven POX.XML

```xml
<profiles>
    <profile>
      <id>dev</id>
      <activation> <activeByDefault>true</activeByDefault> </activation>
      <properties>
        <war.classifier>dev</war.classifier>
        <conf.directory>conf/dev</conf.directory>
        <environment>DEV</environment>

        <mailerror.host></mailerror.host>
        <mailerror.port></mailerror.port>
        <mailerror.from></mailerror.from>
        <mailerror.to></mailerror.to>
        <env.mail.subject></env.mail.subject>
      </properties>
    </profile>
</profiles> 
```

> `log4j.properties`

```properties
# Set root logger level to DEBUG and its only appender to A1.
log4j.rootLogger=DEBUG, RFile, email

# File based log output
log4j.appender.RFile.File=${catalina.home}/logs/MyAppNameSpecificLog.log
log4j.appender.RFile=org.apache.log4j.RollingFileAppender
log4j.appender.RFile.MaxFileSize=10000KB
# Keep 80 backup files
log4j.appender.RFile.MaxBackupIndex=80
log4j.appender.RFile.layout=org.apache.log4j.PatternLayout
log4j.appender.RFile.layout.ConversionPattern=   %5p\t[%d] [%t] (%F:%L) %c \n     \t%m%n\n

#Email Delivery failure
log4j.appender.email=org.apache.log4j.net.SMTPAppender
log4j.appender.email.SMTPHost=${mailerror.host}
log4j.appender.email.SMTPPort=${mailerror.port}
log4j.appender.email.SMTPUsername=myuser@mydomain.com
log4j.appender.email.SMTPPassword=mypw
log4j.appender.email.From=${mailerror.from}
log4j.appender.email.To=${mailerror.to}
log4j.appender.email.Subject=${env.mail.subject}

log4j.appender.email.layout=org.apache.log4j.PatternLayout
log4j.appender.email.layout.ConversionPattern=%d %-5p (%F:%L) - %m%n
log4j.appender.email.filter.LevelRFilter=org.apache.log4j.varia.LevelRangeFilter
log4j.appender.email.filter.LevelRFilter.LevelMin=fatal
log4j.appender.email.filter.LevelRFilter.LevelMax=fatal
```

#### Third-party Log level changing

```properties
#####Configuration related to Apache Axis STARTs###########
#https://wiki.apache.org/ws/FrontPage/Axis/DealingWithCommonExceptions
log4j.logger.org.apache.axis.ConfigurationException = INFO
#####Configuration related to Apache Axis ENDs###########

# To handle different jar files log level
log4j.logger.de.eonis=INFO

# This sets all FOP logging to INFO. The only output from the renderers is logged on the DEBUG level.
log4j.logger.org.apache.fop = INFO
log4j.logger.org.apache.fop.render = DEBUG
```



-----

> `log4j2.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="trace" name="MyAppName" packages="">
  <Appenders>
    <RollingRandomAccessFile  name="RollFile" fileName="${sys:catalina.home}/logs/MyAppNameSpecificLog.log"
                 filePattern="${sys:catalina.home}/logs/archive/$${date:yyyy-MM}/MyAppNameSpecificLog-${environment}-%d{MM-dd-yyyy}-%i.log.gz">
      <PatternLayout>
        <Pattern>%d %-5p (%F:%L) - %m%n</Pattern>
      </PatternLayout>
      <Policies>
        <TimeBasedTriggeringPolicy />
        <SizeBasedTriggeringPolicy size="10 MB"/>
      </Policies>
      <DefaultRolloverStrategy max="20"/>
    </RollingRandomAccessFile>

    <SMTP name="MailError" subject="${env.mail.subject}" to="${mailerror.to}" from="${mailerror.from}"
          smtpHost="${mailerror.host}" smtpPort="${mailerror.port}" bufferSize="50" >
      <ThresholdFilter level="ERROR" onMatch="ACCEPT" onMismatch="DENY"/>
      <PatternLayout>
        <pattern>%d %-5p (%F:%L) - %m%n</pattern>
      </PatternLayout>
    </SMTP>
  </Appenders>

  <Loggers>
    <Root level="trace">
      <AppenderRef ref="RollFile"/>
      <AppenderRef ref="MailError" level="ERROR"/>
    </Root>
  </Loggers>
</Configuration>
```
