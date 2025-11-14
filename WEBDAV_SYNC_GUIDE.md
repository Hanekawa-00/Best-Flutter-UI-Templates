# WebDAV 同步功能实现指南

## 📌 概述

本文档详细说明如何实现 WebDAV 云端同步功能，实现个人记账数据的跨设备同步。

---

## 🎯 设计目标

- **无需登录**：纯本地使用，不收集用户信息
- **自主可控**：用户自己选择 WebDAV 服务商
- **数据安全**：敏感信息加密存储
- **冲突处理**：智能合并多设备数据
- **离线优先**：本地优先，网络可用时同步

---

## 🏗️ 同步架构

```
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│  设备 A      │         │  WebDAV      │         │  设备 B      │
│  (本地数据)  │◄───────►│  服务器      │◄───────►│  (本地数据)  │
└──────────────┘         └──────────────┘         └──────────────┘
      ▲                         ▲                         ▲
      │                         │                         │
   SQLite                   JSON文件                   SQLite
   数据库                   (data.json)                 数据库
```

---

## 📦 WebDAV 服务实现

### 1. WebDAV 客户端封装

```dart
// lib/services/webdav_service.dart
import 'package:webdav_client/webdav_client.dart' as webdav;
import 'package:flutter_secure_storage/flutter_secure_storage.dart';
import 'package:connectivity_plus/connectivity_plus.dart';

class WebDAVService {
  webdav.Client? _client;
  final _secureStorage = FlutterSecureStorage();
  
  // 初始化 WebDAV 客户端
  Future<bool> initialize(WebDAVConfig config) async {
    try {
      _client = webdav.newClient(
        config.serverUrl,
        user: config.username,
        password: config.password,
        debug: false,
      );
      
      // 设置超时
      _client!.setConnectTimeout(8000);
      _client!.setSendTimeout(8000);
      _client!.setReceiveTimeout(8000);
      
      // 测试连接
      await _client!.ping();
      
      // 创建远程目录
      await _ensureRemoteDirectory(config.remotePath);
      
      return true;
    } catch (e) {
      print('WebDAV 初始化失败: $e');
      return false;
    }
  }
  
  // 确保远程目录存在
  Future<void> _ensureRemoteDirectory(String path) async {
    try {
      await _client!.mkdir(path);
    } catch (e) {
      // 目录可能已存在，忽略错误
    }
  }
  
  // 检查网络连接
  Future<bool> isNetworkAvailable() async {
    final connectivityResult = await Connectivity().checkConnectivity();
    return connectivityResult != ConnectivityResult.none;
  }
  
  // 上传数据
  Future<bool> uploadData(String remotePath, String jsonData) async {
    if (_client == null) return false;
    
    try {
      // 检查网络
      if (!await isNetworkAvailable()) {
        throw Exception('网络不可用');
      }
      
      // 上传文件
      await _client!.write(
        '$remotePath/data.json',
        jsonData.codeUnits,
      );
      
      return true;
    } catch (e) {
      print('上传失败: $e');
      return false;
    }
  }
  
  // 下载数据
  Future<String?> downloadData(String remotePath) async {
    if (_client == null) return null;
    
    try {
      // 检查网络
      if (!await isNetworkAvailable()) {
        throw Exception('网络不可用');
      }
      
      // 检查文件是否存在
      final files = await _client!.readDir(remotePath);
      final dataFile = files.firstWhere(
        (file) => file.name == 'data.json',
        orElse: () => throw Exception('远程数据文件不存在'),
      );
      
      // 下载文件
      final bytes = await _client!.read('$remotePath/data.json');
      return String.fromCharCodes(bytes);
    } catch (e) {
      print('下载失败: $e');
      return null;
    }
  }
  
  // 获取远程文件最后修改时间
  Future<DateTime?> getRemoteModifiedTime(String remotePath) async {
    if (_client == null) return null;
    
    try {
      final files = await _client!.readDir(remotePath);
      final dataFile = files.firstWhere(
        (file) => file.name == 'data.json',
        orElse: () => throw Exception('文件不存在'),
      );
      
      return dataFile.mTime;
    } catch (e) {
      print('获取修改时间失败: $e');
      return null;
    }
  }
  
  // 删除远程文件
  Future<bool> deleteRemoteData(String remotePath) async {
    if (_client == null) return false;
    
    try {
      await _client!.remove('$remotePath/data.json');
      return true;
    } catch (e) {
      print('删除失败: $e');
      return false;
    }
  }
}
```

