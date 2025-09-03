# Design Document

## Overview

游戏自动化框架是一个基于机器视觉的智能自动化平台，采用模块化架构设计，通过OpenCV和YOLO技术实现游戏画面识别，结合键鼠自动化技术完成游戏任务的自动执行。系统设计遵循单一职责原则，采用插件化架构支持扩展，并严格遵循Windows 11 + Git Bash环境规范。

## Steering Document Alignment

### Technical Standards (tech.md)
由于项目尚未建立技术标准文档，本设计将遵循以下技术原则：
- 使用Python作为主要开发语言，配合Conda环境管理
- 采用FastAPI构建RESTful API服务
- 使用SQLite作为轻量级数据存储方案
- 遵循Windows 11 + Git Bash环境约束，禁用Linux特有命令

### Project Structure (structure.md)
按照项目指导原则，实现将遵循以下组织结构：
- 单文件不超过400行代码
- 模块化设计，每个文件承担单一职责
- 使用正斜杠路径格式，支持Git Bash环境
- 配置文件采用JSON/YAML格式，便于跨平台兼容

## Code Reuse Analysis

### Existing Components to Leverage
由于这是新项目，暂无现有组件可重用，但设计时将考虑以下通用组件的创建：
- **配置管理器**: 统一管理系统配置、用户设置和模板配置
- **日志系统**: 提供结构化日志记录，支持不同级别和输出格式
- **事件系统**: 实现发布-订阅模式，支持模块间松耦合通信
- **插件管理器**: 支持动态加载和卸载插件，提供安全的执行环境

### Integration Points
- **系统API**: 与Windows系统API集成，实现屏幕捕获和键鼠控制
- **文件系统**: 与本地文件系统集成，管理模板、配置和日志文件
- **进程管理**: 与游戏进程集成，实现窗口识别和焦点管理
- **网络服务**: 提供HTTP API接口，支持远程控制和状态监控

## Architecture

系统采用分层架构设计，结合插件化模式，确保高内聚低耦合。核心架构包括表示层、业务逻辑层、数据访问层和基础设施层。

### Modular Design Principles
- **Single File Responsibility**: 视觉识别、自动化执行、配置管理、插件系统各自独立
- **Component Isolation**: OpenCV处理器、YOLO检测器、键鼠控制器等组件完全隔离
- **Service Layer Separation**: 清晰分离数据访问、业务逻辑和用户界面层
- **Utility Modularity**: 工具类按功能域拆分，如图像处理、文件操作、系统调用等

```mermaid
graph TD
    subgraph "表示层 (Presentation Layer)"
        UI[Web界面]
        API[REST API]
        CLI[命令行接口]
    end
    
    subgraph "业务逻辑层 (Business Logic Layer)"
        TM[任务管理器]
        VM[视觉识别管理器]
        AM[自动化执行管理器]
        PM[插件管理器]
        CM[配置管理器]
    end
    
    subgraph "核心服务层 (Core Services Layer)"
        VS[视觉识别服务]
        AS[自动化服务]
        TS[任务调度服务]
        LS[日志服务]
        ES[事件服务]
    end
    
    subgraph "数据访问层 (Data Access Layer)"
        CR[配置仓储]
        TR[模板仓储]
        LR[日志仓储]
        SR[状态仓储]
    end
    
    subgraph "基础设施层 (Infrastructure Layer)"
        CV[OpenCV引擎]
        YL[YOLO检测器]
        KC[键鼠控制器]
        SC[屏幕捕获器]
        FS[文件系统]
        DB[(SQLite数据库)]
    end
    
    UI --> TM
    API --> TM
    CLI --> TM
    
    TM --> VM
    TM --> AM
    TM --> PM
    TM --> CM
    
    VM --> VS
    AM --> AS
    TM --> TS
    
    VS --> CV
    VS --> YL
    AS --> KC
    VS --> SC
    
    CM --> CR
    VM --> TR
    LS --> LR
    TS --> SR
    
    CR --> FS
    TR --> FS
    LR --> DB
    SR --> DB
```

