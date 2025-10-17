# Yu AI Agent - 智能AI助手平台

## 中文介绍

Yu AI Agent 是一个基于 Spring Boot 和 Vue.js 开发的智能AI助手平台，集成了多种AI服务和工具，支持多轮对话、RAG检索增强生成、文件操作、网络搜索等功能。

### 🚀 主要特性

- **多AI模型集成**: 支持通义千问（DashScope）、Ollama等多种大语言模型
- **RAG检索增强**: 集成向量数据库，支持知识库问答
- **智能工具调用**: 内置文件操作、网页抓取、终端操作、PDF生成等工具
- **对话记忆管理**: 基于文件的会话记忆持久化
- **恋爱咨询应用**: 内置恋爱咨询专家系统，提供个性化建议
- **前后端分离**: Spring Boot 后端 + Vue.js 前端
- **跨域支持**: 完整的CORS配置

### 🛠️ 技术栈

**后端:**
- Spring Boot 3.x
- Spring AI
- Maven
- Kryo序列化
- 通义千问API

**前端:**
- Vue.js 3
- Vite
- Element Plus UI
- Axios

### 📁 项目结构

```
yu-ai-agent/
├── src/main/java/com/yupi/yuaiagent/
│   ├── agent/          # AI智能体实现
│   ├── app/            # 应用层（恋爱咨询等）
│   ├── chatmemory/     # 对话记忆管理
│   ├── config/         # 配置类
│   ├── controller/     # REST控制器
│   ├── rag/            # RAG检索增强生成
│   └── tools/          # 工具集合
├── yu-ai-agent-frontend/  # Vue.js前端项目
└── src/main/resources/
    └── document/       # 知识库文档
```

### 🏃‍♂️ 快速开始

#### 后端启动

1. 克隆项目
```bash
git clone https://github.com/你的用户名/yu-ai-agent.git
cd yu-ai-agent
```

2. 配置API密钥
在 `src/main/resources/application-local.yml` 中配置：
```yaml
spring:
  ai:
    dashscope:
      api-key: 你的通义千问API密钥

search-api:
  api-key: 你的搜索API密钥
```

3. 启动后端服务
```bash
./mvnw spring-boot:run
```

#### 前端启动

1. 进入前端目录
```bash
cd yu-ai-agent-frontend
```

2. 安装依赖
```bash
npm install
```

3. 启动开发服务器
```bash
npm run dev
```

访问 http://localhost:5173 即可使用。

### 🎯 功能模块

- **智能对话**: 支持多轮对话，具备上下文理解能力
- **恋爱咨询**: 专业的恋爱建议和情感分析
- **文件操作**: 文件读写、PDF生成等
- **网络搜索**: 实时网络信息检索
- **知识库问答**: 基于向量数据库的专业问答

### 📝 许可证

MIT License

---

## English Description

Yu AI Agent is an intelligent AI assistant platform built with Spring Boot and Vue.js, integrating multiple AI services and tools with support for multi-turn conversations, RAG (Retrieval-Augmented Generation), file operations, web search, and more.

### 🚀 Key Features

- **Multi AI Model Integration**: Support for Tongyi Qianwen (DashScope), Ollama, and other large language models
- **RAG Enhancement**: Integrated vector database for knowledge base Q&A
- **Smart Tool Calling**: Built-in tools for file operations, web scraping, terminal operations, PDF generation, etc.
- **Conversation Memory**: File-based session memory persistence
- **Love Consultation App**: Built-in relationship counseling expert system with personalized advice
- **Frontend-Backend Separation**: Spring Boot backend + Vue.js frontend
- **Cross-Origin Support**: Complete CORS configuration

### 🛠️ Tech Stack

**Backend:**
- Spring Boot 3.x
- Spring AI
- Maven
- Kryo Serialization
- Tongyi Qianwen API

**Frontend:**
- Vue.js 3
- Vite
- Element Plus UI
- Axios

### 📁 Project Structure

```
yu-ai-agent/
├── src/main/java/com/yupi/yuaiagent/
│   ├── agent/          # AI Agent implementations
│   ├── app/            # Application layer (love consultation, etc.)
│   ├── chatmemory/     # Chat memory management
│   ├── config/         # Configuration classes
│   ├── controller/     # REST controllers
│   ├── rag/            # RAG retrieval-augmented generation
│   └── tools/          # Tool collections
├── yu-ai-agent-frontend/  # Vue.js frontend project
└── src/main/resources/
    └── document/       # Knowledge base documents
```

### 🏃‍♂️ Quick Start

#### Backend Setup

1. Clone the project
```bash
git clone https://github.com/your-username/yu-ai-agent.git
cd yu-ai-agent
```

2. Configure API keys
In `src/main/resources/application-local.yml`:
```yaml
spring:
  ai:
    dashscope:
      api-key: your-tongyi-qianwen-api-key

search-api:
  api-key: your-search-api-key
```

3. Start backend service
```bash
./mvnw spring-boot:run
```

#### Frontend Setup

1. Navigate to frontend directory
```bash
cd yu-ai-agent-frontend
```

2. Install dependencies
```bash
npm install
```

3. Start development server
```bash
npm run dev
```

Visit http://localhost:5173 to use the application.

### 🎯 Feature Modules

- **Intelligent Conversation**: Multi-turn conversations with context understanding
- **Love Consultation**: Professional relationship advice and emotional analysis
- **File Operations**: File reading/writing, PDF generation, etc.
- **Web Search**: Real-time web information retrieval
- **Knowledge Base Q&A**: Professional Q&A based on vector database

### 📝 License

MIT License
