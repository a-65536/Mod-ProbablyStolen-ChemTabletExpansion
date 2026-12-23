# 开发者文档：化学制剂机压片扩展 1.1.3

- 模组 ID：`chem_tablet_expansion`
- 作者：Astriclypeus, DeepSeek v4.1 Flash
- 程序集：`ChemTabletExpansion.dll`
- 版本：`1.1.3`
- 目标游戏：**Probably Stolen / 深空当铺 0.46D**
- Steam AppID：`4348910`
- 运行时：Unity 2021.3.45f2（Mono），游戏自带 Harmony 2.4.2
- 许可证：MIT

---

## 1. 当前范围

### 1.1 功能

1. 向化学制剂机追加两条配方：
   - `nutrient_tablet`：水培营养片
   - `water_tablet`：净水片
2. 把配方配置界面重绘为可配置网格，默认每行 **6** 个。
3. 每个格子显示：居中图标、物品名、核心材料 + 体积、干燥要求。
4. 提供两个配置项：
   - 是否开启 UI 重绘
   - 每行物品数量（输入框，4-8，默认 6）
5. **不包含**满瓶模式、满瓶配方、满瓶按钮或满瓶输出补丁。

### 1.2 约束

- 产物成分与原料一致；除原版机器按等级扣除并加入物理污染物外，不做任何转换。
- 不新增物品定义、掉落、贴图、音效或存档字段。
- 不考虑原料获取来源、配方收益等平衡因素。
- 不向游戏安装目录写入内容。

---

## 2. “干燥原料”的精确定义

它不是固定物品 ID，而是化学制剂机输入槽接受的**液体容器状态**：

1. 物品必须是 `LIQUID_CONTAINER_TAG` 液体容器，且归玩家所有；不能是 `CHEM_ITEM_TAG` 的固体片剂。
2. 所有液体成分总量 ≥ `requiredVolume` = **15,000 µL（15 mL）**。
3. 所有 `Liquid.isEvaporative == true` 的液体总量 **≤ 100 µL（0.1 mL）**。

0.46D 中 `isEvaporative` 只在 `Liquid.SetBoilingPoint` 中置位；调用它的液体只有：

| 液体 ID | 沸点 |
| --- | --- |
| `water` | 100 °C |
| `alcohol` | 78.37 °C |
| `lipobond_agent` | 55 °C |

其余液体（`mineral`、`chlorine`、`acid`、`base`、`caffeine` 等）默认非蒸发。判定以 `Liquid.isEvaporative` 为准；外部模组新增的可蒸发液体同样计入 0.1 mL 上限。

`WaterHelper.IsWet` 使用 `> 100` 判定，因此恰好 100 µL 仍算干燥。

---

## 3. 开发环境

| 项目 | 值 |
| --- | --- |
| OS | Windows 10 x64 |
| .NET SDK | 6.0.420 |
| TargetFramework | `netstandard2.1` |
| Unity | 2021.3.45f2 Mono |
| 游戏 | 0.46D |
| Harmony | 游戏自带 `0Harmony.dll` 2.4.2 |
| 构建结果 | 0 警告、0 错误 |
| 当前 DLL | 18,432 字节，程序集版本 `1.1.3.0` |

没有 Unity Editor、官方 Mod SDK 或自动化游戏内测试；构建使用 `dotnet build`，运行时验证需手动启动游戏。

---

## 4. 加载与配方安装

### 4.1 ModLoader

`ModLoader.LoadModDll` 的流程：

1. `Assembly.LoadFrom` 加载 DLL。
2. 查找实现全局 `IMod` 的类型。
3. `Harmony.PatchAll(assembly)`。
4. 调用 `IMod.Init(ModManifest)`。
5. 调用 `IMod.OnEnable()`。
6. 禁用时调用 `OnDisable()` 并 `UnpatchAll`。

本模组实现：

```csharp
public sealed class ChemTabletExpansionMod : IMod
{
    public void Init(ModManifest manifest);
    public void OnEnable();
    public void OnDisable();
}
```

### 4.2 Hook

`Hook()` 订阅：

```csharp
ModHook.OnGameLoadedInit += Install;
ModHook.OnGameLoadedLate += OnGameLoadedLate;
ModHook.OnNewGameStarted += OnNewGameStarted;
ModHook.OnModConfigApplied += OnConfigApplied;
```

- `OnGameLoadedInit` 在读档前触发，保证机器存档中的 `SELECTED_CHEM_ID_TAG` 能解析到新配方。
- `OnNewGameStarted` 在新游戏开始时补充安装。
- `OnGameLoadedLate` 用于清理旧版本残留的满瓶选中 ID（见 4.5）。
- `OnDisable` 按对象引用移除本模组安装的配方。

