# Antigravity 上下文素材管理器

**CAM 0.6.0 · Windows 桌面插件 · MIT 许可证**

把本地图片、视频、音频或 PDF 交给独立子代理读取，只把文字分析带回主会话。「上下文素材」面板按会话轮次保留原件引用，方便预览和重新打开。

## 安装与使用

需要 Windows、Python 3.10+，以及支持插件、钩子、自定义子代理和 MCP 应用的 Antigravity 桌面版。在仓库目录打开 PowerShell，选择一种安装范围。

```powershell
# 当前用户全局安装
.\install.ps1 -Global

# 仅安装到指定工作区
.\install.ps1 -Workspace 'D:\your-workspace'
```

如果 `python` 不在 PATH，在安装命令后加 `-Python 'C:\path\to\python.exe'`。

完全退出并重新打开 Antigravity，然后将**纯文本绝对路径**和问题发给主会话。请用路径提交素材，聊天附件和文件引用会走 Antigravity 自己的处理流程。

> 请分析 D:/media/sample.mp4，按时间顺序总结三个关键画面。

打开「插件 → 上下文素材」查看当前会话的归档，也可以切换到历史会话。预览和打开素材时会访问原路径。已有文字分析足够时，可以直接追问。

## 素材读取模式

| 模式 | 行为 |
| --- | --- |
| **省流模式（默认）** | 使用一次性的 `cam-media` 子代理读取原件并返回文字。每个子代理只读一份素材。实际可读格式取决于 Antigravity 和所选模型。 |
| **原生模式** | 主代理可直接读取用户授权的素材。面板归档的是经验证的子代理读取记录。 |
| **放行一次** | 在省流模式下，打开目标主会话，在面板填入原件的绝对路径并点击「放行一次」，再请主代理直接读取该路径。授权只匹配该会话和路径，5 分钟内首次尝试时消耗。 |

省流和原生模式全局生效，切换时会撤销未使用的临时授权。源码、Markdown、CSV 等普通文本照常读取。

## 可选的上行统计

面板可以显示主代理和子代理在模型调用窗口内的上行估算。启用时，CAM 读取本机 V2Ray/Xray 的 Metrics 出站计数。共享出站可能计入其他流量，因此这些估算仅适合观察趋势。

默认使用 `127.0.0.1:10812/debug/vars` 和 `proxy` 出站标签。可在 `%LOCALAPPDATA%\antigravity-context-attachment-manager\traffic.json` 调整配置。

```json
{
  "enabled": true,
  "port": 10812,
  "outboundTag": "proxy"
}
```

将 `enabled` 设为 `false` 可关闭采样，素材隔离和归档仍可使用。

## 卸载

完全退出 Antigravity，在仓库目录按安装范围执行对应命令。加 `-WhatIf` 可先预览。

```powershell
.\uninstall.ps1 -Global
.\uninstall.ps1 -Workspace 'D:\your-workspace'
```

**卸载会清除所有 CAM 安装共享的本地目录** `%LOCALAPPDATA%\antigravity-context-attachment-manager`，包括素材归档、流量记录和采样配置。素材原件和 Antigravity 会话会保留。

## 测试与参考

```powershell
python -m unittest discover -s tests -v
```

[Antigravity 钩子](https://antigravity.google/docs/hooks/) · [Antigravity 自定义子代理](https://antigravity.google/docs/subagents/) · [Xray 指标配置](https://xtls.github.io/en/config/metrics.html) · [MIT 许可证](LICENSE)
