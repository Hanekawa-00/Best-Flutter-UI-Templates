# 开发指南 - 基于模板开发记账应用

## 📌 目标
基于 Best Flutter UI Templates 开发一个**个人使用**的记账应用

**设计理念**：参考钱迹（MoneyThings）的操作逻辑和设计
- 简洁直观的记账流程
- 快速记账体验
- 丰富的数据统计
- 无需登录，纯本地使用
- WebDAV 云端同步（可选）

---

## 🎯 记账应用功能规划（参考钱迹设计）

### 核心功能

#### 1. **快速记账**（主要交互）
   - **底部悬浮按钮**：快速打开记账页面
   - **计算器式输入**：大按钮数字键盘
   - **分类快速选择**：常用分类置顶
   - **智能备注**：历史备注快速填充
   - **日期时间**：默认当前，可快速调整
   - **账户选择**：支持多账户（现金、支付宝、微信等）
   - **连续记账**：记完一笔自动清空继续记

#### 2. **账单列表**
   - **时间轴展示**：按日期分组，显示每日收支
   - **月度切换**：左右滑动切换月份
   - **搜索功能**：按分类、备注、金额搜索
   - **筛选功能**：按账户、分类、类型筛选
   - **滑动操作**：左滑删除，右滑编辑
   - **长按多选**：批量删除或导出

#### 3. **数据统计**
   - **月度报表**：
     - 收入/支出/结余概览
     - 分类排行（支出Top5）
     - 日均支出趋势
   - **年度报表**：
     - 年度收支对比
     - 月度趋势图
     - 分类占比饼图
   - **自定义报表**：
     - 自选时间段
     - 多维度分析

#### 4. **预算管理**
   - **月度预算**：设置总预算和分类预算
   - **预算进度**：实时显示剩余额度
   - **预警提醒**：超支提醒
   - **预算建议**：基于历史数据

#### 5. **数据管理**（无需登录）
   - **本地存储**：SQLite 数据库
   - **数据备份**：
     - 本地备份（导出到文件）
     - WebDAV 云端同步
   - **数据恢复**：从备份恢复
   - **数据导出**：CSV/Excel 格式
   - **数据清理**：删除指定时间段数据

#### 6. **分类管理**
   - **预设分类**：常用分类模板
   - **自定义分类**：添加/编辑/删除
   - **分类图标**：丰富的图标库
   - **分类排序**：拖拽调整顺序
   - **分类统计**：查看各分类使用频率

#### 7. **账户管理**
   - **多账户支持**：现金、银行卡、支付宝、微信等
   - **账户余额**：实时计算
   - **转账记录**：账户间转账
   - **账户统计**：各账户收支分析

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
│   ├── database_service.dart      # SQLite 数据库
│   ├── storage_service.dart       # 本地存储（SharedPreferences）
│   ├── webdav_service.dart        # WebDAV 同步服务
│   ├── backup_service.dart        # 备份恢复服务
│   └── export_service.dart        # 数据导出服务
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
  final TransactionType type;      // 收入/支出/转账
  final double amount;              // 金额
  final String categoryId;          // 分类ID
  final String accountId;           // 账户ID
  final String? toAccountId;        // 转账目标账户ID（仅转账时使用）
  final DateTime date;              // 日期
  final String? note;               // 备注
  final List<String>? images;       // 图片附件（可选）
  final DateTime createdAt;         // 创建时间
  final DateTime updatedAt;         // 更新时间
  final bool isSynced;              // 是否已同步到云端

  Transaction({
    required this.id,
    required this.type,
    required this.amount,
    required this.categoryId,
    required this.accountId,
    this.toAccountId,
    required this.date,
    this.note,
    this.images,
    required this.createdAt,
    required this.updatedAt,
    this.isSynced = false,
  });

  // JSON序列化
  Map<String, dynamic> toJson() => {...};
  factory Transaction.fromJson(Map<String, dynamic> json) => ...;
}

enum TransactionType {
  income,    // 收入
  expense,   // 支出
  transfer,  // 转账
}
```

### Category (分类)
```dart
class Category {
  final String id;
  final String name;                // 分类名称
  final int iconCode;               // 图标代码（IconData.codePoint）
  final int colorValue;             // 颜色值
  final TransactionType type;       // 适用类型
  final bool isDefault;             // 是否默认分类
  final int sortOrder;              // 排序顺序
  final bool isHidden;              // 是否隐藏

