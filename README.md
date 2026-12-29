# 爱心捐助与公益活动平台

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/52682) · [GitHub](https://github.com/ouyangxiaobai/charity-donation-ssh) · [Gitee](https://gitee.com/asdfasdasdfe/charity-donation-ssh)

网站围绕公益活动、捐赠登记、公告与留言组织。huodongAction 维护活动，JuanzengAction 处理捐赠记录，gonggaoAction 负责公告发布。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 公益门户

![公益门户](docs/1.png)

### 前台信息查询

![前台信息查询](docs/2.png)

### 后台列表

![后台列表](docs/3.png)

### 资料维护

![资料维护](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 10 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE zyfw CHARACTER SET utf8mb4;
USE zyfw;
SOURCE schema.sql;
~~~

## 部署应用

在 IDE 中将 src 设为源码与资源目录、WebRoot 设为 Web 根目录。编辑 [Spring 配置](WebRoot/WEB-INF/applicationContext.xml) 的数据源地址、用户名和密码，检查 MySQL 驱动与 Hibernate 方言。通过 [首页入口](WebRoot/index.jsp) 核对默认跳转路径。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/zyfw`，访问 `http://localhost:8080/zyfw/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

建立虚构公益活动并登记一条模拟物资捐赠，检查活动页面与后台列表。不要发起真实募捐或填写真实受助人信息。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
FCKeditor-2.3.jar
antlr-2.7.6rc1.jar
asm-attrs.jar
asm.jar
c3p0-0.9.0.jar
c3p0-0.9.1.1.jar
cglib-2.1.3.jar
commons-attributes-api.jar
commons-attributes-compiler.jar
commons-collections-2.1.1.jar
commons-collections-3.2.jar
commons-dbcp.jar
commons-fileupload-1.2.1.jar
commons-io-1.3.2.jar
commons-lang.jar
commons-logging-1.0.4.jar
commons-pool-1.2.jar
connector.jar
cos.jar
dom4j-1.6.1.jar
dwr.jar
ehcache-1.2.4.jar
fckeditor-java-core-2.4.1.jar
freemarker-2.3.8.jar
freemarker.jar
hibernate3.jar
jakarta-oro-2.0.8.jar
java-core-2.4.1.jar
javaee.jar
jcommon-1.0.14.jar
jdbc2_0-stdext.jar
jdo2-api.jar
jotm.jar
jspsmartupload.jar
jstl-1.2.jar
jta.jar
jtds-1.2.jar
liuliu.jar
log4j-1.2.14.jar
msbase.jar
mssqlserver.jar
msutil.jar
mysql-connector-java-5.1.21.jar
ognl-2.6.11.jar
oro-2.0.8.jar
oscache-2.1.jar
persistence.jar
proxool-0.8.3.jar
slf4j-api-1.5.2.jar
slf4j-simple-1.5.2.jar
spring-beans.jar
spring-context.jar
spring-core.jar
spring-dao.jar
spring-hibernate3.jar
spring-jdbc.jar
spring-struts.jar
spring-tomcat-weaver.jar
spring-web.jar
spring-webmvc.jar
spring.jar
sqljdbc_2005.jar
struts2-core-2.0.9.jar
struts2-spring-plugin-2.0.9.jar
xapool.jar
xml-apis.jar
xwork-2.0.4.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
