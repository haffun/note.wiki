1. 安装并启动james（通过./james start命令启动解压后的james）,按照james提供的[quick start](https://james.apache.org/server/3/quick-start.html) 的步骤添加域名和用户。
2. 修改smtpServer.xml配置，将<**authorizedAddresses**>127.0.0.0/8</**authorizedAddresse**>节点注释掉，默认是开启状态，此节点是指定ip的客户端可使用。（此处是深坑），如果未注释客户端会报错 **550 5.7 1 unable to relay for** （客户端）
3. 修改mailetcontainer.xml配置，将下面的节点去掉
&nbsp;<mailet match="RemoteAddrNotInNetwork=127.0.0.1" class="ToProcessor">
          <processor>relay-denied</processor>
          <notice>550 - Requested action not taken: relaying denied</notice>
       </mailet>
**此节点配置是指向指定网络发送邮件，如果发送放邮箱服务器不在此列将会视为垃圾邮件，不会向对方发送邮件**。 默认只会向localhost发邮件。（这个没注释不能向外部邮箱发送服务邮件）