  Category({
    required this.id,
    required this.name,
    required this.iconCode,
    required this.colorValue,
    required this.type,
    this.isDefault = false,
    this.sortOrder = 0,
    this.isHidden = false,
  });

  // 便捷访问器
  IconData get icon => IconData(iconCode, fontFamily: 'MaterialIcons');
  Color get color => Color(colorValue);
}

// 预设分类示例
class DefaultCategories {
  // 支出分类
  static final expenseCategories = [
    Category(id: '1', name: '餐饮', iconCode: 0xe56c, colorValue: 0xFFFF9800, type: TransactionType.expense, isDefault: true),
    Category(id: '2', name: '交通', iconCode: 0xe531, colorValue: 0xFF2196F3, type: TransactionType.expense, isDefault: true),
    Category(id: '3', name: '购物', iconCode: 0xe8cc, colorValue: 0xFF9C27B0, type: TransactionType.expense, isDefault: true),
    Category(id: '4', name: '娱乐', iconCode: 0xe30a, colorValue: 0xFFE91E63, type: TransactionType.expense, isDefault: true),
    Category(id: '5', name: '医疗', iconCode: 0xe3c9, colorValue: 0xFFF44336, type: TransactionType.expense, isDefault: true),
    Category(id: '6', name: '住房', iconCode: 0xe88a, colorValue: 0xFF795548, type: TransactionType.expense, isDefault: true),
    Category(id: '7', name: '通讯', iconCode: 0xe0b0, colorValue: 0xFF00BCD4, type: TransactionType.expense, isDefault: true),
    Category(id: '8', name: '学习', iconCode: 0xe80c, colorValue: 0xFF4CAF50, type: TransactionType.expense, isDefault: true),
  ];
  
  // 收入分类
  static final incomeCategories = [
    Category(id: '101', name: '工资', iconCode: 0xe227, colorValue: 0xFF4CAF50, type: TransactionType.income, isDefault: true),
    Category(id: '102', name: '奖金', iconCode: 0xe8e1, colorValue: 0xFFFFEB3B, type: TransactionType.income, isDefault: true),
    Category(id: '103', name: '投资', iconCode: 0xe8e5, colorValue: 0xFF009688, type: TransactionType.income, isDefault: true),
    Category(id: '104', name: '兼职', iconCode: 0xe8f9, colorValue: 0xFF03A9F4, type: TransactionType.income, isDefault: true),
  ];
}
```

### Account (账户)
```dart
class Account {
  final String id;
  final String name;                // 账户名称
  final AccountType type;           // 账户类型
  final int iconCode;               // 图标代码
  final int colorValue;             // 颜色值
  final double initialBalance;      // 初始余额
  final double currentBalance;      // 当前余额
  final bool isDefault;             // 是否默认账户
  final bool isHidden;              // 是否隐藏
  final int sortOrder;              // 排序顺序

  Account({
    required this.id,
    required this.name,
    required this.type,
    required this.iconCode,
    required this.colorValue,
    this.initialBalance = 0.0,
    this.currentBalance = 0.0,
    this.isDefault = false,
    this.isHidden = false,
    this.sortOrder = 0,
  });

  IconData get icon => IconData(iconCode, fontFamily: 'MaterialIcons');
  Color get color => Color(colorValue);
}