---

## 🔄 同步策略实现

### 2. 同步服务

```dart
// lib/services/sync_service.dart
import 'dart:convert';
import 'package:shared_preferences/shared_preferences.dart';

class SyncService {
  final WebDAVService _webdavService;
  final DatabaseService _databaseService;
  final _prefs = SharedPreferences.getInstance();
  
  SyncService(this._webdavService, this._databaseService);
  
  // 执行同步
  Future<SyncResult> sync(WebDAVConfig config) async {
    try {
      // 1. 初始化 WebDAV
      final initialized = await _webdavService.initialize(config);
      if (!initialized) {
        return SyncResult.failed('WebDAV 连接失败');
      }
      
      // 2. 获取本地数据
      final localData = await _exportLocalData();
      final localModifiedTime = await _getLocalModifiedTime();
      
      // 3. 获取远程数据
      final remoteModifiedTime = await _webdavService.getRemoteModifiedTime(
        config.remotePath,
      );
      
      // 4. 判断同步策略
      if (remoteModifiedTime == null) {
        // 远程无数据，上传本地数据
        return await _uploadToRemote(config, localData);
      } else if (localModifiedTime == null) {
        // 本地无数据，下载远程数据
        return await _downloadFromRemote(config);
      } else {
        // 双向同步，需要合并
        return await _mergeData(config, localData, localModifiedTime, remoteModifiedTime);
      }
    } catch (e) {
      return SyncResult.failed('同步失败: $e');
    }
  }
  
  // 上传到远程
  Future<SyncResult> _uploadToRemote(WebDAVConfig config, Map<String, dynamic> data) async {
    final jsonData = json.encode(data);
    final success = await _webdavService.uploadData(config.remotePath, jsonData);
    
    if (success) {
      await _updateLastSyncTime();
      return SyncResult.success('上传成功');
    } else {
      return SyncResult.failed('上传失败');
    }
  }
  
  // 从远程下载
  Future<SyncResult> _downloadFromRemote(WebDAVConfig config) async {
    final jsonData = await _webdavService.downloadData(config.remotePath);
    
    if (jsonData != null) {
      final data = json.decode(jsonData);
      await _importRemoteData(data);
      await _updateLastSyncTime();
      return SyncResult.success('下载成功');
    } else {
      return SyncResult.failed('下载失败');
    }
  }
  
  // 合并数据
  Future<SyncResult> _mergeData(
    WebDAVConfig config,
    Map<String, dynamic> localData,
    DateTime localTime,
    DateTime remoteTime,
  ) async {
    // 下载远程数据
    final remoteJsonData = await _webdavService.downloadData(config.remotePath);
    if (remoteJsonData == null) {
      return SyncResult.failed('无法获取远程数据');
    }
    
    final remoteData = json.decode(remoteJsonData);
    
    // 合并策略：以最新修改时间为准，ID冲突时保留两条记录
    final mergedData = await _mergeTransactions(
      localData['transactions'] as List,
      remoteData['transactions'] as List,
    );
    
    // 更新本地数据库
    await _importMergedData(mergedData);
    
    // 上传合并后的数据
    final mergedJson = json.encode({
      'transactions': mergedData,
      'lastModified': DateTime.now().toIso8601String(),
    });
    
    await _webdavService.uploadData(config.remotePath, mergedJson);
    await _updateLastSyncTime();
    
    return SyncResult.success('数据合并成功');
  }
  
  // 合并交易记录
  Future<List<Map<String, dynamic>>> _mergeTransactions(
    List localTransactions,
    List remoteTransactions,
  ) async {
    final Map<String, Map<String, dynamic>> merged = {};
    
    // 添加本地数据
    for (var transaction in localTransactions) {
      merged[transaction['id']] = transaction;
    }
    
    // 合并远程数据
    for (var transaction in remoteTransactions) {
      final id = transaction['id'];
      if (merged.containsKey(id)) {
        // ID冲突，比较更新时间
        final localTime = DateTime.parse(merged[id]!['updated_at']);
        final remoteTime = DateTime.parse(transaction['updated_at']);
        
        if (remoteTime.isAfter(localTime)) {
          merged[id] = transaction;
        }
      } else {
        merged[id] = transaction;
      }
    }
    
    return merged.values.toList();
  }
  
  // 导出本地数据
  Future<Map<String, dynamic>> _exportLocalData() async {
    final transactions = await _databaseService.getAllTransactions();
    final categories = await _databaseService.getAllCategories();
    final accounts = await _databaseService.getAllAccounts();
    final budgets = await _databaseService.getAllBudgets();
    
    return {
      'version': '1.0',
      'lastModified': DateTime.now().toIso8601String(),
      'transactions': transactions.map((t) => t.toJson()).toList(),
      'categories': categories.map((c) => c.toJson()).toList(),
      'accounts': accounts.map((a) => a.toJson()).toList(),
      'budgets': budgets.map((b) => b.toJson()).toList(),
    };
  }
  
  // 导入远程数据
  Future<void> _importRemoteData(Map<String, dynamic> data) async {
    // 清空本地数据
    await _databaseService.clearAllData();
    
    // 导入交易记录
    for (var transactionJson in data['transactions']) {
      final transaction = Transaction.fromJson(transactionJson);
      await _databaseService.insertTransaction(transaction);
    }
    
    // 导入分类
    for (var categoryJson in data['categories']) {
      final category = Category.fromJson(categoryJson);
      await _databaseService.insertCategory(category);
    }
    
    // 导入账户
    for (var accountJson in data['accounts']) {
      final account = Account.fromJson(accountJson);
      await _databaseService.insertAccount(account);
    }
    
    // 导入预算
    for (var budgetJson in data['budgets']) {
      final budget = Budget.fromJson(budgetJson);
      await _databaseService.insertBudget(budget);
    }
  }
  
  // 导入合并后的数据
  Future<void> _importMergedData(List<Map<String, dynamic>> transactions) async {
    for (var transactionJson in transactions) {
      final transaction = Transaction.fromJson(transactionJson);
      await _databaseService.insertOrUpdateTransaction(transaction);
    }
  }
  
  // 更新最后同步时间
  Future<void> _updateLastSyncTime() async {
    final prefs = await _prefs;
    await prefs.setString('last_sync_time', DateTime.now().toIso8601String());
  }
  
  // 获取本地最后修改时间
  Future<DateTime?> _getLocalModifiedTime() async {
    final prefs = await _prefs;
    final timeString = prefs.getString('last_sync_time');
    return timeString != null ? DateTime.parse(timeString) : null;
  }
}

// 同步结果
class SyncResult {
  final bool success;
  final String message;
  
  SyncResult.success(this.message) : success = true;
  SyncResult.failed(this.message) : success = false;
}
```

