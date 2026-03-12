# 游戏后台管理系统项目设计文档

## 1. 项目概要

### 1.1 项目背景
本项目定位为一个**游戏后台管理系统 + 轻量前台演示系统**。  
当前阶段**不开发实际游戏战斗与完整前台玩法**，重点建设用于管理游戏配置数据的后台系统，并提供一个简单的前台抽卡演示页面，用于验证配置数据的可用性和完整性。

该项目适合作为一个完整的中后台练手项目，覆盖以下能力：

- 通用后台管理系统建设
- 基于权限的系统设计
- 游戏配置型数据库设计
- 图片上传与资源管理
- 前后端分离开发
- 配置驱动的抽卡功能演示
- 安全、日志、监控、限流等成熟项目能力建设

---

### 1.2 项目目标
本项目的目标包括：

1. 建设一个具备完整后台管理能力的中后台系统
2. 实现游戏相关配置数据的集中管理
3. 支持角色、技能、武器、敌人、道具、抽卡池等核心配置
4. 支持立绘、头像、图标等资源上传和替换
5. 提供基础安全能力、审计能力和监控能力
6. 提供一个简单的前台登录与抽卡演示功能
7. 尽量复用成熟生态和现成组件，不重复造轮子

---

### 1.3 项目范围

#### 当前阶段包含
- 管理后台登录与权限管理
- 系统基础模块（用户、部门、角色、菜单、日志、在线用户等）
- 游戏配置模块（角色、技能、敌人、武器、道具、阵营、抽卡池）
- 图片上传与文件管理
- 前台登录
- 前台抽卡页面
- 接口文档、日志、限流、监控、异常处理

#### 当前阶段不包含
- 游戏战斗逻辑
- 游戏关卡系统
- 实时对战
- 完整游戏客户端
- 支付系统
- 社交系统
- 邮件系统
- 排行榜系统

---

### 1.4 项目形态
项目采用**前后端分离架构**，分为两个主要部分：

- **管理后台（Admin）**
  - 供运营、策划、管理员使用
  - 负责系统管理与游戏配置管理

- **前台演示（Gacha Demo）**
  - 供演示抽卡结果使用
  - 仅实现登录、抽卡、结果展示

---

### 1.5 用户角色

#### 系统管理员
- 负责用户、角色、权限、菜单维护
- 查看系统日志、登录日志、在线用户
- 维护数据字典和基础配置

#### 游戏策划/配置人员
- 配置角色、技能、武器、敌人、道具
- 维护技能效果与道具效果
- 配置抽卡池内容与概率权重
- 上传和替换立绘、头像、图标

#### 运营人员
- 查看游戏内容配置
- 管理活动抽卡池
- 查看部分操作日志与配置版本

#### 普通前台用户
- 登录前台演示页面
- 使用抽卡功能
- 查看抽卡结果

---

## 2. 组织架构设计

### 2.1 总体架构
建议项目采用**单体应用 + 模块化设计**的组织形式，先保证结构清晰和开发效率，再考虑后续扩展。

项目可以划分为如下层级：

- 前端层
- 接口层
- 应用层
- 领域/业务层
- 数据访问层
- 基础设施层

---

### 2.2 后端模块组织

建议后端按业务模块拆分：

```text
server
├─ common              # 公共模块：统一返回、异常、工具类、枚举
├─ auth                # 认证授权：登录、JWT、Security、权限校验
├─ system              # 系统管理：用户、部门、角色、菜单、日志、字典
├─ file                # 文件管理：上传、下载、图片资源、对象存储
├─ game                # 游戏配置：角色、技能、武器、敌人、道具、抽卡池
├─ monitor             # 监控模块：在线用户、健康检查、指标
├─ scheduler           # 定时任务：配置同步、日志清理、缓存预热
└─ generator(optional) # 代码生成器，可选
```

---

### 2.3 前端模块组织

建议前端统一使用 React 项目管理两个业务入口：

```text
web
├─ src
│  ├─ admin                # 管理后台
│  │  ├─ pages
│  │  ├─ components
│  │  ├─ layouts
│  │  ├─ services
│  │  └─ hooks
│  ├─ gacha                # 抽卡演示前台
│  │  ├─ pages
│  │  ├─ components
│  │  └─ services
│  ├─ shared               # 通用组件、工具、常量、请求封装
│  ├─ router
│  └─ store
```

这样可以减少维护成本，同时方便复用登录、请求、权限、主题等公共能力。

---

### 2.4 分层职责设计

#### Controller 层
- 接收前端请求
- 参数校验
- 返回统一响应结构
- 不写复杂业务逻辑

