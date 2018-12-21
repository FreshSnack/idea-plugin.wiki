idea日志默认使用的是log4j框架<br/>
设置idea的日志输出级别```%IDEA_HOME%/bin/log.xml```<br/>
```xml
<root>
    <priority value="INFO"/>
    <appender-ref ref="DIALOG"/>
    <appender-ref ref="FILE"/>
</root>
```
修改priority的value为DEBUG即可<br/>
若只需输出相应category的debug信息，则可设置如下<br/>
```xml
<category name="#com.amar.plugin">
   <priority value="DEBUG"/>
</category>
```
则只输出包```com.amar.plugin```的debug信息<br/>
查看idea.log则可通过ide=>Help menu=>Show log in Explore打开<br/>
idea.log默认路径为```C:\Users\Administrator\.IntelliJIdea2018.1\system\log```<br/>
参考[https://intellij-support.jetbrains.com/hc/en-us/articles/207241085-Locating-IDE-log-files](https://intellij-support.jetbrains.com/hc/en-us/articles/207241085-Locating-IDE-log-files)<br/>
<br/>
idea plugin中使用log如下<br/>
```java
private static final Logger LOG = Logger.getInstance(SomeClass.class);
```