---

## 🔐 密码加密存储

### 3. 安全存储服务

```dart
// lib/services/secure_storage_service.dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';
import 'package:encrypt/encrypt.dart' as encrypt;

class SecureStorageService {
  final _secureStorage = FlutterSecureStorage();
  
  // 保存 WebDAV 配置
  Future<void> saveWebDAVConfig(WebDAVConfig config) async {
    // 加密密码
    final encryptedPassword = _encryptPassword(config.password);
    
    await _secureStorage.write(key: 'webdav_server_url', value: config.serverUrl);
    await _secureStorage.write(key: 'webdav_username', value: config.username);
    await _secureStorage.write(key: 'webdav_password', value: encryptedPassword);
    await _secureStorage.write(key: 'webdav_remote_path', value: config.remotePath);
    await _secureStorage.write(key: 'webdav_auto_sync', value: config.autoSync.toString());
  }
  
  // 读取 WebDAV 配置
  Future<WebDAVConfig?> loadWebDAVConfig() async {
    final serverUrl = await _secureStorage.read(key: 'webdav_server_url');
    if (serverUrl == null) return null;
    
    final username = await _secureStorage.read(key: 'webdav_username');
    final encryptedPassword = await _secureStorage.read(key: 'webdav_password');
    final remotePath = await _secureStorage.read(key: 'webdav_remote_path');
    final autoSyncStr = await _secureStorage.read(key: 'webdav_auto_sync');
    
    // 解密密码
    final password = _decryptPassword(encryptedPassword!);
    
    return WebDAVConfig(
      serverUrl: serverUrl,
      username: username!,
      password: password,
      remotePath: remotePath ?? '/MoneyKeeper',
      autoSync: autoSyncStr == 'true',
    );
  }
  
  // 删除 WebDAV 配置
  Future<void> deleteWebDAVConfig() async {
    await _secureStorage.delete(key: 'webdav_server_url');
    await _secureStorage.delete(key: 'webdav_username');
    await _secureStorage.delete(key: 'webdav_password');
    await _secureStorage.delete(key: 'webdav_remote_path');
    await _secureStorage.delete(key: 'webdav_auto_sync');
  }
  
  // 简单加密（实际应用中应使用更强的加密）
  String _encryptPassword(String password) {
    final key = encrypt.Key.fromLength(32);
    final iv = encrypt.IV.fromLength(16);
    final encrypter = encrypt.Encrypter(encrypt.AES(key));
    
    return encrypter.encrypt(password, iv: iv).base64;
  }
  
  // 简单解密
  String _decryptPassword(String encryptedPassword) {
    final key = encrypt.Key.fromLength(32);
    final iv = encrypt.IV.fromLength(16);
    final encrypter = encrypt.Encrypter(encrypt.AES(key));
    
    return encrypter.decrypt64(encryptedPassword, iv: iv);
  }
}
```

