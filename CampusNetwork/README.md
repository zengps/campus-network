# 校园网重连

启动器打开 tkinter 页面，查看网络状态与守护进程，按需手动修复。

## 构建与启动

从仓库根目录执行：

```powershell
.\CampusNetwork\build.cmd
```

首次启用 Windows 登录守护前，需要管理员显式登记本机计划任务（使用已部署目录中的脚本）：

```powershell
pwsh -NoProfile -File D:\APP\CampusNetwork\register-logon.ps1
```

没有任务时页面会保持只读，不会自行创建任务。核对依赖与本机配置后，在仓库根目录启动：

```powershell
.\CampusNetwork\bin\CampusNet.exe
```

## 使用前请确认

需带 tkinter 的 Python 3.11+，默认解释器 D:\APP\Python\pythonw.exe。部署目录里的首次运行配置应从 `config.example.json` 复制为 `data/config.json`，再填入获授权的门户地址、接入点编号、接口与无线配置名；示例使用文档地址和示例 SSID，不含账号。凭据仅在本机界面录入并使用 Windows DPAPI 保存；不要复制 `secret.bin`。登录、守护、自检可能访问真实网络，修复可能切换 Wi-Fi 或注销后重连。