#### Service 层
- 承载主要业务逻辑
- 处理事务
- 调用 Mapper/Repository

#### Mapper / DAO 层
- 数据库读写
- 简单 SQL 与条件查询
- 复杂列表分页、联表查询

#### Domain / BO / DTO / VO 分层建议
- **DTO**：接收请求参数
- **BO**：业务对象（可选）
- **Entity**：数据库实体
- **VO**：响应给前端的数据结构

---

### 2.5 权限组织架构设计
权限模型采用 **RBAC（基于角色的访问控制）**：

- 用户（User）
- 部门（Dept）
- 角色（Role）
- 菜单（Menu）
- 按钮权限（Permission）
- 用户-角色关系
- 角色-菜单关系

关系如下：

- 一个用户属于一个部门
- 一个用户可以拥有多个角色
- 一个角色可以绑定多个菜单和按钮权限
- 菜单既包括页面菜单，也包括接口权限标识

---

### 2.6 游戏配置组织架构设计
游戏配置模块建议按“基础主数据 + 业务配置 + 效果配置 + 资源配置”组织：

#### 基础主数据
- 阵营
- 稀有度
- 角色类型
- 武器类型
- 道具类型
- 技能类型
- 敌人类型

#### 业务配置
- 角色
- 武器
- 技能
- 敌人
- 道具
- 抽卡池

#### 效果配置
- 技能效果
- 道具效果

#### 资源配置
- 角色头像
- 角色立绘
- 武器图标
- 道具图标
- 卡池 Banner

---

## 3. 功能描述

## 3.1 通用后台管理模块

### 3.1.1 登录与认证
功能点：
- 用户登录
- 用户退出
- JWT 令牌签发与校验
- 记住登录态（可选）
- 登录验证码（可选）
- 登录失败次数控制
- 登录日志记录

---

### 3.1.2 用户管理
功能点：
- 用户列表查询
- 用户新增
- 用户编辑
- 用户删除
- 用户启用/停用
- 重置密码
- 分配角色
- 绑定部门
- 查看用户详情

字段示例：
- 用户名
- 昵称
- 手机号
- 邮箱
- 所属部门
- 状态
- 最近登录时间
- 最近登录 IP

---

### 3.1.3 部门管理
功能点：
- 部门树形展示
- 新增部门
- 编辑部门
- 删除部门
- 调整部门层级
- 设置负责人

---

### 3.1.4 角色管理
功能点：
- 角色列表
- 新增角色
- 编辑角色
- 删除角色
- 绑定菜单权限
- 绑定按钮权限
- 分配用户

---

### 3.1.5 菜单与权限管理
功能点：
- 菜单树管理
- 页面菜单配置
- 按钮权限配置
- 接口权限标识配置
- 菜单排序
- 菜单显隐控制

---

### 3.1.6 日志管理
包括两类：

#### 登录日志
- 登录账号
- 登录时间
- 登录 IP
- 浏览器
- 操作系统
- 登录结果
- 失败原因

#### 操作日志
- 操作模块
- 请求路径
- 请求方法
- 请求参数
- 响应结果摘要
- 执行耗时
- 操作人
- 操作时间

---

### 3.1.7 在线用户检测
功能点：
- 当前在线用户列表
- 最后活跃时间
- 访问 IP
- Token 状态
- 强制下线（可选）

---

### 3.1.8 数据字典管理
用于维护：
- 状态枚举
- 角色稀有度
- 技能类型
- 道具类型
- 阵营类型
- 资源分类

---

### 3.1.9 文件管理
功能点：
- 文件上传
- 图片预览
- 文件删除
- 替换文件
- 查询上传记录
- 根据业务类型筛选文件

---

## 3.2 游戏配置模块

### 3.2.1 阵营配置
功能点：
- 阵营列表
- 新增阵营
- 编辑阵营
- 删除阵营
- 上传阵营图标
- 设置排序与状态

字段建议：
- 阵营编码
- 阵营名称
- 图标
- 描述
- 状态
- 排序

---

### 3.2.2 角色配置
功能点：
- 角色列表
- 角色详情
- 新增角色
- 编辑角色
- 删除角色
- 上传头像
- 上传立绘
- 绑定阵营
- 绑定技能
- 绑定武器
- 设置基础属性
- 设置稀有度

字段建议：
- 角色编码
- 角色名称
- 称号
- 稀有度
- 性别
- 阵营
- 等级上限
- 基础生命
- 基础攻击
- 基础防御
- 速度
- 头像
- 立绘
- 描述
- 状态

---