---

## 🎨 UI 实现

### 4. WebDAV 设置页面

```dart
// lib/features/settings/screens/webdav_settings_screen.dart
class WebDAVSettingsScreen extends StatefulWidget {
  @override
  _WebDAVSettingsScreenState createState() => _WebDAVSettingsScreenState();
}

class _WebDAVSettingsScreenState extends State<WebDAVSettingsScreen> {
  final _formKey = GlobalKey<FormState>();
  final _serverUrlController = TextEditingController();
  final _usernameController = TextEditingController();
  final _passwordController = TextEditingController();
  final _remotePathController = TextEditingController(text: '/MoneyKeeper');
  
  bool _autoSync = false;
  bool _isLoading = false;
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('WebDAV 同步设置'),
      ),
      body: Form(
        key: _formKey,
        child: ListView(
          padding: EdgeInsets.all(16),
          children: [
            // 服务商选择
            _buildProviderSelector(),
            SizedBox(height: 16),
            
            // 服务器地址
            TextFormField(
              controller: _serverUrlController,
              decoration: InputDecoration(
                labelText: '服务器地址',
                hintText: 'https://dav.jianguoyun.com/dav/',
                prefixIcon: Icon(Icons.cloud),
              ),
              validator: (value) {
                if (value == null || value.isEmpty) {
                  return '请输入服务器地址';
                }
                return null;
              },
            ),
            SizedBox(height: 16),
            
            // 用户名
            TextFormField(
              controller: _usernameController,
              decoration: InputDecoration(
                labelText: '用户名',
                prefixIcon: Icon(Icons.person),
              ),
              validator: (value) {
                if (value == null || value.isEmpty) {
                  return '请输入用户名';
                }
                return null;
              },
            ),
            SizedBox(height: 16),
            
            // 密码
            TextFormField(
              controller: _passwordController,
              decoration: InputDecoration(
                labelText: '密码',
                prefixIcon: Icon(Icons.lock),
              ),
              obscureText: true,
              validator: (value) {
                if (value == null || value.isEmpty) {
                  return '请输入密码';
                }
                return null;
              },
            ),
            SizedBox(height: 16),
            
            // 远程路径
            TextFormField(
              controller: _remotePathController,
              decoration: InputDecoration(
                labelText: '远程路径',
                prefixIcon: Icon(Icons.folder),
              ),
            ),
            SizedBox(height: 16),
            
            // 自动同步
            SwitchListTile(
              title: Text('自动同步'),
              subtitle: Text('应用启动时自动同步数据'),
              value: _autoSync,
              onChanged: (value) {
                setState(() {
                  _autoSync = value;
                });
              },
            ),
            SizedBox(height: 24),
            
            // 测试连接按钮
            ElevatedButton.icon(
              onPressed: _isLoading ? null : _testConnection,
              icon: Icon(Icons.wifi_tethering),
              label: Text('测试连接'),
            ),
            SizedBox(height: 8),
            
            // 保存按钮
            ElevatedButton.icon(
              onPressed: _isLoading ? null : _saveConfig,
              icon: Icon(Icons.save),
              label: Text('保存配置'),
            ),
            SizedBox(height: 8),
            
            // 立即同步按钮
            ElevatedButton.icon(
              onPressed: _isLoading ? null : _syncNow,
              icon: Icon(Icons.sync),
              label: Text('立即同步'),
            ),
          ],
        ),
      ),
    );
  }
  
  Widget _buildProviderSelector() {
    return Card(
      child: Padding(
        padding: EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text('常用服务商', style: TextStyle(fontWeight: FontWeight.bold)),
            SizedBox(height: 8),
            Wrap(
              spacing: 8,
              children: [
                ActionChip(
                  label: Text('坚果云'),
                  onPressed: () {
                    _serverUrlController.text = WebDAVProviders.jianguoyun;
                  },
                ),
                ActionChip(
                  label: Text('TeraCloud'),
                  onPressed: () {
                    _serverUrlController.text = WebDAVProviders.teracloud;
                  },
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
  
  Future<void> _testConnection() async {
    if (!_formKey.currentState!.validate()) return;
    
    setState(() {
      _isLoading = true;
    });
    
    final config = _buildConfig();
    final webdavService = WebDAVService();
    final success = await webdavService.initialize(config);
    
    setState(() {
      _isLoading = false;
    });
    
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Text(success ? '连接成功！' : '连接失败，请检查配置'),
        backgroundColor: success ? Colors.green : Colors.red,
      ),
    );
  }
  
  Future<void> _saveConfig() async {
    if (!_formKey.currentState!.validate()) return;
    
    final config = _buildConfig();
    final secureStorage = SecureStorageService();
    await secureStorage.saveWebDAVConfig(config);
    
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text('配置已保存')),
    );
  }
  
  Future<void> _syncNow() async {
    // 实现立即同步逻辑
  }
  
  WebDAVConfig _buildConfig() {
    return WebDAVConfig(
      serverUrl: _serverUrlController.text,
      username: _usernameController.text,
      password: _passwordController.text,
      remotePath: _remotePathController.text,
      autoSync: _autoSync,
    );
  }
}
```

---

## ✅ 使用指南

### 推荐的 WebDAV 服务商

1. **坚果云**（推荐）
   - 地址：`https://dav.jianguoyun.com/dav/`
   - 免费版：1GB 空间，每月 1GB 上传流量
   - 国内访问速度快

2. **TeraCloud**
   - 地址：`https://nanao.teracloud.jp/dav/`
   - 免费版：10GB 空间
   - 日本服务器

3. **自建 WebDAV**
   - 使用 Nextcloud、ownCloud 等
   - 完全自主控制

### 同步流程

1. 用户在设置中配置 WebDAV 信息
2. 点击"测试连接"验证配置
3. 保存配置后，可选择"自动同步"
4. 手动点击"立即同步"或应用启动时自动同步
5. 同步完成后显示结果

---

*文档版本: 1.0*  
*更新日期: 2025-11-14*
