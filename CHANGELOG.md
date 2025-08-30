# 更新日志

本文档记录了 fastapi-stoplight 项目的所有重要变更。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，
并且本项目遵循 [语义化版本](https://semver.org/lang/zh-CN/) 规范。

## [未发布]

### 计划中
- 添加更多主题选项
- 支持自定义CSS样式
- 添加插件系统
- 国际化支持

## [0.1.0] - 2025-08-31

### 新增
- 初始版本发布
- 基本的 Stoplight Elements 集成功能
- 支持 FastAPI OpenAPI 规范自动生成
- 提供美观的 API 文档界面
- 支持交互式 API 测试（Try It 功能）
- 支持明暗主题切换
- 响应式设计，适配各种屏幕尺寸
- 高度可配置的文档展示选项
- 支持多种布局模式（侧边栏、响应式、堆叠式）
- 支持多种路由模式
- 支持自定义 Logo、标题等个性化设置
- 提供隐藏特定功能的选项（Try It、导出按钮等）
- 支持 CORS 代理配置
- 完整的文档和示例代码

### 功能特性
- `get_stoplight_elements_html()` 核心函数
- `TryItCredentialsPolicy` 枚举类型
- `DocumentationLayout` 枚举类型  
- `NavigationRouter` 枚举类型
- 完整的类型注解支持
- 详细的参数文档说明

### 文档
- 完整的 README.md 使用说明
- API 参数详细说明
- 快速开始指南
- 配置选项说明
- 界面预览截图

### 示例
- demo.py 完整示例代码
- 用户管理 API 示例
- 集成 FastAPI 示例