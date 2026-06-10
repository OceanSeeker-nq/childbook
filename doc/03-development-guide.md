# 开发指南

# MVP版本

## V1.0

目标：

完成基础阅读能力

功能：

- PDF阅读
- 翻页
- 页面锁定
- 高亮
- 区域截图
- 书签

---

# 页面结构

## 首页

```text
课本列表
最近阅读
继续学习
```

---

## 阅读页

```text
┌────────────────┐
│ 顶部工具栏      │
├────────────────┤
│                │
│    PDF页面     │
│                │
├────────────────┤
│ 底部工具栏      │
└────────────────┘
```

---

# 阅读器开发

## pdfx

核心组件：

```dart
PdfViewPinch
```

---

# 锁页开发

状态：

```dart
bool pageLocked;
```

控制：

```dart
if(pageLocked){
  return;
}
```

---

# 标注开发

采用：

```dart
Stack(
 children:[
   PdfView(),
   AnnotationLayer(),
 ]
)
```

---

# 截图开发

流程：

```text
长按

↓

框选区域

↓

确认

↓

生成PNG

↓

保存
```

---

# Hive数据结构

## Book

```dart
Book
{
 id
 title
 cover
 path
}
```

---

## Bookmark

```dart
Bookmark
{
 page
 createTime
}
```

---

## Annotation

```dart
Annotation
{
 page
 type
 rect
 content
}
```

---

# 性能要求

启动：

< 2秒

翻页：

< 100ms

标注响应：

< 50ms

截图生成：

< 500ms