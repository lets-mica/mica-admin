# AGENTS.md

This file provides guidance to AI coding agents (Codex / Claude Code / AtomCode 等) when working with code in this repository.

## 项目概述

mica-admin 是基于 [mica](https://gitee.com/596392912/mica) 工具集的低代码权限管理平台，使用 Maven、Spring Boot 4.1、Spring Security、MyBatis-Plus（后端）+ Vben Admin 5.x（前端）+ uniapp x（移动 App）。

仓库根目录结构（mono-repo，单 git 仓库）：

| 目录 | 说明 | 技术栈 |
|---|---|---|
| `mica-admin-server/` | Spring Boot 后端（Java 17+） | Maven 模块 |
| `mica-admin-web/` | Web 管理端（Vben Admin 5.x 本地化） | Vite + Vue 3 + Naive UI |
| `mica-admin-uniapp/` | **移动 App（uniapp x）** | uniapp x + Vue 3 + TypeScript + Pinia |
| `docs/` | 设计文档 | - |

> **`mica-admin-uniapp/` 不进 Maven**：它是独立的 npm/pnpm 工程，与 `mica-admin-web/` 平级。
> 三者放在同一 git 仓库是为了 AI 编码时能"看见完整上下文",便于跨模块协作。

`.agents/skills/` 下有三套开发配方 skill（`mica-admin-backend` / `mica-admin-web` / `mica-admin-uniapp`），对应模块编码时先加载对应 skill，不要凭空发明 CRUD 套路。

## 工作准则(必读)

- **❌ 禁止擅自 `git commit` / `git push`**。所有变更默认保持 `M` / `A` 状态,等用户明确说"提交"、"commit"、"push" 时再执行。需要提交时,先把 `git status` 摘要给用户看一眼。
- **❌ 禁止擅自重命名既有字段**。即使觉得"更合理"也不动,字段名/列名属于业务决策,改之前必须先和用户确认。
- **✅ 改动默认只改类型,不改命名**(除非用户明确要求)。
- 命名 / 删文件 / 改 schema 之前,**先用 `AskUserQuestion` 确认**,不要先斩后奏。

## 构建命令

### 后端 (`mica-admin-server`)

从仓库根目录执行：

```bash
# 默认 dev profile，跳过前端构建
mvn package
# 生产构建：触发 pnpm install + pnpm build:prod，把 dist 打入 META-INF/resources
mvn clean package -Pprod -U -Dmaven.test.skip=true

# 单测
mvn test -Dtest=ClassName#methodName -DfailIfNoTests=false

# 本地启动
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

Maven profile 行为：
- `dev`（默认激活）：`skipNpmBuild=true`，不构建前端。
- `prod`：`skipNpmBuild=false`，通过 `exec-maven-plugin` 触发前端构建，并把 `mica-admin-web/dist` 复制到 `META-INF/resources`，与后端 jar 合并。

### 前端 (`mica-admin-web`)

```bash
cd mica-admin-web
pnpm install
pnpm dev               # Vite dev server，端口 5888，/api 代理到 http://localhost:8080
pnpm typecheck         # vue-tsc --noEmit --skipLibCheck
pnpm lint              # eslint --fix
pnpm build             # 类型检查 + 生产构建
pnpm build:prod        # 仅打包，跳过类型检查（Maven prod profile 调的就是这个）
pnpm build:analyze     # 构建并分析包体积
```

## 后端架构 (`mica-admin-server`)

主包：`net.dreamlu.mica.admin`，源码 `src/main/java/`：

- `net.dreamlu.mica.admin.common` — 公共常量（`ApiCode`、`MicaAdminConstants`）。
- `net.dreamlu.mica.admin.framework` — 框架核心：安全、MyBatis、AOP 日志、控制器基类、VO、工具类。
- `net.dreamlu.mica.admin.project` — 业务模块，目前主要是 `project.system`（用户/角色/菜单/部门/字典/文件存储/监控/日志/通知）。

### 关键框架细节

- **容器**：Tomcat（Spring Boot 4.1 已移除 Undertow 适配），日志 Log4j2（非 Logback）。
- **ORM**：MyBatis-Plus 3.5 + Druid。实体扫描 `net.dreamlu.mica.admin.**.entity`；Mapper XML 位于 `classpath:net/dreamlu/mica/admin/**/mapper/*Mapper.xml`。
- **存储**：MySQL（schema 见 `docs/database/mysql.sql`）+ Redis（localhost:6379）。
- **安全**：Spring Security + JWT（HMAC，密钥在 `mica.security.jwt-token.secret`）+ RSA 公钥加密登录密码 + 算术图形验证码。配置见 `framework.config.MicaAdminSecurityConfig`。
  - 放行白名单在 `application.yml` 的 `mica.security.permit-all` 中。
  - 表单登录端点：`POST /api/session`（form-urlencoded）。
  - 注销端点：`GET /api/logout`。
  - 认证相关组件：`framework.security.auth.*`（`SecAuthenticationProvider`、`SecAuthHandler`、`SecWebAuthDetailsSource`、`AuthUserArgumentResolver`）。
  - JWT：`framework.security.jwt.*`（`JwtTokenService`、`JwtTokenStore`、`JwtAuthenticationTokenFilter`、`JwtUser`）。
- **基础类**：`framework.base.BaseModel`（含 `id/created_by/created_at/updated_by/updated_at` 审计字段，由 `framework.mybatis.MybatisPlusMetaObjectHandler` 自动填充）和 `framework.base.BaseController`（统一响应封装）。
- **系统日志**：`@ApiLog` 注解 + AOP 切面（`framework.syslog.SysLogAspect`）→ 事件 → `SysLogListener` 异步落库。
- **API 文档**：`mica-openapi`（Swagger/Knife4j），访问 `/doc.html`。
- **文件存储**：`dromara.x-file-storage`（本地 + OSS 抽象），控制器 `SysFileStorageController`。

### 代码生成

`spring-boot-starter-test` scope 下含 `mybatis-plus-generator` + Freemarker 引擎。生成器入口：`mica-admin-server/src/test/java/net/dreamlu/mica/admin/generator/MysqlAutoGenerator.java`。

执行 `main()` 时：
- 从 `application-dev.yml` 读取 JDBC 配置。
- Entity 继承 `BaseModel`，Controller 继承 `BaseController`。
- 输出到 `src/gen_code/`（在 `.gitignore` 中）。

切换表名时只需修改 `strategyConfig.addInclude(...)`。

## 前端架构（`mica-admin-web/`）

完整说明见 `mica-admin-web/AGENTS.md`。摘要要点：

- 框架：Vue 3.5 + Naive UI 2.44 + Vite 6 + TypeScript 5.7 + Tailwind CSS 4 + Pinia 3。
- **包管理**：pnpm workspace，Vben 源码本地化到 `vben/packages/*`、`vben/core/*`、`vben/tailwind-config/`。`vite.config.ts` 中的 `vbenResolver()` 插件负责解析 `@vben/*`、`@vben-core/*`、`@vben/common-ui/es/*`、`@vben/plugins/*` 等别名到本地路径。
- **后端联调**：dev server 通过 `/api` 代理到 `http://localhost:8080`。
- **认证流程已针对 mica-admin 后端定制**（直接实现在 `src/store/auth.ts` + `src/api/core/auth.ts`，无单独 `auth-mica-admin.*` 文件）：
  - 登录顺序：获取 RSA 公钥 (`GET /api/auth/public-key`) → 获取算术验证码 (`GET /api/auth/captcha`) → `POST /api/session`（密码 RSA 加密，form-urlencoded，字段 `username`/`password`/`validateCodeId`/`validateCode`/`rememberMe`）→ `GET /api/auth/info` → `GET /api/auth/menus`。
- **响应处理**：`src/api/request.ts` 是手写 axios 封装（`createApi()` / `api` / `parsePage()` / `pickData()`），**不使用** Vben 的 `defaultResponseInterceptor`。成功响应直接返回数据体（无 R 包装）；失败才包装为 `{ code: 非0, msg }`；请求 config 加 `skipErrorHandler: true` 可跳过全局错误弹窗。详见"注意事项"的响应约定。
- **路由**：静态路由只有 `src/router/routes/core.ts`（原 `routes/modules/` 目录已删除，不要在那里新增静态路由）。业务页面全部走后端动态路由：`src/router/access.ts` 的 `generateAccessible()` 拉取 `GET /api/auth/menus` 后配合 `import.meta.glob('../views/**/*.vue')` 匹配页面组件。
- **i18n**：`src/locales/langs/{zh-CN,en-US}/`，通过 `vue-i18n` 引用。
- **API 接口层**：手写维护在 `src/api/<module>/<res>.ts`（类型 `interface` + 请求函数）。**无 swagger 代码生成**，后端改字段需手工同步；可用 `/doc.html` 核对。

## 移动 App 架构（`mica-admin-uniapp/`）

- **框架**:uniapp x(Vue 3 + Vite)+ TypeScript + Pinia + Vite。
- **UI**:uni-ui 或 uView Plus(按需引入,跨端一致)。
- **后端联调**:dev server 通过 `/api` 代理到 `http://localhost:8080`(同 Web 端)。
- **认证**:与 Web 端同一套 RSA + 算术验证码流程,实现在 `src/modules/auth/` + `src/utils/rsa.ts`(JSEncrypt;App 端缺 `atob`/`btoa` 时需补 polyfill)。
- **响应**:`src/utils/request.ts` 手写封装(基于 `uni.request`),响应约定同 Web 端——成功直接返回数据体,失败 `R{ code: 非0, msg }`。
- **目录规范**:
  - `src/modules/auth/` — 登录(通用,不修改)
  - `src/modules/{业务}/` — 业务模块
  - `src/modules/extension/` — **二次开发预留**,只新增不修改

## 配置文件

后端：
- `mica-admin-server/src/main/resources/application.yml` — 公共配置（端口、Redis、Mail、MyBatis-Plus、Security 白名单、JWT 密钥）。
- `mica-admin-server/src/main/resources/application-dev.yml` — 本地开发配置（MySQL、Redis、文件存储）。
- `mica-admin-server/src/main/resources/application-prod.yml` — 生产配置。
- `mica-admin-server/src/main/resources/messages/messages*.properties` — i18n 文案。
- `mica-admin-server/src/main/resources/templates/email.ftl` — Freemarker 邮件模板。

前端：
- `mica-admin-web/.env.development` / `.env.production` — `VITE_GLOB_API_URL`（默认 `/api`）、`VITE_PORT`（dev=5888）、`VITE_ROUTER_HISTORY`（dev=`web`、prod=`hash`）、`VITE_APP_NAMESPACE`、`VITE_APP_STORE_SECURE_KEY`。

App:
- `mica-admin-uniapp/.env.development` / `.env.production` — 同 mica-admin-web 的环境变量。

## 部署

- **Linux systemd 脚本**：`script/start.sh`。服务目录约定 `/www/server/${SERVER_NAME}/${SERVER_NAME}.jar`，命令 `start.sh 服务名 {startd|restartd|stopd}`。脚本会自动写入 `/etc/systemd/system/${SERVER_NAME}.service` 并 `enable`。
- **一键发布**：仓库根 `deploy.sh`（`mvn clean package -Pprod -U -Dmaven.test.skip=true` → scp jar 与 `start.sh` 到远端 host `tx` → 远端执行 `restartd` → 清理本地 prod 包）。
- **App 发布**:`mica-admin-uniapp/` 走各平台商店上架流程(不在 deploy.sh 范围内)。仓库当前没有 `.github/workflows`，如需 App CI 需自行创建。

## 前置依赖

- MySQL：导入 `docs/database/mysql.sql`。
- Redis：localhost:6379。
- Java 17+（后端）。
- Node.js 18+ + pnpm（前端 + App）。
- Linux 部署需 jdk8（脚本按序探测 `/www/server/jdk8/`、`/usr/local/jdk`、`/data/jdk`）。

## 编辑器约定（`.editorconfig`）

| 文件类型 | 缩进 |
|---|---|
| `*.java` | Tab |
| `*.{vue,js,json,yml,yaml}` | 2 空格 |
| 其它 | 4 空格 |

行尾 `lf`，UTF-8，文件末尾保留换行（`*.{txt,md}` 除外）。

## 注意事项

- 前端工作**不要**直接改 `vben/` 内的"包对包"导入路径（别名由 `vbenResolver()` 接管，改了反而破坏解析）。
- `vben/` 内**不要**使用 Tailwind `@apply`（历史遗留已批量转为纯 CSS，新增代码继续遵守；原 `scripts/fix-apply.mjs` 已移除）。
- 业务侧 RBAC：路由/菜单/按钮权限通过后端 `sys_menu` + `sys_role_menu` 控制，前端通过 `v-permission` 自定义指令与动态路由消费。
- README 中 TODO 列表（数据权限）尚未实现，新增需求前先确认是否落在该 TODO。
- **响应约定**（Web/App 一致，新写接口必须保持）：成功响应**直接返回数据体，无 `R{code,msg,data}` 包装**——分页返回 MyBatis-Plus IPage 扁平结构 `{ records: [...], total }`，对象/列表直接返回 JSON。失败才由 `R.throwFail(ApiCode.*)` / `framework.config.MicaAdminExceptionTranslator` 包装为 `{ code: 非0, msg, data: null }` 且 HTTP 状态码同步设置。Web 端用 `parsePage()` 解析分页；uniapp 端自动识别 R 包装。

### mica-admin-uniapp(App)

- **二次开发只新增不修改**:`src/modules/extension/` 是二次开发预留目录,通用模块(`auth/`、`profile/` 等)**不要修改**。

## 本文件维护规则

项目结构、构建/测试命令、架构边界、开发约定或本文件记录的其它事实发生变化时，**在同一次变更中更新本文件**：直接把旧陈述替换为当前事实，不要追加历史变更记录。详细的事故报告、基准数据、迁移过程放在 `docs/` 等链接文档中，仅相关时阅读。子模块细则分别在 `mica-admin-web/AGENTS.md` 与 `mica-admin-uniapp/AGENTS.md`，同样遵守本规则。
