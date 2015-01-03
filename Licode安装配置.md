## 1、安装
参见[官方文档](http://lynckia.com/licode/install.html)
## 2、配置
测试环境：AWS虚拟机  
Public IP：端口映射  
模块：ERIZO CONTROLLER、ERIZO AGENT、ERIZO JS、NUVE
### 2.1、通过Public IP Server中转
信令通道：
  
> Client -- Socket.IO -- Controller -- Socket.IO -- Client  

数据通道：  

> Client -- Agent -- Client   

配置修改：
* ERIZO CONTROLLER CONFIGURATION  

> // Public erizoController IP for websockets (useful when behind NATs)  
> // Use '' to automatically get IP from the interface  
> config.erizoController.publicIP = '54.169.10.157'; //default value: ''  
> // Use '' to use the public IP address instead of a hostname  
> config.erizoController.hostname = '54.169.10.157'; //default value: ''

### 2.2、Agent放置在私网环境下，在Public IP下架设[Turn Server](https://github.com/buaiti/buaiti-app-web/wiki/rfc5766-turn-server%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE)
信令通道：  

> Client -- Socket.IO -- Controller -- Socket.IO -- Client  

数据通道：  

> Client -- Turn Server -- Agent -- Client  
> Client -- Agent -- Client  

配置修改：
* ERIZO CONTROLLER CONFIGURATION(Public IP)  

> //Use undefined to run clients without Stun  
> config.erizoController.stunServerUrl = 'stun:54.169.10.157:3478'; // default value: 'stun:stun.l.google.com:19302'  
>   
> // Public erizoController IP for websockets (useful when behind NATs)  
> // Use '' to automatically get IP from the interface  
> config.erizoController.publicIP = '54.169.10.157'; //default value: ''  
> // Use '' to use the public IP address instead of a hostname  
> config.erizoController.hostname = '54.169.10.157'; //default value: ''

>   
> //Use undefined to run clients without Turn  
> config.erizoController.turnServer = {}; // default value: undefined  
> config.erizoController.turnServer.url = 'turn:54.*.*.*:3478'; // default value: null  
> config.erizoController.turnServer.username = 'gorst'; // default value: null  
> config.erizoController.turnServer.password = 'hero'; // default value: null

* COMMON CONFIGURATION(Private IP)

> config.rabbit.host = '54.169.10.157'; //default value: 'localhost'  
> config.rabbit.port = 5672; //default value: 5672

* ERIZO JS CONFIGURATION(Private IP)

> //STUN server IP address and port to be used by the server.  
> //if '' is used, the address is discovered locally  
> config.erizo.stunserver = '54.169.10.157'; // default value: ''  
> config.erizo.stunport = 3478; // default value: 0