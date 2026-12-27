# 贡献指南

本规则源是 [Serein](https://github.com/Vanadiry/Serein) 软件使用的规则数据。  
如果你遇到了 Serein 软件的使用问题，或功能请求等，请前往上述储存库提交 Issue 或 PR。

## 报告规则错误

请首先排查网络问题，因为一些规则不能在某些网络下运行。

仍有问题的，请新建 Issue，列出你发现有问题的规则 AppID，并附带 Serein 软件中显示错误报告（如有）。  
若要提交修正 PR，请确保符合下面的“[将规则提交到本仓库](#将规则提交到本仓库)”小节内容。

## 创建和分发规则

若要创建自己的规则，请前往 [此处](https://github.com/Vanadiry/Serein/blob/main/docs/rules/_rules.md) 查看自定义规则和规则源的方式。

若要分发，你可以直接分享规则 toml 文件，使用者只需要将其放在 `Serein主目录/rules/_local` 内，并在 Tracker 添加对应 AppID 即可。

## 将规则提交到本仓库

### 新规则存放的位置

你只需要将 `.toml` 规则放在对应分类的目录下，然后执行 `tool_update_files.py --all` 即可。  
若要署名，你可以在你规则文件的注释中标注。

如果你贡献总计 10 个及以上有效且合规的规则，你可以以你的名义维护一个子目录（但不能再嵌套子目录）。  
你需要在仓库根目录创建一个仅包含大小写字母、数字、下划线和连字符的子目录。  
在子目录中建立 `_source.json` 文件，并填入对应字段。其中 `source_id` 必须与子目录名一致。  
然后，将 `.toml` 规则放在你的目录中，执行 `tool_update_files.py --all` 即可。

`_source.json` 示例：

```json
{
    "source_id": "<子目录名>",
    "type": "rules",
    "name": "<显示名称>",
    "description": "",
    "baseurl": "",
    "files": {}
}
```

### 规则规范

若软件同时存在多个系统的版本，请尽量全部列出。  
遵循 [README](README.md#收录架构和版本规则) 中记录的“收录架构和版本规则”。

规则文件中的 `official_website` 字段，需尽量与下载地址所在网域一致，并优先记录下载页、详情页。  
若下载页会自动下载、为 XML 或 JSON 等不适合直接访问的，可以记录为官网首页。

此外，下列类型的软件规则不被接受：

1. 盗版或恶意的
2. 来自非官方源的
3. 完全依赖中心化网络的（例如大多数社交媒体/即时聊天软件等）
4. 必须登录才能获取版本信息的
5. 滥用更新检查的

### 规则版本

规则版本在 `_source.json` 记录，你可以运行 `tool_update_files.py` 来方便地刷新版本。  
如有新增规则，执行 `tool_update_files.py --all` 能够自动将规则添加到 `_source.json`。

每当你变更了规则，都建议执行这个脚本。

### 更名规则

你只能更名由你创建的规则。

若要更改一个规则的 AppID，你把原规则复制一份到项目根目录的 `_deleted` 子目录。  
根据[规则表#状态](https://github.com/Vanadiry/Serein/blob/main/docs/rules/_toml.md#%E7%8A%B6%E6%80%81status)文档，对复制后的规则添加 `removed` 等级的 `status` 字段，并注明新的规则 AppID。

然后，可以变更原规则的 AppID，规则文件名称需要与 AppID 一致。

### 预删除规则

你只能预删除由你创建的规则。

如果你不再维护某个规则，你需要将它移动到项目根目录的 `_deleted` 子目录。  
然后根据[规则表#状态](https://github.com/Vanadiry/Serein/blob/main/docs/rules/_toml.md#%E7%8A%B6%E6%80%81status)文档，对规则添加 `status` 字段。必要时，可以采用 `removed` 等级。  

`_deleted` 目录下的数据会定期删除而不提前通知，移动到此，表示你同意仓库所有者定期代你删除它们。
