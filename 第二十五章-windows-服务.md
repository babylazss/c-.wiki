## windows服务的体系结构

操作服务需要三种程序：
* 服务程序
* 服务控制程序
* 服务配置程序

### 服务程序
服务程序需要三部分：

* 主函数
* service-main函数
* 处理程序

### 服务控制管理器（scm）

### 主函数，service-main和处理程序

服务的主函数是程序的一般入口点，他可以注册多个service-main函数，

### 服务控制程序

### 服务配置程序

不能用xcopy安装服务，服务必须在注册表中配置，

### windows服务的类

在system.ServiceProcess名称空间中找到实现服务的三部分的服务类

* 必须从Servicesbase继承才可以实现服务
* serviceControl类用于实现服务控制程序，使用这个类可以把请求发送给服务
* ServicesProcessInstaller类和ServicesInstaller类可用于安装和配置服务程序

## 创建windows服务程序

## 创建服务的核心功能

## ServicesBase类

ServicesBase是所有用.net FramWork开发的windows服务的基类


# 以下的未看完
































































































