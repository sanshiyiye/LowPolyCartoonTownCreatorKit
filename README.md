# Cartoon Town Unity 项目

## 项目概述

- 基于 Unity 2021.3.22f1 LTS 的示例项目，核心内容为 Cartoon Town Low Poly Assets 城市场景包。
- 资源库包含成套建筑、道路、植被、角色及 TextMeshPro 字体示例，可直接用于城市或卡通风格原型。
- 代码量极少（一个 `Resolution` 脚本与 Unity Standard Assets 脚本），更聚焦于美术、Prefab 与场景编排。

## 主要特性

- 预置 18+ 个示例场景（`Demo_Town`, `Demo_Beach`, `Demo_Hotel-Lighthouse`, `Demo_TrainStation` 等）用于快速浏览各类街区。
- 完整保留 `Prefabs`, `Models`, `Textures`, `Animations`，便于直接拖拽构建自定义城市。
- 集成 TextMeshPro、Unity Timeline、UGUI 及所有核心模块，默认即可导出多平台版本。

## 仓库结构

| 路径 | 说明 |
| --- | --- |
| `Assets/CartoonTown-LowPolyAssets/` | 主要资源（场景、模型、材质、Prefab、Standard Assets 及少量脚本）。 |
| `Assets/CartoonTown-LowPolyAssets/DemoScenes/` | Demo 场景，`Demo_Town` 为综合示例，其余按主题拆分。 |
| `Packages/manifest.json` | Unity 包依赖（IDE 集成、TextMeshPro、Timeline、UGUI 及全部模块）。 |
| `ProjectSettings/` | Unity 项目配置（图形、输入、质量、Package 版本等）。 |
| `Library/`, `Logs/`, `obj/` | Unity 生成文件，建议勿纳入版本控制。 |

## 环境要求

- Unity Hub + Unity Editor 2021.3.22f1（或兼容 LTS 版本）。
- 建议 IDE：Rider、Visual Studio、VS Code（项目已包含 IDE 扩展包）。
- macOS 10.15+（当前开发机为 Darwin 20.4.0），Windows 同样适用。

## 快速开始

1. 克隆仓库并（可选）移除 `Library/`、`Logs/` 等生成目录。
2. 在 Unity Hub 中 **Add > Add project from disk**，选择 `/Users/wangxiaoguang/Desktop/workspace/unity/My project`。
3. 确保 Editor 版本为 2021.3.22f1；首次打开会导入大量资源，等待进度完成。
4. 在 `Project` 面板打开 `Assets/CartoonTown-LowPolyAssets/DemoScenes/Demo_Town.unity`，进入 Play Mode 预览。

常用命令（需根据本机 Unity 安装路径调整）：

```bash
# 通过命令行启动 Unity
/Applications/Unity/Hub/Editor/2021.3.22f1/Unity.app/Contents/MacOS/Unity \
  -projectPath "/Users/wangxiaoguang/Desktop/workspace/unity/My project"
```

## 运行与构建

- 编辑器内：打开任意 Demo 场景，点击 `Play` 按钮即可实时查看。
- 构建发布：`File > Build Settings`，选择目标平台（默认 PC/Mac/Linux），添加需要的 Scene，点击 `Build` 或 `Build And Run`。
- CLI 构建示例（macOS）：

```bash
/Applications/Unity/Hub/Editor/2021.3.22f1/Unity.app/Contents/MacOS/Unity \
  -projectPath "/Users/wangxiaoguang/Desktop/workspace/unity/My project" \
  -quit -batchmode -buildOSXUniversalPlayer Builds/macOS.app
```

## 测试

项目已启用 `com.unity.test-framework`，可在 Unity Test Runner 执行 Edit Mode 或 Play Mode 测试；亦可使用 CLI：

```bash
/Applications/Unity/Hub/Editor/2021.3.22f1/Unity.app/Contents/MacOS/Unity \
  -projectPath "/Users/wangxiaoguang/Desktop/workspace/unity/My project" \
  -runTests -testPlatform editmode -batchmode -nographics -quit
```

当前仓库尚未提供测试用例，可按需创建 `Assets/Tests` 目录及相应 `Assembly Definition`。

## 资源与许可

- `CartoonTown-LowPolyAssets` 来自 Unity Asset Store；使用、再分发需遵循资产包许可。
- `Standard Assets` 仅供示例；若发布到生产项目，建议替换或精简未用脚本。
- TextMeshPro 字体资源沿用默认授权。

## 开发提示

- 统一使用 TextMeshPro UI 组件；避免混用传统 `UI.Text`。
- 需要自定义分辨率或窗口逻辑时，可扩展现有 `Resolution` 脚本（`Assets/CartoonTown-LowPolyAssets/Scripts`）。
- 新增资源请保持与 Unity 约定的文件夹结构（Scenes、Prefabs、Materials 等）以利组织。
- 建议更新 `.gitignore` 避免提交 `Library/`, `Logs/`, `obj/`, `Temp/` 等生成物。

## 故障排查

- **Missing TextMeshPro resources**：打开任意 TMP 组件时按提示导入 TMP Essential Resources。
- **材质变粉色**：确认使用的渲染管线与资源一致（本项目基于内置渲染管线）。
- **导入缓慢或报错**：删除本地 `Library/` 后重新打开项目，Unity 会重新生成缓存。

如需了解更细粒度的资源来源或使用方式，可直接浏览 `Assets/CartoonTown-LowPolyAssets` 内对应子目录。欢迎在 README 中补充团队自定义的美术/脚本规范与工作流。
