# Android APK 逆向分析工具集

## 项目简介

这是一个专门用于 Android APK 逆向工程的工具集合，旨在研究和解决遗留工程的代码还原问题。本项目整合了多个业界主流的 APK 分析工具，为 Android 应用程序的安全研究、代码审计和二次开发提供完整的解决方案。

## 工具概览

### 🔧 核心工具

| 工具 | 版本 | 用途 | 特点 |
|------|------|------|------|
| **JADX** | 1.5.3 | Dex 到 Java 反编译 | 支持 GUI 界面，功能强大 |
| **Apktool** | 2.12.0 | APK 资源反编译/回编译 | 处理 AndroidManifest.xml 和资源文件 |
| **dex2jar** | v2.4 | DEX 转换为 JAR | 命令行工具，批量处理 |
| **JD-GUI** | 1.6.6 | Java 源码查看器 | 轻量级 GUI 工具 |
| **Smali/Baksmali** | 3.0.9 | Smali 汇编/反汇编 | 底层字节码分析 |

## 工具详细说明

### 1. JADX - 主要反编译工具

**JADX** 是本项目的核心工具，提供最全面的 APK 分析功能。

#### 快速启动
```bash
# GUI 模式
jadx-gui.bat

# 命令行模式
jadx -d output_dir target.apk
```

#### 主要特性
- 🎯 支持 APK、DEX、AAR、AAB、ZIP 等多种格式
- 🔍 内置反混淆器
- 📊 语法高亮显示
- 🔗 跳转声明和查找引用
- 🔎 全文搜索功能
- 🐛 Smali 调试器支持

#### 常用命令示例
```bash
# 基础反编译
jadx -d output app.apk

# 仅反编译源码，不处理资源
jadx --no-res -d output app.apk

# 导出为 Gradle 项目
jadx --export-gradle -d output app.apk

# 启用反混淆
jadx --deobf -d output app.apk

# 设置线程数（提高处理速度）
jadx --threads-count 8 -d output app.apk
```

### 2. Apktool - 资源处理工具

用于处理 APK 的资源文件和清单文件。

#### 基础使用
```bash
# 反编译 APK
apktool d target.apk -o output_folder

# 回编译 APK
apktool b output_folder -o new.apk

# 仅处理主类（解决某些兼容性问题）
apktool d --only-main-classes target.apk
```

#### 常见问题解决
- **反编译错误**: 添加 `--only-main-classes` 参数
- **编码问题**: 确保系统使用 UTF-8 编码
- **内存不足**: 调整 JVM 堆内存大小

### 3. dex2jar - DEX 转换工具

将 DEX 文件转换为 JAR 文件，便于使用 Java 反编译器分析。

#### 使用方法
```bash
# 进入 dex-tools 目录
cd dex-tools/dex-tools-v2.4

# 转换 APK 为 JAR
d2j-dex2jar -f target.apk

# 转换 DEX 文件
d2j-dex2jar classes.dex
```

### 4. JD-GUI - 源码查看器

轻量级的 Java 源码查看工具，适合快速浏览反编译后的代码。

#### 启动方式
```bash
# 使用批处理文件
"打开 jd-gui.bat"

# 或手动启动
java -jar jd-gui-1.6.6.jar
```

### 5. Smali/Baksmali - 字节码工具

用于底层的 Smali 字节码分析和修改。

#### 基础命令
```bash
# 反汇编 DEX 为 Smali
java -jar baksmali-3.0.9.jar classes.dex

# 汇编 Smali 为 DEX
java -jar smali-3.0.9.jar output_dir
```

## 工作流程建议

### 🔍 完整分析流程

1. **初步分析**
   ```bash
   # 使用 JADX GUI 快速查看
   jadx-gui target.apk
   ```

2. **资源提取**
   ```bash
   # 使用 Apktool 提取资源
   apktool d target.apk -o resources_output
   ```

3. **代码反编译**
   ```bash
   # 完整反编译
   jadx --deobf --export-gradle -d full_output target.apk
   ```

4. **深度分析**
   ```bash
   # 如需字节码级别分析
   d2j-dex2jar target.apk
   # 然后使用 JD-GUI 查看 JAR 文件
   ```

### 🛠️ 代码修改流程

1. **反编译获取源码**
2. **使用 Apktool 修改资源**
3. **修改 Smali 代码（如需要）**
4. **回编译 APK**
5. **签名和测试**

## 项目结构

```
decompose/
├── jadx-1.5.3/              # JADX 反编译器
│   ├── bin/                 # 可执行文件
│   └── lib/                 # 库文件
├── apktool/                 # Apktool 资源工具
│   ├── apktool_2.12.0.jar   # 主程序
│   ├── apktool.bat          # Windows 启动脚本
│   └── scripts/             # 各平台脚本
├── dex-tools/               # dex2jar 工具集
│   └── dex-tools-v2.4/      # 主程序目录
├── jd-gui/                  # JD-GUI 源码查看器
│   ├── jd-gui-1.6.6.jar     # 主程序
│   └── 打开 jd-gui.bat       # 启动脚本
├── smali-3.0.9.jar          # Smali 汇编器
├── baksmali-3.0.9.jar       # Smali 反汇编器
└── claude.md               # 本文档
```

## 环境要求

- **Java**: JDK 11 或更高版本（推荐 64 位）
- **操作系统**: Windows 10/11, macOS, Linux
- **内存**: 建议 4GB 以上 RAM
- **磁盘空间**: 至少 2GB 可用空间

## 最佳实践

### 🎯 性能优化
- 使用多线程处理: `--threads-count 8`
- 大型项目建议分批处理
- 定期清理临时文件和缓存

### 🔒 安全注意事项
- 仅在授权范围内进行逆向分析
- 遵守相关法律法规
- 不要分发或修改受版权保护的代码

### 📝 文档建议
- 记录分析过程和发现
- 保存重要的配置和映射文件
- 建立版本控制和备份机制

## 常见问题

### Q: 反编译失败或出错
A: 尝试以下解决方案：
- 使用 `--only-main-classes` 参数
- 检查 APK 文件完整性
- 更新工具到最新版本

### Q: 内存不足错误
A: 增加 JVM 堆内存：
```bash
java -Xmx4g -jar jadx-1.5.3-all.jar target.apk
```

### Q: 中文字符显示异常
A: 确保使用 UTF-8 编码：
```bash
-Dfile.encoding=UTF8
```

## 更新日志

- **v1.0**: 初始版本，整合基础工具集
- 工具版本定期更新，跟随上游项目

## 贡献指南

欢迎提交问题报告和改进建议：
1. 详细描述遇到的问题
2. 提供复现步骤
3. 包含系统环境信息
4. 附上相关日志文件

## 许可证

本项目遵循各工具的原有许可证：
- JADX: Apache 2.0
- Apktool: Apache 2.0
- dex2jar: Apache 2.0
- JD-GUI: GPL v3

## 联系方式

如有问题或建议，请通过项目仓库提交 Issue。

---

**⚠️ 免责声明**: 本工具集仅用于合法的安全研究和学习目的。使用者应确保遵守当地法律法规，不得用于任何非法活动。