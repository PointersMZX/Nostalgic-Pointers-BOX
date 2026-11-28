# Pointers-BOX · 中元（网页怀旧版本）

Pointers-BOX 的网页怀旧版：单文件 `index.html`，样式与脚本全部内嵌，无任何外部依赖。资源库与客户端版本日志均从官方数据服务实时获取。

## 快速开始

用浏览器直接打开 `index.html`，或部署到任意静态托管（GitHub Pages、虚拟主机等）即可。

> 部署提示：页面会访问 `https://api.pointers-box.cc.cd/box/` 获取实时数据。如果部署域名不同且浏览器拦截了跨域请求（服务器暂未开启跨域共享），把 `resources.mcx` 和 `boxbbgxrz.mcx` 两个数据文件放到与页面相同的目录即可，页面会自动改用同目录读取。

## 页面内容

- **资源库**：实时资源数据，分类筛选、排序、全局搜索、宫格/列表两种版式
- **资源详情**：名称、简介、分类、发布日期与分享项，链接一键复制、一键跳转
- **应用详情**：官网 / GitHub / 网盘下载入口，客户端版本更新日志
- **中元节主题**：开屏「万鬼同行」、血红墨封、浮动的鬼灯烛影
- 中英双语、浅色/深色外观切换、版本检查

## 数据来源

| 文件 | 用途 |
| --- | --- |
| `https://api.pointers-box.cc.cd/box/resources.mcx` | 资源库 |
| `https://api.pointers-box.cc.cd/box/boxbbgxrz.mcx` | 客户端版本更新日志 |

数据文件为 .mcx 加密容器，页面内置对应解码器；拉取失败时显示内置兜底数据并保留重试入口，不影响页面使用。

## 相关入口

- 官网：<https://www.pointers-box.cc.cd>
- Pointers-BOX 客户端：<https://github.com/PointersMZX/Pointers-BOX>
- 网盘下载：<https://share.feijipan.com/s/2qzZO6qy>
