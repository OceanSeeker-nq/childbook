# 小学课本学习阅读器系统架构

## 项目定位

本项目是一款专为小学阶段设计的课本学习阅读器。

不支持用户导入外部文档。

所有课本资源由系统内置管理。

目标平台：

- iOS
- Android

技术方案：

- Flutter
- pdfx
- CustomPainter(Canvas)
- Hive

---

# 核心目标

## 学习优先

避免传统 PDF 阅读器的复杂操作。

重点支持：

- 固定页面阅读
- 重点标注
- 学习截图
- 笔记记录

---

# 技术架构

```text
App
│
├── Presentation Layer
│
├── Business Layer
│
├── Rendering Layer
│
├── Data Layer
│
└── Resource Layer
```

---

# 分层说明

## Presentation Layer

负责：

- 页面展示
- 用户交互
- 工具栏
- 动画

模块：

```text
ui/
├── home
├── reader
├── annotation
├── screenshot
└── settings
```

---

## Business Layer

负责：

- 阅读控制
- 翻页控制
- 标注控制
- 截图控制

模块：

```text
controllers/
├── reader_controller
├── annotation_controller
├── screenshot_controller
└── bookmark_controller
```

---

## Rendering Layer

负责：

- PDF渲染
- 标注绘制
- 截图区域绘制

模块：

```text
render/
├── pdf_renderer
├── annotation_layer
└── screenshot_layer
```

---

## Data Layer

负责：

- 本地存储
- 数据缓存

方案：

Hive

数据：

- 阅读进度
- 标注
- 书签
- 学习记录

---

## Resource Layer

负责：

课本资源管理

目录结构：

assets/

```text
assets/
└── books
    ├── grade1
    ├── grade2
    ├── grade3
    ├── grade4
    ├── grade5
    └── grade6
```

---

# 页面锁定机制

## 设计目标

防止学生思考时误翻页。

---

## 状态

```dart
enum PageLockState {
  locked,
  unlocked
}
```

---

## 锁定状态

禁用：

- 左右滑动
- 双击翻页
- 音量键翻页

允许：

- 缩放
- 标注
- 截图
- 查看目录

---

# 标注系统

支持：

- 高亮
- 下划线
- 方框
- 手写
- 文字批注

采用：

Canvas Overlay

结构：

```dart
Annotation
{
  id
  pageIndex
  type
  rect
  color
  content
}
```

---

# 区域截图系统

支持：

- 矩形截图
- 保存图片
- 插入笔记

输出格式：

PNG

---

# 状态管理

推荐：

Riverpod

不使用：

- GetX
- 全局变量

---

# 数据流

```text
User Action

↓

Controller

↓

Repository

↓

Hive

↓

UI Refresh
```