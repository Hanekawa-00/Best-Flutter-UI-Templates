# 组件使用示例

本文档提供项目中各个可复用组件的使用示例和最佳实践。

---

## 📑 目录
- [动画组件](#动画组件)
- [导航组件](#导航组件)
- [列表组件](#列表组件)
- [卡片组件](#卡片组件)
- [输入组件](#输入组件)
- [图表组件](#图表组件)

---

## 动画组件

### 1. 淡入 + 位移动画

**位置**: `home_screen.dart` - `HomeListView`

**使用场景**: 列表项、卡片的进入动画

**示例代码**:
```dart
class AnimatedListItem extends StatefulWidget {
  @override
  _AnimatedListItemState createState() => _AnimatedListItemState();
}

class _AnimatedListItemState extends State<AnimatedListItem>
    with TickerProviderStateMixin {
  AnimationController? animationController;

  @override
  void initState() {
    animationController = AnimationController(
      duration: const Duration(milliseconds: 600),
      vsync: this,
    );
    animationController?.forward();
    super.initState();
  }

  @override
  void dispose() {
    animationController?.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final Animation<double> animation = Tween<double>(
      begin: 0.0,
      end: 1.0,
    ).animate(
      CurvedAnimation(
        parent: animationController!,
        curve: Curves.fastOutSlowIn,
      ),
    );

    return AnimatedBuilder(
      animation: animationController!,
      builder: (BuildContext context, Widget? child) {
        return FadeTransition(
          opacity: animation,
          child: Transform(
            transform: Matrix4.translationValues(
              0.0,
              50 * (1.0 - animation.value),
              0.0,
            ),
            child: YourWidget(),
          ),
        );
      },
    );
  }
}
```

**参数说明**:
- `duration`: 动画持续时间
- `curve`: 动画曲线 (fastOutSlowIn, easeIn, bounceIn等)
- `begin/end`: 动画起始和结束值

---

### 2. 波浪动画

**位置**: `fitness_app/ui_view/wave_view.dart`

**使用场景**: 背景装饰、加载动画

**示例代码**:
```dart
class WaveView extends StatefulWidget {
  final double percentageValue;
  
  const WaveView({
    Key? key,
    this.percentageValue = 0.5,
  }) : super(key: key);

  @override
  _WaveViewState createState() => _WaveViewState();
}

class _WaveViewState extends State<WaveView>
    with TickerProviderStateMixin {
  AnimationController? animationController;

  @override
  void initState() {
    animationController = AnimationController(
      duration: const Duration(milliseconds: 2000),
      vsync: this,
    );
    animationController?.repeat();
    super.initState();
  }

  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: animationController!,
      builder: (context, child) {
        return CustomPaint(
          painter: WavePainter(
            animationController!.value,
            widget.percentageValue,
          ),
        );
      },
    );
  }
}

class WavePainter extends CustomPainter {
  final double animationValue;
  final double percentageValue;

  WavePainter(this.animationValue, this.percentageValue);

  @override
  void paint(Canvas canvas, Size size) {
    // 绘制波浪路径
    final path = Path();
    final paint = Paint()
      ..color = Colors.blue.withOpacity(0.5)
      ..style = PaintingStyle.fill;

    // 波浪效果实现
    // ...
    
    canvas.drawPath(path, paint);
  }

  @override
  bool shouldRepaint(WavePainter oldDelegate) => true;
}
```

---

## 导航组件

### 1. 底部导航栏

**位置**: `fitness_app/bottom_navigation_view/bottom_bar_view.dart`

**使用场景**: 主要页面切换

**示例代码**:
```dart
class BottomBarView extends StatefulWidget {
  final Function(int)? onTabChanged;
  final int currentIndex;

  const BottomBarView({
    Key? key,
    this.onTabChanged,
    this.currentIndex = 0,
  }) : super(key: key);

  @override
  _BottomBarViewState createState() => _BottomBarViewState();
}

class _BottomBarViewState extends State<BottomBarView>
    with TickerProviderStateMixin {
  AnimationController? animationController;

  List<TabIconData> tabIconsList = [
    TabIconData(
      iconPath: 'assets/fitness_app/tab_1.png',
      selectedIconPath: 'assets/fitness_app/tab_1s.png',
      index: 0,
      isSelected: true,
    ),
    TabIconData(
      iconPath: 'assets/fitness_app/tab_2.png',
      selectedIconPath: 'assets/fitness_app/tab_2s.png',
      index: 1,
      isSelected: false,
    ),
    // 更多Tab...
  ];

  @override
  void initState() {
    animationController = AnimationController(
      duration: const Duration(milliseconds: 600),
      vsync: this,
    );
    super.initState();
  }

  @override
  Widget build(BuildContext context) {
    return Container(
      height: 62,
      decoration: BoxDecoration(
        color: Colors.white,
        boxShadow: [
          BoxShadow(
            color: Colors.grey.withOpacity(0.2),
            spreadRadius: 1,
            blurRadius: 8,
          ),
        ],
      ),
      child: Row(
        children: tabIconsList.map((tab) {
          return Expanded(
            child: TabIcon(
              tabIconData: tab,
              onTap: () {
                if (widget.onTabChanged != null) {
                  widget.onTabChanged!(tab.index);
                }
              },
            ),
          );
        }).toList(),
      ),
    );
  }
}

class TabIcon extends StatelessWidget {
  final TabIconData tabIconData;
  final VoidCallback onTap;

  const TabIcon({
    Key? key,
    required this.tabIconData,
    required this.onTap,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return InkWell(
      onTap: onTap,
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Image.asset(
            tabIconData.isSelected
                ? tabIconData.selectedIconPath
                : tabIconData.iconPath,
            width: 24,
            height: 24,
          ),
          const SizedBox(height: 4),
          if (tabIconData.isSelected)
            Container(
              width: 4,
              height: 4,
              decoration: BoxDecoration(
                color: Colors.blue,
                shape: BoxShape.circle,
              ),
            ),
        ],
      ),
    );
  }
}
```

**使用示例**:
```dart
BottomBarView(
  currentIndex: _currentIndex,
  onTabChanged: (index) {
    setState(() {
      _currentIndex = index;
      // 切换页面
    });
  },
)
```

---

### 2. 侧边抽屉

**位置**: `custom_drawer/home_drawer.dart`

**使用场景**: 设置、关于等辅助功能入口

**示例代码**:
```dart
class CustomDrawer extends StatelessWidget {
  final Function(DrawerIndex)? onMenuSelected;

  const CustomDrawer({Key? key, this.onMenuSelected}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Container(
      width: MediaQuery.of(context).size.width * 0.75,
      decoration: BoxDecoration(
        color: Colors.white,
        boxShadow: [
          BoxShadow(
            color: Colors.grey.withOpacity(0.3),
            blurRadius: 10,
          ),
        ],
      ),
      child: Column(
        children: [
          // 头部
          _buildHeader(),
          
          // 菜单列表
          Expanded(
            child: ListView(
              padding: EdgeInsets.zero,
              children: [
                _buildMenuItem(
                  icon: Icons.home,
                  title: '首页',
                  onTap: () => onMenuSelected?.call(DrawerIndex.HOME),
                ),
                _buildMenuItem(
                  icon: Icons.settings,
                  title: '设置',
                  onTap: () => onMenuSelected?.call(DrawerIndex.Settings),
                ),
                _buildMenuItem(
                  icon: Icons.info,
                  title: '关于',
                  onTap: () => onMenuSelected?.call(DrawerIndex.About),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }

  Widget _buildHeader() {
    return Container(
      padding: const EdgeInsets.all(24),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          CircleAvatar(
            radius: 40,
            backgroundColor: Colors.blue,
            child: Icon(Icons.person, size: 40, color: Colors.white),
          ),
          const SizedBox(height: 16),
          Text(
            '用户名',
            style: TextStyle(
              fontSize: 20,
              fontWeight: FontWeight.bold,
            ),
          ),
        ],
      ),
    );
  }

  Widget _buildMenuItem({
    required IconData icon,
    required String title,
    required VoidCallback onTap,
  }) {
    return ListTile(
      leading: Icon(icon),
      title: Text(title),
      onTap: onTap,
    );
  }
}

enum DrawerIndex {
  HOME,
  Settings,
  About,
}
```

---

## 列表组件

### 1. 分组列表

**使用场景**: 按日期分组的交易记录

**示例代码**:
```dart
class GroupedTransactionList extends StatelessWidget {
  final Map<String, List<Transaction>> groupedTransactions;

  const GroupedTransactionList({
    Key? key,
    required this.groupedTransactions,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: groupedTransactions.length,
      itemBuilder: (context, index) {
        final date = groupedTransactions.keys.elementAt(index);
        final transactions = groupedTransactions[date]!;

        return Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            // 日期标题
            Padding(
              padding: const EdgeInsets.all(16),
              child: Text(
                date,
                style: TextStyle(
                  fontSize: 16,
                  fontWeight: FontWeight.bold,
                  color: Colors.grey[600],
                ),
              ),
            ),
            
            // 交易列表
            ...transactions.map((transaction) {
              return TransactionCard(transaction: transaction);
            }).toList(),
          ],
        );
      },
    );
  }
}
```

---

### 2. 滑动操作列表

**使用场景**: 可滑动删除/编辑的列表项

**示例代码**:
```dart
class SwipeableListItem extends StatelessWidget {
  final Transaction transaction;
  final VoidCallback? onEdit;
  final VoidCallback? onDelete;

  const SwipeableListItem({
    Key? key,
    required this.transaction,
    this.onEdit,
    this.onDelete,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Dismissible(
      key: Key(transaction.id),
      background: Container(
        color: Colors.blue,
        alignment: Alignment.centerLeft,
        padding: const EdgeInsets.only(left: 20),
        child: Icon(Icons.edit, color: Colors.white),
      ),
      secondaryBackground: Container(
        color: Colors.red,
        alignment: Alignment.centerRight,
        padding: const EdgeInsets.only(right: 20),
        child: Icon(Icons.delete, color: Colors.white),
      ),
      confirmDismiss: (direction) async {
        if (direction == DismissDirection.endToStart) {
          // 删除确认
          return await showDialog(
            context: context,
            builder: (context) => AlertDialog(
              title: Text('确认删除'),
              content: Text('确定要删除这条记录吗？'),
              actions: [
                TextButton(
                  onPressed: () => Navigator.pop(context, false),
                  child: Text('取消'),
                ),
                TextButton(
                  onPressed: () => Navigator.pop(context, true),
                  child: Text('删除'),
                ),
              ],
            ),
          );
        } else {
          // 编辑
          onEdit?.call();
          return false;
        }
      },
      onDismissed: (direction) {
        if (direction == DismissDirection.endToStart) {
          onDelete?.call();
        }
      },
      child: TransactionCard(transaction: transaction),
    );
  }
}
```

---

## 卡片组件

### 1. 统计卡片

**使用场景**: 显示收入、支出、结余等统计数据

**示例代码**:
```dart
class StatisticCard extends StatelessWidget {
  final String title;
  final String value;
  final IconData icon;
  final Color color;
  final Color? backgroundColor;

  const StatisticCard({
    Key? key,
    required this.title,
    required this.value,
    required this.icon,
    required this.color,
    this.backgroundColor,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.all(16),
      decoration: BoxDecoration(
        color: backgroundColor ?? Colors.white,
        borderRadius: BorderRadius.circular(12),
        boxShadow: [
          BoxShadow(
            color: Colors.grey.withOpacity(0.1),
            spreadRadius: 1,
            blurRadius: 5,
            offset: Offset(0, 2),
          ),
        ],
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Row(
            children: [
              Container(
                padding: const EdgeInsets.all(8),
                decoration: BoxDecoration(
                  color: color.withOpacity(0.1),
                  borderRadius: BorderRadius.circular(8),
                ),
                child: Icon(icon, color: color, size: 24),
              ),
              const Spacer(),
              Icon(
                Icons.trending_up,
                color: Colors.green,
                size: 20,
              ),
            ],
          ),
          const SizedBox(height: 12),
          Text(
            title,
            style: TextStyle(
              fontSize: 14,
              color: Colors.grey[600],
            ),
          ),
          const SizedBox(height: 4),
          Text(
            value,
            style: TextStyle(
              fontSize: 24,
              fontWeight: FontWeight.bold,
              color: color,
            ),
          ),
        ],
      ),
    );
  }
}
```

**使用示例**:
```dart
Row(
  children: [
    Expanded(
      child: StatisticCard(
        title: '本月收入',
        value: '¥5,000',
        icon: Icons.arrow_downward,
        color: Colors.green,
      ),
    ),
    SizedBox(width: 12),
    Expanded(
      child: StatisticCard(
        title: '本月支出',
        value: '¥3,200',
        icon: Icons.arrow_upward,
        color: Colors.red,
      ),
    ),
  ],
)
```

---

### 2. 交易卡片

**使用场景**: 显示单条交易记录

**示例代码**:
```dart
class TransactionCard extends StatelessWidget {
  final Transaction transaction;
  final VoidCallback? onTap;

  const TransactionCard({
    Key? key,
    required this.transaction,
    this.onTap,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    final isIncome = transaction.type == TransactionType.income;
    final color = isIncome ? Colors.green : Colors.red;

    return InkWell(
      onTap: onTap,
      child: Container(
        padding: const EdgeInsets.all(16),
        margin: const EdgeInsets.symmetric(horizontal: 16, vertical: 4),
        decoration: BoxDecoration(
          color: Colors.white,
          borderRadius: BorderRadius.circular(8),
          boxShadow: [
            BoxShadow(
              color: Colors.grey.withOpacity(0.1),
              spreadRadius: 1,
              blurRadius: 3,
            ),
          ],
        ),
        child: Row(
          children: [
            // 分类图标
            Container(
              width: 48,
              height: 48,
              decoration: BoxDecoration(
                color: color.withOpacity(0.1),
                borderRadius: BorderRadius.circular(8),
              ),
              child: Icon(
                transaction.category.icon,
                color: color,
              ),
            ),
            const SizedBox(width: 12),
            
            // 信息
            Expanded(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    transaction.category.name,
                    style: TextStyle(
                      fontSize: 16,
                      fontWeight: FontWeight.w500,
                    ),
                  ),
                  const SizedBox(height: 4),
                  Text(
                    transaction.note ?? '',
                    style: TextStyle(
                      fontSize: 14,
                      color: Colors.grey[600],
                    ),
                    maxLines: 1,
                    overflow: TextOverflow.ellipsis,
                  ),
                ],
              ),
            ),
            
            // 金额
            Text(
              '${isIncome ? '+' : '-'}¥${transaction.amount.toStringAsFixed(2)}',
              style: TextStyle(
                fontSize: 18,
                fontWeight: FontWeight.bold,
                color: color,
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

## 输入组件

### 1. 金额输入器

**使用场景**: 输入交易金额

**示例代码**:
```dart
class AmountInput extends StatefulWidget {
  final Function(double)? onChanged;
  final double? initialValue;

  const AmountInput({
    Key? key,
    this.onChanged,
    this.initialValue,
  }) : super(key: key);

  @override
  _AmountInputState createState() => _AmountInputState();
}

class _AmountInputState extends State<AmountInput> {
  final TextEditingController _controller = TextEditingController();

  @override
  void initState() {
    super.initState();
    if (widget.initialValue != null) {
      _controller.text = widget.initialValue.toString();
    }
  }

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.all(16),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(
            '金额',
            style: TextStyle(
              fontSize: 16,
              fontWeight: FontWeight.w500,
            ),
          ),
          const SizedBox(height: 8),
          TextField(
            controller: _controller,
            keyboardType: TextInputType.numberWithOptions(decimal: true),
            style: TextStyle(
              fontSize: 32,
              fontWeight: FontWeight.bold,
            ),
            decoration: InputDecoration(
              prefix: Text(
                '¥ ',
                style: TextStyle(fontSize: 32),
              ),
              hintText: '0.00',
              border: OutlineInputBorder(
                borderRadius: BorderRadius.circular(12),
              ),
            ),
            onChanged: (value) {
              final amount = double.tryParse(value) ?? 0.0;
              widget.onChanged?.call(amount);
            },
          ),
          const SizedBox(height: 16),
          
          // 快捷金额按钮
          Wrap(
            spacing: 8,
            children: [10, 20, 50, 100, 200, 500].map((amount) {
              return ActionChip(
                label: Text('¥$amount'),
                onPressed: () {
                  _controller.text = amount.toString();
                  widget.onChanged?.call(amount.toDouble());
                },
              );
            }).toList(),
          ),
        ],
      ),
    );
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }
}
```

---

### 2. 分类选择器

**使用场景**: 选择交易分类

**示例代码**:
```dart
class CategorySelector extends StatelessWidget {
  final List<Category> categories;
  final Category? selectedCategory;
  final Function(Category)? onSelected;

  const CategorySelector({
    Key? key,
    required this.categories,
    this.selectedCategory,
    this.onSelected,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Container(
      height: 120,
      child: ListView.builder(
        scrollDirection: Axis.horizontal,
        padding: const EdgeInsets.symmetric(horizontal: 16),
        itemCount: categories.length,
        itemBuilder: (context, index) {
          final category = categories[index];
          final isSelected = category.id == selectedCategory?.id;

          return GestureDetector(
            onTap: () => onSelected?.call(category),
            child: Container(
              width: 80,
              margin: const EdgeInsets.only(right: 12),
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  Container(
                    width: 60,
                    height: 60,
                    decoration: BoxDecoration(
                      color: isSelected
                          ? category.color
                          : category.color.withOpacity(0.1),
                      borderRadius: BorderRadius.circular(12),
                      border: Border.all(
                        color: isSelected
                            ? category.color
                            : Colors.transparent,
                        width: 2,
                      ),
                    ),
                    child: Icon(
                      category.icon,
                      color: isSelected ? Colors.white : category.color,
                      size: 30,
                    ),
                  ),
                  const SizedBox(height: 8),
                  Text(
                    category.name,
                    style: TextStyle(
                      fontSize: 12,
                      fontWeight: isSelected
                          ? FontWeight.bold
                          : FontWeight.normal,
                    ),
                    textAlign: TextAlign.center,
                  ),
                ],
              ),
            ),
          );
        },
      ),
    );
  }
}
```

---

### 3. 日期选择器

**位置**: 基于 `hotel_booking/custom_calendar.dart`

**使用场景**: 选择交易日期

**示例代码**:
```dart
class DateSelector extends StatelessWidget {
  final DateTime selectedDate;
  final Function(DateTime)? onDateSelected;

  const DateSelector({
    Key? key,
    required this.selectedDate,
    this.onDateSelected,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return InkWell(
      onTap: () async {
        final date = await showDatePicker(
          context: context,
          initialDate: selectedDate,
          firstDate: DateTime(2020),
          lastDate: DateTime.now(),
          builder: (context, child) {
            return Theme(
              data: Theme.of(context).copyWith(
                colorScheme: ColorScheme.light(
                  primary: Colors.blue,
                ),
              ),
              child: child!,
            );
          },
        );

        if (date != null) {
          onDateSelected?.call(date);
        }
      },
      child: Container(
        padding: const EdgeInsets.all(16),
        decoration: BoxDecoration(
          border: Border.all(color: Colors.grey[300]!),
          borderRadius: BorderRadius.circular(8),
        ),
        child: Row(
          children: [
            Icon(Icons.calendar_today, color: Colors.blue),
            const SizedBox(width: 12),
            Text(
              _formatDate(selectedDate),
              style: TextStyle(fontSize: 16),
            ),
            const Spacer(),
            Icon(Icons.arrow_drop_down),
          ],
        ),
      ),
    );
  }

  String _formatDate(DateTime date) {
    return '${date.year}-${date.month.toString().padLeft(2, '0')}-${date.day.toString().padLeft(2, '0')}';
  }
}
```

---

## 图表组件

### 使用 fl_chart 库

**添加依赖**:
```yaml
dependencies:
  fl_chart: ^0.65.0
```

### 1. 饼图 - 分类占比

**示例代码**:
```dart
import 'package:fl_chart/fl_chart.dart';

class CategoryPieChart extends StatelessWidget {
  final Map<Category, double> categoryData;

  const CategoryPieChart({
    Key? key,
    required this.categoryData,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Container(
      height: 200,
      child: PieChart(
        PieChartData(
          sections: _buildSections(),
          centerSpaceRadius: 40,
          sectionsSpace: 2,
        ),
      ),
    );
  }

  List<PieChartSectionData> _buildSections() {
    final total = categoryData.values.reduce((a, b) => a + b);

    return categoryData.entries.map((entry) {
      final percentage = (entry.value / total * 100);
      
      return PieChartSectionData(
        value: entry.value,
        title: '${percentage.toStringAsFixed(1)}%',
        color: entry.key.color,
        radius: 50,
        titleStyle: TextStyle(
          fontSize: 12,
          fontWeight: FontWeight.bold,
          color: Colors.white,
        ),
      );
    }).toList();
  }
}
```

---

### 2. 折线图 - 趋势分析

**示例代码**:
```dart
class TrendLineChart extends StatelessWidget {
  final List<DailyData> data;

  const TrendLineChart({
    Key? key,
    required this.data,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Container(
      height: 200,
      padding: const EdgeInsets.all(16),
      child: LineChart(
        LineChartData(
          gridData: FlGridData(show: true),
          titlesData: FlTitlesData(
            leftTitles: AxisTitles(
              sideTitles: SideTitles(showTitles: true),
            ),
            bottomTitles: AxisTitles(
              sideTitles: SideTitles(
                showTitles: true,
                getTitlesWidget: (value, meta) {
                  return Text('${value.toInt()}日');
                },
              ),
            ),
          ),
          borderData: FlBorderData(show: true),
          lineBarsData: [
            LineChartBarData(
              spots: data.asMap().entries.map((entry) {
                return FlSpot(
                  entry.key.toDouble(),
                  entry.value.amount,
                );
              }).toList(),
              isCurved: true,
              color: Colors.blue,
              barWidth: 3,
              dotData: FlDotData(show: true),
            ),
          ],
        ),
      ),
    );
  }
}

class DailyData {
  final DateTime date;
  final double amount;

  DailyData(this.date, this.amount);
}
```

---

## 最佳实践

### 1. 性能优化
```dart
// 使用 const 构造函数
const Text('标题');

// 避免在 build 中创建对象
final textStyle = TextStyle(...);  // 在类级别定义

// 使用 ListView.builder 而不是 ListView
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) => ItemWidget(items[index]),
)
```

### 2. 代码复用
```dart
// 提取通用组件
class CustomButton extends StatelessWidget {
  final String text;
  final VoidCallback onPressed;
  
  const CustomButton({
    required this.text,
    required this.onPressed,
  });
  
  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: onPressed,
      child: Text(text),
    );
  }
}
```

### 3. 响应式设计
```dart
// 使用 MediaQuery 适配不同屏幕
final screenWidth = MediaQuery.of(context).size.width;
final isTablet = screenWidth > 600;

// 使用 LayoutBuilder
LayoutBuilder(
  builder: (context, constraints) {
    if (constraints.maxWidth > 600) {
      return DesktopLayout();
    }
    return MobileLayout();
  },
)
```

---

*持续更新中...*
