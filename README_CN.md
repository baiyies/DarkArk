# DarkArk
DarkArk是一款Windows Anti-Rootkit(ARK)工具，已在win10 win11上测试成功。目前项目处于**早期开发阶段**。

[下载DarkArk](https://github.com/baiyies/DarkArk/releases)

# 免责声明
DarkArk是一款高级反木马病毒，反RootKit工具，本项目只限个人学习研究使用，请勿用于任何商业用途。在使用时必须遵守当地法律法规，不得用于恶意用途。同时在使用DarkArk时对于可能造成的任何蓝屏或数据损失等作者不承担任何责任。
除非您已充分阅读、完全理解并接受本协议所有条款，否则，请您不要安装并使用本工具。您的使用行为或者您以其他任何明示或者默示方式表示接受本协议的，即视为您已阅读并同意本协议的约束。

# 功能列表
部分已实现功能如下
- 进程枚举 驱动枚举 派遣函数查询 系统线程 系统回调 MiniFilter SSDT Shadow SSDT 驱动痕迹 系统监控 ETW-TI 反截图/反反截图 句柄提权 DLL注入 Shellcode注入 EXE/DLL/SYS拦截 目录保护 驱动映射...
- 目前已支持使用mcp调用

# 运行截图
![](images/1.png)
![](images/2.png)
![](images/3.png)
![](images/4.png)
![](images/5.png)
![](images/6.png)
![](images/7.png)
![](images/8.png)
![](images/9.png)
![](images/10.png)
![](images/11.png)
![](images/12.png)
![](images/13.png)
![](images/14.png)
![](images/15.png)


# 更新日志
v1.3
- 新增全局热键枚举
- 新增消息钩子枚举
- 新增进程内存搜索
- 优化MCP性能
- 优化UI界面

v1.2
- 新增AI mcp自动调用
- 新增支持HVCI

v1.1
- 修复32位进程模块遍历问题
- 优化文件管理性能
- 优化Inline Hook/IAT Hook检测逻辑
- 优化ETW-TI界面交互
- 新增文件解锁
- 新增启动项管理
- 新增DSE Patch
- 新增Notify回调全局禁用
- 新增WFP Callout/WFP Filter/Hosts
- 新增ETW Hook检测

v1.0
- 重大更新，更新大量基础性功能，美化界面
- 新增注册表浏览
- 新增挂起 恢复 终止系统线程
- 新增进程 注入DLL 注入Shellcode 卸载DLL
- 新增拦截指定EXE/DLL/SYS加载
- 新增目录保护
- 新增漏洞驱禁用
- 新增映射驱动
- 新增KDMapper-dumper
- MiniFiter信息显示优化

v0.4
- 新增驱动痕迹清除
- 新增启用/禁用/移除 回调
- 新增反汇编浏览视图
- 修复已知bug

v0.3
- 新增窗口查找
- 新增反截图/反反截图
- 新增句柄提取
- 新增ETW-TI监控

v0.2
- 增加英文翻译
- 优化一些细节

v0.1
- 初始化