### 4.3 配方

`Install()` 向 `ChemFinisherRecipe.chemFinisherRecipes` 追加：

| identifier | displayName key | requiredVolume | activeIngredientId |
| --- | --- | --- | --- |
| `nutrient_tablet` | `item_hydroponic_nutrient_tablet_name` | 15,000 | `mineral` |
| `water_tablet` | `item_water_tablet_name` | 15,000 | `chlorine` |

```csharp
ChemFinisherRecipe recipe = new ChemFinisherRecipe
{
    identifier = id,
    displayName = LocHelper.GetLocalizedItem(nameKey),
    requiredVolume = TabletVolume,
    isRequireDry = true,
    activeIngredientId = activeIngredient
};
```

- 按 ID 去重；若其他模组已有同 ID 配方则跳过。
- 不安装 `full_nutrient_tablet_box` / `full_water_purification_tablet_box`，也不存在满瓶输出路径。
- `activeIngredientId` 只用于核心材料显示和元数据，不参与机器筛选。

### 4.4 当前项目结构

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

仓库根目录的 `ChemTabletExpansion.dll` 是预编译二进制；源码位于 `Source/`；构建输出在 `bin/Release/`；`Dist/chem-tablet-expansion/` 是本次构建的发布副本，只含运行时文件。`Source/`、`.csproj`、`Documents/` 不需要复制进游戏 `Mods` 目录。

Steam Workshop 的 `contentfolder` 必须是**只包含 mod 运行时文件的暂存目录**，其根目录直接放：

```text
manifest.xml
ChemTabletExpansion.dll
```

可以直接使用 `Dist/chem-tablet-expansion/` 作为 contentfolder；不要使用 `Dist/` 本身，否则 item 根目录会多出一层 `chem-tablet-expansion/`，游戏找不到 `manifest.xml`。也不要把包含 `Source/`、`.csproj`、`Documents/` 的仓库根目录直接作为 Workshop contentfolder。

### 4.5 旧版本满瓶清理

旧版本曾使用：

```text
full_nutrient_tablet_box
full_water_purification_tablet_box
```

1.1.3 不再安装这些配方，但旧存档中的机器可能仍把这两个 ID 写入 `SELECTED_CHEM_ID_TAG`。`OnGameLoadedLate` 会遍历当前机器和 `EmporiumEntry.GetAllItems()`，清空匹配旧 ID 的选中标签，避免原版 `GetRecipeById` 返回 null 后回调空引用。

---

## 5. 配置

`ChemTabletExpansionMod.InitConfig()` 通过 `ModConfig.Define` 注册：

| key | 类型 | 默认 | 范围 | 标签 |
| --- | --- | --- | --- | --- |
| `redraw_ui` | bool | `true` | — | 重绘配方界面 / Redraw recipe UI |
| `columns_per_row` | int | `6` | 输入框，有效 4-8 | 每行物品数量 / Items per row |

关键点：

- `columns_per_row` **不设置 min/max**，使 `ConfigEntry.HasRange == false`。
- `ModConfigWindow` 对无范围的 int 渲染 `AddInput`，而不是 `AddSlider`。
- `ColumnsPerRow` 读取时 `Math.Max(4, Math.Min(8, value))`。
- `OnConfigApplied` 再次夹取越界值并保存。
- 配置修改后下一次打开配方窗口生效，不需要重启。

---

## 6. 化学制剂机内部

### 6.1 配方窗口 prefab

```text
_ChemFinisherConfigPanel  720 x 759.775
└─ Scroll                666.6 x 675.68
   └─ LayoutGroup        宽 stretch，高 675.68
      └─ ChemFinisherElement prefab  600 x 100
         ├─ Text (TMP)   物品名
         ├─ Text (TMP)   体积
         ├─ Text (TMP)   干燥提示
         └─ Select       Button
```

`ChemFinisherUIManager.OpenUI` 每次打开都会销毁 `LayoutGroup` 子对象，再按 `chemFinisherRecipes` 实例化 `ChemFinishElementPrefab`。

### 6.2 产出流程

```csharp
GameItem product = DirectoryMaster.Item(recipeId);
ChemicalHelper.RemoveAllLiquid(product);
ChemicalHelper.TransferLiquidToChem(inputContainer, product, recipe.requiredVolume);
MachineChemFinisher.IntroduceImpurity(product, MachineChemFinisher.GetLoss(machine));
GraphUtils.TryAcceptAll(outputGrid, product);
```

