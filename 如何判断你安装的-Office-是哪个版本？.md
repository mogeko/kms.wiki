**以 Office 2020 为例**

用管理员权限打开命令行（CMD 或 PowerShell）, 来到 Office 的安装目录，输入命令 ：`cscript ospp.vbs /dstatus`

```
cd 'C:\Program Files\Microsoft Office\Office16'
cscript ospp.vbs /dstatus
```

如果输出的信息中包含下面这句话说明你安装的是零售版

```
LICENSE DESCRIPTION: Office 16, RETAIL(Grace) channel
```

如果输出的信息中包含下面这句话说明你安装的是批量授权版

```
LICENSE DESCRIPTION: Office 16, VOLUME_KMSCLIENT channel
```