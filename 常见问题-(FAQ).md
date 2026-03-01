# Q: 如何刷新应用列表

添加了新的APK后，请点击“重启体验中心”旁边的“安装”按钮，触发体验中心里面的💩山代码使其闪退，随后重新打开“体验中心”来刷新应用列表。

# Q: 切换到“应用管理”板块时，体验中心闪退

可能是一些特定的APK触发了体验中心里面的💩山代码，确保appsettings.json中配置了 `"UseFakePackageName": true` ，或移除一些可疑的APK文件。


# Q: “体验中心”的“应用管理”板块显示“无数据”

使用另一台设备连接热点，访问 `https://pkica.mychery.com:651/applist`

* 若程序工作正常且按教程正确配置，则浏览器会呈现一个JSON列表，其中包含Apps文件夹下所有APK文件的信息

* 若显示 `[]` ，则你放入的APK可能损坏，请查看控制台输出：

  若控制台输出如下信息，则你放入的APK可能损坏了，请重新下载
     ```
     warn: CheryAppStoreTool.Services.ApkFilesMonitorService[0]
           Error occurred while parsing "*.apk", skipped.
     ```
  若控制台未输出新的消息，可能是文件夹监视失败，此为小概率事件，请尝试重启程序解决。

  成功解析APK时，控制台将会输出类似这样的信息，且接下来没有输出警告或错误日志：
    ```
    info: CheryAppStoreTool.Services.ApkFilesMonitorService[0]
          New APK file found: *.apk
    ```

* 若显示 `{"message":"no Route matched with those values"}` ，则表示当前请求被发送到了真正的服务器上，表明DNS劫持失败，请尝试以下操作：
  1. 检查DNS设置，确保将流量出口的DNS配置为127.0.0.1
  2. 禁用IPv6
  3. 关闭Clash/Mihomo等代理工具，这些代理工具可能会影响DNS解析
  4. 在cmd中执行 `ipconfig /flushdns` 来清除DNS缓存
  5. 在cmd中执行 `nslookup pkica.mychery.com` ，查看Addresss是否与在appsettings.json中配置的一致

  最后，尝试从其它界面切回“应用管理”，此时车机应该会进行一次自动刷新，若仍显示“无数据”，则可能是客户端的DNS缓存仍有效，尝试：
  1. 关闭车机的Wi-Fi开关，稍后重新打开并连接热点；
  2. 若问题仍未解决，长按副仪表板上的音量滚轮或电源按钮，重启车机后再试一次。
  > 如果热点无法上网，则车机也有可能会保持热点连接但使用流量上网，此时DNS劫持无法生效。

* 若该链接无法访问，可能是防火墙未放行相关端口；

  执行 `Set-NetworkFirewallRules.ps1` 来放行需要用到的端口（53、650、651），建议在退出程序后执行`Remove-NetworkFirewallRules.ps1`清除通过上一个脚本设置的防火墙规则，避免未知的网络安全风险。

  如果担心脚本的安全性，也可在 Windows 安全中心 > 防火墙和网络保护 中手动关闭专用网络和公用网络的防火墙。

  > 在[源代码](https://github.com/Ayu0K/CheryAppStoreTool/tree/master/CheryAppStoreTool/Scripts)中获取防火墙规则脚本

# Q: 安装Magisk模块后，第一次重启可以正常工作，后续重启卡第一屏很长时间，并且进入系统后Magisk管理器显示Magisk状态无法获取

这种情况可能是模块冲突，或者是在启动过程中Magisk尝试挂载Ubuntu文件系统里面的挂载点，导致启动超时，跳过Magisk的初始化并强行进入系统（此时root仍然可用，切勿胡乱刷机）。请按以下步骤手动卸载模块：

1. 使用ADB连接电脑，进入ADB Shell（手机上有termux也可以使用termux，请确保已在termux中进入过root shell，否则可能无法正常执行 `su` 命令）
2. 执行 `/debug_ramdisk/su` 获得root权限
3. 执行以下两条命令来强制删除模块文件

   `rm -rf /data/adb/CheryAppStoreTool`

   `rm -rf /data/adb/modules/CheryAppStoreTool`

4. 执行 `reboot` 重启手机，后续不再使用此模块