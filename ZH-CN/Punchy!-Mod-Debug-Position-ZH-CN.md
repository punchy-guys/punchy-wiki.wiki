<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Resource-Pack-Compatibility-Guide-ZH-CN">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Specific-Animation-&-More-Tuning-System-ZH-CN">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Punchy 调试位置和调整指南

本页面展示了如何启用调试位置以及如何在游戏中调整物品和手臂。

## 1. 开启调试位置
在聊天中运行此命令：
```
/punchy debugposition
```
如果调试位置关闭，调整按键将不起作用。

## 2. 您可以编辑什么
您可以编辑三个上下文：
* 物品变换 (Item transforms)
* 手臂变换 (Arm transforms)
* 手臂网格变换 (Arm mesh transforms)

您也可以选择特异性：
* 按 ToolKind 分组
* 特定物品 ID
* 全局值

屏幕上的文本显示当前的目标、手、模式和轴。

## 3. 默认按键绑定
您可以在“控制”下的 Punchy Tuning 中更改这些设置。

导航
* 切换上下文：`INSERT`
* 切换特异性：`PAGE UP`
* 循环种类或类型：`HOME`
* 切换手：`PAGE DOWN`

调整模式
* 循环模式：`DELETE`
* 循环轴：`END`
* 直接设置轴：`NUMPAD 4`, `NUMPAD 5`, `NUMPAD 6`

应用更改
* 增加值：`UP ARROW` (上箭头)
* 减少值：`DOWN ARROW` (下箭头)
* 按住 `Sprint` (疾跑) 进行 5倍步进
* 按住 `Shift` (潜行) 进行 0.2倍步进

保存和重置
* 保存调整：`F6`
* 重置当前目标：`R`
* 镜像当前目标：`F8`

## 4. 上下文如何工作
* ITEM 移动物品。
* ARM 移动手臂，物品跟随。
* ARM MESH 仅移动 Punchy 手臂网格，不移动物品。

## 5. 特异性如何工作
* GROUP 应用于整个 ToolKind 或自定义组。
* SPECIFIC 仅应用于您持有的物品。
* GLOBAL 应用于所有内容。

在 ARM SPECIFIC 模式下，按 `HOME` 会更改持有物品的 `armKind`。

## 6. 保存和导出
按 `F6` 保存到：
`config/punchy/punchy_tuning.json`

Punchy 还会创建：
`config/punchy/creator_tuning_helper.json`

该辅助文件仅包含 `item` 和 `itemSpecific` 的更改。您可以将其粘贴到资源包兼容性文件中。

如果您编辑了手臂网格，请从 `punchy_tuning.json` 复制这些部分。

## 7. 提示
* 编辑 JSON 后使用 `F3 + T` 重新加载资源包。
* 轴心 (Pivot) 模式仅影响物品变换。
* 屏幕上的文本是确认您正在编辑内容的最佳方式。
