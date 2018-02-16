> ## Install Tomcat with brew
```
$ brew install tomcat
```
> ## Tomcat Info
```
$ brew list tomcat
```
> ## Catalina (Servlet Container): used to run apache tomcat
* **Start tomcat**
```
$ catalina run
```
* **Stop tomcat**
```
$ catalina stop
```
> ## Configure Tomcat
```
$ vim /usr/local/Cellar/tomcat/9.0.4/libexec/conf/tomcat-users.xml
```
* **Enable the GUI manager**
```
<tomcat-users...>
  ...
  <user username="username" password="password" roles="manager-gui"/>
</tomcat-users>
```
> ## GUI Manager
[http://localhost:8080/manager/html](http://localhost:8080/manager/html){:target="_blank"}
<a href="http://localhost:8080/manager/html" target="_blank">http://localhost:8080/manager/html</a>