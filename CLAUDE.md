# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在此仓库中工作时提供指引。

## 仓库结构

这是一个**基于 git submodule 的 monorepo**（非 workspace 形式）。两个应用是独立的 git 仓库：
- `apps/frontend` → `git@github.com:crazymad-apps/yaojiaji.git` — React 管理后台
- `apps/backend` → `git@github.com:crazymad-apps/common-server.git` — Spring Boot REST API

根目录没有 package.json 或共享 packages 目录，每个应用独立管理。

## 前端 (`apps/frontend`)

**技术栈：** React 18、TypeScript 4.9、MobX 6、Ant Design 5、Craco（CRA 封装）、Yarn

### 常用命令
```bash
yarn install           # 安装依赖（使用内部 npm 镜像：172.16.20.4:40087）
yarn start             # 启动开发服务器，端口 3000（CONFIG_ENV=dev）
yarn start:company     # 使用 company 配置启动开发服务器
yarn build             # 生产构建（CONFIG_ENV=dev）
yarn build:company     # 使用 company 配置生产构建
yarn test              # 运行 Jest 测试
yarn api               # 从后端 http://127.0.0.1:8081/v3/api-docs 重新生成 OpenAPI 客户端
```

### 架构

**状态管理：** MobX 单例 Store，位于 `src/stores/`：
- `AuthStore` — JWT token、localStorage 中的用户信息
- `MenuStore` — 动态菜单树、当前激活路由追踪
- `ModalStore` — 全局弹窗状态
- `CacheDataStore` — 共享的 API 缓存数据

**API 层：** `src/request/openapi/` 由后端 Swagger 规范（`api-docs.json`）自动生成，后端变更后需执行 `yarn api`。手写服务位于 `src/services/`。

**路由：** `src/App.tsx` 定义路由。导航由菜单驱动——`MenuStore` 追踪当前激活菜单项并映射到对应路由。

**环境配置：** 由 `CONFIG_ENV` 环境变量控制（可选值：`dev`、`company`），配置文件位于 `public/config/`。

**提交信息**必须遵循 commitlint 规范：`upd|feat|fix|refactor|docs|chore|style|revert`。

## 后端 (`apps/backend`)

**技术栈：** Java 17、Spring Boot 3.0.2、PostgreSQL、MyBatis（XML mapper）、JWT

### 常用命令
```bash
mvn clean install              # 编译并打包
mvn spring-boot:run            # 启动开发服务器，端口 8081
mvn mybatis-generator:generate # 重新生成 MyBatis 实体类和 Mapper 接口
```

### 架构

**分层结构：** Controller → (Service) → Mapper → DB

**MyBatis：** SQL 写在 `src/main/resources/mapper/` 下的 XML 文件中。实体类和 Mapper 接口通过 `mbg.xml` 代码生成，请勿手动编辑生成文件，变更后执行 `mvn mybatis-generator:generate`。

**认证：** 基于 JWT。`TokenUtil` 负责签发/校验 token，`UserContext` 是请求级别的已认证用户持有者，由过滤器填充。

**OpenAPI：** Swagger UI 地址为 `/swagger-ui.html`，规范地址为 `/v3/api-docs`，前端通过此接口生成 API 客户端。

**数据库：** PostgreSQL，地址 `localhost:5432`，数据库名 `gismap`。Schema 迁移采用手动 SQL 脚本，位于 `src/main/resources/db/migration_export/`（未使用 Flyway/Liquibase）。

## 前后端联调

1. 后端在端口 8081 暴露 REST API，OpenAPI 规范地址为 `/v3/api-docs`
2. 下载规范：`curl http://127.0.0.1:8081/v3/api-docs -o apps/frontend/api-docs.json`
3. 重新生成前端客户端：`cd apps/frontend && yarn api`
4. 生成文件输出到 `src/request/openapi/`，请勿手动编辑

## 部署

前端容器化部署（Nginx 提供静态文件，并反向代理 API 到后端）。Jenkins 流水线文件：`apps/frontend/Jenkinsfile`（dev）和 `apps/frontend/Jenkinsfile_company`（company）。后端部署独立管理。
