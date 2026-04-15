# 指挥调度系统设计说明书

## 1. 引言

### 1.1 文档目的

本文档旨在详细说明指挥调度系统的设计方案，包括系统架构、详细设计、数据库设计、部署方案等内容。文档为开发人员、测试人员和系统维护人员提供技术参考，确保系统开发和维护的一致性和规范性。

### 1.2 术语定义

| 术语 | 解释 |
|------|------|
| 后端服务 | 系统核心，处理所有业务逻辑和数据存储的服务器端应用 |
| Web管理端 | 供管理员和调度人员使用的Web应用界面 |
| 移动端APP | 供一线执行人员使用的移动应用 |
| 任务 | 需要完成的工作内容，包含标题、描述、时间要求等信息 |
| 证据 | 任务执行过程中产生的证明材料，如照片、视频等 |
| JWT | JSON Web Token，用于用户认证的令牌 |
| RESTful API | 基于REST架构风格的API接口 |
| Docker | 容器化平台，用于应用的打包和部署 |
| PostgreSQL | 开源关系型数据库 |
| Redis | 开源内存数据结构存储，用作缓存和消息代理 |

## 2. 系统概述

### 2.1 系统功能

指挥调度系统主要功能包括：

- **任务管理**：创建、查询、签收、处理、完成任务
- **用户认证**：用户登录、注销、权限管理
- **位置管理**：实时位置追踪、位置历史记录
- **证据管理**：上传、管理任务相关证据
- **联系人管理**：管理系统用户联系人
- **设备管理**：管理设备信息
- **数据分析**：任务统计、人员绩效分析

### 2.2 系统架构

系统采用三层架构：

- **前端层**：Web管理端（Vue 3）和移动端APP（Flutter）
- **后端层**：Spring Boot应用，处理业务逻辑
- **数据层**：PostgreSQL数据库存储持久化数据，Redis缓存热点数据

### 2.3 技术栈

| 类别 | 技术 | 版本 | 用途 |
|------|------|------|------|
| 后端框架 | Spring Boot | 3.2.0 | 应用开发框架 |
| 数据访问 | MyBatis Plus | 3.5.5 | ORM框架 |
| 数据库 | PostgreSQL | 14.0+ | 持久化存储 |
| 缓存 | Redis | 7.0+ | 缓存和会话管理 |
| 认证 | JWT | 0.12.3 | 用户认证 |
| Web框架 | Spring MVC | 内置 | RESTful API开发 |
| 工具库 | Hutool | 5.8.24 | 通用工具类 |
| 前端框架 | Vue | 3.0+ | Web管理端开发 |
| 前端状态管理 | Pinia | 2.0+ | 前端状态管理 |
| 前端UI | Element Plus | 2.0+ | Web管理端UI组件 |
| 前端构建工具 | Vite | 4.0+ | 前端构建和开发服务器 |
| 移动端框架 | Flutter | 3.0+ | 移动端APP开发 |
| 移动端状态管理 | Provider | 6.0+ | 移动端状态管理 |
| 容器化 | Docker | 20.10+ | 应用容器化 |
| 容器编排 | Docker Compose | 1.29+ | 多容器编排 |

## 3. 架构设计

### 3.1 整体架构

系统采用微服务架构思想，虽然当前版本为单体应用，但设计上考虑了后续的服务拆分。整体架构分为以下几个部分：

1. **前端应用**：
   - Web管理端：基于Vue 3的单页应用
   - 移动端APP：基于Flutter的跨平台应用

2. **后端服务**：
   - API网关：处理请求路由和认证
   - 业务服务：处理核心业务逻辑
   - 数据服务：处理数据访问

3. **数据存储**：
   - PostgreSQL：存储持久化数据
   - Redis：缓存热点数据和管理会话

4. **外部服务**：
   - 地图服务：用于位置展示和路径规划
   - 短信服务：用于消息通知

### 3.2 模块划分

| 模块 | 职责 | 对应文件/目录 |
|------|------|---------------|
| 认证模块 | 用户登录、注销、JWT管理 | backend/src/main/java/com/dispatch/controller/AuthController.java |
| 任务模块 | 任务管理相关功能 | backend/src/main/java/com/dispatch/controller/TaskController.java |
| 位置模块 | 位置追踪相关功能 | backend/src/main/java/com/dispatch/controller/LocationController.java |
| 证据模块 | 证据管理相关功能 | backend/src/main/java/com/dispatch/controller/EvidenceController.java |
| 联系人模块 | 联系人管理相关功能 | backend/src/main/java/com/dispatch/controller/ContactController.java |
| 设备模块 | 设备管理相关功能 | backend/src/main/java/com/dispatch/controller/DeviceController.java |
| 用户模块 | 用户管理相关功能 | backend/src/main/java/com/dispatch/controller/UserController.java |

