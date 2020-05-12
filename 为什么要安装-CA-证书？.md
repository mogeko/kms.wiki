因为 PowerShell 的执行策略有限制，默认不允许执行网上下载的，没有合法签名的 PowerShell 脚本

```
PS C:\Users\mogeko\Downloads> ./run.ps1
./run.ps1 : File C:\Users\mogeko\Downloads\run.ps1 cannot be loaded. The file C:\Users\mo
geko\Downloads\run.ps1 is not digitally signed. You cannot run this script on the current 
system. For more information about running scripts and setting execution policy, see abou
t_Execution_Policies at https:/go.microsoft.com/fwlink/?LinkID=135170.
At line:1 char:1
+ ./run.ps1
+ ~~~~~~~~~
    + CategoryInfo          : SecurityError: (:) [], PSSecurityException
    + FullyQualifiedErrorId : UnauthorizedAccess
```

所以就只要委屈大家安装一下我的 CA 证书了

## 其他解决方案

### 更改执行策略

管理员权限下是可以更改 PowerShell 的执行策略，从而让它不检查签名运行脚本

PowerShell 的执行策略有:
- **Restricted**
  允许单个命令运行，但无法运行脚本。
- **AllSigned**
  可以运行脚本。
  要求可信发布者对所有脚本和配置文件 (包括本地计算机上编写的脚本) 的数字签名。
  在运行来自可信发布者的脚本之前对您进行提示。
  有运行已签名但有恶意的脚本带来的风险。
- **RemoteSigned (默认)**
  可以运行脚本。
  要求可信发布者对从 Internet (包括电子邮件和即时消息程序) 下载的脚本和配置文件的数字签名。
  无需从本地计算机上运行的脚本的数字签名。
  在运行来自可信发布者的脚本之前不向您提示。
  有运行已签名但有恶意的脚本带来的风险。
- **Unrestricted**
  可以运行未签名脚本。
  在警告您文件来源于 Internet 后，运行从 Internet (包括 Microsoft Outlook、Outlook Express 和 Windows Messenger) 下载的脚本和配置文件。
  有运行恶意脚本带来的风险。

我们只需要将运行策略设置为 Unrestricted 就可以绕过签名检测了 (在管理员权限下执行)
```
Set-ExecutionPolicy Unrestricted
```
**这样确实会带来安全风险，非常不建议这样做**

## 本地编写脚本

默认的执行策略 RemoteSigned 是不要求签名本地编写的脚本的

**如果你实在是不想安装我的 CA 证书**，可以考虑在本地创建一个 `run.ps1` 脚本

然后打开[我编写的脚本](https://raw.githubusercontent.com/Mogeko/kms/master/run.ps1)，`Ctrl+A` 全选，`Ctrl+C` 复制

将复制好的内容粘贴到本地创建的 `run.ps1` 中，执行 `run.ps1`