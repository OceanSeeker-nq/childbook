# CLAUDE CODE 指南 - 小学课本学习阅读器

## 1. 技术栈固定

- **语言**: Dart >= 3.5  
- **框架**: Flutter >= 3.24  
- **状态管理**: Riverpod  
- **PDF渲染**: pdfx  
- **绘制标注**: Canvas / CustomPainter  
- **本地存储**: Hive  
- **目标平台**: Android + iOS  
- **禁止插件**: GetX, Provider, Redux  

---

## 2. 项目架构

### Feature First 架构

```
lib/
├── features/
│   ├── reader/
│   │   ├── pages/
│   │   ├── widgets/
│   │   ├── controllers/
│   │   ├── models/
│   │   └── repositories/
│   └── annotation/
│       └── ...
├── core/
├── shared/
└── main.dart
```

### 分层原则

| 层 | 责任 |
|----|------|
| UI / Widget | 展示页面，不处理业务逻辑 |
| Controller | 管理状态和业务逻辑，不写 UI |
| Repository | 数据访问，操作 Hive，不直接接 UI |
| Rendering | PDF 渲染、Canvas 标注、截图 |
| Models | 数据模型，轻量，序列化存储 |

---

## 3. 命名规范

| 类型 | 命名方式 |
|------|-----------|
| 类 | PascalCase，例如 `ReaderController` |
| 方法/函数 | camelCase，例如 `saveAnnotation()` |
| 变量 | camelCase，例如 `currentPageIndex` |
| 文件 | snake_case，例如 `reader_controller.dart` |
| 常量 | UPPER_SNAKE_CASE，例如 `DEFAULT_HIGHLIGHT_COLOR` |

---

## 4. Widget 规范

- 每个 Widget 单一职责  
- 页面 Widget ≤ 300 行  
- 组件 Widget ≤ 150 行  
- 不允许直接操作 Hive 或 Controller  
- UI Widget 只通过 Controller / Riverpod 读取状态  

---

## 5. Controller 规范

- 只管理状态和业务逻辑  
- 不允许写 UI 相关代码  
- 方法 ≤ 50 行  
- 必须有文档注释  

示例：

```dart
/// 阅读器控制器
///
/// 负责翻页、缩放、锁页等功能
class ReaderController {}
```

---

## 6. Repository 规范

- 所有数据访问通过 Repository  
- 不允许直接在 UI / Controller 写 Hive / 本地存储逻辑  
- Repository 方法必须返回数据对象，不处理 UI  

---

## 7. PDF / Canvas 规范

- PDF 渲染使用 `pdfx`  
- Canvas 标注层单独绘制  
- 支持：
  - 高亮
  - 下划线
  - 文字批注
  - 手写批注
- 所有标注数据必须存储 Hive

---

## 8. 翻页与锁页

- 支持单页 / 双页模式  
- 支持页面锁定，锁定状态禁止滑动  
- 手势控制必须可配置  
- 翻页动画时间 200~300ms，禁止复杂3D翻页  

---

## 9. 区域截屏

- 使用 Canvas + 截屏 API  
- 输出 PNG  
- 用户可拖动选择区域  
- 截屏与标注层分离  

---

## 10. 跨平台要求

- 所有功能必须在 Android + iOS 上可运行  
- UI 必须适配手机和平板  
- 禁止使用原生平台私有 API  

---

## 11. 提交与分支规范

- 主分支: `main`  
- 开发分支: `develop`  
- 功能分支: `feature/xxx`  
- 提交类型:
  - `feat:` 新功能  
  - `fix:` Bug修复  
  - `refactor:` 重构  
  - `docs:` 文档  
  - `test:` 测试  

---

## 12. 注释规范

- 所有类必须有类注释  
- 所有方法必须有功能说明 + 参数说明 + 返回值说明  
- 不允许无意义注释  

---

## 13. 性能与体验约束

- 启动 < 2 秒  
- 翻页响应 < 100ms  
- 标注响应 < 50ms  
- 截图生成 < 500ms  
- UI 操作简洁、直观，符合小学学生习惯  
- 禁止复杂交互和多余动画  

---

## 14. AI生成约束

- 遵守 Feature First 架构  
- 不生成多余页面或插件  
- 遵守 Flutter + pdfx + Canvas 技术栈  
- 所有 Widget / Controller / Repository 规范必须遵守  
- 强制页面锁定、标注和区域截屏功能  