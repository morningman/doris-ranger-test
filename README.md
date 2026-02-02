# Doris Ranger Test Program

独立的测试程序，用于快速验证 Doris Ranger 服务的连通性和 policy 获取功能。

## 功能特性

- **连通性测试**: 验证 Ranger Admin 服务是否可达
- **Plugin 初始化测试**: 检查 RangerDorisPlugin 是否正确初始化
- **Policy 获取测试**: 测试不同资源层级的权限检查
- **详细输出**: 显示 policy ID、版本、优先级等详细信息

## 项目结构

```
doris-ranger-test/
├── pom.xml                         # Maven 配置文件
├── src/
│   └── main/
│       ├── java/
│       │   └── org/apache/doris/ranger/test/
│       │       ├── DorisRangerTester.java      # 主测试类
│       │       ├── RangerConnectionTest.java   # 连通性测试
│       │       ├── RangerPolicyTest.java       # Policy 测试
│       │       ├── DorisObjectType.java        # 对象类型枚举
│       │       ├── DorisAccessType.java        # 访问类型枚举
│       │       ├── RangerDorisResource.java    # 资源定义类
│       │       └── RangerDorisPlugin.java      # Ranger 插件类
│       └── resources/
│           ├── ranger-doris-security.xml.template  # Ranger 配置模板
│           └── log4j2.xml                          # 日志配置
├── config/
│   └── ranger-doris-security.xml.example       # 配置示例
├── build.sh                        # 编译脚本
├── run.sh                          # 运行脚本
└── README.md                       # 使用说明
```

## 快速开始

### 1. 编译项目

```bash
cd doris-ranger-test
./build.sh
```

### 2. 配置 Ranger 连接

复制配置模板并编辑：

```bash
cp config/ranger-doris-security.xml.example config/ranger-doris-security.xml
vim config/ranger-doris-security.xml
```

修改以下关键配置项：

```xml
<!-- Ranger Admin 服务地址 -->
<property>
    <name>ranger.plugin.doris.policy.rest.url</name>
    <value>http://your-ranger-admin-host:6080</value>
</property>

<!-- Ranger 服务名称 -->
<property>
    <name>ranger.plugin.doris.service.name</name>
    <value>your-doris-service-name</value>
</property>
```

### 3. 运行测试

```bash
./run.sh --config config/ranger-doris-security.xml
```

#### 带参数运行

```bash
# 指定服务名称和测试用户
./run.sh --config config/ranger-doris-security.xml \
         --service-name doris \
         --test-user admin
```

## 命令行参数

### run.sh 参数

| 参数 | 说明 | 必需 | 默认值 |
|------|------|------|--------|
| `--config <file>` | Ranger 配置文件路径 | 是 | - |
| `--service-name <name>` | Ranger 服务名称 | 否 | doris |
| `--test-user <user>` | 测试用户名 | 否 | test_user |
| `--help, -h` | 显示帮助信息 | 否 | - |

## 配置文件说明

### ranger-doris-security.xml 关键配置项

```xml
<!-- Ranger Admin REST API 地址 -->
<property>
    <name>ranger.plugin.doris.policy.rest.url</name>
    <value>http://localhost:6080</value>
</property>

<!-- Doris 服务名称（需要与 Ranger Admin 中配置的服务名一致） -->
<property>
    <name>ranger.plugin.doris.service.name</name>
    <value>doris</value>
</property>

<!-- 策略刷新间隔（毫秒） -->
<property>
    <name>ranger.plugin.doris.policy.pollIntervalMs</name>
    <value>30000</value>
</property>

<!-- 策略缓存目录 -->
<property>
    <name>ranger.plugin.doris.policy.cache.dir</name>
    <value>/tmp/ranger-doris-cache</value>
</property>

<!-- 连接超时时间（毫秒） -->
<property>
    <name>ranger.plugin.doris.policy.rest.client.connection.timeoutMs</name>
    <value>120000</value>
</property>

<!-- 读取超时时间（毫秒） -->
<property>
    <name>ranger.plugin.doris.policy.rest.client.read.timeoutMs</name>
    <value>30000</value>
</property>
```

