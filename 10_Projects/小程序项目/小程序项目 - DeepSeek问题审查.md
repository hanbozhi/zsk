---
type: project-note
status: active
project: 小程序项目
topic: 问题审查

created: 2026-06-05
updated: 2026-06-15
tags:
  - project/小程序项目
  - status/active
---

The user wants me to examine the overall project structure and find problems, but not make any changes. Let me do a thorough exploration of the project. I already have some initial information. Let me continue reading more files to get a complete picture.

Let me read the key files in parallel - the backend pom.xml, the docs, scripts, and explore the backend source structure.
好的，我继续深入分析项目结构。让我并行读取关键文件。
Now let me understand the backend structure more deeply, especially the RC modules and the key source files.
让我继续深入查看后端核心结构和小程序/前端的关键文件。
I now have a very comprehensive picture of the project. Let me also check a few more things to give a complete analysis - specifically the RcAdminController and RcMobileActionController, and the frontend router configuration.
让我再看几个关键文件来完成分析。
Now I have a very comprehensive understanding of the project. Let me compile my findings and present them to the user. I should organize the issues by category and severity.

Let me summarize what I've found:

**Project Overview:**
- This is a Red Cross mini-program project for Karamay city
- 3 sub-projects: `yyyc_boot` (Spring Boot backend), `yyyc_web` (Vue3 admin frontend), `zhsz_rider` (uni-app mini-program)
- Built on BladeX framework (v4.3.0)
- Currently at "demo-ready" stage, not production-ready

**Key Issues I've identified:**

1. **Architecture Issues:**
   - `RcJdbcDataGateway.java` - a 511-line God Object that mixes too many responsibilities
   - `RcAdminController` has a massive if-else chain for module routing instead of using proper dispatching
   - Mobile API uses a single `/blade-rf-mobile/rc` endpoint with action-based routing instead of RESTful design

2. **Naming/Migration Issues:**
   - Still using `rf` naming everywhere (blade-rf-mobile, pages/rf/, api/rf.js)
   - Backend login page still shows "人防系统" (Civil Defense) instead of Red Cross

3. **Security/DevOps Issues:**
   - Docker credentials hardcoded in pom.xml (line 22-26)
   - `/rc/:module` routes have dev-direct access enabled (isAuth: false)
   - Database auto-creation in Java startup code
   - SQL string concatenation risks in RcJdbcDataGateway

4. **Code Quality Issues:**
   - GBK fallback parsing in RcAdminController (line 279) - temporary hack for encoding issues
   - MySQL-specific `LIMIT` syntax not compatible with GaussDB
   - Many commented-out dependencies and code blocks
   - pom.xml has lots of empty lines (103-117)

5. **Dependency Issues:**
   - iTextPDF version mismatch: 5.5.13.3 in dependencyManagement vs 5.5.13.2 in dependencies
   - Multiple JDBC drivers included (MySQL, openGauss, Dameng) - some might be unnecessary
   - Both fastjson and Jackson in the same project

6. **Missing Infrastructure:**
   - Redis not configured/deployed (required for production login)
   - No proper database migration tool (Flyway/Liquibase)
   - Missing deployment configs

Let me organize this clearly.
现在我对整个项目有了全面的了解。以下是我的分析报告。

---

## 📊 项目整体概览

**定位**：克拉玛依市红十字会小程序 + 后台管理系统  
**状态**：**演示基线**，尚未达到生产可上线标准  
**架构**：3 个子项目
| 子项目 | 技术栈 | 说明 |
|---|---|---|
| `yyyc_boot` | Spring Boot 3.2 + BladeX 4.3 | 后端（端口 19527） |
| `yyyc_web` | Vue3 + Vite + AVUE | PC 管理后台（端口 2888） |
| `zhsz_rider` | uni-app (HBuilderX) | 微信小程序 |

---

## 🔴 问题一：架构层 — 严重设计债

### 1. `RcJdbcDataGateway.java` 是典型的"上帝类"（511 行，32KB）

```
d:\klmy\yyyc_boot\src\main\java\org\springblade\modules\rc\service\RcJdbcDataGateway.java
```
**单一类混合了以下职责**：
- 移动端 15 个 action 的 `switch-case` 路由分发
- 后台 11 个模块的 CRUD（直接用 `JdbcTemplate` 拼 SQL）
- `@PostConstruct` 在启动时自动建表（10 张表的 DDL 硬编码在 Java 里）
- 硬编码种子数据插入
- 驼峰/下划线字段转换工具方法
- 内联字符串拼接 SQL（**存在 SQL 注入风险**）

➡ 好消息是已有 10 个模块拆成了正式的 MyBatis Plus 结构（article、notice、training、activity、aed、feedback、donation、message、volunteer + 3 个 registration 子模块）。但 `RcJdbcDataGateway` 的调用分发和建表逻辑尚未完全清理。

### 2. `RcAdminController` 中大量 if-else 分发

```56:96:d:/klmy/yyyc_boot/src/main/java/org/springblade/modules/rc/controller/RcAdminController.java
	@GetMapping("/{module}/page")
	public R<Map<String, Object>> page(@PathVariable String module, ...) {
		// ... 11 个 if-else 判断模块名，手动委托对应 Facade
		if (isFeedback(module)) { return R.data(feedbackFacade.adminPage(...)); }
		if (isDonation(module))  { return R.data(donationFacade.adminPage(...)); }
		// ... 重复 4 个方法 × 11 个模块 = 44 个 if/else 分支
	}
```
同样的 if-else 链在 `page`、`detail`、`submit`、`remove` 四个方法中各重复一遍。应改为 **策略模式 + Map<String, Facade>** 或 Spring 自动注入。

