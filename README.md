# a-stock-menubar

在 macOS 菜单栏显示 A 股自选股行情的 [SwiftBar](https://github.com/swiftbar/SwiftBar) / [xbar](https://xbarapp.com) 插件。

```
保利 5.18 -1.33%        ← 菜单栏
┌─────────────────────────────────┐
│ 保利发展 600048  5.18 -0.07 -1.33% │
│ 平安银行 000001 12.12 -0.04 -0.33% │
│ ─────────────────────────────── │
│ 添加股票… / 编辑列表文件…          │
│ 刷新间隔 ▸  名称长度 ▸  隐藏为图标   │
└─────────────────────────────────┘
```

## 功能

- 菜单栏常驻列表第一只股票，下拉菜单列出全部自选股的价格、涨跌额和涨跌幅，涨红跌绿
- 在菜单里添加、删除、上移、置顶自选股；6 位代码自动判断沪、深、北交所，指数加前缀，如 `sh000001`
- 刷新间隔可选 10s、30s、1m、5m、15m，默认 30s
- 菜单栏股票名可显示 2 个字、3 个字或全部
- 可隐藏为一个小图标，点开图标选「显示行情」恢复
- 只依赖 macOS 自带的 bash、curl、awk、iconv，不需要安装 node 或 python

## 安装

先安装 SwiftBar：`brew install --cask swiftbar`，首次启动时选一个插件目录。

**一键安装**（已安装 SwiftBar 时点击，或在终端执行）：

```bash
open "swiftbar://addplugin?src=https://raw.githubusercontent.com/Jawf/a-stock-menubar/main/a-stock-menubar.30s.sh"
```

**手动安装**：

```bash
PLUGIN_DIR="$(defaults read com.ameba.SwiftBar PluginDirectory)"
curl -fsSL -o "$PLUGIN_DIR/a-stock-menubar.30s.sh" \
  https://raw.githubusercontent.com/Jawf/a-stock-menubar/main/a-stock-menubar.30s.sh
chmod +x "$PLUGIN_DIR/a-stock-menubar.30s.sh"
```

然后点 SwiftBar 图标选 “Refresh All”。

## 配置文件

配置保存在 `~/.config/swiftbar-stock/`：

| 文件 | 内容 |
|---|---|
| `stocks.txt` | 自选股，一行一个代码，第一行显示在菜单栏，`#` 后为注释 |
| `namelen` | 菜单栏名称长度：`2`、`3` 或 `all` |
| `hidden` | 文件存在时菜单栏只显示图标 |

## 免责声明

行情数据来自腾讯财经公开接口，可能有延迟或中断，仅供参考，不构成投资建议。

## 致谢

灵感来自 [hustcer/star](https://github.com/hustcer/star)。

## 许可证

[Apache-2.0](LICENSE)
