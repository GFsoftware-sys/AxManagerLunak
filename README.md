# AxManagerLunak

AxManager 二改版源码（3.0.0.r0，电脑激活版），作为疾风反病毒「扩展模式」的插件宿主。

## 源码

- 完整源码：`AxManagerLunak-src.zip`
- 主要模块：`api` / `manager` / `server` / `reignite` / `plugins` / `website`
- 包名：`gfs.axeron.lunak`

## 激活

安装 APK 后，在电脑执行：

```sh
adb shell <安装目录>/lib/arm64/libaxeron.so
```

完整路径以 App 内「激活 → 查看命令」显示为准。

## 说明

本仓库仅用于源码归档，基于 AxManager 二次修改；插件控制接口 `gfs.axeron.lunak.plugincontrol` 供疾风反病毒调用。
