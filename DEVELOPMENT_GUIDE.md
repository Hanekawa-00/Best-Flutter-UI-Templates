# 开发指南 - 基于模板开发记账应用

## 📌 目标
基于 Best Flutter UI Templates 开发一个功能完整的记账应用

---

## 🎯 记账应用功能规划

### 核心功能
1. **收支记录**
   - 添加收入/支出
   - 分类管理（餐饮、交通、购物等）
   - 金额输入
   - 备注说明
   - 日期选择

2. **数据统计**
   - 月度/年度统计
   - 分类占比图表
   - 收支趋势图
   - 预算管理

3. **账单列表**
   - 按日期分组
   - 搜索和筛选
   - 编辑和删除
   - 滑动操作

4. **数据可视化**
   - 饼图（分类占比）
   - 折线图（趋势）
   - 柱状图（对比）

---

## 🏗️ 架构设计

### 推荐架构
```
lib/
├── main.dart                      # 应用入口
├── app/
│   ├── theme/                     # 主题配置
│   │   └── app_theme.dart
│   ├── routes/                    # 路由配置
│   │   └── app_routes.dart
│   └── constants/                 # 常量定义
│       └── app_constants.dart
│
├── features/                      # 功能模块
│   ├── home/                      # 首页
│   │   ├── screens/
│   │   ├── widgets/
│   │   └── home_controller.dart
│   │
│   ├── transaction/               # 交易记录
│   │   ├── screens/
│   │   │   ├── add_transaction_screen.dart
│   │   │   └── transaction_list_screen.dart
│   │   ├── widgets/
│   │   │   ├── transaction_card.dart
│   │   │   └── category_selector.dart
│   │   └── transaction_controller.dart
│   │
│   ├── statistics/                # 统计分析
│   │   ├── screens/
│   │   │   └── statistics_screen.dart
│   │   ├── widgets/
│   │   │   ├── pie_chart_widget.dart
│   │   │   └── trend_chart_widget.dart
│   │   └── statistics_controller.dart
│   │
│   └── settings/                  # 设置
│       ├── screens/
│       └── settings_controller.dart
│
├── models/                        # 数据模型
│   ├── transaction.dart
│   ├── category.dart
│   └── budget.dart
│
├── services/                      # 服务层
│   ├── database_service.dart      # 数据库
│   ├── storage_service.dart       # 本地存储
│   └── export_service.dart        # 数据导出
│
├── widgets/                       # 通用组件
│   ├── custom_button.dart
│   ├── custom_input.dart
│   └── loading_widget.dart
│
└── utils/                         # 工具类
    ├── date_utils.dart
    ├── format_utils.dart
    └── validators.dart
```

---

## 🎨 可复用的模板组件

### 1. 从 Fitness App 借鉴
- ✅ **底部导航栏** (`bottom_bar_view.dart`)
  - 用于：首页、记录、统计、设置的Tab切换
  
- ✅ **卡片布局** (`body_measurement.dart`)
  - 用于：显示月度总收入、总支出、结余
  
- ✅ **列表视图** (`meals_list_view.dart`)
  - 用于：交易记录列表
  
- ✅ **波浪动画** (`wave_view.dart`)
  - 用于：统计页面的装饰效果

### 2. 从 Hotel Booking 借鉴
- ✅ **日历组件** (`custom_calendar.dart`)
  - 用于：选择交易日期、查看历史记录
  
- ✅ **筛选页面** (`filters_screen.dart`)
  - 用于：按分类、日期、金额筛选交易
  
- ✅ **评分组件** (改造为金额输入)
  - 用于：快速输入常用金额

### 3. 从 Design Course 借鉴
- ✅ **分类列表** (`category_list_view.dart`)
  - 用于：收支分类选择
  
- ✅ **卡片网格** (`popular_course_list_view.dart`)
  - 用于：快速记账入口

### 4. 从 Custom Drawer 借鉴
- ✅ **侧边栏导航** (`home_drawer.dart`)
  - 用于：设置、导出数据、关于等功能入口

---

## 📊 数据模型设计