### 3.2.3 技能配置
功能点：
- 技能列表
- 技能详情
- 新增技能
- 编辑技能
- 删除技能
- 上传技能图标
- 设置技能类型
- 设置目标类型
- 设置冷却回合
- 设置能量消耗
- 维护技能效果列表

字段建议：
- 技能编码
- 技能名称
- 技能类型
- 目标类型
- 冷却时间
- 能量消耗
- 图标
- 描述
- 状态

---

### 3.2.4 技能效果配置
这是项目中最重要的配置之一。

一个技能可以对应多个效果，例如：

- 造成伤害
- 附加灼烧
- 回复生命
- 增加攻击
- 降低防御
- 添加护盾

功能点：
- 在技能详情页内动态维护效果
- 支持多条效果配置
- 支持效果排序
- 支持不同公式类型
- 支持描述配置

字段建议：
- 效果类型
- 目标范围
- 公式类型
- 数值 1
- 数值 2
- 持续回合
- 触发概率
- 说明
- 排序

---

### 3.2.5 武器配置
功能点：
- 武器列表
- 武器详情
- 新增武器
- 编辑武器
- 删除武器
- 上传图标
- 维护武器基础加成
- 配置适用角色类型（可选）

字段建议：
- 武器编码
- 名称
- 类型
- 稀有度
- 攻击加成
- 生命加成
- 防御加成
- 图标
- 描述
- 状态

---

### 3.2.6 敌人配置
功能点：
- 敌人列表
- 敌人详情
- 新增敌人
- 编辑敌人
- 删除敌人
- 上传头像与立绘
- 绑定技能
- 配置属性
- 绑定阵营（可选）

字段建议：
- 敌人编码
- 敌人名称
- 敌人类型
- 阵营
- 等级
- 生命
- 攻击
- 防御
- 速度
- 头像
- 立绘
- 描述
- 状态

---

### 3.2.7 道具配置
功能点：
- 道具列表
- 道具详情
- 新增道具
- 编辑道具
- 删除道具
- 上传图标
- 配置道具效果
- 配置堆叠上限

字段建议：
- 道具编码
- 道具名称
- 道具类型
- 稀有度
- 图标
- 堆叠上限
- 描述
- 状态

---

### 3.2.8 道具效果配置
和技能效果类似，一个道具可能包含多条效果：

- 恢复生命
- 恢复能量
- 增加攻击
- 解除负面状态

功能点：
- 在道具详情页内配置多个效果
- 支持效果排序
- 支持公式参数配置
- 支持文字描述维护

---

### 3.2.9 抽卡池配置
功能点：
- 卡池列表
- 卡池详情
- 新增卡池
- 编辑卡池
- 删除卡池
- 配置生效时间
- 上传 Banner
- 配置卡池条目
- 设置权重
- 设置 UP 标记

字段建议：
- 卡池编码
- 卡池名称
- 卡池类型
- Banner 图
- 开始时间
- 结束时间
- 描述
- 状态

---

### 3.2.10 抽卡池内容配置
用于配置池中有哪些角色或道具。

字段建议：
- 所属卡池
- 目标类型（角色/道具）
- 目标 ID
- 权重
- 是否 UP
- 排序

---

## 3.3 前台演示模块

### 3.3.1 前台登录
功能点：
- 用户登录
- Token 保存
- 登录后跳转抽卡页面

---

### 3.3.2 抽卡页
功能点：
- 选择抽卡池
- 单抽
- 十连（可选）
- 展示抽到的角色
- 展示角色立绘、名称、稀有度、阵营

---

### 3.3.3 抽卡结果展示
结果页建议展示：
- 抽到的角色大图
- 角色头像
- 名称
- 稀有度
- 阵营
- 简要描述
- 再抽一次按钮

---

## 3.4 工程与安全模块

### 3.4.1 统一返回与异常处理
功能点：
- 统一响应格式
- 全局异常拦截
- 参数校验异常处理
- 业务异常处理
- 未授权异常处理

---

### 3.4.2 安全控制
功能点：
- Spring Security 认证授权
- JWT 校验
- 接口权限控制
- 方法级权限控制
- 密码加密
- 登录失败限制
- 限流防刷

---

### 3.4.3 审计与日志
功能点：
- 操作审计日志
- 登录日志
- 错误日志
- 请求链路日志
- TraceId 跟踪

---

### 3.4.4 监控与健康检查
功能点：
- 应用健康检查
- 数据库连接状态
- Redis 状态
- JVM 指标
- 接口耗时指标
- 活跃连接数

---

### 3.4.5 定时任务
功能点：
- 日志清理
- 缓存预热
- 过期卡池检查
- 资源失效巡检

---

## 4. 技术栈选取与功能对应

## 4.1 后端技术栈

