# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

若依(RuoYi)是一个基于 Spring Boot 4.x 的开源后台管理系统。提供完整的后台管理解决方案，包括用户管理、角色权限控制、部门管理、菜单管理、定时任务、代码生成等功能。

**技术栈：**
- Java 17, Spring Boot 4.0.3
- Apache Shiro (安全认证框架)
- MyBatis + PageHelper (ORM/分页插件)
- Thymeleaf (服务端模板引擎)
- MySQL + Druid (数据库/连接池)
- Springdoc OpenAPI (API文档)

## 构建命令

```bash
# 构建整个项目
mvn clean package

# 跳过测试构建
mvn clean package -DskipTests

# 安装到本地Maven仓库
mvn clean install

# 运行应用（构建后）
java -jar ruoyi-admin/target/ruoyi-admin.jar

# 开发模式运行（支持热部署，需在ruoyi-admin目录下执行）
mvn spring-boot:run
```

## 模块架构

项目采用多模块Maven结构：

| 模块 | 说明 |
|------|------|
| `ruoyi-admin` | 应用入口、Web控制器、Thymeleaf模板 |
| `ruoyi-framework` | 核心配置（Shiro、Druid、MyBatis）、AOP切面、安全组件 |
| `ruoyi-system` | 系统业务模块 - 用户、角色、菜单、部门、岗位、字典、参数、通知、操作日志、登录日志 |
| `ruoyi-common` | 公共组件 - 工具类、基类、注解、枚举、异常 |
| `ruoyi-generator` | 代码生成器（Velocity模板）- 根据数据库表生成CRUD代码 |
| `ruoyi-quartz` | 定时任务模块（Quartz集成） |

**依赖关系：** ruoyi-admin → ruoyi-framework/ruoyi-generator/ruoyi-quartz → ruoyi-system → ruoyi-common

## 核心架构模式

### Controller层
控制器继承 `BaseController`（`ruoyi-common/.../core/controller/BaseController.java`），提供：
- `startPage()` / `getDataTable()` - 分页查询
- `toAjax(int rows)` - 将服务层结果转换为AjaxResult
- `getSysUser()` / `getUserId()` / `getLoginName()` - 获取当前登录用户信息
- `success()` / `error()` - 标准响应封装

### Service层
- Service对应Mapper接口（MyBatis），位于 `ruoyi-system/.../mapper/`
- XML映射文件位于 `ruoyi-system/src/main/resources/mapper/`
- 通过 `@DataScope` 注解实现数据权限过滤

### Entity层
实体类继承 `BaseEntity`，包含通用审计字段：`createBy`、`createTime`、`updateBy`、`updateTime`、`remark`、`params`

### 响应格式
`AjaxResult` 继承 `HashMap<String, Object>`，标准响应结构：
- `code`：0（成功）、301（警告）、500（错误）
- `msg`：提示信息
- `data`：数据对象（可选）

### 自定义注解（ruoyi-common/.../annotation/）
- `@Log(title, businessType)` - 记录操作日志到sys_oper_log表
- `@DataScope(deptAlias, userAlias)` - 数据权限过滤（行级权限）
- `@DataSource(value)` - 动态数据源切换（主从切换）
- `@Excel` - Excel导入导出字段标记
- `@RepeatSubmit(interval)` - 防重复提交

### 安全框架
- Shiro配置位于 `ruoyi-framework/.../config/ShiroConfig.java`
- 自定义Realm：`ruoyi-framework/.../shiro/realm/UserRealm.java`
- 控制器方法使用 `@RequiresPermissions("模块:操作")` 进行权限控制
- 密码加密：SHA256 + 盐值

## 数据库配置

配置文件：`ruoyi-admin/src/main/resources/application-druid.yml`
- 默认数据库：MySQL，数据库名 `ry`
- 默认账号：root/password
- 初始化脚本位于 `sql/` 目录（ry_20250416.sql）

## 新增功能

1. 创建数据库表
2. 使用代码生成器：系统工具 → 代码生成 → 导入表 → 生成代码
3. 生成的代码包括：Entity、Mapper、Service、Controller、Thymeleaf模板
4. 手动开发请遵循现有模式：
   - Entity继承 `BaseEntity`，放在 `ruoyi-system/.../domain/`
   - Mapper接口放在 `ruoyi-system/.../mapper/`，XML放在 `resources/mapper/`
   - Service接口和实现类放在 `ruoyi-system/.../service/`
   - Controller继承 `BaseController`，放在 `ruoyi-admin/.../web/controller/`
   - Thymeleaf模板放在 `ruoyi-admin/src/main/resources/templates/`

## API文档

本地运行后访问 Swagger UI：`http://localhost/swagger-ui.html`