## 测试内容

### 1. 连通性测试

- Plugin 初始化检查
- Ranger Admin 连接检查
- Policy Engine 状态检查
- Policy 版本信息

### 2. Policy 测试

测试以下资源层级的权限检查：

- **GLOBAL**: 全局权限（如 ADMIN）
- **CATALOG**: Catalog 级别权限（如 internal）
- **DATABASE**: Database 级别权限（如 internal.test_db）
- **TABLE**: Table 级别权限（如 internal.test_db.test_table）
- **COLUMN**: Column 级别权限（如 internal.test_db.test_table.col1）

## 输出示例

### 成功连接示例

```
========================================
Doris Ranger Test Program
========================================
Configuration File: /path/to/ranger-doris-security.xml
Service Name: doris
Test User: test_user

Ranger Admin URL: http://localhost:6080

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
  Policy Priority: NORMAL

...

========================================
Summary
========================================
Total Tests: 5
Passed: 5
Failed: 0

Note: To verify complete functionality, you may need to
create corresponding policies in Ranger first.
```

## 故障排查

### 问题 1: 无法连接到 Ranger Admin

**症状**:
```
✗ Policy Engine is null
! This may indicate connection issues with Ranger Admin
```

**解决方法**:
1. 检查 Ranger Admin 服务是否运行: `curl http://ranger-host:6080`
2. 检查配置文件中的 URL 是否正确
3. 检查网络连接和防火墙设置
4. 检查 Ranger Admin 日志

### 问题 2: 配置文件未找到

**症状**:
```
Error: Configuration file not found: xxx
```

**解决方法**:
1. 确认配置文件路径正确
2. 使用绝对路径或相对于运行目录的路径
3. 确认配置文件存在且可读

### 问题 3: Policy 测试全部返回 DENIED

**症状**:
```
Result: DENIED
Policy ID: -1
```

**解决方法**:
1. 在 Ranger Admin 中创建相应的 policies
2. 确认服务名称与 Ranger 中的服务名称一致
3. 确认测试用户在 Ranger policies 中有对应权限
4. 等待 policy 刷新（默认 30 秒）

## 依赖版本

- Java: 1.8+
- Maven: 3.6+
- Ranger: 2.4.0
- Hadoop: 3.3.4
- Log4j: 2.17.1

## Maven 依赖

主要依赖：
- `org.apache.ranger:ranger-plugins-common:2.4.0`
- `org.apache.hadoop:hadoop-common:3.3.4`
- `org.apache.logging.log4j:log4j-core:2.17.1`

## 开发说明

### 添加新的测试场景

1. 在 `RangerPolicyTest.java` 中添加新的测试方法
2. 使用 `testAccessRequest()` 方法构造测试请求
3. 重新编译并运行测试

### 修改日志级别

编辑 `src/main/resources/log4j2.xml`:

```xml
<!-- 调整 Ranger 日志级别为 debug -->
<Logger name="org.apache.ranger" level="debug" additivity="false">
    <AppenderRef ref="Console"/>
</Logger>
```

## 限制和注意事项

1. 本程序仅用于测试目的，不适合生产环境
2. 不支持 SSL/TLS 连接（可通过配置文件添加）
3. 不支持 Kerberos 认证（需要额外配置）
4. 测试结果依赖于 Ranger Admin 中的 policy 配置

## 许可证

Licensed under the Apache License, Version 2.0

## 相关资源

- [Apache Ranger 官方文档](https://ranger.apache.org/)
- [Apache Doris 官方文档](https://doris.apache.org/)
- [Ranger Plugin 开发指南](https://ranger.apache.org/developer-guide.html)

## 联系方式

如有问题或建议，请提交 issue。