### 4.1.1 Java 21
用途：
- 作为主开发语言
- 使用现代语法和长期支持版本
- 提高项目长期维护能力

---

### 4.1.2 Spring Boot
用途：
- 快速搭建后端服务
- 提供自动配置能力
- 统一整合 Web、Security、Redis、Quartz、Actuator 等生态

适用模块：
- 全部后端模块

---

### 4.1.3 Spring MVC
用途：
- 提供 RESTful API 接口
- 处理前后端交互

适用模块：
- 所有 Controller 接口

---

### 4.1.4 Spring Security
用途：
- 登录认证
- 权限控制
- 接口鉴权
- 方法级权限注解
- 安全拦截器链

适用模块：
- 登录
- 用户权限
- 菜单权限
- 前台登录保护
- 后台管理接口保护

---

### 4.1.5 JWT
用途：
- 无状态登录认证
- 前后端分离场景下的 Token 认证

适用模块：
- 后台登录
- 前台登录

---

### 4.1.6 MyBatis-Plus
用途：
- 快速完成单表 CRUD
- 分页查询
- 条件构造器
- 乐观锁
- 逻辑删除
- 自动填充

适用模块：
- 用户管理
- 部门管理
- 角色管理
- 游戏配置模块
- 文件记录模块

---

### 4.1.7 MySQL
用途：
- 核心业务数据存储
- 系统表与游戏配置表存储

适用模块：
- 全部业务模块

---

### 4.1.8 Redis
用途：
- Token 与在线状态缓存
- 验证码缓存
- 登录失败次数控制
- 接口限流
- 热点配置缓存

适用模块：
- 登录
- 安全
- 在线用户
- 抽卡池热点配置
- 限流控制

---

### 4.1.9 MinIO
用途：
- 存储立绘、头像、图标、Banner 等静态资源
- 统一文件对象存储管理

适用模块：
- 角色图片上传
- 武器图标
- 道具图标
- 卡池 Banner
- 文件管理模块

---

### 4.1.10 Quartz
用途：
- 定时任务调度
- 定时检查卡池状态
- 缓存预热
- 日志归档清理

适用模块：
- scheduler 模块

---

### 4.1.11 springdoc-openapi / Swagger UI
用途：
- 自动生成接口文档
- 联调测试
- 接口调试

适用模块：
- 全部 API

---

### 4.1.12 Jakarta Validation
用途：
- 参数校验
- 表单请求校验
- 防止脏数据进入系统

适用模块：
- 所有新增/编辑接口

---

### 4.1.13 Lombok
用途：
- 减少 Java 样板代码
- 自动生成 getter/setter/构造器

适用模块：
- 实体类、DTO、VO

---

### 4.1.14 MapStruct
用途：
- Entity/DTO/VO 转换
- 提高对象映射效率与可维护性

适用模块：
- Service 层数据转换

---

### 4.1.15 Hutool
用途：
- 常用工具类
- 字符串、日期、文件、集合、ID 生成等辅助开发

适用模块：
- 公共工具层

---

### 4.1.16 Logback
用途：
- 应用日志输出
- 错误日志记录
- SQL / 请求日志

适用模块：
- 全项目

---

### 4.1.17 Spring Boot Actuator
用途：
- 健康检查
- 监控指标
- 服务状态查看

适用模块：
- monitor 模块

---

## 4.2 前端技术栈

### 4.2.1 React
用途：
- 构建管理后台和抽卡演示前台

适用模块：
- admin
- gacha

---

### 4.2.2 TypeScript
用途：
- 提供类型安全
- 减少前端数据结构错误
- 提升可维护性

适用模块：
- 全前端项目

---

### 4.2.3 Vite
用途：
- 前端构建工具
- 本地开发服务
- 提高开发启动速度与打包效率

适用模块：
- 全前端项目

---

### 4.2.4 React Router
用途：
- 页面路由管理
- 管理后台路由
- 前台抽卡页路由

适用模块：
- 管理后台页面
- 抽卡演示页面

---

### 4.2.5 Axios
用途：
- 统一请求封装
- Token 自动携带
- 请求拦截
- 响应拦截
- 错误统一处理

适用模块：
- 所有接口请求

---

### 4.2.6 Ant Design
用途：
- 后台 UI 组件库
- 表格、表单、树、弹窗、上传组件等

适用模块：
- 用户管理
- 角色管理
- 菜单管理
- 游戏配置页
- 文件管理页

---

### 4.2.7 Ant Design Pro / ProComponents
用途：
- 中后台模板与高级组件
- ProTable、ProForm、ProDescriptions、ModalForm、DrawerForm

适用模块：
- 几乎全部后台列表与表单页面