### Transaction (交易记录)
```dart
class Transaction {
  final String id;
  final TransactionType type;      // 收入/支出
  final double amount;              // 金额
  final String categoryId;          // 分类ID
  final DateTime date;              // 日期
  final String? note;               // 备注
  final DateTime createdAt;         // 创建时间
  final DateTime updatedAt;         // 更新时间

  Transaction({
    required this.id,
    required this.type,
    required this.amount,
    required this.categoryId,
    required this.date,
    this.note,
    required this.createdAt,
    required this.updatedAt,
  });

  // JSON序列化
  Map<String, dynamic> toJson() => {...};
  factory Transaction.fromJson(Map<String, dynamic> json) => ...;
}

enum TransactionType {
  income,   // 收入
  expense,  // 支出
}
```

### Category (分类)
```dart
class Category {
  final String id;
  final String name;                // 分类名称
  final IconData icon;              // 图标
  final Color color;                // 颜色
  final TransactionType type;       // 适用类型
  final bool isDefault;             // 是否默认分类

  Category({
    required this.id,
    required this.name,
    required this.icon,
    required this.color,
    required this.type,
    this.isDefault = false,
  });
}
```

### Budget (预算)
```dart
class Budget {
  final String id;
  final String categoryId;          // 分类ID
  final double amount;              // 预算金额
  final DateTime startDate;         // 开始日期
  final DateTime endDate;           // 结束日期
  final bool isActive;              // 是否激活

  Budget({
    required this.id,
    required this.categoryId,
    required this.amount,
    required this.startDate,
    required this.endDate,
    this.isActive = true,
  });
}
```

---

## 🗄️ 数据存储方案

### 推荐使用 SQLite (sqflite)

**依赖添加**:
```yaml
dependencies:
  sqflite: ^2.3.0
  path: ^1.8.3
```

**数据库设计**:
```sql
-- 交易表
CREATE TABLE transactions (
  id TEXT PRIMARY KEY,
  type TEXT NOT NULL,
  amount REAL NOT NULL,
  category_id TEXT NOT NULL,
  date TEXT NOT NULL,
  note TEXT,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL
);

-- 分类表
CREATE TABLE categories (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  icon_code INTEGER NOT NULL,
  color_value INTEGER NOT NULL,
  type TEXT NOT NULL,
  is_default INTEGER DEFAULT 0
);

-- 预算表
CREATE TABLE budgets (
  id TEXT PRIMARY KEY,
  category_id TEXT NOT NULL,
  amount REAL NOT NULL,
  start_date TEXT NOT NULL,
  end_date TEXT NOT NULL,
  is_active INTEGER DEFAULT 1
);
```

---

## 🎨 UI设计建议

### 配色方案
```dart
// 基于 AppTheme 扩展
class AccountTheme extends AppTheme {
  // 收入相关
  static const Color incomeColor = Color(0xFF4CAF50);      // 绿色
  static const Color incomeLightColor = Color(0xFFE8F5E9);
  
  // 支出相关
  static const Color expenseColor = Color(0xFFF44336);     // 红色
  static const Color expenseLightColor = Color(0xFFFFEBEE);
  
  // 分类颜色
  static const List<Color> categoryColors = [
    Color(0xFF2196F3),  // 蓝色 - 餐饮
    Color(0xFFFF9800),  // 橙色 - 交通
    Color(0xFF9C27B0),  // 紫色 - 购物
    Color(0xFF00BCD4),  // 青色 - 娱乐
    Color(0xFFFFEB3B),  // 黄色 - 医疗
    Color(0xFF795548),  // 棕色 - 住房
  ];
}
```

### 页面布局

#### 首页布局
```
┌─────────────────────────┐
│  本月概览               │
│  ┌─────┐ ┌─────┐ ┌─────┐│
│  │收入 │ │支出 │ │结余 ││
│  └─────┘ └─────┘ └─────┘│
├─────────────────────────┤
│  快速记账               │
│  [餐饮] [交通] [购物]... │
├─────────────────────────┤
│  最近交易               │
│  ○ 午餐      -50.00     │
│  ○ 工资    +5000.00     │
│  ○ 打车      -20.00     │
└─────────────────────────┘
│  [首页] [记录] [统计] [我]│
└─────────────────────────┘
```

---

## 🚀 开发步骤

### 第一阶段：基础框架 (1-2天)
1. ✅ 创建项目分支
2. ⬜ 设置底部导航结构
3. ⬜ 创建基础页面框架
4. ⬜ 配置路由
5. ⬜ 定义数据模型

