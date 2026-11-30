---
sidebar_position: 1
---

# 扩展介绍

通过自定义扩展来扩展可视化的功能，以更好地支持您团队的独特工作流程。您可以构建定制面板、将自定义消息转换为可视化支持的架构、为主题名称创建别名，或注册团队共享的用户脚本工具模块。

一旦您开发并安装了扩展，您可以在可视化界面的**右侧边栏【插件】面板**中查看和管理所有已安装的扩展。

## 自定义面板

虽然可视化提供了一套内置面板用于机器人数据可视化和调试，但许多用户有我们开箱即用的产品无法满足的特定领域需求。

自定义面板扩展允许您构建完整的面板。自定义面板可以订阅各种主题上的消息，发布和接收消息，并以最适合您工作流程的形式显示消息信息。

当您的可视化或交互需求是定制的，且不容易通过内置面板解决时，自定义面板是理想的选择。

### 链接和资源

- [指南：创建自定义面板](./4-guides/1-create-custom-panel.md)
- [构建自定义面板扩展（React）](./3-best-practices/2-custom-panel.md)

## 消息转换器 {#message-converters}

消息转换器扩展允许您将消息从一种架构转换为另一种架构。通过将消息转换为符合可视化支持的架构，您可以使用可视化的内置可视化功能检查它们。例如，您可以使用消息转换器将自定义 GPS 消息转换为 foxglove.LocationFix 消息，以便在地图面板中可视化。

> 注意：消息转换器仅在面板订阅主题时按需运行。

### 链接和资源

- [指南：创建消息转换器](./4-guides/2-create-message-converter.md)
- [编写消息转换器扩展（3D 面板）](./3-best-practices/1-using-message-converters-to-display-3d-markers-in-3d-panel.md)

## 主题别名

主题别名扩展允许您将数据源中的主题别名到新主题。可视化面板可以同时订阅别名主题和原始数据源的主题。

## 用户脚本共享工具 {#user-script-utilities}

扩展可以通过 [`ExtensionContext.registerUserScriptUtility()`](/docs/viz/extensions/api/entry-point/extension-context#registeruserscriptutility) 向右侧边栏的[用户脚本](../4-panel/10-user-scripts.md#extension-shared-utilities)注册团队共享的 TypeScript 工具模块，让所有布局中的用户脚本直接通过相对路径导入复用。

## 编写扩展

您可以使用 JavaScript 或 TypeScript 编写扩展，并将其打包成 `.coe` 文件。您可以私下将这些文件分发给您的组织，或通过我们的注册表公开分发(开发中) - 通过注册表安装扩展仅支持桌面应用。单个扩展可以包含多个面板或转换器。

刻行时空在 [create-coscene-extension](https://github.com/coscene-io/create-coscene-extension) 包中提供了一套入门模板和命令，以简化扩展的编写。

要求：

- Node.js 24（与脚手架 CI 使用的版本一致）

要设置您的扩展项目，请导航到您希望源代码所在的目录，并在终端窗口中运行以下命令：

```
npm init coscene-extension@1.1.0 my-extension-name
cd my-extension-name
```

此命令使用脚手架 1.1.0 创建 React 19.3.1 面板，并安装依赖。扩展入口点是 `src/index.ts`。React 与 ReactDOM 随扩展一起打包。已有扩展是否需要迁移，请参阅 [React 19 兼容与迁移](./3-react-19-migration.md)。

入口模块遵循 `ExtensionModule` 接口，必须导出一个接受单个 `ExtensionContext` 参数的 `activate` 函数。

## API 参考

- [ExtensionContext](/docs/viz/extensions/api/entry-point/extension-context)
- [`@coscene/extension` SDK](https://www.npmjs.com/package/@coscene/extension)