enum AccountType {
  cash,          // 现金
  bankCard,      // 银行卡
  alipay,        // 支付宝
  wechat,        // 微信
  creditCard,    // 信用卡
  other,         // 其他
}
```

### Budget (预算)
```dart
class Budget {
  final String id;
  final String? categoryId;         // 分类ID（null表示总预算）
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

### WebDAVConfig (WebDAV配置)
```dart
class WebDAVConfig {
  final String serverUrl;           // WebDAV 服务器地址
  final String username;            // 用户名
  final String password;            // 密码
  final String remotePath;          // 远程路径
  final bool autoSync;              // 是否自动同步
  final DateTime? lastSyncTime;     // 最后同步时间

  WebDAVConfig({
    required this.serverUrl,
    required this.username,
    required this.password,
    this.remotePath = '/MoneyKeeper',
    this.autoSync = false,
    this.lastSyncTime,
  });

  // JSON序列化
  Map<String, dynamic> toJson() => {
    'serverUrl': serverUrl,
    'username': username,
    'password': password,  // 实际应用中应加密存储
    'remotePath': remotePath,
    'autoSync': autoSync,
    'lastSyncTime': lastSyncTime?.toIso8601String(),
  };

  factory WebDAVConfig.fromJson(Map<String, dynamic> json) => WebDAVConfig(
    serverUrl: json['serverUrl'],
    username: json['username'],
    password: json['password'],
    remotePath: json['remotePath'] ?? '/MoneyKeeper',
    autoSync: json['autoSync'] ?? false,
    lastSyncTime: json['lastSyncTime'] != null 
        ? DateTime.parse(json['lastSyncTime']) 
        : null,
  );
}

// 常用 WebDAV 服务商示例
class WebDAVProviders {
  static const jianguoyun = 'https://dav.jianguoyun.com/dav/';  // 坚果云
  static const teracloud = 'https://nanao.teracloud.jp/dav/';    // TeraCloud
  static const box = 'https://dav.box.com/dav';                  // Box
  // 用户可以自定义添加其他 WebDAV 服务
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
  type TEXT NOT NULL,                    -- income/expense/transfer
  amount REAL NOT NULL,
  category_id TEXT NOT NULL,
  account_id TEXT NOT NULL,
  to_account_id TEXT,                    -- 转账目标账户
  date TEXT NOT NULL,
  note TEXT,
  images TEXT,                           -- JSON数组存储图片路径
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  is_synced INTEGER DEFAULT 0,           -- 是否已同步
  FOREIGN KEY (category_id) REFERENCES categories(id),
  FOREIGN KEY (account_id) REFERENCES accounts(id)
);

-- 分类表
CREATE TABLE categories (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  icon_code INTEGER NOT NULL,
  color_value INTEGER NOT NULL,
  type TEXT NOT NULL,                    -- income/expense
  is_default INTEGER DEFAULT 0,
  sort_order INTEGER DEFAULT 0,
  is_hidden INTEGER DEFAULT 0
);

-- 账户表
CREATE TABLE accounts (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  type TEXT NOT NULL,                    -- cash/bankCard/alipay/wechat/creditCard/other
  icon_code INTEGER NOT NULL,
  color_value INTEGER NOT NULL,
  initial_balance REAL DEFAULT 0,
  current_balance REAL DEFAULT 0,
  is_default INTEGER DEFAULT 0,
  is_hidden INTEGER DEFAULT 0,
  sort_order INTEGER DEFAULT 0
);

-- 预算表
CREATE TABLE budgets (
  id TEXT PRIMARY KEY,
  category_id TEXT,                      -- NULL表示总预算
  amount REAL NOT NULL,
  start_date TEXT NOT NULL,
  end_date TEXT NOT NULL,
  is_active INTEGER DEFAULT 1,
  FOREIGN KEY (category_id) REFERENCES categories(id)
);

-- 索引优化
CREATE INDEX idx_transactions_date ON transactions(date);
CREATE INDEX idx_transactions_category ON transactions(category_id);
CREATE INDEX idx_transactions_account ON transactions(account_id);
CREATE INDEX idx_transactions_type ON transactions(type);
CREATE INDEX idx_transactions_synced ON transactions(is_synced);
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
  provider: ^6.1.1              # 轻量级状态管理
  
  # 数据库
  sqflite: ^2.3.0               # SQLite 数据库
  path: ^1.8.3                  # 路径处理
  
  # 图表
  fl_chart: ^0.65.0             # 数据可视化图表
  
  # 日期处理
  intl: ^0.19.0                 # 国际化和日期格式化
  
  # UUID生成
  uuid: ^4.2.1                  # 生成唯一ID
  
  # 图标
  font_awesome_flutter: ^10.8.0 # 丰富的图标库
  
  # 动画
  animations: ^2.0.11           # 页面切换动画
  
  # 本地存储
  shared_preferences: ^2.2.2    # 简单键值对存储
  
  # WebDAV 同步（核心）
  webdav_client: ^1.2.5         # WebDAV 客户端
  http: ^1.1.0                  # HTTP 请求
  
  # 文件操作
  path_provider: ^2.1.1         # 获取应用目录
  file_picker: ^6.1.1           # 文件选择器
  
  # 数据导出
  csv: ^5.1.1                   # CSV 文件生成
  excel: ^4.0.2                 # Excel 文件生成
  
  # 加密（用于密码存储）
  encrypt: ^5.0.3               # 数据加密
  flutter_secure_storage: ^9.0.0 # 安全存储敏感信息
  
  # 权限管理
  permission_handler: ^11.1.0   # 文件访问权限
  
  # 其他工具
  connectivity_plus: ^5.0.2     # 网络连接检测（同步前检查）
  package_info_plus: ^5.0.1     # 应用信息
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
