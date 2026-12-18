<!-- mg-workbench-catalog -->
# 口播 MG 工作台 · 公开素材包

这是「口播 MG 工作台」的公开在线素材源仓库。`catalog.json` 是一份**纯声明式数据**清单：没有远程脚本、没有可执行模板代码；工作台拉取后会先按 `catalog.js` 的规则校验、清洗，再决定哪些条目生效。

## 素材源地址

在 GitHub 仓库启用 Pages（来源 `main` / `/`）后，清单地址为：

```text
https://<你的 GitHub 用户名>.github.io/<仓库名>/catalog.json
```

备用地址（同一份 `main` 分支文件）：

```text
https://raw.githubusercontent.com/<用户名>/<仓库名>/main/catalog.json
https://cdn.jsdelivr.net/gh/<用户名>/<仓库名>@main/catalog.json
```

## 当前内容（v1.1.0）

在内置素材之上新增 **31 项**，全部条目通过工作台校验器且无警告：

| 分类 | 新增数 | 内容 |
| --- | ---: | --- |
| 模板预设 | 10 | 极光数据、霜蓝玻璃卡、落日标题、冰蓝大字报、柑橘花字、紫夜霓虹、深海立体字、松墨古风、杂志极简、薄荷要点 |
| 图标 | 8 | 咖啡杯、嫩芽、书本、钱包、云端同步、礼物盒、环球视野、安全锁（原创线性 SVG） |
| 贴纸 | 5 | 珊瑚旗标、咖啡时间、灵感灯泡、增长徽章、金色皇冠（原创彩色 SVG） |
| 背景 | 8 | 午夜紫霞、深海青岚、落日珊瑚、蓝图坐标、蜜桃纸感、柠檬波普、葡萄汽水、石墨纯色 |

模板只复用工作台内置的 16 种渲染器（`base`），预设的差异来自配色、入场缓动、时长、示例文案与模板参数，例如玻璃卡的 `label`、标题卡的 `title/subtitle`、古风卡的 `seal`、极简卡的 `kicker`、要点清单的 `itemsText`。

## 如何更新

1. 编辑 `catalog.json`，建议同步提高 `version`（如 `1.1.1`）并更新 `updatedAt`。
2. 生效字段与长度限制以工作台 `catalog.js` 的 `validateCatalogData` 为准：模板可声明 `id/name/base/color/description/entrance/duration/sampleText/params`；图标和贴纸只保留白名单 SVG 图元；背景使用 `bgMode/bg1/bg2/angle/pattern` 等声明字段。
3. 提交并推送到 `main`。GitHub Pages / raw / jsDelivr 可能存在少量缓存延迟；工作台默认每 30 分钟检查一次，也可在设置里点「立即检查更新」。
4. 只添加你有权公开的素材。本仓库随附的扩展图标、贴纸与预设为本项目原创绘制/配置；若加入第三方素材，请同时补充其许可说明。
