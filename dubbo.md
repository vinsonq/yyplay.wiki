如何测试，首先debug把项目启动（dubbo:provider filter="DLProviderFilter"的token改为false）

然后telnet

http://dubbo.apache.org/zh-cn/docs/user/references/telnet.html
缺点：参数不能过长，否则无法执行

上述问题如何解决？
自己写个dubbo客户端