### 第二阶段：核心功能 (3-5天)
1. ⬜ 实现数据库服务
2. ⬜ 开发添加交易功能
3. ⬜ 实现交易列表展示
4. ⬜ 添加编辑和删除功能
5. ⬜ 实现分类管理

### 第三阶段：统计功能 (2-3天)
1. ⬜ 开发统计页面
2. ⬜ 集成图表库 (fl_chart)
3. ⬜ 实现数据统计逻辑
4. ⬜ 添加筛选功能

### 第四阶段：优化完善 (2-3天)
1. ⬜ UI美化和动画
2. ⬜ 数据导出功能
3. ⬜ 备份和恢复
4. ⬜ 性能优化
5. ⬜ 测试和修复bug

---

## 📦 推荐依赖包

```yaml
dependencies:
  flutter:
    sdk: flutter
  
  # 状态管理
  provider: ^6.1.1              # 或 riverpod, bloc
  
  # 数据库
  sqflite: ^2.3.0
  path: ^1.8.3
  
  # 图表
  fl_chart: ^0.65.0
  
  # 日期处理
  intl: ^0.19.0
  
  # UUID生成
  uuid: ^4.2.1
  
  # 图标
  font_awesome_flutter: ^10.8.0
  
  # 动画
  animations: ^2.0.11
  
  # 本地存储
  shared_preferences: ^2.2.2
  
  # 文件选择
  file_picker: ^6.1.1
  
  # 权限管理
  permission_handler: ^11.1.0
```

---

## 🔧 开发工具配置

### VS Code 推荐插件
- Flutter
- Dart
- Flutter Widget Snippets
- Awesome Flutter Snippets
- Error Lens

### 代码片段示例

#### 快速创建 StatefulWidget
```dart
stful + Tab
```

#### 快速创建 Provider
```dart
class TransactionProvider extends ChangeNotifier {
  List<Transaction> _transactions = [];
  
  List<Transaction> get transactions => _transactions;
  
  void addTransaction(Transaction transaction) {
    _transactions.add(transaction);
    notifyListeners();
  }
}
```

---

## 📝 编码规范

### 命名规范
- 文件名：`snake_case.dart`
- 类名：`PascalCase`
- 变量/方法：`camelCase`
- 常量：`UPPER_SNAKE_CASE`
- 私有成员：`_leadingUnderscore`

### 代码组织
```dart
class MyWidget extends StatelessWidget {
  // 1. 常量
  static const double padding = 16.0;
  
  // 2. 成员变量
  final String title;
  
  // 3. 构造函数
  const MyWidget({Key? key, required this.title}) : super(key: key);
  
  // 4. 生命周期方法
  @override
  Widget build(BuildContext context) {
    return Container();
  }
  
  // 5. 私有方法
  void _privateMethod() {}
  
  // 6. 公共方法
  void publicMethod() {}
}
```

---

## 🐛 调试技巧

### 1. 数据库调试
```dart
// 打印SQL语句
await db.execute('SELECT * FROM transactions');
print('Query result: $result');
```

### 2. 状态调试
```dart
// 使用 debugPrint
debugPrint('Current transactions: ${_transactions.length}');
```

### 3. 布局调试
```dart
// 显示布局边界
MaterialApp(
  debugShowCheckedModeBanner: false,
  debugShowMaterialGrid: true,  // 显示网格
)
```

---

## 📚 学习资源

### 官方文档
- [Flutter 官方文档](https://flutter.dev/docs)
- [Dart 语言指南](https://dart.dev/guides)

### 推荐教程
- Flutter 实战
- Flutter 中文网
- YouTube: The Net Ninja - Flutter Tutorial

### 社区
- Flutter 中文社区
- Stack Overflow
- GitHub Discussions

---

## ✅ 检查清单

### 开发前
- [ ] 理解项目结构
- [ ] 熟悉模板组件
- [ ] 设计数据模型
- [ ] 规划功能模块

### 开发中
- [ ] 遵循编码规范
- [ ] 及时提交代码
- [ ] 编写注释
- [ ] 处理异常情况

### 开发后
- [ ] 功能测试
- [ ] 性能优化
- [ ] UI适配
- [ ] 文档更新

---

## 🎯 下一步行动

1. **立即开始**：创建底部导航框架
2. **今天完成**：搭建基础页面结构
3. **本周目标**：实现添加交易功能
4. **两周目标**：完成核心功能开发

---

*祝开发顺利！有问题随时查阅此文档。*
