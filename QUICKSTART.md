# Doris Ranger Test - Quick Start Guide

本文档提供快速开始指南，帮助你在 5 分钟内完成 Doris Ranger 测试程序的编译、配置和运行。

## 前提条件

- Java 1.8 或更高版本
- Maven 3.6 或更高版本
- 可访问的 Ranger Admin 服务（或准备测试连接失败的场景）

## 快速开始（3 步）

### 步骤 1: 编译项目

```bash
cd /mnt/disk1/yy/git/doris-ranger-test
./build.sh
```

预期输出：
```
==========================================
Building Doris Ranger Test
==========================================
[INFO] Scanning for projects...
[INFO] Building Doris Ranger Test 1.0-SNAPSHOT
...
[INFO] BUILD SUCCESS
==========================================
Build completed successfully!
==========================================
JAR location: target/doris-ranger-test-1.0-SNAPSHOT-jar-with-dependencies.jar

To run the test program:
  ./run.sh --config config/ranger-doris-security.xml
```

### 步骤 2: 配置 Ranger 连接

```bash
# 复制配置模板
cp config/ranger-doris-security.xml.example config/ranger-doris-security.xml

# 编辑配置文件（根据实际情况修改）
vim config/ranger-doris-security.xml
```

**必须修改的配置项**：

```xml
<!-- 修改为你的 Ranger Admin 地址 -->
<property>
    <name>ranger.plugin.doris.policy.rest.url</name>
    <value>http://YOUR-RANGER-HOST:6080</value>
</property>

<!-- 修改为你在 Ranger 中创建的 Doris 服务名 -->
<property>
    <name>ranger.plugin.doris.service.name</name>
    <value>YOUR-SERVICE-NAME</value>
</property>
```

### 步骤 3: 运行测试

```bash
./run.sh --config config/ranger-doris-security.xml
```

**带参数运行**：

```bash
./run.sh --config config/ranger-doris-security.xml \
         --service-name your-service \
         --test-user admin
```

## 预期输出

### 成功连接到 Ranger 的情况

```
========================================
Doris Ranger Test Program
========================================
Configuration File: config/ranger-doris-security.xml
Service Name: doris
Test User: test_user

Ranger Admin URL: http://your-ranger-host:6080

Initializing Ranger Plugin...
✓ Ranger Plugin initialized

========================================
Doris Ranger Connectivity Test
========================================
Service Name: doris

[TEST 1] Plugin Initialization
  ✓ RangerDorisPlugin created successfully
  ✓ Service name: doris

[TEST 2] Ranger Admin Connection
  ✓ Connected to Ranger Admin
  ✓ Policy Engine initialized: true
  ✓ Policy download successful

[TEST 3] Policy Cache Information
  ✓ Policy version: 5
  ✓ Current time: 2026-02-03 10:30:15
  ! Note: Policy count and cache details require Ranger Admin API access

========================================
Doris Ranger Policy Test
========================================
Test User: test_user
Test Resources: various (GLOBAL, CATALOG, DATABASE, TABLE, COLUMN)

[TEST 1] Global Privilege Check
  Resource: GLOBAL (*)
  Access Type: ADMIN
  Result: DENIED
  Policy ID: -1

[TEST 2] Catalog Privilege Check
  Resource: CATALOG (internal)
  Access Type: SELECT
  Result: ALLOWED
  Policy ID: 101
  Policy Version: 2
  Policy Priority: 0

...

========================================
Summary
========================================
Total Tests: 5
Passed: 5
Failed: 0

Note: To verify complete functionality, you may need to
create corresponding policies in Ranger first.

========================================
Test Completed
========================================
```

### 无法连接到 Ranger 的情况

```
Initializing Ranger Plugin...
✗ Failed to initialize Ranger Plugin
Error: Connection refused

Connectivity test failed. Please check:
  1. Ranger Admin service is running and accessible
  2. Configuration file has correct settings
  3. Network connectivity to Ranger Admin
```

## 常见问题排查

### 1. 编译失败

**问题**: Maven 找不到依赖

**解决方法**:
```bash
# 清理并重新下载依赖
mvn clean
rm -rf ~/.m2/repository/org/apache/ranger
mvn package -DskipTests
```

### 2. 配置文件未找到

**问题**: `Error: Configuration file not found`

**解决方法**:
```bash
# 确保配置文件存在
ls -l config/ranger-doris-security.xml

# 使用绝对路径
./run.sh --config /full/path/to/ranger-doris-security.xml
```

### 3. 连接超时

**问题**: 连接 Ranger Admin 超时

**解决方法**:
1. 检查 Ranger Admin 服务状态
2. 检查网络连接：`curl http://ranger-host:6080`
3. 增加超时时间（在配置文件中）：
```xml
<property>
    <name>ranger.plugin.doris.policy.rest.client.connection.timeoutMs</name>
    <value>300000</value>  <!-- 增加到 5 分钟 -->
</property>
```

### 4. Policy 测试全部返回 DENIED

这是正常现象！需要在 Ranger Admin 中创建相应的 policies。

**解决步骤**:
1. 登录 Ranger Admin Web UI
2. 创建 Doris 服务（如果还没有）
3. 为测试用户添加 policies
4. 等待 30 秒（policy 刷新间隔）
5. 重新运行测试

## 测试场景说明

程序会测试以下 5 种资源类型的权限：

1. **GLOBAL**: `*` - 全局管理权限
2. **CATALOG**: `internal` - Catalog 访问权限
3. **DATABASE**: `internal.test_db` - Database 访问权限
4. **TABLE**: `internal.test_db.test_table` - Table 访问权限
5. **COLUMN**: `internal.test_db.test_table.col1` - Column 访问权限

## 下一步

1. 在 Ranger Admin 中创建测试 policies
2. 使用不同的用户和资源进行测试
3. 验证 policy 的优先级和继承关系
4. 测试 row-level filtering 和 column masking

## 获取帮助

```bash
# 查看命令行帮助
./run.sh --help

# 查看完整文档
cat README.md
```

## 项目目录结构

```
doris-ranger-test/
├── build.sh                    # 编译脚本
├── run.sh                      # 运行脚本
├── pom.xml                     # Maven 配置
├── config/
│   └── ranger-doris-security.xml.example  # 配置模板
├── src/
│   └── main/
│       ├── java/              # Java 源代码
│       └── resources/         # 资源文件
└── target/                    # 编译输出（编译后生成）
    └── doris-ranger-test-1.0-SNAPSHOT-jar-with-dependencies.jar
```

## 许可证

Apache License 2.0