---

### 4.2.8 Tailwind CSS
用途：
- 用于前台抽卡页的快速样式构建
- 适合做视觉展示页、卡片布局、按钮交互
- 可以和 Ant Design 并存，但建议主要用于前台演示页而不是后台管理

适用模块：
- 抽卡页面
- 结果展示页
- 登录页美化

说明：
- 管理后台建议还是以 Ant Design 为主
- 演示页和游戏风格区域可以用 Tailwind CSS 快速实现更自由的界面

---

### 4.2.9 Zustand
用途：
- 轻量级全局状态管理
- 管理用户信息、Token、当前卡池等状态

适用模块：
- 登录状态
- 抽卡状态
- 全局用户上下文

---

### 4.2.10 dayjs
用途：
- 日期时间格式化
- 卡池时间展示
- 日志时间展示

适用模块：
- 卡池配置
- 日志列表
- 详情页

---

### 4.2.11 Framer Motion
用途：
- 前台抽卡动画
- 页面切换动画
- 卡片浮现、缩放、翻转等动效

适用模块：
- 抽卡按钮点击反馈
- 抽卡结果展示
- 卡片出现动画

说明：
- 如果只是做简单演示，Framer Motion 足够
- 不建议为这个项目上过重的 3D 动画库

---

### 4.2.12 Lottie React（可选）
用途：
- 展示抽卡动画、稀有角色出现特效、空状态插画

适用模块：
- 抽卡结果页
- 登录页插画
- 成功提示动画

说明：
- 适合快速接入美术导出的动画 JSON
- 可选，不是必须

---

### 4.2.13 clsx / classnames
用途：
- 动态 class 拼接
- Tailwind CSS 场景下更方便写条件样式

适用模块：
- 抽卡页
- 自定义组件

---

### 4.2.14 react-hook-form（可选）
说明：
本项目后台表单优先建议直接使用 Ant Design ProForm。  
如果后续需要做更灵活的自定义表单或轻量表单，也可以在前台使用 react-hook-form。

---

### 4.2.15 TanStack Query（可选）
用途：
- 服务端数据缓存
- 请求状态管理
- 列表自动刷新
- 提高接口复用体验

适用模块：
- 配置列表页
- 详情页
- 卡池列表
- 抽卡池数据查询

说明：
- 如果项目规模不大，可以先不引入
- 若后续接口变多，推荐加入

---

## 4.3 各功能对应技术选型汇总

| 功能 | 推荐技术 |
|---|---|
| 登录认证 | Spring Security + JWT + Axios 拦截器 |
| 用户权限 | Spring Security + RBAC |
| CRUD 列表页 | React + Ant Design ProTable + Axios |
| 表单页 | ProForm / ModalForm / DrawerForm |
| 图片上传 | Ant Upload + Spring Boot + MinIO |
| 文件存储 | MinIO |
| 技能效果配置 | ProForm + Form.List |
| 抽卡功能 | Spring Boot + Redis（可选缓存）+ React |
| 抽卡动画 | Framer Motion + Tailwind CSS |
| 系统监控 | Spring Boot Actuator |
| 日志审计 | AOP + Logback + 数据库日志表 |
| 定时任务 | Quartz |
| 数据校验 | Jakarta Validation |
| 接口文档 | springdoc-openapi |
| 缓存与限流 | Redis |
| 时间处理 | dayjs |
| 状态管理 | Zustand |
| 页面路由 | React Router |

---

## 5. 数据库设计

数据库建议按两大类设计：

1. 系统管理表
2. 游戏配置表

---

## 5.1 系统管理表设计

### 5.1.1 sys_user（用户表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| username | varchar(64) | 登录账号 |
| password_hash | varchar(255) | 加密密码 |
| nickname | varchar(64) | 昵称 |
| email | varchar(128) | 邮箱 |
| phone | varchar(32) | 手机号 |
| dept_id | bigint | 所属部门 |
| status | tinyint | 状态 |
| last_login_time | datetime | 最后登录时间 |
| last_login_ip | varchar(64) | 最后登录 IP |
| created_by | bigint | 创建人 |
| created_time | datetime | 创建时间 |
| updated_by | bigint | 更新人 |
| updated_time | datetime | 更新时间 |
| deleted | tinyint | 逻辑删除 |
| version | int | 乐观锁版本 |

---

### 5.1.2 sys_dept（部门表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| parent_id | bigint | 上级部门 |
| dept_name | varchar(128) | 部门名称 |
| leader | varchar(64) | 负责人 |
| phone | varchar(32) | 联系电话 |
| email | varchar(128) | 邮箱 |
| sort | int | 排序 |
| status | tinyint | 状态 |
| created_time | datetime | 创建时间 |
| updated_time | datetime | 更新时间 |