- 产物成分 = 输入成分。
- 机器等级损耗：0 级 12%、1 级 6%、2 级 3%、3 级 1%、4 级 0%。
- `isRequireDry` 为 true 时，`CanOutput` 会调用 `WaterHelper.IsWet`。
- 输入槽过滤器只接受玩家拥有的液体容器。

---

## 7. 网格 UI

### 7.1 入口

`ChemFinisherGridPatch` 是 `ChemFinisherUIManager.OpenUI` 的 Harmony postfix：

```csharp
[HarmonyPatch(typeof(ChemFinisherUIManager), nameof(ChemFinisherUIManager.OpenUI))]
internal static class ChemFinisherGridPatch
{
    [HarmonyPostfix]
    private static void Postfix(ChemFinisherUIManager __instance)
    {
        ChemFinisherGridUi.OnOpened(__instance);
    }
}
```

`ChemFinisherGridUi.OnOpened`：

- `RedrawUi == false`：调用 `RestoreVanillaLayout`，恢复原版竖直列表后返回。
- `RedrawUi == true`：`BuildGrid` 清掉原版元素并构建网格。
- `BuildGrid` 外层有 try/catch；失败时记录 `[ChemTabletExpansion] Grid UI failed` 并尝试恢复原版布局。

### 7.2 为什么手动布局

`UnityEngine.UI.LayoutGroup` 带 `[DisallowMultipleComponent]`，而原版 `LayoutGroup` 上已有 `VerticalLayoutGroup`。不能在同一个 GameObject 上再添加 `GridLayoutGroup`；0.46D 下 `AddComponent<GridLayoutGroup>()` 会返回 null，随后访问会 NRE。

因此本模组：

1. 记录 content 的原始 `sizeDelta` 和 `ContentSizeFitter.enabled`。
2. 禁用 `ContentSizeFitter` 和所有 `LayoutGroup` 组件。
3. 销毁原版子元素。
4. 手动计算 `cellWidth` / `cellHeight` 并逐个创建格子。

### 7.3 BuildGrid

当前常量：

```csharp
Padding = 12f;
Spacing = 12f;
FallbackWidth = 666.6f;
```

步骤：

1. 取 `host = ui.LayoutGroup`。
2. 记录原始 content 尺寸和 fitter 状态（按 host 缓存）。
3. 禁用 fitter 与布局组件。
4. `Canvas.ForceUpdateCanvases()` 后销毁旧子对象。
5. 读取 `ColumnsPerRow`，夹到 4-8。
6. 计算：

```text
cellWidth  = (availableWidth - 24 - 12*(cols-1)) / cols
cellWidth  = max(cellWidth, 48)
cellHeight = clamp(cellWidth * 1.55, 132, 172)
```

7. 每个格子：

```text
anchorMin = anchorMax = (0,1)
pivot = (0,1)
sizeDelta = (cellWidth, cellHeight)
anchoredPosition = (12 + col*(cellWidth+12),
                    -(12 + row*(cellHeight+12)))
```

8. content 高度：

```text
24 + rows*cellHeight + (rows-1)*12
```

9. `Canvas.ForceUpdateCanvases()`；`ScrollRect.verticalNormalizedPosition = 1`。
10. `ApplySelection(GetSelectedRecipe(ui))` 恢复当前选中标记。

### 7.4 单个格子

```text
ChemTabletCell (RectTransform + Image + Button + ChemFinishElement + Outline)
├─ ItemIcon    Image，居中，约格宽 52%
├─ Name        TMP，RGB(65,69,84)
├─ Material    TMP，核心材料 + 体积（mL）
└─ Requirement TMP，干燥要求
```

- **背景**：`Image.sprite = null`，纯色 `RGB(209,200,165)`；`Button.transition = None`，避免 hover 或旧贴图改变目标颜色。
- **图标**：
  - `iconBox = clamp(cellWidth*0.52, 28, 92)`。
  - 用 `sprite.rect` 计算宽高比，得到实际 `iconWidth/iconHeight`。
  - `contentHeight = iconBox + 4 + 18 + 16 + 16`。
  - `top = max(3, (cellHeight-contentHeight)/2)`。
  - 图标在 `iconBox` 内水平、纵向居中；非正方形图标不会顶到上方。
- **文字**：
  - 名称 `fontSize = clamp(cellWidth*0.155, 11, 15)`
  - 材料 `fontSize = clamp(cellWidth*0.135, 10, 13)`
  - 要求 `fontSize = clamp(cellWidth*0.125, 9, 12)`
  - TMP auto-size 最小 7，关闭换行，使用 Ellipsis。