### 3. 移动端接口仍是 action 路由

```
/blade-rf-mobile/rc?action=getHomeData&payload={}
```
所有移动端业务靠一个 `action` 参数区分（`getHomeData`、`listArticles`、`submitDonation` 等），不合 RESTful 规范。代码注释也已标注为临时方案。

---

## 🟠 问题二：命名与路径 — 人防残留

### 1. `rf` 命名大量残留

| 位置 | 当前命名 | 应改为 |
|---|---|---|
| 后端路由 | `blade-rf-mobile/rc` | `blade-rc-mobile` |
| 小程序页面目录 | `pages/rf/`、`pages/rf-sub/` | `pages/rc/`、`pages/rc-sub/` |
| 小程序旧接口 | `api/rf.js` | 已废弃但未删除 |
| 后台登录页 | "人防系统" | "克拉玛依红十字会" |

### 2. 旧业务代码没有清理

后端的 `src/main/java/sql/` 下有大量与人防/医疗监管相关的 SQL（`dsrjc.menu.sql`、`medical_supervision.sql`、`rf_tables.sql`、`bid.menu.sql` 等 20+ 个非 RC 相关 SQL），旧人防后端代码也未删除。

---

## 🟡 问题三：安全性问题

### 1. Docker 仓库密码硬编码在 pom.xml

```22:26:d:/klmy/yyyc_boot/pom.xml
<docker.registry.url>192.168.0.1882</docker.registry.url>
<docker.username>admin111</docker.username>
<docker.password>admin12345</docker.password>
```
凭证已提交到公开 GitHub 仓库。

### 2. 后台 `/rc/:module` 免登录直达

```text
http://localhost:2888/rc/article  ← isAuth: false，可绕过登录
```
虽然已有 `rc.admin.dev-direct-enabled` 配置开关，但当前默认开发模式是放行的。生产环境若忘记关闭，后台数据将无任何认证保护。

### 3. Java 启动时自动建表

`RcJdbcDataGateway.init()` → `createTables()` → `seedDemoData()` 在应用启动时自动执行 DDL。生产环境会导致不可预期的数据库变更。

---

## 🟢 问题四：代码质量

| 问题 | 详情 |
|---|---|
| **SQL 注入风险** | `RcJdbcDataGateway` 中直接用字符串拼接 SQL（`"WHERE " + key + " LIKE '%" + value + "%'"`） |
| **MySQL 方言依赖** | 多处分页使用 `LIMIT`，与 GaussDB 不兼容 |
| **GBK 编码兜底** | `RcAdminController.readJsonBody()` 中做了 GBK fallback，说明 UTF-8 编码问题没有根治 |
| **依赖版本不一致** | iTextPDF 在 dependencyManagement 声明为 `5.5.13.3`，实际 dependencies 使用了 `5.5.13.2` |
| **pom.xml 冗余** | 大量空行（103-117 行），多个被注释的依赖块未清理 |
| **同时引入 fastjson 和 Jackson** | 项目已用 Jackson（Spring 默认），又额外引入 `fastjson 1.2.73`，存在已知 CVE |
| **没有 API 参数校验** | 移动端 `action` 接口的 payload 没有 @Valid/JSR303 校验 |

---

## 🔵 问题五：基础设施缺失

| 缺失项 | 影响 |
|---|---|
| **Redis 未部署** | 正式登录、验证码、Token、缓存全部无法工作 |
| **无数据库迁移工具** | 建表依赖 Java 代码启动，无 Flyway/Liquibase |
| **GaussDB 迁移只做了说明文档** | `gaussdb-migration-notes.md` 写了注意事项但未实际生成方言 SQL |
| **缺少集成测试** | 只有模块级的 WorkflowTest，没有端到端测试 |
| **前端 `.env` 文件** | `yyyc_web/.env.development` 和 `.env.production` 存在但未知是否提交到 Git |
| **微信真实登录未打通** | 当前是小程序本地开发兜底，生产 `code2Session` 未联调 |

---

## 📋 优先级汇总

| 优先级 | 问题 | 风险等级 |
|---|---|---|
| **P0** | RcJdbcDataGateway 清理 + 分页 SQL 防注入 | 生产阻断 |
| **P0** | 移除 pom.xml 硬编码 Docker 密码 | 安全合规 |
| **P1** | 部署 Redis 并恢复正式登录鉴权 | 生产阻断 |
| **P1** | `/rc/:module` 免登录入口收口 | 安全合规 |
| **P1** | 移除 Java 自动建表，改用 SQL 脚本 + Flyway | 生产风险 |
| **P2** | rf → rc 命名统一 | 维护性 |
| **P2** | 清理旧人防代码和 SQL | 可维护性 |
| **P2** | 移除 fastjson，统一用 Jackson | 安全性 |
| **P3** | 清理 pom.xml 冗余和版本不一致 | 代码规范 |
| **P3** | GaussDB 方言 SQL 生成 | 兼容性 |

---

以上是完整的问题梳理。总体判断：**项目已具备演示能力，但从架构和安全性角度看，距离可上线生产还有一段差距**。`docs/current-status.md` 和 `docs/todo-next.md` 中的记录与实际情况基本一致。需要我针对某个具体问题开始修复吗？