## Components and Interfaces

### 视觉识别管理器 (VisionManager)
- **Purpose:** 统一管理所有视觉识别相关功能，包括模板匹配、目标检测和结果处理
- **Interfaces:** 
  - `detect_template(template_path, threshold)` - 模板匹配检测
  - `detect_objects(model_path, confidence)` - YOLO目标检测
  - `capture_screen(region)` - 屏幕区域捕获
  - `get_detection_results()` - 获取检测结果
- **Dependencies:** OpenCV引擎、YOLO检测器、屏幕捕获器
- **Reuses:** 配置管理器获取检测参数，日志服务记录检测过程

### 自动化执行管理器 (AutomationManager)
- **Purpose:** 管理所有自动化操作的执行，包括鼠标、键盘操作和延迟控制
- **Interfaces:**
  - `click(x, y, button, delay)` - 鼠标点击操作
  - `key_press(key, modifiers, delay)` - 键盘按键操作
  - `drag(start_x, start_y, end_x, end_y, delay)` - 鼠标拖拽操作
  - `type_text(text, delay_per_char)` - 文本输入操作
- **Dependencies:** 键鼠控制器、任务调度服务
- **Reuses:** 配置管理器获取操作参数，事件服务发布操作事件

### 任务管理器 (TaskManager)
- **Purpose:** 管理自动化任务的创建、执行、暂停和停止，支持复杂的任务流程控制
- **Interfaces:**
  - `create_task(task_config)` - 创建新任务
  - `start_task(task_id)` - 启动任务执行
  - `pause_task(task_id)` - 暂停任务执行
  - `stop_task(task_id)` - 停止任务执行
  - `get_task_status(task_id)` - 获取任务状态
- **Dependencies:** 视觉识别管理器、自动化执行管理器、任务调度服务
- **Reuses:** 配置管理器加载任务配置，日志服务记录任务执行过程

### 插件管理器 (PluginManager)
- **Purpose:** 管理插件的加载、卸载和执行，提供安全的插件运行环境
- **Interfaces:**
  - `load_plugin(plugin_path)` - 加载插件
  - `unload_plugin(plugin_id)` - 卸载插件
  - `execute_plugin(plugin_id, params)` - 执行插件功能
  - `list_plugins()` - 列出已加载插件
- **Dependencies:** 文件系统、事件服务
- **Reuses:** 配置管理器管理插件配置，日志服务记录插件操作

### 配置管理器 (ConfigManager)
- **Purpose:** 统一管理系统配置、用户设置和模板配置，支持配置的持久化和热更新
- **Interfaces:**
  - `get_config(key, default)` - 获取配置值
  - `set_config(key, value)` - 设置配置值
  - `load_template(template_name)` - 加载模板配置
  - `save_template(template_name, config)` - 保存模板配置
- **Dependencies:** 文件系统、配置仓储
- **Reuses:** 事件服务通知配置变更，日志服务记录配置操作

## Data Models

### 任务配置模型 (TaskConfig)
```python
class TaskConfig:
    id: str                    # 任务唯一标识符
    name: str                  # 任务名称
    description: str           # 任务描述
    game_window: str           # 目标游戏窗口标题
    steps: List[TaskStep]      # 任务步骤列表
    conditions: List[Condition] # 执行条件
    settings: TaskSettings     # 任务设置
    created_at: datetime       # 创建时间
    updated_at: datetime       # 更新时间
```

### 任务步骤模型 (TaskStep)
```python
class TaskStep:
    id: str                    # 步骤唯一标识符
    type: StepType            # 步骤类型（视觉识别/自动化操作/延迟等待）
    parameters: Dict[str, Any] # 步骤参数
    conditions: List[Condition] # 执行条件
    retry_count: int          # 重试次数
    timeout: int              # 超时时间（毫秒）
    next_step: Optional[str]  # 下一步骤ID
```

