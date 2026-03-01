# 【必读】运行前请务必仔细阅读，操作即视为认可全部风险与责任条款

## ⚠️ 核心风险警示

1. 系统运行风险：本程序涉及DNS 配置修改操作，可能导致网络断连、服务异常、软件冲突。
2. 权限与安全风险：本教程中使用的Powershell脚本需管理员权限运行，请自行判断脚本的安全性；同时可能触发杀毒软件、防火墙的风险拦截，需手动放行的操作均由使用者自行判断并承担风险。
3. 数据安全风险：操作过程中可能影响网络流量解析，存在网络传输数据异常等风险，开发者不对任何数据损坏或丢失承担责任。
4. 法律与合规风险：程序仅可在本人自有 Windows 设备、授权网络环境中用于技术研究，严禁用于未授权网络劫持、服务伪造、流量篡改等违法违规行为；严禁利用本程序在闲鱼、社群等平台提供付费服务牟利，此类行为与开发者无关，违者自行承担全部法律责任。

## ✅ 操作前提要求

1. 操作设备为使用者本人所有，且已充分知晓并自愿承担上述所有风险。
2. 运行前务必备份系统关键配置、重要数据，关闭不必要的杀毒软件、防火墙（操作后可恢复），避免程序运行异常。
3. 需具备基础的 Windows 系统操作、网络配置知识，务必按照教程进行操作，盲目操作有一定风险。

## 📌 责任声明

下载、安装、运行本 Windows 版二进制分发，即视为你已阅读、理解并同意上述所有内容，自愿承担操作带来的全部系统风险、数据风险、法律责任及经济损失，项目开发者、贡献者不对任何操作后果承担责任。

---

# 教程正文

## 环境准备

1. 一台运行Windows 10及以上版本，且能够开启Wi-Fi热点的笔记本电脑
2. 一台手机/电脑/路由器/随身WiFi等能够创建WLAN接入点的设备
3. 部分杀毒软件会阻止无数字签名的程序运行，可添加信任项或手动放行

## 操作步骤

进行以下操作前请下载net8.0-windows-x64.zip并完整解压，切勿在压缩包中直接运行！

### 一、配置网络

1. 将笔记本电脑连接到任意网络
2. 按下Win+R，输入control，回车打开控制面板
3. 确保控制面板右上角的“查看方式”为“大图标”
4. 打开“网络与共享中心”
5. 选择左侧边栏中的“更改适配器设置”
6. 双击当前联网的适配器（一般情况下连接Wi-Fi是WLAN，网线是“以太网”）
7. 点击“属性”
8. 取消“Internet 协议版本 6 (TCP/IPv6)”前的复选框禁用IPv6
9. 双击“Internet 协议版本 4 (TCP/IPv4)”
10. 点亮“使用下面的 DNS 服务器地址”单选框
11. 将“首选DNS服务器”配置为 127.0.0.1
12. 依次点击这三层对话框的“确定”“确定”“关闭”按钮，使配置生效

### 二、开启热点

在控制中心或“设置”中开启“移动热点”，具体步骤略。<br/>
注意：若车机无法搜索到电脑的热点，则你的车机可能不支持连接5GHz频段的Wi-Fi，请改用2.4GHz频段广播。

### 三、查看热点IP并配置appsettings.json

1. 在第一步打开的“网络连接”窗口中找到热点接口（名称为本地连接 *{数字}，设备名为Microsoft Wi-Fi Direct Virtual Adapter #{数字}），若看不到，检查热点是否正常开启并刷新页面。
2. 双击刚才找到的热点接口，点击“详细信息”，记下“IPv4 地址”的值（一般是192.168.137.1）
3. 将解压出来的appsettings.json的`"BindInternetAddressString"`字段的值设为刚才记下的IP地址
4. 保存文件

***补充说明***<br/>
appsettings.json中默认配置了`"UseFakePackageName": true`，此时无法通过“体验中心”卸载软件，但可以避免在导入了一些特定APK文件时体验中心异常闪退的问题，此时将向“体验中心”发送APK的文件名作为应用名以及将文件名的MD5作为包名。<br/>
若将该项配置为`false`，则程序将向“体验中心”发送真实的应用名称和包名，此时“体验中心”能够正常卸载这些APP，但可能增加闪退的情况，请谨慎开启！另外，当Apps文件夹中存在相同包名不同版本的APK文件时，体验中心的下载行为可能不可控，请避免包名重复的情况。

### 四、开搞！

1. 双击运行CheryAppStoreTool.exe<br/>
   若程序正常启动，你应该能看到类似这样的输出：
   
   ```
   info: CheryAppStoreTool.Services.DomainNameServerService[0]
         Built-in DNS will resolve "pkica.mychery.com" to 192.168.137.1
   info: CheryAppStoreTool.Services.DomainNameServerService[0]
         Built-in DNS now listening on：0.0.0.0:53
   info: CheryAppStoreTool.Services.ApkFilesMonitorService[0]
         Loaded 0 apk files.
   info: Microsoft.Hosting.Lifetime[14]
         Now listening on: http://[::]:650
   info: Microsoft.Hosting.Lifetime[14]
         Now listening on: https://[::]:651
   info: Microsoft.Hosting.Lifetime[0]
         Application started. Press Ctrl+C to shut down.
   info: Microsoft.Hosting.Lifetime[0]
         Hosting environment: Production
   ```
2. 将需要在车机中安装的APK复制到程序目录下的“Apps”文件夹<br/>
   本程序会自动监视该文件夹，若APK信息被成功解析，你应该能看到类似这样的输出：
   
   ```
   info: CheryAppStoreTool.Services.ApkFilesMonitorService[0]
         New APK file found: {文件名}
   ```
3. 将车机连接到电脑的热点
4. 打开“体验中心”，切换到“应用管理”<br/>
   此时应该能正常显示Apps文件夹中被成功解析的应用信息；
5. 想装啥软件点“安装”就行

### 五、环境恢复

**使用完毕，关闭程序后需要恢复网络配置，否则不能正常上网！**