---

### 5.1.3 sys_role（角色表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| role_code | varchar(64) | 角色编码 |
| role_name | varchar(128) | 角色名称 |
| data_scope | varchar(32) | 数据权限范围 |
| status | tinyint | 状态 |
| remark | varchar(255) | 备注 |
| created_time | datetime | 创建时间 |
| updated_time | datetime | 更新时间 |

---

### 5.1.4 sys_menu（菜单表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| parent_id | bigint | 父菜单 |
| menu_type | varchar(16) | 目录/菜单/按钮 |
| menu_name | varchar(128) | 名称 |
| path | varchar(255) | 路由路径 |
| component | varchar(255) | 组件路径 |
| permission_code | varchar(128) | 权限标识 |
| icon | varchar(64) | 图标 |
| sort | int | 排序 |
| visible | tinyint | 是否可见 |
| status | tinyint | 状态 |
| created_time | datetime | 创建时间 |
| updated_time | datetime | 更新时间 |

---

### 5.1.5 sys_user_role（用户角色关系表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| user_id | bigint | 用户 ID |
| role_id | bigint | 角色 ID |

---

### 5.1.6 sys_role_menu（角色菜单关系表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| role_id | bigint | 角色 ID |
| menu_id | bigint | 菜单 ID |

---

### 5.1.7 sys_login_log（登录日志表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| username | varchar(64) | 用户名 |
| login_ip | varchar(64) | 登录 IP |
| browser | varchar(128) | 浏览器 |
| os | varchar(128) | 操作系统 |
| login_status | tinyint | 成功/失败 |
| message | varchar(255) | 结果说明 |
| login_time | datetime | 登录时间 |

---

### 5.1.8 sys_operation_log（操作日志表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| module_name | varchar(128) | 模块名 |
| biz_type | varchar(64) | 业务类型 |
| request_uri | varchar(255) | 请求地址 |
| request_method | varchar(16) | 请求方法 |
| operator_id | bigint | 操作人 ID |
| operator_name | varchar(64) | 操作人 |
| request_param | text | 请求参数 |
| response_data | text | 响应摘要 |
| cost_time | int | 耗时 ms |
| operation_time | datetime | 操作时间 |

---

### 5.1.9 sys_online_user（在线用户表/缓存映射表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| user_id | bigint | 用户 ID |
| username | varchar(64) | 用户名 |
| token | varchar(255) | 当前 token 摘要 |
| login_ip | varchar(64) | 登录 IP |
| last_active_time | datetime | 最后活跃时间 |
| status | tinyint | 在线状态 |

---

### 5.1.10 sys_dict（字典类型表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| dict_code | varchar(64) | 字典编码 |
| dict_name | varchar(128) | 字典名称 |
| status | tinyint | 状态 |
| remark | varchar(255) | 备注 |

---

### 5.1.11 sys_dict_item（字典项表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| dict_id | bigint | 字典 ID |
| item_label | varchar(128) | 显示名称 |
| item_value | varchar(128) | 字典值 |
| sort | int | 排序 |
| status | tinyint | 状态 |

---

### 5.1.12 sys_file（文件表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| biz_type | varchar(64) | 业务类型 |
| biz_id | bigint | 业务主键 |
| origin_name | varchar(255) | 原始文件名 |
| file_name | varchar(255) | 存储文件名 |
| content_type | varchar(128) | 文件类型 |
| file_size | bigint | 文件大小 |
| storage_type | varchar(32) | 存储方式 |
| bucket | varchar(128) | 存储桶 |
| object_key | varchar(255) | 对象键 |
| url | varchar(500) | 文件访问地址 |
| uploaded_by | bigint | 上传人 |
| uploaded_time | datetime | 上传时间 |

---

## 5.2 游戏配置表设计

### 5.2.1 game_faction（阵营表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| code | varchar(64) | 阵营编码 |
| name | varchar(128) | 阵营名称 |
| description | varchar(255) | 描述 |
| icon_url | varchar(500) | 图标地址 |
| sort | int | 排序 |
| status | tinyint | 状态 |
| created_time | datetime | 创建时间 |
| updated_time | datetime | 更新时间 |

---