### 3.3 核心流程图

#### 3.3.1 任务生命周期流程

```mermaid
sequenceDiagram
    participant Admin as 管理员
    participant Backend as 后端服务
    participant DB as 数据库
    participant Mobile as 移动端

    Admin->>Backend: 创建任务
    Backend->>DB: 保存任务数据
    DB-->>Backend: 返回任务ID
    Backend-->>Admin: 返回创建结果

    Backend->>Mobile: 推送任务通知
    Mobile->>Backend: 签收任务
    Backend->>DB: 更新任务状态为已签收
    DB-->>Backend: 更新成功
    Backend-->>Mobile: 返回签收结果

    Mobile->>Backend: 上报位置
    Backend->>DB: 保存位置数据
    DB-->>Backend: 保存成功

    Mobile->>Backend: 到场确认
    Backend->>DB: 更新任务状态为处理中
    DB-->>Backend: 更新成功
    Backend-->>Mobile: 返回确认结果

    Mobile->>Backend: 上传证据
    Backend->>DB: 保存证据信息
    Backend->>Backend: 存储证据文件
    Backend-->>Mobile: 返回上传结果

    Mobile->>Backend: 完成任务
    Backend->>DB: 更新任务状态为已完成
    DB-->>Backend: 更新成功
    Backend-->>Mobile: 返回完成结果
    Backend->>Admin: 推送任务完成通知
```

#### 3.3.2 用户认证流程

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant Backend as 后端服务
    participant DB as 数据库
    participant Redis as Redis缓存

    Client->>Backend: 发送登录请求(用户名,密码)
    Backend->>DB: 查询用户信息
    DB-->>Backend: 返回用户数据
    Backend->>Backend: 验证密码
    alt 验证成功
        Backend->>Backend: 生成JWT令牌
        Backend->>Redis: 存储令牌(可选)
        Backend-->>Client: 返回令牌和用户信息
    else 验证失败
        Backend-->>Client: 返回认证失败
    end

    Client->>Backend: 发送API请求(带JWT令牌)
    Backend->>Backend: 验证JWT令牌
    alt 令牌有效
        Backend->>Backend: 处理业务逻辑
        Backend-->>Client: 返回业务结果
    else 令牌无效
        Backend-->>Client: 返回认证失败
    end
