# 📝 用提示词实现一个记事本 —— 从零开始的 AI 编程实战教程

> **写给学生的第一句话：**
>
> 这不是一篇纯讲 Java 或 Vue 的教程。这是一篇教你「如何向 AI 提需求」的教程。技术本身会变，但「把模糊想法拆成清晰 prompt」的能力，才是你毕业后最值钱的本事。
>
> 今天我们用一个**记事本**这个小而完整的项目，带你走一遍完整的 prompt-driven 开发流程。

---

## 目录

1. [我们要做什么？](#1-我们要做什么)
2. [Step 1：系统设计 —— 给 AI 的第一道 prompt](#step-1系统设计--给-ai-的第一道-prompt)
3. [Step 2：后端骨架 —— 创建 Spring Boot 项目](#step-2后端骨架--创建-spring-boot-项目)
4. [Step 3：数据层 —— 定义 Note 模型与 SQLite 数据库](#step-3数据层--定义-note-模型与-sqlite-数据库)
5. [Step 4：业务层 —— Service 与 REST API](#step-4业务层--service-与-rest-api)
6. [Step 5：前端骨架 —— 创建 Vue 3 项目](#step-5前端骨架--创建-vue-3-项目)
7. [Step 6：前端组件 —— 笔记列表与编辑器](#step-6前端组件--笔记列表与编辑器)
8. [Step 7：前后端联调 —— Axios 打通最后一公里](#step-7前后端联调--axios-打通最后一公里)
9. [Step 8：集成与验证](#step-8集成与验证)
10. [总结：提示词心法](#总结提示词心法)

---

## 1. 我们要做什么？

一个**极简记事本**，功能不多但完整：

| 功能 | 说明 |
|------|------|
| 📋 笔记列表 | 展示所有笔记标题和更新时间 |
| ➕ 新增笔记 | 填写标题和内容，保存 |
| ✏️ 编辑笔记 | 点进已有笔记修改 |
| 🗑️ 删除笔记 | 删除不需要的笔记 |

**技术栈：**

```
前端：Vue 3 + Axios
后端：Java + Spring Boot + Spring Data JPA
数据库：SQLite
```

> **本章学什么？**
> 学会「把功能需求转化成 AI 能理解的结构化 prompt」。

---

## Step 1：系统设计 —— 给 AI 的第一道 prompt

### 🎯 目标

在你写任何代码之前，先让 AI 帮你画出全貌。

### 💬 Prompt

> 把下面这段 prompt 复制发给你的 AI 助手（ChatGPT / Claude / 豆包 / 通义千问 都可以）：

```
请帮我设计一个「记事本」Web 应用的系统架构。

技术栈要求：
- 后端：Java + Spring Boot 3 + Spring Data JPA
- 数据库：SQLite（通过本地文件存储，不需要安装数据库服务）
- 前端：Vue 3 + Axios

功能需求：
1. 查看所有笔记列表
2. 新增笔记（标题 + 内容）
3. 编辑笔记
4. 删除笔记

数据模型：
- 笔记包含：id、标题、内容、创建时间、更新时间

请给我：
1. 项目的目录结构（前后端分开）
2. 数据库表设计
3. REST API 接口清单（URL、方法、请求体、响应体）
4. 前端组件树
5. 数据流图（前端如何调用后端、后端如何处理）

尽量详细，用中文回答。
```

### 🔍 你会看到什么

AI 会给你一个类似这样的回答框架：

```
📁 project-root/
├── backend/
│   └── src/main/java/com/notepad/
│       ├── entity/Note.java
│       ├── repository/NoteRepository.java
│       ├── service/NoteService.java
│       └── controller/NoteController.java
├── frontend/
│   └── src/
│       ├── api/noteApi.js
│       ├── components/NoteList.vue
│       └── components/NoteEditor.vue
└── README.md

📋 API 清单：
GET    /api/notes       → 获取所有笔记
POST   /api/notes       → 新增笔记
PUT    /api/notes/{id}  → 更新笔记
DELETE /api/notes/{id}  → 删除笔记
```

### 💡 关键学习

| 观察点 | 为什么重要 |
|--------|-----------|
| Prompt 越**结构化**，AI 回复越有条理 | 你给了技术栈、功能列表、期望输出格式，AI 才能针对性回答 |
| 要求"用中文回答" | 避免 AI 默认输出英文 |
| 先求设计再写代码 | 这个顺序叫 **top-down thinking**，AI 开发中同样适用 |

> **进阶思考**：如果 AI 给出的 API 设计少了某个接口，你会怎么补充 prompt？

---

## Step 2：后端骨架 —— 创建 Spring Boot 项目

### 🎯 目标

快速搭建一个可运行的 Spring Boot 后端工程，引入 SQLite 依赖。

### 💬 Prompt

```
我现在要在本地创建一个 Spring Boot 3 项目，使用 SQLite 作为数据库。

请按以下步骤给我完整的指引：

1. 使用 Spring Initializr（start.spring.io）需要勾选哪些依赖？
   - 如果手动创建 Maven 项目，pom.xml 怎么写？

2. 我的项目结构是：
   group: com.notepad
   artifact: notepad-backend
   Java 版本: 17

3. 关键依赖清单：
   - Spring Web
   - Spring Data JPA
   - SQLite JDBC 驱动（用 org.xerial:sqlite-jdbc）
   - 需要配置 Hibernate 方言（org.hibernate.community.dialect.SQLiteDialect）

4. 请给我完整的 application.yml 配置，包括：
   - SQLite 数据库文件路径（存在项目根目录的 data/notepad.db）
   - JPA 配置（自动建表、显示 SQL）
   - 跨域配置提示（后面前端会跨端口调用）

注意：给出可以直接复制使用的代码，不要省略任何内容。
```

### 🔍 你会看到什么

核心的 `application.yml` 配置大概是这样的：

```yaml
spring:
  datasource:
    url: jdbc:sqlite:data/notepad.db
    driver-class-name: org.sqlite.JDBC
  jpa:
    database-platform: org.hibernate.community.dialect.SQLiteDialect
    hibernate:
      ddl-auto: update
    show-sql: true
```

### 💡 关键学习

| 观察点 | 为什么重要 |
|--------|-----------|
| 你指定了**具体依赖名**和**方言类** | SQLite 不是 Spring Boot 默认支持的数据库，不告诉 AI 细节它可能给错配置 |
| 你加了"给出可以直接复制使用的代码" | 防止 AI 给省略号或伪代码 |

### 🛠️ 动手操作

按 AI 给出的指引，创建好 `pom.xml` 和 `application.yml`。

然后运行一次确认项目能编译通过：

```bash
cd backend
./mvnw clean compile
```

> 如果报错，直接把报错信息贴给 AI，说：
> "我运行 mvn compile 报了这个错，请帮我修复：[粘贴错误]"

---

## Step 3：数据层 —— 定义 Note 模型与 SQLite 数据库

### 🎯 目标

创建 Note 实体类、Repository 接口，让 JPA 自动在 SQLite 中建表。

### 💬 Prompt

```
在我的 Spring Boot 项目（com.notepad 包）中，我需要创建数据层。

1. 请给我一个 Note 实体类，放在 entity 包下，包含以下字段：
   - id: Long (自增主键)
   - title: String (标题，不能为空)
   - content: String (内容，用 @Column(columnDefinition = "TEXT") 支持长文本)
   - createdAt: LocalDateTime (创建时间，自动填充)
   - updatedAt: LocalDateTime (更新时间，自动更新)

2. 请给我一个 NoteRepository 接口，放在 repository 包下：
   - 继承 JpaRepository<Note, Long>
   - 添加一个方法：findAllByOrderByUpdatedAtDesc()

3. 实体类中要使用 @PrePersist 和 @PreUpdate 自动处理时间戳

4. 请同时告诉我：启动项目后，如何确认 SQLite 数据库文件和表已经自动创建？

所有代码用 Java 17 风格。
```

### 🔍 你会看到什么

AI 会给你类似这样的代码：

```java
@Entity
@Table(name = "notes")
public class Note {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @NotBlank
    private String title;

    @Column(columnDefinition = "TEXT")
    private String content;

    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;

    @PrePersist
    protected void onCreate() {
        createdAt = LocalDateTime.now();
        updatedAt = LocalDateTime.now();
    }

    @PreUpdate
    protected void onUpdate() {
        updatedAt = LocalDateTime.now();
    }
    // getters & setters ...
}
```

### 💡 关键学习

| 观察点 | 为什么重要 |
|--------|-----------|
| 你明确说了**包名**和**字段类型** | AI 不会猜错包路径或数据类型 |
| 你要求了 `@PrePersist` / `@PreUpdate` | 省了自己手写时间戳逻辑 |
| 你加了一句"启动项目后如何确认" | 让 AI 帮你补充了验证步骤 —— 这是**测试意识**的培养 |

### 🛠️ 动手操作

1. 把 AI 给的代码创建到项目里
2. 启动项目（`./mvnw spring-boot:run`）
3. 检查控制台输出的 SQL 日志，看 `create table notes` 有没有执行
4. 用 AI 给的验证方法确认表已创建

---

## Step 4：业务层 —— Service 与 REST API

### 🎯 目标

创建 NoteService 处理业务逻辑，NoteController 暴露 REST 接口。

### 💬 Prompt

```
现在我要为 Spring Boot 记事本项目添加 Service 和 Controller 层。

接口需求：
1. GET /api/notes - 返回所有笔记列表（按更新时间降序）
2. GET /api/notes/{id} - 根据 ID 获取单条笔记
3. POST /api/notes - 新增笔记（请求体 {title, content}）
4. PUT /api/notes/{id} - 更新笔记（请求体 {title, content}）
5. DELETE /api/notes/{id} - 删除笔记

请给我完整的代码：

1. NoteService.java（放在 service 包下）
   - 每个方法写清楚的注释
   - 处理笔记不存在的异常，抛出自定义异常或使用 Optional

2. NoteController.java（放在 controller 包下）
   - 使用 @RestController 和 @RequestMapping("/api/notes")
   - 使用 @CrossOrigin(origins = "http://localhost:5173") 允许前端跨域访问
   - 返回统一格式的 ResponseEntity
   - 用 @Valid 校验请求体

3. 如果笔记不存在，请定义一个全局异常处理器 GlobalExceptionHandler
   - 放在 exception 包下
   - 使用 @ControllerAdvice
   - 返回 JSON 格式的错误信息 {error: "消息", status: 404}

请给出可直接粘贴使用的完整代码。
```

### 🔍 你会看到什么

Controller 大概是这样的：

```java
@RestController
@RequestMapping("/api/notes")
@CrossOrigin(origins = "http://localhost:5173")
public class NoteController {

    private final NoteService noteService;

    public NoteController(NoteService noteService) {
        this.noteService = noteService;
    }

    @GetMapping
    public ResponseEntity<List<Note>> getAllNotes() {
        return ResponseEntity.ok(noteService.getAllNotes());
    }

    @GetMapping("/{id}")
    public ResponseEntity<Note> getNoteById(@PathVariable Long id) {
        return ResponseEntity.ok(noteService.getNoteById(id));
    }

    @PostMapping
    public ResponseEntity<Note> createNote(@Valid @RequestBody Note note) {
        return ResponseEntity.status(HttpStatus.CREATED).body(noteService.createNote(note));
    }

    @PutMapping("/{id}")
    public ResponseEntity<Note> updateNote(@PathVariable Long id, @Valid @RequestBody Note note) {
        return ResponseEntity.ok(noteService.updateNote(id, note));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteNote(@PathVariable Long id) {
        noteService.deleteNote(id);
        return ResponseEntity.noContent().build();
    }
}
```

### 💡 关键学习

| 观察点 | 为什么重要 |
|--------|-----------|
| 你按**接口清单**一条条描述 | AI 不会漏掉任何接口 |
| 你特意加了 `@CrossOrigin` | Vue 前端运行在 5173 端口，Spring Boot 在 8080，不处理跨域会被浏览器拦截 |
| 你要求了**全局异常处理器** | 这是一个"好代码"的特征，值得让 AI 自动生成 |
| 你每次都加了"请给出可直接粘贴使用的完整代码" | 这是 prompt 工程中的**防省略咒语** |

### 🛠️ 动手操作

1. 粘贴代码到项目里
2. 启动后端，用 curl 或 Postman 测试：
```bash
# 新增笔记
curl -X POST http://localhost:8080/api/notes \
  -H "Content-Type: application/json" \
  -d '{"title":"我的第一条笔记","content":"Hello AI World!"}'

# 获取列表
curl http://localhost:8080/api/notes
```

---

## Step 5：前端骨架 —— 创建 Vue 3 项目

### 🎯 目标

用 Vite 创建 Vue 3 项目，安装 Axios，搭建基本目录。

### 💬 Prompt

```
请指导我使用 Vite 创建 Vue 3 前端项目，用于连接 Spring Boot 记事本后端。

操作步骤：
1. 在项目的 frontend/ 目录下创建 Vue 3 项目
   - 使用 npm create vite@latest
   - 模板选择 vue

2. 安装依赖：
   - axios（HTTP 请求库）
   - 不需要安装额外 UI 库，我们用原生 CSS

3. 请告诉我以下文件的初始代码：
   - src/api/noteApi.js：封装所有对 /api/notes 的请求（使用 axios）
     包括 getAllNotes, getNoteById, createNote, updateNote, deleteNote
     axios 的 baseURL 设置为 http://localhost:8080

4. 目录结构建议：
   src/
   ├── api/
   │   └── noteApi.js
   ├── components/
   │   ├── NoteList.vue    (稍后创建)
   │   └── NoteEditor.vue  (稍后创建)
   ├── App.vue
   ├── main.js
   └── style.css

先给我第一步的创建命令和 noteApi.js 的代码就行，组件的代码后面再问。
```

### 🔍 你会看到什么

`noteApi.js` 大概是这样：

```javascript
import axios from 'axios'

const api = axios.create({
  baseURL: 'http://localhost:8080'
})

export const getAllNotes = () => api.get('/api/notes')
export const getNoteById = (id) => api.get(`/api/notes/${id}`)
export const createNote = (note) => api.post('/api/notes', note)
export const updateNote = (id, note) => api.put(`/api/notes/${id}`, note)
export const deleteNote = (id) => api.delete(`/api/notes/${id}`)
```

### 💡 关键学习

| 观察点 | 为什么重要 |
|--------|-----------|
| 你明确说了**不需要 UI 库** | 否则 AI 可能给你装 Element Plus 或 Naive UI，增加复杂度 |
| 你说了"组件的代码后面再问" | 一次只问一个模块，**分步 prompt** 比一次性大 prompt 效果更好 |

### 🛠️ 动手操作

```bash
cd frontend
npm create vite@latest . -- --template vue
npm install axios
npm run dev
```

确认看到 Vite 启动页面后，进入下一步。

---

## Step 6：前端组件 —— 笔记列表与编辑器

### 🎯 目标

创建两个核心 Vue 组件：笔记列表页和笔记编辑页。

### 💬 Prompt

```
在我的 Vue 3 记事本前端中，我需要两个核心组件。请分别给我完整的代码：

### 组件一：NoteList.vue

功能：
- 页面加载时调用 getAllNotes() 获取所有笔记
- 以列表形式展示笔记标题和更新时间（格式化为 yyyy-MM-dd HH:mm）
- 点击笔记跳转到 NoteEditor 进行编辑（通过路由或事件）
- 有一个"新增笔记"按钮
- 每条笔记右侧有一个删除按钮
- 删除前弹出确认对话框

要求：
- 使用 <script setup> 语法
- 使用 onMounted 生命周期获取数据
- 样式简洁干净，不需要额外 UI 库

### 组件二：NoteEditor.vue

功能：
- 如果传入笔记 ID，则加载该笔记的数据进行编辑
- 如果没有 ID，则为新增模式
- 标题用 input 输入框
- 内容用 textarea 多行输入
- 保存按钮调用 createNote 或 updateNote
- 保存成功后跳转回列表页
- 取消按钮返回列表页

要求：
- 使用 <script setup> 语法
- 使用 vue-router 的 useRoute 获取参数，useRouter 进行跳转

注意：我的前端使用 Vue Router，所以请也告诉我如何配置路由：
- / → NoteList
- /note/:id? → NoteEditor（:id 可选）

请给我完整的 NoteList.vue, NoteEditor.vue, 以及 router/index.js 的代码。
```

### 🔍 你会看到什么

一个典型的组件结构：

```vue
<!-- NoteList.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { getAllNotes, deleteNote } from '../api/noteApi'

const router = useRouter()
const notes = ref([])

onMounted(async () => {
  const res = await getAllNotes()
  notes.value = res.data
})

const handleDelete = async (id) => {
  if (confirm('确定要删除这条笔记吗？')) {
    await deleteNote(id)
    notes.value = notes.value.filter(n => n.id !== id)
  }
}
</script>
```

### 💡 关键学习

| 观察点 | 为什么重要 |
|--------|-----------|
| 你描述了**组件的行为**而非代码细节 | "点击笔记跳转到 NoteEditor"——你说了"做什么"，AI 负责"怎么做" |
| 你告诉了 AI 你用的**技术约定** | `<script setup>`、`onMounted`、`vue-router` —— 这些上下文让 AI 生成更准确的代码 |
| 你明确说了路由规则 | `/note/:id?` —— `?` 表示可选参数，这是一个 Vue Router 的细节，不告诉 AI 它可能写错 |

### 🛠️ 动手操作

1. 创建 `src/router/index.js`
2. 创建 `src/components/NoteList.vue`
3. 创建 `src/components/NoteEditor.vue`
4. 修改 `src/main.js` 注册路由
5. 运行 `npm run dev` 查看效果（后端也要同时运行）

> **调试技巧**：如果页面空白，打开浏览器开发者工具（F12）的 Console 面板，把报错信息贴给 AI：
> "我的页面显示空白，控制台报错：[粘贴错误]，请帮我修复"

---

## Step 7：前后端联调 —— Axios 打通最后一公里

### 🎯 目标

确保前端能正确调用后端 API，数据能正常增删改查。

### 💬 Prompt

```
我的 Vue 3 记事本前端和后端 Spring Boot 联调时，请帮我检查以下常见问题：

1. CORS 配置：前端在 localhost:5173，后端在 localhost:8080
   - 后端的 @CrossOrigin 是否正确？
   - Spring Boot 是否需要额外的 CORS 配置类？

2. Axios 请求配置：
   - baseURL 设置为 http://localhost:8080 是否足够？
   - 跨域请求是否会发送 OPTIONS 预检请求？

3. 如果调用 API 时遇到 Network Error，可能是哪些原因？
   - 请列出排查步骤

4. 请给我一个最简单的测试方法：用 curl 验证后端是否正常工作

5. 请给我一个 App.vue 的完整代码，它应该：
   - 使用 <router-view> 显示当前路由对应的组件
   - 包含一个简单的导航栏（标题 + 返回按钮区域）
   - 样式整洁
```

### 🔍 你会看到什么

一个常见的 CORS 配置类：

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("http://localhost:5173")
                .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS");
    }
}
```

### 💡 关键学习

| 观察点 | 为什么重要 |
|--------|-----------|
| 你主动问了**常见问题** | AI 开发中，**预防性提问**能省掉大量调试时间 |
| 你让 AI 给你**排查步骤** | 比直接问"为什么不能访问"更好，AI 会给你系统性方法而不是猜测 |
| 你让 AI 给了 curl 测试命令 | 这让你能**分层验证**：先确认后端没问题，再查前端 |

---

## Step 8：集成与验证

### 🎯 目标

完整跑通全流程，验证每一个功能。

### 💬 Prompt

```
我的记事本项目前后端都写好了，请帮我生成一个完整的功能验证清单：

验证环境：
- 后端运行在 http://localhost:8080
- 前端运行在 http://localhost:5173

请按这个模板给我：

## 验证步骤

### 1. 启动顺序
- 先启动后端 → 日志显示 "Started Application in X seconds"
- 再启动前端 → 显示 "Local: http://localhost:5173"

### 2. API 验证（用 curl）
- 每条 API 的测试命令和期望输出

### 3. 功能验证（在浏览器中操作）
- 每一步操作和期望看到的结果

### 4. 边界情况
- 新增空标题会怎样？
- 删除不存在的笔记会怎样？
- 编辑时内容为空能保存吗？

### 5. 如果出现问题
- 后端问题怎么看日志
- 前端问题怎么看控制台
- 数据库文件在哪里，如何查看

请完整列出，用表格形式。
```

### 🔍 你会看到什么

一个类似这样的验证表格：

| 步骤 | 操作 | 期望结果 |
|------|------|---------|
| 1 | 打开 http://localhost:5173 | 看到空笔记列表 |
| 2 | 点击"新增笔记" | 跳转到编辑页面 |
| 3 | 输入标题和内容，点击保存 | 跳回列表，新笔记出现 |
| 4 | 点击笔记标题 | 进入编辑模式，加载已有内容 |
| 5 | 修改后保存 | 列表显示更新时间更新 |
| 6 | 点击删除 | 笔记从列表消失 |

### 💡 关键学习

| 观察点 | 为什么重要 |
|--------|-----------|
| 你让 AI 生成了**完整的验证清单** | 这是 QA 思维 —— 好程序员不只写代码，还会验证代码 |
| 你特意问了**边界情况** | 这是专业开发者和初学者的区别 |
| 你要求了**问题排查指引** | AI 不只是你的代码生成器，还可以是你的**运维助手** |

---

## 总结：提示词心法

恭喜你！通过 8 个步骤，你已经用提示词搭出了一个完整的 Web 应用。现在让我们总结一下这堂课真正的收获：

### 🧠 提示词金字塔

```
               ┌─────────────┐
               │  给足上下文   │  ← 技术栈、包名、路径
               ├─────────────┤
               │  分步提问     │  ← 一次只做一个模块
               ├─────────────┤
               │  描述行为     │  ← 说"做什么"不说"怎么做"
               ├─────────────┤
               │  要求完整     │  ← "请给出可直接粘贴的完整代码"
               ├─────────────┤
               │  给出口格式   │  ← 表格、代码块、JSON
               ├─────────────┤
               │  验证与追问   │  ← 拿结果去测试，报错就贴给 AI
               └─────────────┘
```

### 🛠️ 三条黄金规则

**规则 1：先问设计，再问代码**
> 让 AI 先出架构图、API 清单、组件树。你审核通过再往下走。
> 这相当于你当**产品经理**，AI 当**架构师**。

**规则 2：一次只问一个模块**
> 不要一个 prompt 就要整个项目。
> 数据库 → Service → Controller → 组件 → 联调，分层推进。
> 每一层的输出都是下一层的输入。

**规则 3：拿输出去跑，报错就贴回来**
> AI 给的代码一次跑通是理想，跑不通是常态。
> 把错误信息原样贴回去，说：
> "我按照你给的代码运行，出现以下错误：[粘贴]，请修复"
> —— 这是最实用的 prompt 调试技巧，没有之一。

### 📝 你的五个"救命 prompt"

遇到什么问题，就用什么 prompt：

| 场景 | Prompt 模板 |
|------|------------|
| 看不懂 AI 给的代码 | "请逐行解释这段代码的作用：[粘贴代码]" |
| 代码跑不通 | "我运行报这个错：[粘贴错误]，请分析原因并修复" |
| 想加功能 | "我想在现有代码上加一个功能：[描述]，请告诉我改哪些文件" |
| 代码看不懂 | "请给这段代码加上详细注释：[粘贴代码]" |
| 想优化 | "这段代码有哪些可以改进的地方？考虑性能和可读性：[粘贴代码]" |

### 🎓 最后的话

> 课程到此结束，但你真正的学习才刚刚开始。
>
> 提示词不是魔法咒语，而是一种**结构化沟通能力**。你和 AI 交流的方式，决定了你得到的结果质量。
>
> 今天的记事本只是一个起点。同样的方法，你可以用来做：
> - 一个记账本
> - 一个代办事项管理器
> - 一个博客系统
> - 任何一个你想到的小项目
>
> **别怕问 AI"笨问题"，也别怕它给的代码跑不通。**
> **把错误喂回去，把需求讲清楚，它是你最耐心的编程伙伴。**

---

*本教程由 AI 生成，但方法论来自真实开发经验。祝你编码愉快！*
