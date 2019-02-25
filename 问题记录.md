- 切换EFI时网卡接口错误（en2），导致App Store不能正常使用

解决：

1. BIOS禁用有线网卡
2. 删除`/Library/Preferences/SystemConfiguration/NetworkInterfaces.plist`
3. 系统偏好设置 -> 网络 ，删除所有网络连接
4. 重启重新添加WiFi