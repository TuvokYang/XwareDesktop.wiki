## 说明
该版本fork至Xinkai的[XwareDesktop](https://github.com/Xinkai/XwareDesktop), 针对Ubuntu 16.04 Unity 桌面进行了升级修改.
现在基本可以使用了, 下载功能没有问题了. 

## 已知bug:
1. 窗口关闭按钮不能设置关闭时最小化(最小化按钮可以正常最小化)
2. 网站上的下载任务会卡到99.xx%, 但是实际已经下载完成
3. XwareDesktop使用[http://yuancheng.xunlei.com/3](http://yuancheng.xunlei.com/3)作为前端, 该站点无法建立磁力链接任务... 但[http://yuancheng.xunlei.com/](http://yuancheng.xunlei.com/)可以正常建立磁力链接任务
4. 导致系统完全卡死(正常运行时遇见过一次, 调试时遇见N次...)
5. 计划任务不能用
## 安装说明
编译依赖见[编译说明](https://github.com/yyk123/XwareDesktop/wiki/%E7%BC%96%E8%AF%91%E8%AF%B4%E6%98%8E)

`make `

`sudo make install`