```

## 4. 详细设计

### 4.1 后端设计

#### 4.1.1 目录结构

```
backend/src/main/java/com/dispatch/
├── common/             # 公共类
│   ├── Constants.java  # 常量定义
│   └── Result.java     # 统一响应结构
├── config/             # 配置类
│   ├── MyMetaObjectHandler.java  # MyBatis Plus元对象处理器
│   └── SwaggerConfig.java        # Swagger配置
├── controller/         # 控制器
│   ├── AuthController.java       # 认证控制器
│   ├── TaskController.java       # 任务控制器
│   ├── LocationController.java   # 位置控制器
│   ├── EvidenceController.java   # 证据控制器
│   ├── ContactController.java    # 联系人控制器
│   ├── DeviceController.java     # 设备控制器
│   └── UserController.java       # 用户控制器
├── dto/                # 数据传输对象
│   ├── LoginRequest.java         # 登录请求
│   └── LoginResponse.java        # 登录响应
├── entity/             # 实体类
│   ├── Task.java                 # 任务实体
│   ├── User.java                 # 用户实体
│   ├── Location.java             # 位置实体
│   ├── Evidence.java             # 证据实体
│   ├── Contact.java              # 联系人实体
│   ├── Device.java               # 设备实体
│   └── Organization.java         # 组织实体
├── mapper/             # 数据访问层
│   ├── TaskMapper.java           # 任务Mapper
│   ├── UserMapper.java           # 用户Mapper
│   ├── LocationMapper.java       # 位置Mapper
│   ├── EvidenceMapper.java       # 证据Mapper
│   ├── ContactMapper.java        # 联系人Mapper
│   ├── DeviceMapper.java         # 设备Mapper
│   └── OrganizationMapper.java   # 组织Mapper
├── service/            # 服务层
│   ├── TaskService.java          # 任务服务接口
│   ├── UserService.java          # 用户服务接口
│   ├── LocationService.java      # 位置服务接口
│   ├── EvidenceService.java      # 证据服务接口
│   ├── ContactService.java       # 联系人服务接口
│   ├── DeviceService.java        # 设备服务接口
│   └── impl/                     # 服务实现
│       ├── TaskServiceImpl.java  # 任务服务实现
│       ├── UserServiceImpl.java  # 用户服务实现
│       ├── LocationServiceImpl.java  # 位置服务实现
│       ├── EvidenceServiceImpl.java  # 证据服务实现
│       ├── ContactServiceImpl.java   # 联系人服务实现
│       └── DeviceServiceImpl.java    # 设备服务实现
├── util/               # 工具类
│   └── JwtUtil.java              # JWT工具类
└── DispatchApplication.java      # 应用主类
```

#### 4.1.2 关键类设计

##### 4.1.2.1 TaskController

| 方法 | URL | 方法类型 | 功能描述 | 请求体 (JSON) | 成功响应 (200 OK) |
|------|-----|----------|----------|--------------|------------------|
| list | /tasks | GET | 分页查询任务列表 | N/A | `{"code": 200, "message": "success", "data": {"records": [...], "total": 100, "size": 10, "current": 1}}` |
| detail | /tasks/{id} | GET | 查询任务详情 | N/A | `{"code": 200, "message": "success", "data": {...}}` |
| create | /tasks | POST | 创建任务 | `{"title": "任务标题", "description": "任务描述", "priority": "high"}` | `{"code": 200, "message": "success", "data": {...}}` |
| accept | /tasks/{id}/accept | POST | 签收任务 | N/A | `{"code": 200, "message": "success"}` |
| arrive | /tasks/{id}/arrive | POST | 到场确认 | N/A | `{"code": 200, "message": "success"}` |
| complete | /tasks/{id}/complete | POST | 完成任务 | `"处理结果"` | `{"code": 200, "message": "success"}` |
| cancel | /tasks/{id}/cancel | POST | 取消任务 | `"取消原因"` | `{"code": 200, "message": "success"}` |
| countToday | /tasks/statistics/today | GET | 统计今日任务数量 | N/A | `{"code": 200, "message": "success", "data": 10}` |

##### 4.1.2.2 TaskServiceImpl

| 方法 | 参数 | 返回值 | 功能描述 |
|------|------|--------|----------|
| selectTaskPage | Integer page, Integer size, Long orgId, String status | IPage<Task> | 分页查询任务列表 |
| createTask | Task task | Task | 创建任务 |
| acceptTask | Long taskId, Long userId, String userName | void | 签收任务 |
| arriveTask | Long taskId, Long userId, String userName | void | 到场确认 |
| completeTask | Long taskId, Long userId, String userName, String result | void | 完成任务 |
| cancelTask | Long taskId, Long userId, String userName, String reason | void | 取消任务 |
| countTodayTasks | Long userId, String status | Long | 统计今日任务数量 |

##### 4.1.2.3 JwtUtil

| 方法 | 参数 | 返回值 | 功能描述 |
|------|------|--------|----------|
| generateToken | Long userId, String username, Long roleId, Long orgId | String | 生成JWT令牌 |
| generateToken | Map<String, Object> claims | String | 生成JWT令牌（带自定义声明） |
| getClaimsFromToken | String token | Claims | 从令牌中获取声明 |
| getUserIdFromToken | String token | Long | 从令牌中获取用户ID |
| getUsernameFromToken | String token | String | 从令牌中获取用户名 |
| validateToken | String token | boolean | 验证令牌是否有效 |
| isTokenExpired | String token | boolean | 检查令牌是否过期 |

### 4.2 前端设计

#### 4.2.1 Web管理端

##### 4.2.1.1 目录结构

```
web-admin/src/
├── api/                # API调用
│   ├── auth.js         # 认证相关API
│   ├── task.js         # 任务相关API
│   ├── user.js         # 用户相关API
│   └── index.js        # API配置
├── router/             # 路由
│   └── index.js        # 路由配置
├── stores/             # 状态管理
│   ├── user.js         # 用户状态
│   ├── task.js         # 任务状态
│   └── index.js        # 状态管理配置
├── styles/             # 样式
│   └── index.scss      # 全局样式
├── utils/              # 工具
│   └── request.js      # 请求工具
├── views/              # 视图
│   ├── Dashboard.vue   # 仪表盘
│   ├── Layout.vue      # 布局组件
│   ├── Login.vue       # 登录页面
│   ├── TaskManagement.vue  # 任务管理
│   ├── UserManagement.vue  # 用户管理
│   ├── ContactManagement.vue  # 联系人管理
│   └── DeviceManagement.vue   # 设备管理
├── App.vue             # 根组件
└── main.js             # 入口文件
```

##### 4.2.1.2 核心组件

| 组件 | 功能 | 路径 |
|------|------|------|
| Dashboard | 系统概览和关键指标 | views/Dashboard.vue |
| TaskManagement | 任务管理，包括创建、编辑、删除任务 | views/TaskManagement.vue |
| UserManagement | 用户管理，包括创建、编辑、禁用用户 | views/UserManagement.vue |
| ContactManagement | 联系人管理，包括添加、编辑联系人 | views/ContactManagement.vue |
| DeviceManagement | 设备管理，包括查看、编辑设备信息 | views/DeviceManagement.vue |
| Login | 用户登录 | views/Login.vue |

#### 4.2.2 移动端APP

##### 4.2.2.1 目录结构

```
flutter-app/lib/
├── config/             # 配置
│   └── api_config.dart # API配置
├── models/             # 模型
│   ├── task.dart       # 任务模型
│   └── user.dart       # 用户模型
├── pages/              # 页面
│   ├── login_page.dart # 登录页面
│   ├── main_page.dart  # 主页面
│   ├── task_page.dart  # 任务页面
│   ├── contact_page.dart  # 联系人页面
│   └── profile_page.dart  # 个人中心页面
├── providers/          # 状态管理
│   ├── user_provider.dart  # 用户状态
│   └── task_provider.dart  # 任务状态
├── theme/              # 主题
│   └── app_theme.dart  # 应用主题
├── utils/              # 工具
│   └── http_util.dart  # HTTP请求工具
└── main.dart           # 入口文件
```

##### 4.2.2.2 核心页面

| 页面 | 功能 | 路径 |
|------|------|------|
| LoginPage | 用户登录 | pages/login_page.dart |
| MainPage | 主页面，包含底部导航栏 | pages/main_page.dart |
| TaskPage | 任务列表和详情 | pages/task_page.dart |
| ContactPage | 联系人列表 | pages/contact_page.dart |
| ProfilePage | 个人中心，包括设置和个人信息 | pages/profile_page.dart |

### 4.3 API设计

#### 4.3.1 认证API

| API路径 | 方法 | 功能 | 请求体 | 响应 |
|---------|------|------|--------|------|
| /auth/login | POST | 用户登录 | `{"username": "admin", "password": "admin123"}` | `{"code": 200, "message": "success", "data": {"token": "...", "user": {...}}}` |
| /auth/logout | POST | 用户注销 | N/A | `{"code": 200, "message": "success"}` |

#### 4.3.2 任务API

| API路径 | 方法 | 功能 | 请求体 | 响应 |
|---------|------|------|--------|------|
| /tasks | GET | 分页查询任务列表 | N/A | `{"code": 200, "message": "success", "data": {"records": [...], "total": 100}}` |
| /tasks/{id} | GET | 查询任务详情 | N/A | `{"code": 200, "message": "success", "data": {...}}` |
| /tasks | POST | 创建任务 | `{"title": "任务标题", "description": "任务描述"}` | `{"code": 200, "message": "success", "data": {...}}` |
| /tasks/{id}/accept | POST | 签收任务 | N/A | `{"code": 200, "message": "success"}` |
| /tasks/{id}/arrive | POST | 到场确认 | N/A | `{"code": 200, "message": "success"}` |
| /tasks/{id}/complete | POST | 完成任务 | `"处理结果"` | `{"code": 200, "message": "success"}` |
| /tasks/{id}/cancel | POST | 取消任务 | `"取消原因"` | `{"code": 200, "message": "success"}` |
| /tasks/statistics/today | GET | 统计今日任务数量 | N/A | `{"code": 200, "message": "success", "data": 10}` |

#### 4.3.3 位置API

| API路径 | 方法 | 功能 | 请求体 | 响应 |
|---------|------|------|--------|------|
| /locations | GET | 分页查询位置列表 | N/A | `{"code": 200, "message": "success", "data": {"records": [...], "total": 100}}` |
| /locations | POST | 上报位置 | `{"userId": 1, "latitude": 39.9042, "longitude": 116.4074}` | `{"code": 200, "message": "success", "data": {...}}` |
| /locations/latest/{userId} | GET | 查询用户最新位置 | N/A | `{"code": 200, "message": "success", "data": {...}}` |

#### 4.3.4 证据API

| API路径 | 方法 | 功能 | 请求体 | 响应 |
|---------|------|------|--------|------|
| /evidences | GET | 分页查询证据列表 | N/A | `{"code": 200, "message": "success", "data": {"records": [...], "total": 100}}` |
| /evidences/upload | POST | 上传证据 | FormData | `{"code": 200, "message": "success", "data": [...]}` |
| /evidences/{id} | DELETE | 删除证据 | N/A | `{"code": 200, "message": "success"}` |

#### 4.3.5 联系人API

| API路径 | 方法 | 功能 | 请求体 | 响应 |
|---------|------|------|--------|------|
| /contacts | GET | 分页查询联系人列表 | N/A | `{"code": 200, "message": "success", "data": {"records": [...], "total": 100}}` |
| /contacts | POST | 创建联系人 | `{"name": "张三", "phone": "13800138001"}` | `{"code": 200, "message": "success", "data": {...}}` |
| /contacts/{id} | PUT | 更新联系人 | `{"name": "张三", "phone": "13800138002"}` | `{"code": 200, "message": "success", "data": {...}}` |
| /contacts/{id} | DELETE | 删除联系人 | N/A | `{"code": 200, "message": "success"}` |

#### 4.3.6 设备API

| API路径 | 方法 | 功能 | 请求体 | 响应 |
|---------|------|------|--------|------|
| /devices | GET | 分页查询设备列表 | N/A | `{"code": 200, "message": "success", "data": {"records": [...], "total": 100}}` |
| /devices | POST | 注册设备 | `{"deviceId": "device-001", "deviceName": "测试设备"}` | `{"code": 200, "message": "success", "data": {...}}` |
| /devices/{id}/status | PUT | 更新设备状态 | N/A | `{"code": 200, "message": "success", "data": {...}}` |
| /devices/{id} | DELETE | 删除设备 | N/A | `{"code": 200, "message": "success"}` |

## 5. 数据库设计

### 5.1 数据库表结构

#### 5.1.1 organization表

| 字段名 | 数据类型 | 约束 | 描述 |
|--------|----------|------|------|
| id | SERIAL | PRIMARY KEY | 组织ID |
| name | VARCHAR(255) | NOT NULL | 组织名称 |
| code | VARCHAR(50) | NOT NULL | 组织代码 |
| parent_id | INTEGER | REFERENCES organization(id) | 父组织ID |
| level | INTEGER | NOT NULL | 组织层级 |
| status | VARCHAR(20) | NOT NULL DEFAULT 'active' | 组织状态 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |

#### 5.1.2 user表

| 字段名 | 数据类型 | 约束 | 描述 |
|--------|----------|------|------|
| id | SERIAL | PRIMARY KEY | 用户ID |
| username | VARCHAR(50) | NOT NULL UNIQUE | 用户名 |
| password | VARCHAR(255) | NOT NULL | 密码（加密存储） |
| name | VARCHAR(50) | NOT NULL | 姓名 |
| phone | VARCHAR(20) | | 手机号 |
| email | VARCHAR(100) | | 邮箱 |
| role_id | INTEGER | | 角色ID |
| org_id | INTEGER | REFERENCES organization(id) | 所属组织ID |
| status | VARCHAR(20) | NOT NULL DEFAULT 'active' | 用户状态 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |

#### 5.1.3 task表

| 字段名 | 数据类型 | 约束 | 描述 |
|--------|----------|------|------|
| id | SERIAL | PRIMARY KEY | 任务ID |
| title | VARCHAR(255) | NOT NULL | 任务标题 |
| description | TEXT | | 任务描述 |
| priority | VARCHAR(20) | NOT NULL DEFAULT 'medium' | 优先级 |
| status | VARCHAR(20) | NOT NULL DEFAULT 'pending' | 状态 |
| creator_id | INTEGER | REFERENCES user(id) | 创建人ID |
| creator_name | VARCHAR(50) | NOT NULL | 创建人姓名 |
| assignee_id | INTEGER | REFERENCES user(id) | 指派人员ID |
| assignee_name | VARCHAR(50) | | 指派人员姓名 |
| expected_start_time | TIMESTAMP | | 预计开始时间 |
| expected_end_time | TIMESTAMP | | 预计结束时间 |
| actual_start_time | TIMESTAMP | | 实际开始时间 |
| actual_end_time | TIMESTAMP | | 实际结束时间 |
| completed_at | TIMESTAMP | | 完成时间 |
| result_summary | TEXT | | 结果摘要 |
| remark | TEXT | | 备注 |
| org_id | INTEGER | REFERENCES organization(id) | 所属组织ID |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |

#### 5.1.4 location表

| 字段名 | 数据类型 | 约束 | 描述 |
|--------|----------|------|------|
| id | SERIAL | PRIMARY KEY | 位置ID |
| user_id | INTEGER | REFERENCES user(id) | 用户ID |
| latitude | DOUBLE PRECISION | NOT NULL | 纬度 |
| longitude | DOUBLE PRECISION | NOT NULL | 经度 |
| altitude | DOUBLE PRECISION | | 海拔 |
| accuracy | DOUBLE PRECISION | | 精度 |
| speed | DOUBLE PRECISION | | 速度 |
| direction | DOUBLE PRECISION | | 方向 |
| address | TEXT | | 地址 |
| reported_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 上报时间 |

#### 5.1.5 evidence表

| 字段名 | 数据类型 | 约束 | 描述 |
|--------|----------|------|------|
| id | SERIAL | PRIMARY KEY | 证据ID |
| task_id | INTEGER | REFERENCES task(id) | 任务ID |
| user_id | INTEGER | REFERENCES user(id) | 上传用户ID |
| file_name | VARCHAR(255) | NOT NULL | 文件名 |
| file_path | VARCHAR(255) | NOT NULL | 文件路径 |
| file_type | VARCHAR(100) | | 文件类型 |
| file_size | BIGINT | | 文件大小 |
| uploaded_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 上传时间 |

#### 5.1.6 contact表

| 字段名 | 数据类型 | 约束 | 描述 |
|--------|----------|------|------|
| id | SERIAL | PRIMARY KEY | 联系人ID |
| name | VARCHAR(50) | NOT NULL | 姓名 |
| phone | VARCHAR(20) | NOT NULL | 手机号 |
| email | VARCHAR(100) | | 邮箱 |
| organization | VARCHAR(100) | | 所属组织 |
| position | VARCHAR(100) | | 职位 |
| remark | TEXT | | 备注 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |

#### 5.1.7 device表

| 字段名 | 数据类型 | 约束 | 描述 |
|--------|----------|------|------|
| id | SERIAL | PRIMARY KEY | 设备ID |
| device_id | VARCHAR(100) | NOT NULL UNIQUE | 设备唯一标识 |
| device_name | VARCHAR(100) | NOT NULL | 设备名称 |
| type | VARCHAR(50) | NOT NULL | 设备类型 |
| model | VARCHAR(100) | | 设备型号 |
| os | VARCHAR(100) | | 操作系统 |
| version | VARCHAR(50) | | 版本号 |
| status | VARCHAR(20) | NOT NULL DEFAULT 'online' | 设备状态 |
| last_active_at | TIMESTAMP | | 最后活跃时间 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |

### 5.2 索引设计

| 表名 | 索引名 | 字段 | 类型 | 描述 |
|------|--------|------|------|------|
| organization | idx_organization_parent_id | parent_id | BTREE | 加速父组织查询 |
| organization | idx_organization_status | status | BTREE | 加速状态筛选 |
| user | idx_user_username | username | BTREE | 加速用户名查询 |
| user | idx_user_org_id | org_id | BTREE | 加速组织用户查询 |
| user | idx_user_status | status | BTREE | 加速状态筛选 |
| task | idx_task_status | status | BTREE | 加速状态筛选 |
| task | idx_task_assignee_id | assignee_id | BTREE | 加速指派人员查询 |
| task | idx_task_creator_id | creator_id | BTREE | 加速创建人查询 |
| task | idx_task_org_id | org_id | BTREE | 加速组织任务查询 |
| task | idx_task_created_at | created_at | BTREE | 加速时间排序 |
| location | idx_location_user_id | user_id | BTREE | 加速用户位置查询 |
| location | idx_location_reported_at | reported_at | BTREE | 加速时间排序 |
| evidence | idx_evidence_task_id | task_id | BTREE | 加速任务证据查询 |
| evidence | idx_evidence_user_id | user_id | BTREE | 加速用户证据查询 |
| contact | idx_contact_phone | phone | BTREE | 加速手机号查询 |
| device | idx_device_device_id | device_id | BTREE | 加速设备ID查询 |
| device | idx_device_status | status | BTREE | 加速状态筛选 |

### 5.3 数据传输对象 (DTOs)

#### 5.3.1 LoginRequest

```java
public class LoginRequest {
    private String username;
    private String password;
    // getters and setters
}
```

#### 5.3.2 LoginResponse

```java
public class LoginResponse {
    private String token;
    private User user;
    // getters and setters
}
```

## 6. 部署与集成方案

### 6.1 部署架构

系统采用Docker容器化部署，使用Docker Compose进行多容器编排。部署架构如下：

```
┌─────────────────────────────────────────────────────────┐
│                     服务器                             │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐  ┌───────────┐ │
│  │   Web管理端容器  │  │   后端服务容器   │  │  Nginx容器 │ │
│  └─────────────────┘  └─────────────────┘  └───────────┘ │
│          │                   │                   │       │
│          └───────────────────┼───────────────────┘       │
│                              │                           │
│                      ┌─────────────────┐                 │
│                      │   数据库容器    │                 │
│                      └─────────────────┘                 │
│                              │                           │
│                      ┌─────────────────┐                 │
│                      │   Redis容器     │                 │
│                      └─────────────────┘                 │
└─────────────────────────────────────────────────────────┘
```

### 6.2 Docker配置

#### 6.2.1 后端服务Dockerfile

```dockerfile
FROM openjdk:17-jdk-alpine

