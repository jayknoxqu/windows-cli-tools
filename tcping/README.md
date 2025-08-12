## 如何检测Windows的端口是否开放



在Windows系统中，由于标准的ping命令默认只检测目标IP地址的可达性，并不直接检测特定端口的开放状态，因此需要通过其他工具来ping端口。以下是几种常用的方法：

### 一、使用Telnet

1. **启用Telnet客户端：**
   - 在Windows系统中，需要通过“控制面板”中程序分类下的“程序和功能”来开启它。具体为点击“启用或关闭Windows功能”，勾选“Telnet客户端”。
2. **打开命令提示符：**
   - 按下Win+R组合键，输入“cmd”并按回车键，打开命令提示符。
3. **使用Telnet命令：**
   - 在命令提示符中输入`telnet [hostname] [port]`（例如，要检查主机example.com在端口80的状态，输入`telnet example.com 80`）。
   - 如果端口开放，会显示连接信息（如“正在连接...”）随后进入空白屏幕；如果端口关闭或无法访问，则会显示连接失败的信息。

### 二、使用PowerShell

1. **使用Telnet命令：**

   - 在Windows系统中，可以通过开始菜单或搜索栏找到并打开PowerShell。

   - 在PowerShell中输入`Test-NetConnection -ComputerName [hostname] -Port [port]`（例：`Test-NetConnection example.com -Port 80`）。

### 三、使用第三方工具

使用第三方工具都需要单独下载，把相应的exe文件路径追加到环境变量Path中（也可以直接将程序放到C:\Windows目录下），就可以在cmd窗口调用

1. [ tcping](https://www.elifulkerson.com/projects/tcping.php) 
   
   - tcping是一款命令行工具，用于测试TCP连接的连通性，通过向指定IP地址和端口发送请求来检查服务是否可达。
   
   - 使用时，在命令提示符中输入`tcping [hostname] [port]`（例如，检查主机example.com在端口22的状态，`tcping example.com 80`）。
   
   - 然后按回车键，便可以看见是否成功ping了端口。

   [官网]: https://www.elifulkerson.com/projects/tcping.php

2. **curl：**      
   - curl用于在客户端发起请求并接收服务器响应，支持多种协议如HTTP、HTTPS、FTP等，常用于测试API、下载或上传文件。
   - 使用时，在命令行中输入`curl [hostname]:[port]`（例如，检查主机example.com在端口22的状态，输入`curl example.com:22`）。
  - 如果端口会返回一条信息，失败会提示Couldn't connect to server

3. **Netcat（nc）：**
   - Netcat是一个功能强大的网络工具，用于读写网络连接。
   - 使用时，在命令行中输入`nc -zv [hostname] [port]`（例如，检查主机example.com在端口22的状态，输入`nc -zv example.com 22`）。
   - 如果端口开放，会显示“succeeded”消息；如果端口关闭，则会显示“failed”。

4. **Nmap：**
   - Nmap是一个强大的网络扫描和安全审计工具，它不仅可以检测目标主机的开放端口，还能识别运行在这些端口上的服务。
   - 输入命令`nmap -p [port] [hostname]`（例如，检查主机example.com在端口443的状态，输入`nmap -p 443 example.com`）。