- **颜色**：
  - 材料/要求优先取 prefab 的 `volumeTMP.color` / `dryTMP.color`。
  - 原色太亮或透明时回退到深色 fallback。
- **体积单位**：固定 `"mL"`，不随语言切换为“毫升”。
- **选中标记**：给格子根对象添加默认禁用的 `Outline`，选中时启用，橙色 `0.98,0.55,0.06`，`effectDistance = (2,-2)`；这是细矩形描边，不是八边形。
- **点击**：根 `Button.onClick` 调用 `element.OnButtonClick()`，再 `ApplySelection(recipe.identifier)`，沿用原版选择逻辑和音效。

### 7.5 图标来源

`GetItemIcon(identifier)`：

1. 先查 `ItemIconCache`。
2. miss 时 `DirectoryMaster.Create<GameItem>(identifier)`。
3. 读取 `spriteAtlasPath` / `spritePath`，调用 `RenderHandler.TryLoadFromAtlas`。
4. 最后 `item.Destroy()` 清理临时物品。
5. 失败时使用 `RenderHandler.unknownSprite`，并写入缓存。

### 7.6 字体

`GetLocaleFont()` 优先使用：

```csharp
FontLoader.Instance.GetFontByRole(
    FontLoader.FontRole.Noto_Sans,
    LocalizationSettings.SelectedLocale);
```

失败时使用 prefab 的 `displayTMP.font`，再退回 `TMP_Settings.defaultFontAsset`。

### 7.7 恢复原版布局

`RestoreVanillaLayout(host)`：

1. 重新启用所有 `LayoutGroup`。
2. 恢复记录的 `ContentSizeFitter.enabled`。
3. 恢复记录的 content `sizeDelta`。
4. `LayoutRebuilder.ForceRebuildLayoutImmediate`。
5. 清除按 host 缓存的尺寸/fitter 记录。

关闭“重绘配方界面”后无需重启即可恢复原版列表。

---

## 8. 文件与引用

```text
Source/
├─ ChemTabletExpansionMod.cs     # IMod、两条配方、两个配置、旧满瓶选中清理
├─ ChemFinisherGridPatch.cs      # OpenUI postfix
└─ ChemFinisherGridUi.cs         # 网格、格子、图标、字体、矩形选中标记
```

`ChemTabletExpansion.csproj` 引用游戏 Managed 目录中的：

- `0Harmony.dll`
- `Assembly-CSharp.dll`
- `UnityEngine.CoreModule.dll`
- `UnityEngine.UIModule.dll`
- `UnityEngine.UI.dll`
- `UnityEngine.TextRenderingModule.dll`
- `Unity.TextMeshPro.dll`
- `Unity.Localization.dll`
- `UnityEngine.LocalizationModule.dll`

全部 `Private=false`，不复制游戏 DLL。

当前程序集：

- 类型：`ChemTabletExpansionMod`、`ChemFinisherGridPatch`、`ChemFinisherGridUi`
- Harmony patch：仅 `ChemFinisherUIManager.OpenUI` 一个
- 没有 `GridLayoutGroup`
- 没有 `DirectoryMaster.Item` 补丁
- 没有满瓶输出补丁

---

## 9. 构建

```powershell
dotnet build .\ChemTabletExpansion.csproj -c Release `
  -p:GameDir="D:\Program Files (x86)\Steam\steamapps\common\Probably Stolen"