WORKDIR /app

COPY target/dispatch-backend-1.0.0.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

#### 6.2.2 Web管理端Dockerfile

```dockerfile
FROM nginx:alpine

COPY dist/ /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

#### 6.2.3 Docker Compose配置

```yaml
version: '3.8'

services:
  backend:
    build: ../backend
    ports:
      - "8080:8080"
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/dispatch_db
      - SPRING_DATASOURCE_USERNAME=postgres
      - SPRING_DATASOURCE_PASSWORD=postgres
      - SPRING_REDIS_HOST=redis
      - SPRING_REDIS_PORT=6379
      - JWT_SECRET=dispatch-system-secret-key-2024-production
    depends_on:
      - db
      - redis
    restart: always

  db:
    image: postgres:14-alpine
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_DB=dispatch_db
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ../database/schema.sql:/docker-entrypoint-initdb.d/schema.sql
    restart: always

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    restart: always

  web-admin:
    build: ../web-admin
    ports:
      - "80:80"
    depends_on:
      - backend
    restart: always

volumes:
  postgres_data:
```

### 6.3 环境变量配置

| 服务 | 环境变量 | 默认值 | 说明 |
|------|---------|--------|------|
| 后端服务 | SPRING_DATASOURCE_URL | jdbc:postgresql://localhost:5432/dispatch_db | 数据库连接URL |
| 后端服务 | SPRING_DATASOURCE_USERNAME | postgres | 数据库用户名 |
| 后端服务 | SPRING_DATASOURCE_PASSWORD | postgres | 数据库密码 |
| 后端服务 | SPRING_REDIS_HOST | localhost | Redis主机 |
| 后端服务 | SPRING_REDIS_PORT | 6379 | Redis端口 |
| 后端服务 | JWT_SECRET | dispatch-system-secret-key-2024 | JWT密钥 |
| 后端服务 | JWT_EXPIRATION | 86400000 | JWT过期时间（毫秒） |
| 数据库 | POSTGRES_DB | dispatch_db | 数据库名称 |
| 数据库 | POSTGRES_USER | postgres | 数据库用户名 |
| 数据库 | POSTGRES_PASSWORD | postgres | 数据库密码 |

### 6.4 集成方案

#### 6.4.1 API集成

系统提供RESTful API接口，支持与其他系统集成：

1. **认证**：使用JWT令牌进行认证
2. **请求格式**：JSON格式
3. **响应格式**：统一的JSON响应格式
4. **错误处理**：统一的错误码和错误信息

#### 6.4.2 第三方服务集成

系统支持集成以下第三方服务：

1. **地图服务**：集成高德地图、百度地图等，用于位置展示和路径规划
2. **短信服务**：集成阿里云短信、腾讯云短信等，用于发送通知
3. **人脸识别**：集成人脸识别服务，用于身份验证
4. **文件存储**：集成OSS、S3等云存储服务，用于存储证据文件

### 6.5 监控与告警

#### 6.5.1 系统监控

1. **Docker监控**：使用Docker自带的监控功能
2. **应用监控**：集成Spring Boot Actuator
3. **数据库监控**：使用PostgreSQL的监控工具
4. **日志监控**：使用ELK stack（Elasticsearch、Logstash、Kibana）

#### 6.5.2 告警配置

1. **服务告警**：当服务异常时发送告警
2. **性能告警**：当系统负载过高时发送告警
3. **安全告警**：当检测到异常访问时发送告警

## 7. 安全设计

### 7.1 认证与授权

1. **用户认证**：使用JWT进行无状态认证
2. **密码加密**：使用BCrypt等算法加密存储密码
3. **权限控制**：基于角色的权限管理（RBAC）
4. **API保护**：使用Spring Security保护API接口

### 7.2 数据安全

1. **数据加密**：敏感数据加密存储
2. **传输加密**：使用HTTPS加密传输
3. **数据备份**：定期备份数据库
4. **数据恢复**：建立数据恢复机制

### 7.3 网络安全

1. **防火墙**：配置防火墙规则，限制访问
2. **DDoS防护**：部署DDoS防护措施
3. **SQL注入防护**：使用参数化查询，防止SQL注入
4. **XSS防护**：对输入进行过滤，防止XSS攻击
5. **CSRF防护**：使用CSRF令牌，防止CSRF攻击

### 7.4 安全审计

1. **日志记录**：记录所有关键操作的日志
2. **审计追踪**：追踪用户操作记录
3. **安全扫描**：定期进行安全扫描
4. **漏洞修复**：及时修复安全漏洞

## 8. 性能优化

### 8.1 后端优化

1. **缓存策略**：使用Redis缓存热点数据
2. **连接池**：优化数据库连接池配置
3. **异步处理**：将耗时操作改为异步处理
4. **线程池**：优化线程池配置
5. **SQL优化**：优化SQL查询，使用索引

### 8.2 前端优化

1. **代码分割**：使用Vue的代码分割功能
2. **资源压缩**：压缩JS、CSS、图片等静态资源
3. **缓存策略**：配置合理的浏览器缓存策略
4. **懒加载**：使用图片懒加载、组件懒加载
5. **减少请求**：合并请求，减少HTTP请求次数

### 8.3 数据库优化

1. **索引优化**：合理创建和使用索引
2. **分表分库**：对于大数据表，考虑分表分库
3. **读写分离**：使用读写分离，提高并发性能
4. **批量操作**：使用批量插入、更新等操作
5. **定期清理**：定期清理过期数据

## 9. 扩展性设计

### 9.1 模块化设计

系统采用模块化设计，便于扩展和定制：

1. **业务模块**：按业务功能划分为不同模块
2. **数据访问**：使用MyBatis Plus，便于扩展数据访问
3. **服务接口**：定义清晰的服务接口，便于实现替换
4. **配置管理**：使用Spring Boot的配置管理，便于环境配置

### 9.2 插件机制

系统支持插件机制，可通过插件扩展功能：

1. **认证插件**：支持多种认证方式
2. **存储插件**：支持多种存储方式
3. **通知插件**：支持多种通知方式
4. **地图插件**：支持多种地图服务

### 9.3 多租户支持

系统设计考虑了多租户支持：

1. **租户隔离**：数据按租户隔离
2. **配置隔离**：配置按租户隔离
3. **权限隔离**：权限按租户隔离

## 10. 测试方案

### 10.1 单元测试

1. **测试框架**：使用JUnit 5和Mockito
2. **测试覆盖**：覆盖核心业务逻辑
3. **测试工具**：使用SonarQube进行代码质量分析

### 10.2 集成测试

1. **API测试**：测试RESTful API接口
2. **数据库测试**：测试数据库操作
3. **服务集成测试**：测试服务间集成

### 10.3 端到端测试

1. **Web管理端测试**：测试Web管理端功能
2. **移动端测试**：测试移动端APP功能
3. **场景测试**：测试完整业务场景

### 10.4 性能测试

1. **负载测试**：测试系统在高负载下的性能
2. **并发测试**：测试系统的并发处理能力
3. **响应时间测试**：测试系统的响应时间
4. **稳定性测试**：测试系统的稳定性

## 11. 维护与支持

### 11.1 系统维护

1. **日常维护**：定期检查系统状态
2. **日志管理**：定期清理和归档日志
3. **备份恢复**：定期备份数据，测试恢复流程
4. **补丁管理**：及时应用安全补丁

### 11.2 故障处理

1. **故障定位**：快速定位故障原因
2. **故障排除**：及时排除故障
3. **故障记录**：记录故障原因和处理过程
4. **故障分析**：分析故障原因，预防类似故障

### 11.3 技术支持

1. **支持渠道**：提供电话、邮件、在线客服等支持渠道
2. **支持文档**：提供详细的技术文档
3. **培训**：提供系统使用和维护培训
4. **升级支持**：提供系统升级支持

## 12. 总结与展望

### 12.1 系统特点

1. **架构清晰**：采用三层架构，结构清晰
2. **功能完整**：覆盖指挥调度的核心功能
3. **技术先进**：使用主流技术栈，技术先进
4. **安全可靠**：完善的安全设计，安全可靠
5. **易于扩展**：模块化设计，易于扩展

### 12.2 未来规划

1. **微服务化**：将系统拆分为微服务，提高系统的可伸缩性
2. **AI集成**：集成AI技术，提高系统的智能化水平
3. **物联网集成**：集成物联网技术，实现设备的智能管理
4. **大数据分析**：集成大数据分析技术，提供更深入的数据分析
5. **移动办公**：加强移动办公能力，提高工作效率

### 12.3 结论

指挥调度系统设计方案采用了先进的技术栈和架构设计，功能完整，安全可靠，易于扩展。系统能够满足各种指挥调度场景的需求，为用户提供高效、便捷的指挥调度服务。

---

**文档版本**：1.0.0
**发布日期**：2024-01-01
**编制单位**：指挥调度系统开发团队