### 视觉识别结果模型 (DetectionResult)
```python
class DetectionResult:
    id: str                    # 结果唯一标识符
    template_name: str         # 模板名称
    confidence: float          # 置信度分数
    position: Tuple[int, int]  # 检测位置坐标
    bounding_box: Tuple[int, int, int, int] # 边界框坐标
    timestamp: datetime        # 检测时间
    screenshot_path: str       # 截图文件路径
```

### 插件信息模型 (PluginInfo)
```python
class PluginInfo:
    id: str                    # 插件唯一标识符
    name: str                  # 插件名称
    version: str               # 插件版本
    description: str           # 插件描述
    author: str                # 插件作者
    entry_point: str           # 入口函数
    permissions: List[str]     # 所需权限
    status: PluginStatus       # 插件状态
    loaded_at: datetime        # 加载时间
```

## Error Handling

### 错误场景处理

1. **视觉识别失败**
   - **Handling:** 记录失败原因，降低置信度阈值重试，超过最大重试次数后跳过或停止任务
   - **User Impact:** 显示识别失败提示，提供手动调整建议和重新配置选项

2. **自动化操作失败**
   - **Handling:** 检查目标窗口状态，验证坐标有效性，记录失败日志并支持重试机制
   - **User Impact:** 显示操作失败原因，提供操作录制和坐标校准工具

3. **游戏窗口丢失**
   - **Handling:** 自动搜索匹配的游戏窗口，暂停任务执行直到窗口恢复，记录窗口状态变化
   - **User Impact:** 显示窗口丢失警告，提供窗口重新绑定功能

4. **插件执行异常**
   - **Handling:** 隔离插件错误，防止影响主程序，记录异常堆栈信息，自动卸载有问题的插件
   - **User Impact:** 显示插件错误详情，提供插件禁用和重新加载选项

5. **配置文件损坏**
   - **Handling:** 自动备份配置文件，检测到损坏时恢复备份，提供配置重置功能
   - **User Impact:** 显示配置恢复提示，提供配置导入导出功能

6. **系统资源不足**
   - **Handling:** 监控CPU和内存使用率，超过阈值时自动降低处理频率，释放不必要的资源
   - **User Impact:** 显示资源使用警告，提供性能优化建议

## Testing Strategy

### Unit Testing
- **测试框架**: 使用pytest进行单元测试，配合pytest-mock进行依赖模拟
- **核心组件测试**:
  - 视觉识别算法的准确性和性能测试
  - 自动化操作的精确性和时序测试
  - 配置管理的数据完整性测试
  - 插件系统的安全性和隔离性测试
- **测试覆盖率**: 目标代码覆盖率 > 80%，关键业务逻辑覆盖率 > 95%

### Integration Testing
- **测试方法**: 使用Docker容器模拟Windows环境，配合虚拟显示器进行集成测试
- **关键流程测试**:
  - 完整的任务创建到执行流程测试
  - 视觉识别与自动化操作的协调测试
  - 插件加载和API调用的集成测试
  - 错误恢复和异常处理的集成测试
- **性能测试**: 验证系统在不同负载下的响应时间和资源占用

### End-to-End Testing
- **测试环境**: 在真实Windows 11环境中使用实际游戏进行端到端测试
- **用户场景测试**:
  - 新用户首次使用完整流程测试
  - 复杂自动化任务的创建和执行测试
  - 多游戏模板的切换和适配测试
  - 插件安装和使用的完整流程测试
- **兼容性测试**: 验证在不同分辨率、窗口模式和游戏版本下的兼容性

### 测试数据管理
- **测试图像库**: 建立标准化的测试图像库，包含不同分辨率和光照条件的游戏截图
- **模拟数据**: 创建模拟的游戏状态数据，用于测试各种边界条件
- **性能基准**: 建立性能基准数据，用于回归测试和性能优化验证

### 自动化测试流程
- **持续集成**: 集成GitHub Actions，在代码提交时自动运行测试套件
- **测试报告**: 生成详细的测试报告，包含覆盖率、性能指标和错误分析
- **测试环境管理**: 使用Conda环境确保测试环境的一致性和可重现性