### 5.2.2 game_character（角色表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| code | varchar(64) | 角色编码 |
| name | varchar(128) | 角色名称 |
| title | varchar(128) | 称号 |
| rarity | int | 稀有度 |
| gender | varchar(16) | 性别 |
| faction_id | bigint | 阵营 ID |
| level_cap | int | 等级上限 |
| hp_base | decimal(12,2) | 基础生命 |
| atk_base | decimal(12,2) | 基础攻击 |
| def_base | decimal(12,2) | 基础防御 |
| speed_base | decimal(12,2) | 基础速度 |
| avatar_url | varchar(500) | 头像 |
| portrait_url | varchar(500) | 立绘 |
| description | text | 描述 |
| status | tinyint | 状态 |
| created_time | datetime | 创建时间 |
| updated_time | datetime | 更新时间 |

---

### 5.2.3 game_weapon（武器表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| code | varchar(64) | 武器编码 |
| name | varchar(128) | 武器名称 |
| type | varchar(32) | 武器类型 |
| rarity | int | 稀有度 |
| atk_bonus | decimal(12,2) | 攻击加成 |
| hp_bonus | decimal(12,2) | 生命加成 |
| def_bonus | decimal(12,2) | 防御加成 |
| icon_url | varchar(500) | 图标地址 |
| description | text | 描述 |
| status | tinyint | 状态 |
| created_time | datetime | 创建时间 |
| updated_time | datetime | 更新时间 |

---

### 5.2.4 game_skill（技能表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| code | varchar(64) | 技能编码 |
| name | varchar(128) | 技能名称 |
| skill_type | varchar(32) | 技能类型 |
| target_type | varchar(32) | 目标类型 |
| cooldown | int | 冷却时间 |
| energy_cost | int | 能量消耗 |
| icon_url | varchar(500) | 图标地址 |
| description | text | 描述 |
| status | tinyint | 状态 |
| created_time | datetime | 创建时间 |
| updated_time | datetime | 更新时间 |

---

### 5.2.5 game_skill_effect（技能效果表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| skill_id | bigint | 技能 ID |
| effect_type | varchar(32) | 效果类型 |
| target_scope | varchar(32) | 作用目标范围 |
| formula_type | varchar(32) | 公式类型 |
| value_1 | decimal(12,4) | 数值参数 1 |
| value_2 | decimal(12,4) | 数值参数 2 |
| duration | int | 持续回合 |
| trigger_rate | decimal(8,4) | 触发概率 |
| effect_params_json | json | 扩展参数 |
| description | varchar(255) | 说明 |
| sort | int | 排序 |

说明：
- `effect_type` 示例：DAMAGE、HEAL、BUFF、DEBUFF、ADD_SHIELD
- `formula_type` 示例：FIXED、RATE、MIXED
- `effect_params_json` 用于扩展复杂参数，避免字段爆炸

---

### 5.2.6 game_character_skill（角色技能关系表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| character_id | bigint | 角色 ID |
| skill_id | bigint | 技能 ID |
| slot_type | varchar(32) | 技能槽位 |
| unlock_level | int | 解锁等级 |
| sort | int | 排序 |

说明：
- `slot_type` 示例：NORMAL、ACTIVE、PASSIVE、ULTIMATE

---

### 5.2.7 game_enemy（敌人表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| code | varchar(64) | 敌人编码 |
| name | varchar(128) | 敌人名称 |
| enemy_type | varchar(32) | 敌人类型 |
| faction_id | bigint | 阵营 ID |
| level | int | 等级 |
| hp_base | decimal(12,2) | 基础生命 |
| atk_base | decimal(12,2) | 基础攻击 |
| def_base | decimal(12,2) | 基础防御 |
| speed_base | decimal(12,2) | 基础速度 |
| avatar_url | varchar(500) | 头像 |
| portrait_url | varchar(500) | 立绘 |
| description | text | 描述 |
| status | tinyint | 状态 |
| created_time | datetime | 创建时间 |
| updated_time | datetime | 更新时间 |

---

### 5.2.8 game_enemy_skill（敌人技能关系表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| enemy_id | bigint | 敌人 ID |
| skill_id | bigint | 技能 ID |
| sort | int | 排序 |

---

### 5.2.9 game_item（道具表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| code | varchar(64) | 道具编码 |
| name | varchar(128) | 道具名称 |
| item_type | varchar(32) | 道具类型 |
| rarity | int | 稀有度 |
| icon_url | varchar(500) | 图标 |
| stack_limit | int | 堆叠上限 |
| description | text | 描述 |
| status | tinyint | 状态 |
| created_time | datetime | 创建时间 |
| updated_time | datetime | 更新时间 |

---

### 5.2.10 game_item_effect（道具效果表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| item_id | bigint | 道具 ID |
| effect_type | varchar(32) | 效果类型 |
| target_scope | varchar(32) | 目标范围 |
| formula_type | varchar(32) | 公式类型 |
| value_1 | decimal(12,4) | 数值参数 1 |
| value_2 | decimal(12,4) | 数值参数 2 |
| duration | int | 持续回合 |
| effect_params_json | json | 扩展参数 |
| description | varchar(255) | 说明 |
| sort | int | 排序 |

