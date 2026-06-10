# 工程开发规范

## Flutter版本

```yaml
Flutter >= 3.24
Dart >= 3.5
```

---

# 项目目录规范

```text
lib/

├── app
├── core
├── features
├── shared
└── main.dart
```

---

# Feature结构

```text
features/

reader/

├── pages
├── widgets
├── controllers
├── models
├── repositories
└── services
```

---

# 命名规范

## 类

PascalCase

正确：

```dart
ReaderController
AnnotationRepository
```

错误：

```dart
readerController
reader_controller
```

---

## 方法

camelCase

正确：

```dart
loadBook()
saveAnnotation()
captureRegion()
```

---

## 文件

snake_case

正确：

```text
reader_controller.dart
annotation_service.dart
```

---

# Widget规范

每个Widget职责单一。

禁止：

超过300行。

建议：

```text
页面
≤ 300行

组件
≤ 150行
```

---

# Controller规范

只负责：

- 状态
- 业务逻辑

禁止：

- UI代码
- 网络请求

---

# Repository规范

统一数据入口。

禁止：

UI直接访问Hive。

正确：

```text
UI

↓

Controller

↓

Repository

↓

Hive
```

---

# 注释规范

每个公共类必须有文档注释。

示例：

```dart
/// 阅读器控制器
///
/// 负责翻页、缩放、锁页等功能
class ReaderController {}
```

---

# Git规范

主分支：

```text
main
```

开发分支：

```text
develop
```

功能分支：

```text
feature/reader
feature/annotation
feature/screenshot
```

提交规范：

```text
feat:
fix:
refactor:
docs:
test:
```