```

- 产物：`bin\Release\ChemTabletExpansion.dll`
- 程序集版本：`1.1.3.0`
- 仓库根目录的 `ChemTabletExpansion.dll` 是已编译副本，可用于手动安装。
- `Dist/chem-tablet-expansion/` 是本次构建的发布副本，只包含 `manifest.xml` 和 `ChemTabletExpansion.dll`。
- 工程不包含构建/部署脚本。

---

## 10. 测试计划

### 10.1 静态检查（已做）

- `dotnet build -c Release`：0 警告、0 错误。
- 程序集版本：`1.1.3.0`；DLL 18,432 字节。
- 引用仅游戏自带程序集；全部 `Private=false`。
- 没有 `System.IO`、`System.Reflection`、`Process`、`DllImport`、网络/线程 API。
- 没有 `GridLayoutGroup`，没有满瓶相关类型/patch。

### 10.2 游戏内人工测试（待执行）

| # | 场景 | 预期 |
| --- | --- | --- |
| 1 | 打开化学制剂机配置窗口 | 默认 6 列网格；底色 RGB(209,200,165)、物品名 RGB(65,69,84) |
| 2 | 查看格内图标 | 约占格宽 52%；非正方形图标水平/纵向居中；没有顶到上方 |
| 3 | 查看文字 | 名称/材料加大；体积显示 `mL`，不是“毫升” |
| 4 | 点击格子 | 目标标签切换；选中格出现细矩形橙色描边；换选后旧标记消失 |
| 5 | 模组设置 | 只有两个配置；每行数量是输入框；输入 4/8 后重开窗口生效 |
| 6 | 关闭重绘 | 重开窗口恢复原版竖直列表；不再有满瓶按钮或满瓶行 |
| 7 | 输入 15 mL 干燥原料，压一片 | 产物成分与输入一致（扣杂质前） |
| 8 | 输入不足 15 mL / 潮湿原料 | 原版状态提示不足或潮湿，不产出 |
| 9 | 存档、读档 | 两条配方仍在；旧满瓶选中被清理；机器选中项仍能解析 |
| 10 | 卸载 | 先改选原版配方，再禁用；无错误 |

本次交付未启动游戏实机验证，以上为验收步骤。

---

## 11. 兼容性与风险

| 风险 | 影响 | 缓解 |
| --- | --- | --- |
| 游戏更新改动 `ChemFinisherUIManager` / prefab | UI 补丁失效或布局异常 | manifest 限定 0.46D；更新后重新核对 |
| 其他模组也补丁 `OpenUI` | 执行顺序影响布局 | 本模组 postfix 在最后重建内容 |
| `LayoutGroup` 原始布局不是标准 LayoutGroup | 恢复原版可能不完整 | 0.46D prefab 已知为竖直布局；关闭配置后重开验证 |
| 临时创建 `GameItem` 取图标 | 额外 UI 节点/性能开销 | 读取后 `Destroy`，按 ID 缓存 Sprite |
| 字体/中文 | 字体缺失时文字不显示 | 优先使用当前语言字体；TMP 默认回退 |
| 旧存档含已删除满瓶 ID | 原版回调可能 NRE | `OnGameLoadedLate` 清理两个 legacy tag |
| 卸载时机器选中本模组配方 | 机器回调可能 NRE | 卸载前改选原版配方 |

许可边界：本模组为独立实现，MIT。创意工坊无 LICENSE 的模组未反编译、未复制实现；配方模型与 UI 结构来自对原版 `Assembly-CSharp.dll` 和游戏资源的阅读。

---

## 12. 关键 API 速查

```csharp
public interface IMod { void Init(ModManifest m); void OnEnable(); void OnDisable(); }

public class ChemFinisherRecipe
{
    public string identifier;
    public string displayName;
    public int requiredVolume;
    public bool isRequireDry;
    public string activeIngredientId;
    public static List<ChemFinisherRecipe> chemFinisherRecipes;
    public bool CanOutput(GameItem container);
    public static ChemFinisherRecipe GetRecipeById(string id);
}

public static class ModHook
{
    public static event Action OnGameLoadedInit;
    public static event Action OnGameLoadedLate;
    public static event Action<string> OnNewGameStarted;
    public static event Action<string> OnModConfigApplied;
}

public static class ModConfig
{
    ConfigEntry<bool> Define(string key, bool defaultValue, string section, Func<string> label, Func<string> tooltip = null, bool requiresRestart = false);
    ConfigEntry<int> Define(string key, int defaultValue, string section, Func<string> label, int? min = null, int? max = null, Func<string> tooltip = null, bool requiresRestart = false);
}

public static class MachineHelper
{
    public static GraphNodeStorage GetBodyStorage(GameItem machine, int index);
}

public static class WaterHelper
{
    public static int GetTotalVolume(GameItem item);
    public static bool IsWet(GameItem container);
}

public static class ChemicalHelper
{
    public static void RemoveAllLiquid(GameItem item);
    public static void TransferLiquidToChem(GameItem container, GameItem chemical, int volumeInPart);
}

public static class MachineChemFinisher
{
    public static void IntroduceImpurity(GameItem chem, int percentAmount);
    public static int GetLoss(GameItem item);
}
```

---

## 13. 参考资料

- 游戏：`D:\Program Files (x86)\Steam\steamapps\common\Probably Stolen`
- 反编译：`Assembly-CSharp.dll` 中的 `ChemFinisherUIManager`、`ChemFinishElement`、`ChemFinisherRecipe`、`MachineChemFinisher`、`MachineHelper`、`WaterHelper`、`ChemicalHelper`、`GraphUtils`、`DirectoryMaster`、`ModConfig`、`ModConfigWindow`。
- 资源结构：`level1` 中的 `_ChemFinisherConfigPanel`、`Scroll`、`LayoutGroup`、`ChemFinisherElement`。
- Steam Workshop：<https://steamcommunity.com/app/4348910/workshop/>