---

### 5.2.11 game_gacha_pool（抽卡池表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| code | varchar(64) | 卡池编码 |
| name | varchar(128) | 卡池名称 |
| pool_type | varchar(32) | 卡池类型 |
| banner_url | varchar(500) | Banner 图 |
| start_time | datetime | 开始时间 |
| end_time | datetime | 结束时间 |
| description | text | 描述 |
| status | tinyint | 状态 |
| created_time | datetime | 创建时间 |
| updated_time | datetime | 更新时间 |

---

### 5.2.12 game_gacha_pool_entry（抽卡池条目表）
| 字段名 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| pool_id | bigint | 卡池 ID |
| target_type | varchar(32) | 目标类型 |
| target_id | bigint | 目标 ID |
| weight | int | 权重 |
| is_up | tinyint | 是否 UP |
| sort | int | 排序 |

说明：
- `target_type` 可取 `character` 或 `item`
- 抽卡逻辑按 `weight` 做随机

---

## 5.3 表关系设计说明

### 系统管理关系
- `sys_user` -> `sys_dept`：多对一
- `sys_user` -> `sys_role`：多对多，通过 `sys_user_role`
- `sys_role` -> `sys_menu`：多对多，通过 `sys_role_menu`

### 游戏配置关系
- `game_character` -> `game_faction`：多对一
- `game_enemy` -> `game_faction`：多对一
- `game_character` -> `game_skill`：多对多，通过 `game_character_skill`
- `game_enemy` -> `game_skill`：多对多，通过 `game_enemy_skill`
- `game_skill` -> `game_skill_effect`：一对多
- `game_item` -> `game_item_effect`：一对多
- `game_gacha_pool` -> `game_gacha_pool_entry`：一对多

---

## 5.4 数据建模建议

### 5.4.1 不要把所有效果字段都堆在技能表里
技能和道具效果应拆成单独效果表，否则后期会出现字段爆炸问题。

---

### 5.4.2 配置字段和扩展字段结合
建议保留常用字段用于筛选和查询，再增加 `json` 扩展参数用于复杂配置。

例如：
- 核心字段：`effect_type`、`target_scope`、`duration`
- 扩展字段：`effect_params_json`

---

### 5.4.3 图片资源只存地址和文件记录
不要把图片直接存进 MySQL。  
统一存 MinIO，对数据库只记录：
- 文件 URL
- 文件 ID
- 业务关联关系

---

### 5.4.4 审计字段统一
建议大多数表统一带上：
- `created_time`
- `updated_time`
- `created_by`（可选）
- `updated_by`（可选）
- `status`
- `deleted`（适合系统表和部分业务表）

---

## 5.5 后续可扩展设计

当前版本已经够用，但未来可以继续扩展：

- 角色职业表 `game_job`
- 角色成长曲线表 `game_character_growth`
- 武器适配关系表 `game_character_weapon`
- 配置版本表 `game_config_version`
- 配置发布记录表
- 多语言文本表
- 游戏公告表
- 活动配置表

---

## 6. 实施建议

### 第一阶段
- 完成登录、权限、用户、部门、角色、菜单
- 打通统一异常处理、统一返回、日志能力
- 完成文件上传

### 第二阶段
- 完成阵营、角色、技能、技能效果
- 完成敌人、武器、道具
- 完成图片上传与替换

### 第三阶段
- 完成抽卡池与抽卡接口
- 完成前台登录与抽卡页面
- 增加简单动画表现

### 第四阶段
- 增加在线用户
- 增加限流
- 增加监控
- 增加定时任务
- 增加配置版本管理

---

## 7. 结论

本项目适合作为一个兼具学习价值和落地价值的完整练手项目。  
技术路线明确，模块边界清晰，数据模型也具有较好的扩展性。

最终推荐的核心方案如下：

### 后端
- Java 21
- Spring Boot
- Spring Security
- JWT
- MyBatis-Plus
- MySQL
- Redis
- MinIO
- Quartz
- springdoc-openapi
- Actuator

### 前端
- React
- TypeScript
- Vite
- Ant Design
- Ant Design Pro
- Axios
- Zustand
- Tailwind CSS
- Framer Motion

### 数据库设计原则
- 通用后台与游戏配置分离
- 主表 + 关系表 + 效果表
- 文件走对象存储
- 支持配置扩展与后续演进

该方案既能满足当前阶段的开发目标，也为后续扩展预留了空间。
