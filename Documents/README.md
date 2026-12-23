# 化学制剂机：压片扩展 / Chem Finisher Tablets

- 作者：Astriclypeus, DeepSeek v4.1 Flash
- 版本：1.1.3
- 游戏：Probably Stolen / 深空当铺 **0.46D**
- 模组 ID：`chem_tablet_expansion`
- 仓库：<https://github.com/a-65536/Mod-ProbablyStolen-ChemTabletExpansion>

为化学制剂机追加两种片剂配方，并把配方列表重绘为可配置的网格。

## 配方

| 配方 | 原料 | 产物 |
| --- | --- | --- |
| 水培营养片 | 15 mL 符合定义的“干燥原料” | 1 枚营养片 |
| 净水片 | 15 mL 符合定义的“干燥原料” | 1 枚净水片 |

产物成分与原料一致；除原版机器按等级带入的物理杂质外，本模组不做成分转换。原料来源与配方收益由玩家或外部模组负责。

> 当前版本**不包含满瓶/瓶装模式**。旧版本残留的满瓶选中状态会在读档后清理。

## 界面

默认将配方列表重绘为网格：

- 默认每行 **6** 个，可在模组设置中改为 **4-8** 个。
- 格子底色：**RGB(209, 200, 165)**。
- 物品名颜色：**RGB(65, 69, 84)**。
- 每格显示：
  1. 居中的物品图标，约占格宽 **52%**；非正方形图标按比例缩放并纵向居中；
  2. 物品名；
  3. 核心材料与体积，例如 `咖啡因 5.00mL`；
  4. 干燥要求，例如 `不能含有液体原料`。
- 选中项使用上一版的**细矩形描边**，不再使用八边形标记。
- 点击格子选择配方；机器原有的产出按钮继续工作。

## 配置

在游戏的模组设置中打开本模组：

| 配置键 | 默认 | 说明 |
| --- | --- | --- |
| `redraw_ui` | 开 | 关闭后恢复原版竖直配方列表 |
| `columns_per_row` | 6 | 输入框，有效值 4-8；超出范围按 4 或 8 处理 |

配置修改后，下次打开配方窗口生效，不需要重启。

## “干燥原料”是什么

它不是固定物品，而是化学制剂机输入槽中的一种**液体容器状态**：

1. 必须是液体容器（带 `LIQUID_CONTAINER_TAG`），不能直接放入固体片剂；
2. 容器内液体总量至少 **15 mL（15,000 µL）**；
3. 容器内可蒸发液体总量不超过 **0.1 mL（100 µL）**。

0.46D 中 `isEvaporative == true` 的液体为：

- `water`
- `alcohol`
- `lipobond_agent`

判定以 `Liquid.isEvaporative` 为准；外部模组新增的可蒸发液体同样计入 0.1 mL 上限。`WaterHelper.IsWet` 使用 `> 100` 判断，所以恰好 100 µL 仍算干燥。

## 安装

### Steam Workshop

如果从 Steam Workshop 订阅，游戏会自动下载并安装，不需要手动解压。首次启用时按游戏提示确认本地模组，然后重启游戏。

### Release 包

1. 关闭游戏。
2. 下载 Release 中的 `chem-tablet-expansion-v1.1.3.zip`。
3. 解压后应得到 `chem-tablet-expansion` 文件夹，至少包含：
   ```text
   chem-tablet-expansion\
   ├─ manifest.xml
   └─ ChemTabletExpansion.dll
   ```
   如果包内附带 `README.md`、`LICENSE` 或 `Documents/`，可以一并保留；游戏只读取 manifest 和 DLL。
4. 把整个 `chem-tablet-expansion` 文件夹放入：
   `...\steamapps\common\Probably Stolen\Mods\chem-tablet-expansion\`
5. 最终路径必须是：
   `Mods\chem-tablet-expansion\manifest.xml`

**不要把 `manifest.xml` 直接放在 `Mods` 根目录**；游戏只扫描 `Mods` 下的子文件夹。

### 手动安装

至少需要把以下两个文件放进 `Mods\chem-tablet-expansion\`：

```text
manifest.xml
ChemTabletExpansion.dll
```

`Source/`、`.csproj`、`Documents/` 是开发内容，不需要复制进游戏。

> 如果 `Mods` 下还有旧的 `chem_tablet_expansion`（下划线）文件夹，请先删除，避免同一个模组 ID 被加载两次。

## 卸载

卸载前请先在化学制剂机里改选其他配方，或移除/清空机器。机器会把当前选中的配方 ID 写进存档；直接卸载后，该机器可能找不到选中配方。

## 从源码构建

需要 .NET SDK（6.0 或更高）和游戏本体。工程不附带构建脚本，直接使用 `dotnet build`：

```powershell
dotnet build .\ChemTabletExpansion.csproj -c Release `
  -p:GameDir="D:\Program Files (x86)\Steam\steamapps\common\Probably Stolen"
```

编译产物在 `bin\Release\ChemTabletExpansion.dll`。仓库根目录也保留了一份已编译的 `ChemTabletExpansion.dll`，可直接用于手动安装。

本次构建的发布副本在 `Dist/chem-tablet-expansion/`，只包含 `manifest.xml` 和 `ChemTabletExpansion.dll`。把这个 `chem-tablet-expansion` 文件夹放进 `Mods` 即可。

## 工程结构

```text
Mod-ProbablyStolen-ChemTabletExpansion/
├─ ChemTabletExpansion.csproj
├─ ChemTabletExpansion.dll
├─ manifest.xml
├─ Source/
│  ├─ ChemTabletExpansionMod.cs
│  ├─ ChemFinisherGridPatch.cs
│  └─ ChemFinisherGridUi.cs
├─ Documents/
│  ├─ README.md
│  └─ DEVELOPER.md
└─ Dist/
   └─ chem-tablet-expansion/
      ├─ manifest.xml
      └─ ChemTabletExpansion.dll
```

更详细的实现、API、构建与测试说明见 [`DEVELOPER.md`](DEVELOPER.md)。

## 兼容性

- 仅针对 **0.46D** 制作。
- 配方 ID 写入机器存档；卸载前请改选原版配方。
- 其他修改 `ChemFinisherUIManager.OpenUI` 的模组可能影响布局顺序。
- 旧存档里若残留已删除的满瓶 ID，读档时会自动清理选中标签。

## 许可

MIT。游戏本体的代码、资源与商标归 Questing Goose Studio 所有；本模组不包含游戏本体文件。
